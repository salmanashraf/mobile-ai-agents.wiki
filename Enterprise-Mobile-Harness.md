# Enterprise Mobile Harness

Enterprise Mobile Harness adds reproducible, policy-governed execution to the normal PRD-to-device Mobile Harness loop. It is intended for teams that need to prove what changed, why it was allowed, which gates ran, who accepted an exception, and how a risky change can be recovered.

It does not claim regulatory certification. It provides versioned controls and evidence that an organization can connect to its own CI, review, retention, signing, and compliance systems.

---

## Install And Initialize

Install or update Mobile AI Agents:

```bash
npx mobile-ai-agents@1.0.37 install --tool claude
```

From the mobile app repository, initialize and validate policy:

```bash
npx mobile-ai-agents@1.0.37 harness policy init --profile enterprise
npx mobile-ai-agents@1.0.37 harness policy validate
```

Profiles:

- `startup` - lightweight scope and test controls
- `team` - shared review and verification defaults
- `enterprise` - ownership, protected paths, risk gates, evidence, and rollback
- `regulated` - enterprise gates plus privacy, retention, traceable approval, and release approval

Initialization is idempotent. It does not replace a customized `HARNESS_POLICY.json` unless `--force` is explicit. It also installs policy, result, and evidence schemas under `.mobile-ai-agents/harness/schemas/` for offline editor and CI validation.

---

## What Policy Controls

`HARNESS_POLICY.json` defines:

- default risk and path-based risk rules
- required gates for low, medium, high, and regulated changes
- product, engineering, security, and release owners
- build, static-analysis, unit-test, and integration-test commands
- protected files and modules
- evidence location, SHA-256 hashing, redaction terms, and retention
- whether exceptions are allowed, their maximum age, and gates that can never be waived

Start with the generated policy, then add real owners and repository commands before enforcing approvals.

---

## Governed Run Lifecycle

```text
PREFLIGHT
  -> create runId and immutable run directory
  -> record branch, baseline commit, dirty state, task source, and tool/model
  -> classify risk
  -> approve scope, protected paths, and change budget
PLAN -> DESIGN -> TASK -> IMPLEMENT
VERIFY REQUIRED GATES
  -> build, review, tests, PRD/UI/device/security checks as required
  -> compare actual changes with approved scope
  -> hash and redact evidence
RESULT
  -> MOBILE_HARNESS_REPORT.md
  -> result.json
  -> evidence.json
MEMORY -> NEXT ACTION
```

A material baseline or scope change starts a linked run instead of silently mixing evidence from different decisions.

---

## Risk Levels

| Risk | Typical Change | Minimum Handling |
|---|---|---|
| `low` | Documentation, copy, isolated visual token | Scope and focused tests |
| `medium` | Ordinary feature or local refactor | Platform review, static analysis, tests, PRD verification |
| `high` | Authentication, payments, permissions, sensitive storage, migrations, signing, CI | Owner approval, integration/device QA, security, supply-chain review, rollback |
| `regulated` | Health, finance, children, identity, controlled or retained personal data | High-risk gates plus privacy, retention, traceable approval, release approval |

The highest matching policy rule wins. Mobile Harness cannot lower risk to avoid a gate.

---

## Scope And Change Budget

Before editing, every governed run records:

- allowed paths or modules
- expected file count or bounded change budget
- protected paths
- existing unrelated worktree changes
- actual changed files and any out-of-scope files

Dependency, lockfile, generated-code, migration, signing, and CI changes require explicit treatment because their impact can exceed the visible source edit. Unrelated user changes are never absorbed into run evidence.

---

## Gate And Exception Semantics

| Status | Meaning |
|---|---|
| `PASS` | Evidence proves the required gate |
| `FAIL` | Evidence shows the requirement was not met |
| `BLOCKED` | A required dependency or decision prevents execution |
| `WAIVED` | Policy permits an accountable, temporary exception |
| `SKIPPED` | Allowed only when the gate is not required |

A waiver requires an ID, accountable owner, reason, tracking ticket, creation time, and expiry. Expired waivers fail. Security, privacy, rollback, release approval, or other policy-listed gates can be made non-waivable.

---

## Evidence And Results

Every `PASS` claim references evidence IDs rather than prose alone. Each evidence entry contains:

- relative path and evidence type
- UTC timestamp and producer
- SHA-256 hash
- command or source
- redaction state

Credentials, authorization headers, cookies, tokens, private keys, personal data, production payloads, and customer screenshots must be removed before evidence is stored or hashed. Mobile Harness never invents missing command output, screenshots, approvals, or device results.

Each run produces:

| Artifact | Audience |
|---|---|
| `MOBILE_HARNESS_REPORT.md` | Developers, reviewers, product, QA |
| `.mobile-ai-agents/harness/runs/<runId>/result.json` | CI, governance, dashboards, audit systems |
| `.mobile-ai-agents/harness/runs/<runId>/evidence.json` | Traceable command, test, review, screenshot, approval, and rollback evidence |

---

## Rollback

High and regulated changes define rollback before implementation:

- failure trigger
- accountable owner
- exact revert, feature-flag, configuration, or data-recovery action
- validation command and expected result
- maximum recovery time
- backup/restore evidence for data migrations
- forward-fix limit when rollback cannot restore state

Git revert alone is not proof that a data migration can be recovered.

---

## CI Gate

After schema validation, CI can require a passing result, no out-of-scope files, and no failed or blocked gate:

```bash
jq -e '
  .status == "PASS" and
  (.scope.outOfScopeFiles | length == 0) and
  all(.gates[]; .status == "PASS" or .status == "WAIVED")
' .mobile-ai-agents/harness/runs/$RUN_ID/result.json
```

Archive the run directory using the organization's normal artifact access and retention policy.

---

## Recommended Adoption

1. **Observe:** generate results and evidence without blocking merges.
2. **Enforce scope and tests:** enable low/medium gates for one repository.
3. **Add ownership:** require approval for protected paths and high-risk domains.
4. **Add device and security gates:** connect Mobile MCP, security, and dependency review.
5. **Regulated profile:** involve privacy, legal, security, and release owners and align retention with policy.

---

## Prompt

```text
Use MOBILE-HARNESS in PRODUCTION_READY_MVP mode.
Load HARNESS_POLICY.json and enforce the Enterprise Execution Contract.
Create a governed run for TASKS.md task <id>.
Do not edit until run identity, baseline commit, risk, scope, change budget,
protected paths, required gates, and rollback requirements are recorded.
Produce MOBILE_HARNESS_REPORT.md, result.json, and evidence.json.
Stop on any missing required owner, forbidden waiver, out-of-scope change,
unredacted secret, or failed required gate.
```

Repository guide: [docs/mobile-harness-enterprise.md](https://github.com/salmanashraf/mobile-ai-agents/blob/main/docs/mobile-harness-enterprise.md)

[[Home]] · [[Mobile Harness]] · [[Workflows]] · [[Android Device QA Setup]]
