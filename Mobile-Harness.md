# Mobile Harness

Mobile Harness is the top-level agent and workflow for taking a mobile app from an idea or approved task through implementation, verification, device proof, memory, and the next action.

Version `v1.0.37` adds the [[Enterprise Mobile Harness]] contract for governed runs with policy, risk, scope, rollback, hashed evidence, and machine-readable CI results. `BEGINNER_GUIDED` remains available for developers who have a rough idea but do not yet know which platform, stack, or development sequence to choose.

---

## Install

Install the full toolkit:

```bash
npx mobile-ai-agents@1.0.37 install --tool claude
```

Or install only Mobile Harness:

```bash
npx mobile-ai-agents@1.0.37 add agent mobile-harness --tool claude
npx mobile-ai-agents@1.0.37 add workflow mobile-harness --tool claude
```

Replace `claude` with `cursor`, `windsurf`, `copilot`, or `codex` when needed.

---

## When To Use It

Use Mobile Harness when you want the AI to keep ownership of the complete development loop:

- recommend a practical stack when the platform is undecided
- create or read product and design documents
- split work into small independently verifiable tasks
- select the most relevant specialist agent or skill
- implement one task at a time
- run build, lint/static-analysis, and test checks
- verify behavior against the PRD and design
- capture emulator, simulator, or device evidence
- save project context and one clear next action

Use APPFORGE alone when you only want discovery, a PRD, design plan, tasks, or roadmap. Use Mobile Harness when you want that plan implemented and proved.

For larger teams, use [[Enterprise Mobile Harness]] to add run identity, baseline commits, risk classification, scoped change budgets, protected paths, policy gates, accountable exceptions, rollback planning, and schema-backed evidence.

```bash
npx mobile-ai-agents@1.0.37 harness policy init --profile enterprise
npx mobile-ai-agents@1.0.37 harness policy validate
```

---

## Beginner-Guided Mode

Start with:

```text
Use MOBILE-HARNESS in BEGINNER_GUIDED mode.

App idea: A simple meal planner for busy parents.
Target platform: Not sure.
Experience: I know basic TypeScript and this is my first mobile app.
Goal: A polished demo.

Recommend the stack, explain why, create the planning documents,
and stop for approval before coding.
```

Mobile Harness asks only what it cannot infer:

1. What does the app do, and who is it for?
2. Does it target Android, iPhone, or both?
3. Which programming languages does the developer already know?
4. Is the goal a learning prototype, polished demo, or production app?

For a new project, common recommendations are:

| Situation | Default Recommendation |
|---|---|
| Android only | Kotlin + Jetpack Compose |
| iPhone/iPad only | Swift + SwiftUI |
| Android and iOS with TypeScript experience | React Native + Expo + TypeScript |
| Android and iOS with highly consistent custom UI | Flutter + Dart |
| Existing app | Keep the existing stack |

The recommendation includes its reason, alternatives, and tradeoff. Mobile Harness does not claim one stack is best for every app.

---

## Documents It Creates

Before implementation, beginner-guided mode creates or refreshes:

| Document | Purpose |
|---|---|
| `PRD.md` | User problem, smallest useful outcome, requirements, and product decisions |
| `DESIGN.md` | Screens, states, navigation, visual direction, accessibility, and screenshot plan |
| `TASKS.md` | Small ordered tasks with acceptance criteria and verification commands |
| `DEPENDENCIES.md` | Tools, libraries, services, environment variables, and setup blockers |
| `ROADMAP.md` | Milestones, task order, deferred scope, and release checkpoints |
| `MOBILE_MEMORY.md` | Decisions, progress, current task, blockers, and one next action |

Each document explains what it means in plain language. Implementation waits until the product plan, design, and task order are approved.

---

## Development Loop

```text
PLAN -> DESIGN -> TASK -> IMPLEMENT -> VERIFY -> DEVICE PROOF -> MEMORY -> NEXT ACTION
```

| Stage | What Happens |
|---|---|
| Plan | Select delivery profile and stack; create or read the PRD and roadmap |
| Design | Define screens, states, navigation, accessibility, and proof plan |
| Task | Select exactly one small task and its acceptance criteria |
| Implement | Route to the narrowest specialist and change only that task |
| Verify | Run platform review, build, lint/static analysis, tests, and `/prd-verification` |
| Device proof | Run `/mobile-mcp-qa` and record screenshots and results |
| Memory | Update `MOBILE_MEMORY.md`, reports, and Mobile Flight Recorder |
| Next action | Continue, fix a failure, or stop at a human decision |

Use `/mobile-app-design` for screens, navigation changes, redesigns, and reskins. Use `/prd-verification` before marking a task complete and `/mobile-mcp-qa` for real device or simulator evidence.

---

## Human Stop Gates

Mobile Harness stops and asks before:

- the first code change, until PRD/design/tasks are approved
- a product choice that materially changes the MVP
- credentials, signing keys, API keys, accounts, or private data
- destructive actions, irreversible migrations, or deletion of user work
- paid services, billing changes, purchases, or cost-incurring usage
- public deployment, store submission, production rollout, or release approval

At a stop gate it explains what is blocked, why the decision is needed, and the smallest action required from the user.

---

## Resume Later

At session end, Mobile Harness updates Mobile Memory and runs Mobile Flight Recorder. Resume with:

```text
Read MOBILE_AGENCY_CONTEXT.md and MOBILE_MEMORY.md if present.
Continue from Next Recommended Action.
Inspect changed files before editing and update the flight recorder before stopping.
```

---

## Output

Every cycle produces a `MOBILE_HARNESS_REPORT.md` containing the current loop stage, changed files, specialist review, build/tests, PRD verification, UI match, device QA, acceptance criteria, memory update, remaining issues, and one executable next action.

Governed enterprise runs additionally produce `.mobile-ai-agents/harness/runs/<runId>/result.json` and `evidence.json`. Every PASS claim references SHA-256 evidence, and high-risk work must include a tested rollback plan.

[[Home]] · [[Enterprise Mobile Harness]] · [[Agents]] · [[Workflows]] · [[Mobile App Design]]
