# Android Device QA Setup

Use these commands before `/mobile-mcp-qa` to verify Android tooling, configure Mobile MCP without overwriting existing settings, and record the project flow to test.

## Prerequisites

- Node.js 18 or newer
- Android Studio with Android SDK Platform-Tools
- Android Emulator with an AVD, or an authorized physical device
- Claude Code, Cursor, Windsurf, or Codex

## Check The Environment

Run from the Android, Flutter, or React Native project:

```bash
npx mobile-ai-agents doctor --platform android
```

The doctor checks the SDK location, `adb`, connected devices, emulator AVDs, Mobile MCP settings, project config, and configured APK. Each warning or failure includes the next action.

For CI or scripts:

```bash
npx mobile-ai-agents doctor --platform android --json
```

A failed required check returns exit code `1`. Warnings allow the command to succeed while showing what is not ready yet.

## Configure Mobile MCP

Choose the client you use:

```bash
npx mobile-ai-agents mcp setup --client claude
npx mobile-ai-agents mcp setup --client cursor
npx mobile-ai-agents mcp setup --client windsurf
npx mobile-ai-agents mcp setup --client codex
```

This adds `@mobilenext/mobile-mcp@latest` while preserving existing settings and MCP servers. It is idempotent, so running the same setup again does not duplicate or rewrite an already-correct entry.

| Client | Default config file |
|---|---|
| Claude Code | `<project>/.mcp.json` |
| Cursor | `<project>/.cursor/mcp.json` |
| Windsurf | `~/.codeium/windsurf/mcp_config.json` |
| Codex | `~/.codex/config.toml` |

Restart the AI client after setup so the new server is loaded.

## Define The Project Flow

```bash
npx mobile-ai-agents mcp config init \
  --app-id com.example.app \
  --apk app/build/outputs/apk/debug/app-debug.apk \
  --device auto \
  --flow "Launch app|Open settings|Enable notifications|Restart app"
```

This creates `.mobile-ai-agents/android-device.json` with:

- Android application ID
- APK path
- automatic, named-emulator, or serial device selection
- ordered test steps
- boot and action timeouts
- screenshot and report evidence directory

Validate after manual edits:

```bash
npx mobile-ai-agents mcp config validate
npx mobile-ai-agents mcp config validate --json
```

## Run The Skill

When the doctor has no failures, invoke:

```text
/mobile-mcp-qa
```

Use `device-proof-report` after the QA pass when you need a durable `DEVICE_QA_REPORT.md` with screenshots, assertions, logs, bugs, and pass/fail evidence.

## Troubleshooting

| Result | What to do |
|---|---|
| SDK not found | Set `ANDROID_HOME` or `ANDROID_SDK_ROOT` to the installed SDK. |
| `adb` not found | Install Platform-Tools and add `<sdk>/platform-tools` to `PATH`. |
| No ready device | Start an AVD or connect and authorize a physical device. |
| No AVD configured | Create one in Android Studio Device Manager. |
| Mobile MCP missing | Run `mcp setup --client <client>`, then restart that client. |
| Invalid project config | Run `mcp config validate` and fix every listed field. |
| APK missing | Build the configured APK before running device QA. |

The current commands prepare and validate device QA. Automated CLI execution of the recorded flow is the next phase in [issue #54](https://github.com/salmanashraf/mobile-ai-agents/issues/54).

Full repository guide: [docs/android-device-setup.md](https://github.com/salmanashraf/mobile-ai-agents/blob/main/docs/android-device-setup.md)
