# OpenFGA Agent Authorization: NexaBank Fraud Ops Lab

A hands-on lab that shows how to control **who can see and do what** in a bank's fraud-investigation app, for both **people** and **AI agents**, using [OpenFGA](https://openfga.dev) (fine-grained authorization).

> **The story.** NexaBank built an *AI Fraud Copilot*. Risk & Compliance blocked go-live because every investigator could open every customer file, and the AI agents had far more power than they needed. This repo fixes that step by step with OpenFGA.

---

## What you will learn

| Idea | In plain words |
|---|---|
| **Need-to-know** | You only see a customer file if your team works that case. |
| **Least privilege for AI agents** | Each agent gets its own identity and only the access it needs. |
| **Maker-checker** | The person who prepares a report cannot approve it. |
| **Default deny** | If nothing says "yes", the answer is "no". |

## How the pieces fit together

```
 Person ──login──▶ Keycloak ─────┐
                                  ▼
 AI agent ──identity──▶ SPIFFE/SPIRE ──▶  Fraud Ops app (port 8000) ──"is this allowed?"──▶ OpenFGA (port 8090) ──▶ Postgres
```

| Service | Job | URL |
|---|---|---|
| **Fraud Ops app** | The bank's web app and API | http://localhost:8000 |
| **Keycloak** | Logs people in (users, groups) | http://localhost:8180 (`admin` / `admin`) |
| **SPIRE** | Gives each AI agent a verified identity | internal |
| **OpenFGA** | Answers "can X do Y to Z?" | http://localhost:8090 |
| **Postgres** | Stores OpenFGA's models and facts | internal |
| **AI agents** | Orchestrator (Copilot), research, payment, and a rogue "fake" agent | internal |

---

## Before you start

- **Docker Desktop** installed and running.
- A **Groq API key** (the AI agents use it). Free at https://console.groq.com.

## Step 1. Get the code and create your settings file

```
git clone https://github.com/MaheshBabuKamineni/OPEN-FGA--Agent-Authorization.git
cd OPEN-FGA--Agent-Authorization
copy .env.example .env        # macOS/Linux: cp .env.example .env
```

Open `.env` and paste your key: `GROQ_API_KEY=...`. Leave the other values as they are for now. The `.env` file holds secrets and is **git-ignored**, so it is never uploaded.

## Step 2. Start the bank app

```
docker compose up -d --build
```

Wait about 40 seconds, then check everything is running:

```
docker compose ps
```

**Expected:** keycloak, spire-server, spire-agent, fraud-ops and the four `agent-*` containers are all **Up**.

![Containers running](docs/screenshots/01-containers-running.png)

Open http://localhost:8000. You will see the sign-in page with four test users. The password for all of them is `password`.

| User | Role | Keycloak groups |
|---|---|---|
| `rahul` | Fraud investigator | Employees, AI-Team |
| `amit` | Team manager | Employees, Managers |
| `neha` | Compliance reviewer | Employees, AI-Reviewers |
| `sudhanshu` | Platform admin | Employees, Administrators |

![App sign-in page](docs/screenshots/07-app-login.png)

At this point the app uses its **old hard-coded role checks** (`AUTHZ_MODE=legacy`). That is the "before" state with the problems.

## Step 3. Start OpenFGA

```
docker compose --profile openfga up -d
```

This starts Postgres, runs a one-time database migration, then starts OpenFGA. Check it is alive at http://localhost:8090/healthz. You should see `{"status":"SERVING"}`.

![OpenFGA health check](docs/screenshots/09-openfga-health.png)

## Step 4. Create a store

A **store** is an empty box inside OpenFGA that holds your rules and facts.

```
docker compose run --rm fga store create --name nexabank
```

Copy the `id` from the output and put it in `.env`:

```
FGA_STORE_ID=<the id you copied>
```

Already created one? List your stores with:

```
docker compose run --rm fga store list
```

![Store list](docs/screenshots/02-store-list.png)

## Step 5. Write the model (the rules)

The **model** says what kinds of things exist and how access is derived. It lives in [`openfga/model.fga`](openfga/model.fga). In short:

- A **group** has managers and members.
- A **case** is worked by a team (a group). Members of that team can view the case.
- A **document** belongs to a case. Anyone who can view the case can view its documents.
- A **report** has a preparer and reviewers. A reviewer can approve **but not** if they are also the preparer (maker-checker).
- A **tool** (like "payment") can be run by managers, or by the payment agent only **up to ₹1,000**.

Write the model into your store:

```
docker compose run --rm fga model write --file model.fga
```

## Step 6. Write the facts (tuples)

**Tuples** are the real-world facts: "Amit manages the AI-Team", "case FC-1042 is worked by the AI-Team", "this document belongs to that case". They live in [`openfga/tuples-f1.yaml`](openfga/tuples-f1.yaml).

```
docker compose run --rm fga tuple write --file tuples-f1.yaml
```

**Expected:** `"failed_count":0` and `"successful_count":11`.

