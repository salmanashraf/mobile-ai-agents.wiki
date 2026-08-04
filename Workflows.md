# Workflows

Workflows chain agents and skills into full mobile engineering loops. Use a workflow when a task needs multiple stages, evidence, or handoff.

---

## How To Use A Workflow

```text
Use the workflow at workflows/<name>.md.

GOAL:
<what you want done>

CONTEXT:
<PRD, issue, files, build command, device info, logs, screenshots>
```

Installed workflows can also be used as slash commands or copied into your AI tool.

---

## All Workflows

| Workflow | File | Use When | Output |
|---|---|---|---|
| `feature-ship` | `workflows/feature-ship.md` | Turn a feature ticket into implementation, review, tests, and PR notes | Feature shipping plan/report |
| `release-cycle` | `workflows/release-cycle.md` | Run feature freeze through release checks and rollout | Release readiness sequence |
| `game-level` | `workflows/game-level.md` | Build/review a Unity or Unreal gameplay level flow | Game design, perf, test guidance |
| `crash-to-fix` | `workflows/crash-to-fix.md` | Go from crash alert to fix, regression test, and deploy | Root cause, fix, test, monitor plan |
| `ci-setup` | `workflows/ci-setup.md` | Generate mobile CI/CD configuration | GitHub Actions/Bitrise/Fastlane setup |
| `new-screen` | `workflows/new-screen.md` | Build a new screen from spec/design | UI implementation and review loop |
| `new-project-setup` | `workflows/new-project-setup.md` | Start a new mobile app with architecture, CI, security baseline | Setup checklist and starter plan |
| `app-launch` | `workflows/app-launch.md` | Prepare a mobile app for store launch | Security, performance, listing, release checks |
| `perf-sprint` | `workflows/perf-sprint.md` | Run a focused performance improvement cycle | Baseline, fixes, measurements |
| `mobile-memory-workflow` | `workflows/mobile-memory-workflow.md` | Preserve and resume project context | Mobile Memory checkpoint |
| `issue-to-agent` | `workflows/issue-to-agent.md` | Convert a GitHub issue into the right agent/skill execution plan | `ISSUE EXECUTION PLAN` |
| `device-proof-report` | `workflows/device-proof-report.md` | Turn Mobile MCP evidence into durable proof | `DEVICE_QA_REPORT.md` |
| `appforge-workflow` | `workflows/appforge-workflow.md` | Go from app idea to PRD, design, tasks, QA, Play Store prep | Product and implementation artifacts |
| `mobile-mcp-qa` | `workflows/mobile-mcp-qa.md` | Verify a mobile flow on a device, emulator, or simulator | `MOBILE_MCP_QA_REPORT.md` |
| `mobile-harness` | `workflows/mobile-harness.md` | Orchestrate PRD, build, tests, UI match, device QA, reports | `MOBILE_HARNESS_REPORT.md` |

---

## Device Proof Report

Use `device-proof-report` after `/mobile-mcp-qa` when you need evidence a teammate or reviewer can inspect later.

It records:

- build installed and app launched
- device, OS, orientation, app id, build, commit
- actions performed
- screenshots and what each screenshot proves
- assertions with PASS/FAIL/BLOCKED results
- crashes/logs
- accessibility and performance notes
- issues with repro steps and suggested fixes

Use it for PR reviews, release gates, bug fixes, screenshot validation, and Mobile Harness task completion.

---

## Issue To Agent

Use `issue-to-agent` when a GitHub issue needs to become executable work. It classifies the issue type, chooses the right agent/skills, names likely files, creates an implementation plan, and defines verification and done criteria.

Supported issue types include:

- new feature
- crash
- ANR
- memory leak
- UI bug
- security issue
- release task
- store listing
- CI/CD task
- documentation

[[Home]] · [[Agents]] · [[Skills and Prompts]]
