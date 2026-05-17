---
name: openclaw-weixin-active-send
description: Use when OpenClaw must connect to Weixin/WeChat through openclaw-weixin, refresh QR login, debug missing outbound messages, or prove active message delivery.
---

# OpenClaw Weixin Active Send

## Overview

OpenClaw Weixin outbound delivery is conversation-scoped. A QR login proves the
account token, but a cold "active send" can still fail unless the gateway has a
fresh inbound context token for the target user.

## Workflow

1. Confirm local runtime and plugin state:

```powershell
pnpm openclaw config validate
pnpm openclaw gateway status --deep
pnpm openclaw channels status --probe
```

Expected: config valid, gateway reachable, `openclaw-weixin <accountId>:
enabled, configured, running`.

2. If login is expired or uncertain, refresh QR login:

```powershell
pnpm openclaw channels login --channel openclaw-weixin
pnpm openclaw gateway restart
```

Then re-run channel status. If config reload is skipped because of unrelated
legacy channel keys, repair config first. A common blocker is
`channels.onebot: unknown channel id`; remove only that stale channel key or run
`pnpm openclaw doctor --fix --non-interactive`, then validate and restart.

3. Treat CLI "success" as insufficient unless the plugin checks business return
codes. The Weixin backend can return HTTP 200 with a body such as `{"ret":-2}`.
That is a failed send, not success. Check logs:

```powershell
Get-Content "$env:LOCALAPPDATA\Temp\openclaw\openclaw-$(Get-Date -Format yyyy-MM-dd).log" -Tail 160 |
  Select-String 'openclaw-weixin|sendMessage|ret=|contextToken|outbound'
```

If installed plugin code still ignores `sendmessage` response bodies, patch
`sendMessage` to parse JSON and throw on non-zero `ret` or `errcode`.

4. Ensure a context token exists before claiming active delivery. After a fresh
QR login, ask the Weixin user to send any message to the bot, then wait for:

```powershell
Get-ChildItem "$env:USERPROFILE\.openclaw\openclaw-weixin\accounts\*.context-tokens.json"
```

The target should appear as `<userId>@im.wechat`. Logs should show
`inbound: from=...` and later outbound with `contextToken=...`, not
`contextToken missing`.

5. Send with the current account id and the bare Weixin user id:

```powershell
pnpm openclaw message send `
  --channel openclaw-weixin `
  --account <accountId> `
  --target "<userId>@im.wechat" `
  --message "OpenClaw Weixin delivery test $(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')" `
  --json
```

Do not use the session-key prefix (`group:` or `direct:`) as the target. The
target resolver expects the raw `@im.wechat` id.

## Failure Map

- `session expired (errcode -14)`: QR login is stale. Re-login and restart.
- `sendMessage ret=-2`: backend rejected the send, commonly because there is no
  current context token. Have the user message the bot once, then retry.
- CLI returns a `messageId` but Weixin receives nothing: inspect raw backend
  business response handling; older plugin builds may treat HTTP 200 as success.
- `Gateway not reachable`: repair/install/start gateway before channel checks.
- `config reload skipped (invalid config)`: fix config validity first; restart
  after repair.

## Verification

Minimum proof is all of:

- `pnpm openclaw config validate` passes.
- `pnpm openclaw channels status --probe` shows Weixin running.
- Logs show inbound context token capture for the target.
- The outbound send command exits 0 and logs `outbound: text sent OK`.
- The human confirms the message arrived in Weixin/WeChat.