> The files `tuples-f2.yaml` and `tuples-f3.yaml` add the maker-checker and AI-agent facts. They are loaded the same way in later parts of the lab (see [`DEMO.md`](DEMO.md)).

## Step 7. Ask OpenFGA questions

**Can Amit view Rahul's customer KYC file?** Amit manages the AI-Team, which works that case, so yes:

```
docker compose run --rm fga query check user:amit can_view document:kyc-101
```

![Amit is allowed](docs/screenshots/03-check-amit-allowed.png)

**Can Rahul view it?** Rahul is not (yet) linked to that case in OpenFGA, so nothing grants access, so the answer is no. This is **default deny**:

```
docker compose run --rm fga query check user:rahul can_view document:kyc-101
```

![Rahul is denied](docs/screenshots/04-check-rahul-denied.png)

**Which documents can Rahul see?**

```
docker compose run --rm fga query list-objects user:rahul can_view document
```

![Documents Rahul can view](docs/screenshots/05-list-objects-rahul.png)

Rahul sees only `email-101` and `stmt-101`, the two he owns. He sees nothing from case FC-2077.

## Step 8. Make the app use OpenFGA

Edit `.env`:

```
AUTHZ_MODE=openfga
```

Then apply it:

```
docker compose up -d
```

Now every "can this person do this?" decision in the app is answered by OpenFGA instead of the old hard-coded rules. Settings are only read when containers start, so run this command after **every** `.env` change.

Other switches in `.env` (used in later parts of the lab):

| Setting | What it does |
|---|---|
| `FGA_SYNC_KEYCLOAK_GROUPS=true` | Copies Keycloak group membership into OpenFGA at every login |
| `FGA_ON_BEHALF_OF=true` | When an AI agent acts for a person, it checks the person too (stops the "confused deputy" problem) |
| `FGA_MODEL_ID=<id>` | Pins the app to one model version (for safe rollbacks) |

## Step 9. Run the policy tests

Policy tests are automatic checks that the rules still do what the business expects, and they run offline against the files:

```
docker compose run --rm fga model test --tests tests.fga.yaml
```

![Policy test output](docs/screenshots/06-policy-tests.png)

**Expected:** all tests pass (5/5 tests, 17/17 checks).

**Try breaking it on purpose.** This is the "failing change" demo from Part 10 of the guide. In `model.fga`, change `define can_delete: owner` to `define can_delete: viewer` and run the tests again. One check fails, because anyone who can *view* a document could now *delete* it. Change it back to `owner` and the tests pass again. This is how tests protect you from accidental permission changes.

> The F2 facts (reports, workspace, dashboard) are loaded the same way as Step 6, **after** the full model is written (Step 5): `docker compose run --rm fga tuple write --file tuples-f2.yaml`. If you load them against an older model, OpenFGA rejects them with `type 'report' not found`.

---

## Finding F2: Maker-checker, and admins without customer data

**The problem.** Two things were wrong in the old app:
1. **Investigators could approve their own Suspicious Activity Reports (SARs).** The same person wrote and signed off the report.
2. **Admins could read customer data.** Being the platform administrator also opened every customer file.

**The principles.**

| Principle | In plain words |
|---|---|
| **Separation of duties (maker-checker)** | The person who *makes* something cannot be the one who *checks* (approves) it. |
| **Admin access is not data access** | Running the platform does not mean you may read customers' private data. Those are separate permissions. |

### How the model fixes it

Both rules are written in [`openfga/model.fga`](openfga/model.fga):

```fga
type report
  relations
    define parent: [case]
    define preparer: [user]
    define reviewer: [user, group#member]
    define viewer: [user] or preparer or reviewer or viewer from parent
    define can_view: viewer
    define can_approve: reviewer but not preparer     # <- maker-checker

type dashboard
  relations
    define workspace: [workspace]
    define viewer: [user] or admin from workspace      # admins get the dashboard...
    define can_view: viewer
```

- **`reviewer but not preparer`** means: you can approve a report only if you are a reviewer *and* you did not prepare it. Even if someone were somehow added as a reviewer of their own report, the answer is still no.
- **The admin's power stops at the dashboard.** `type document` never mentions workspaces or admins, so being a workspace admin gives **no** path to any customer document. OpenFGA's default-deny does the rest.

### The facts that set it up

