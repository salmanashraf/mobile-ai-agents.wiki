# Test your app from the CLI

Use **`/mobile-mcp-qa`** after implementing a feature. The main README demonstrates building a feature with **`/mobile-harness`**; this guide covers device testing separately.

## Alive API and device verification

[Watch the 37-second app recording and follow the verification guide](Alive-Android-Verification). This resumed run checks real local API failure/retry behavior, History counts and filters, and app-restart persistence. It is separate from the CLI session below.

## Watch the real CLI session

https://github.com/user-attachments/assets/cf3f56be-91c7-489d-a890-de0d7f49bab8

The recording replays actual timestamped CLI input/output, with pauses omitted. It shows setup, the test request, Mobile MCP calls, four device screenshots, and the result. Claude Code uses its screen-reader mode for a readable recording. The device account is synthetic and uses Firebase Emulator Suite.

## 1. Prepare your project

Install the toolkit once from your app folder:

```bash
npx mobile-ai-agents install
```

Prepare device testing for Claude Code:

```bash
npx mobile-ai-agents mobile-test --client claude
```

This configures Mobile MCP and creates `.mobile-ai-agents/MOBILE_TEST.md`. It prepares the test request; **it does not execute device QA by itself**. Open or restart Claude Code so it loads the connection. Start your emulator or connect your test phone.

For Codex or Cursor, use `--client codex` or `--client cursor` and ask the tool to read the generated test request. For Antigravity, use the [manual connection guide](https://github.com/salmanashraf/mobile-ai-agents/blob/main/docs/antigravity.md).

## 2. Describe the test

In Claude Code, run `/mobile-mcp-qa`, then enter a request like this:

```text
Test com.sa.alive on MobileAI_Pixel_9_Pro_API36.
The debug app is already installed and signed in to a synthetic test account.

On History, verify:
1. All shows the check-in history.
2. Check-ins selects the filter and shows check-ins.
3. Alerts shows a helpful empty state when there are no alerts.
4. Show all returns to the complete list.

Read the visible UI before each action. Capture a screenshot for each state
and save a plain-language pass/fail report. Do not clear data, sign out,
send messages, trigger alerts, or use another device.
Mark unavailable checks as unverified.
```

Replace the package ID, device name, and steps with your own app. Ask Mobile MCP to list devices first and use the exact returned device identifier.

An easier starting request is:

```text
Read .mobile-ai-agents/MOBILE_TEST.md and test this app.
Use my selected test device, capture screenshots, and report what passed,
failed, or remains unverified.
```

## 3. Inspect the evidence

The recorded run captured four screenshots and a report. All four requested UI states passed. The test account contained one check-in and no alerts, so this is limited evidence: it does not prove filtering a mixed history or displaying populated alerts. Unit and state-holder tests provide separate coverage for the feature's filtering rules.

TalkBack, rotation, restart, offline behavior, dark mode, other languages, and iOS were not verified in this QA run. A saved screenshot or a configured MCP server alone does not prove that the full app works.

The CLI report also disclosed a read-only density query against the second running emulator. No interaction or data change occurred there; keep device identifiers explicit and review tool calls when multiple devices are connected.

## Troubleshooting and reference

- [Android device setup](https://github.com/salmanashraf/mobile-ai-agents/blob/main/docs/android-device-setup.md)
- [Mobile MCP connection guide](https://github.com/salmanashraf/mobile-ai-agents/blob/main/docs/mobile-mcp.md)
- [QA skill and input format](https://github.com/salmanashraf/mobile-ai-agents/blob/main/skills/cross-platform/mobile-mcp-qa.md)