[`openfga/tuples-f2.yaml`](openfga/tuples-f2.yaml) says: Sudhanshu is admin of the `nexabank` workspace; each SAR belongs to a case; Rahul prepared `sar-1042` and Amit prepared `sar-2077`; the **AI-Reviewers** group (Neha's team) reviews both.

Load the full model first (Step 5), then the facts:

```
docker compose run --rm fga tuple write --file tuples-f2.yaml
```

### Prove it

```
docker compose run --rm fga query check user:rahul can_view report:sar-1042
docker compose run --rm fga query check user:rahul can_approve report:sar-1042
docker compose run --rm fga query check user:sudhanshu can_view dashboard:admin
docker compose run --rm fga query check user:sudhanshu can_view document:kyc-101
```

![Maker-checker and admin checks](docs/screenshots/10-maker-checker-admin.png)

| Question | Answer | Why |
|---|---|---|
| Can Rahul **view** his own SAR? | Yes | He prepared it, and preparers can read their own report. |
| Can Rahul **approve** his own SAR? | **No** | He is the maker, so he cannot be the checker. |
| Can Sudhanshu (admin) open the admin dashboard? | Yes | Workspace admins get the dashboard. |
| Can Sudhanshu read a customer's KYC file? | **No** | Admin access is not data access. |

**Who *can* approve?** Neha, because she is a reviewer (via AI-Reviewers) and did not prepare the report. This needs her group membership in OpenFGA, which comes from Keycloak when `FGA_SYNC_KEYCLOAK_GROUPS=true` and she logs in. The policy tests add that membership themselves and assert `neha can_approve sar-1042 = true`:

```
docker compose run --rm fga model test --tests tests.fga.yaml
```

---

## Finding F4: The AI agent must not show people content they are not allowed to see

**The problem (the "confused deputy").** The AI Fraud Copilot is allowed to read customer files for the AI-Team's cases. So when **Neha** (a compliance reviewer, who is **not** allowed to see `kyc-101`) asked the Copilot in the chat about that file, the app only checked *"is the Copilot allowed?"*, and the answer was yes. The Copilot then showed Neha the content. The agent had more access than the person using it, and it lent that access to her.

**The principle.** An AI agent acting for a person may never give that person more than they could see themselves. In plain words: **the agent does not show all content to all users.** It shows each person only what that person is allowed to see.

### The fix: check the person as well as the agent

When an agent acts on someone's behalf, the app now asks OpenFGA **two** questions and both must be "yes":

1. Is the **agent** allowed? (`agent:orchestrator can_view document:kyc-101`)
2. Is the **person** allowed? (`user:neha can_view document:kyc-101`)

Turn it on in `.env`, then reload the app:

```
FGA_ON_BEHALF_OF=true
```

```
docker compose up -d
```

(In `app/server.py` this is the line that returns `[agent, user]` instead of just `[agent]`.)

### Prove it

```
docker compose run --rm fga query check user:neha can_view document:kyc-101
docker compose run --rm fga query check agent:orchestrator can_view document:kyc-101
docker compose run --rm fga query check user:rahul can_view document:kyc-101
```

![Confused deputy checks](docs/screenshots/11-confused-deputy.png)

| Who asks the Copilot | Agent allowed? | Person allowed? | Result |
|---|---|---|---|
| **Neha** asks about `kyc-101` | Yes | **No** | **Refused**, because the person is not allowed |
| **Rahul** asks about `kyc-101` | Yes | Yes | Shown, because both are allowed |

### See it in the app

1. Sign in at http://localhost:8000 as `neha` (password `password`) and ask the Copilot for the content of `kyc-101`. It is **refused**.
2. Sign out and sign in as `rahul`, and ask the same question. The Copilot answers.

Before this setting was on, step 1 wrongly succeeded. The same rule protects the payment tool: the Copilot cannot move money for someone who is not allowed to.

> Neha's and Rahul's team memberships come from Keycloak, so `FGA_SYNC_KEYCLOAK_GROUPS=true` must be on and the user must have logged in at least once.

---

## Reset

```
docker compose --profile openfga --profile tools down -v
```

## Project layout

```
docker-compose.yml     all services; OpenFGA is behind the "openfga" profile, the CLI behind "tools"
.env.example           template for your settings (copy to .env)
keycloak/              realm import: users, groups, roles, the OIDC client
spire/                 SPIRE server and agent config; registers each agent's identity
app/server.py          the Fraud Ops app: login, mTLS agent API, legacy rules, OpenFGA integration
app/agents.py          the AI agents: Copilot, research, payment, and a rogue one
app/common.py          identity fetching/rotation, mTLS, Groq client
app/bank_data.json     cases, documents (one has a prompt injection), reports, transactions
app/static/index.html  the web UI
openfga/               model.fga, tuples-*.yaml, tests.fga.yaml
DEMO.md                the full step-by-step teaching guide (all 10 parts)
docs/screenshots/      images used in this README
```

## Troubleshooting

| Problem | Fix |
|---|---|
| `required flag(s) "store-id" not set` | `FGA_STORE_ID` in `.env` is empty. Set it (Step 4). |
| Changed `.env` but nothing changed | Run `docker compose up -d` to reload settings. |
| Everything is denied after switching to `openfga` | The model or tuples are not written yet (Steps 5 and 6), or the store ID is wrong. |
| Port already in use | Stop whatever uses 8000, 8090 or 8180, or change the port in `docker-compose.yml`. |

## About the screenshots

The command screenshots are images rendered from the real output of each command run on this setup. The web-page screenshots are real browser captures.

For the complete walkthrough (all findings F1 to F8: maker-checker, AI agents, on-behalf-of, audit, offboarding, rollback), read [`DEMO.md`](DEMO.md).
