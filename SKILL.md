---
name: claude-model-launcher
description: 'Configure Claude Code to launch third-party LLM backends (GLM / DeepSeek / Qwen / Kimi / etc.) via their Anthropic-compatible endpoints. Creates per-provider launcher scripts (`~/.claude/claude-<name>.sh` and `.ps1`) plus matching shell aliases so the user can run `glm`, `ds`, `qwen`, etc. to start Claude Code with that backend. Trigger on: "add <provider> to claude code", "配一个 <模型> 启动器", "加一个 <模型> 的启动方式", "给 claude code 接入 <模型>", "多模型启动器", "切换模型", "how do I use <provider> with claude code", "configure <provider> backend". Also use when the user reports a 403/invalid-key error from a third-party Anthropic-compatible endpoint — the fix is almost always a wrong BASE_URL (see Known Endpoints).'
---

# Claude Code Multi-Model Launcher

> This file is **agent-facing instructions** consumed by Claude Code at runtime. If you are a human looking for install / usage docs, read [README.md](README.md) instead (Chinese).

Claude Code reads the env vars `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN`, and `ANTHROPIC_MODEL` (plus per-slot overrides) at startup. Many third-party providers (z.ai, DeepSeek, Alibaba Bailian, Moonshot, etc.) expose an Anthropic-compatible endpoint, so pointing those env vars at the provider + launching `claude` is all it takes to route every request through that backend.

This skill installs one launcher per provider so the user can switch backends by typing a short command (`glm`, `ds`, `qwen`, ...).

## Workflow

1. **Confirm what the user wants.** Ask (if unclear):
   - Which provider? (GLM / DeepSeek / Qwen / Kimi / custom)
   - API key.
   - Preferred alias name (default: short provider abbreviation).
   - OS / shell (Windows + Git Bash + PowerShell is the common case; Mac/Linux bash/zsh also supported).

2. **Look up the endpoint.** Use the **Known Endpoints** table below. If the provider is not listed, ask the user for the doc URL and use `WebFetch` / `WebSearch`. **Do not guess endpoint URLs.**

3. **Create the launcher script(s).** Location: `~/.claude/claude-<alias>.{sh,ps1}`. The `.sh` is for Git Bash / macOS / Linux; the `.ps1` is for Windows PowerShell. On Windows both should be created so either shell works.

4. **Wire up shell aliases.**
   - Git Bash / bash / zsh: append `alias <alias>='~/.claude/claude-<alias>.sh'` to `~/.bashrc` (or `~/.zshrc`).
   - PowerShell: append a `function <alias> { & "$env:USERPROFILE\.claude\claude-<alias>.ps1" @args }` block to `$PROFILE` (create the profile dir if missing — it often doesn't exist on a fresh Windows install).

5. **Tell the user to open a NEW shell window** (aliases/functions do not load into existing sessions) and run `<alias>` to test. Warn that a 403 usually means a wrong `BASE_URL` or a key from the wrong plan tier.

6. **Never embed the user's API key in chat output after the fact.** If the user has pasted a key into conversation, remind them once to rotate if they are worried about shoulder-surfing or screenshot leaks — do not nag on every turn.

## Script Templates

**`~/.claude/claude-<alias>.sh`** (Unix shell):

```bash
#!/bin/bash
# Launch Claude Code with <Provider> backend
export ANTHROPIC_AUTH_TOKEN="<API_KEY>"
export ANTHROPIC_BASE_URL="<BASE_URL>"
export ANTHROPIC_MODEL="<DEFAULT_MODEL>"
export ANTHROPIC_DEFAULT_OPUS_MODEL="<OPUS_SLOT_MODEL>"
export ANTHROPIC_DEFAULT_SONNET_MODEL="<SONNET_SLOT_MODEL>"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="<HAIKU_SLOT_MODEL>"
# Optional: small/fast background model, subagent model, provider-specific tuning
claude "$@"
```

Make it executable via `chmod +x`.

**`~/.claude/claude-<alias>.ps1`** (PowerShell):

```powershell
# Launch Claude Code with <Provider> backend
$env:ANTHROPIC_AUTH_TOKEN = "<API_KEY>"
$env:ANTHROPIC_BASE_URL = "<BASE_URL>"
$env:ANTHROPIC_MODEL = "<DEFAULT_MODEL>"
$env:ANTHROPIC_DEFAULT_OPUS_MODEL = "<OPUS_SLOT_MODEL>"
$env:ANTHROPIC_DEFAULT_SONNET_MODEL = "<SONNET_SLOT_MODEL>"
$env:ANTHROPIC_DEFAULT_HAIKU_MODEL = "<HAIKU_SLOT_MODEL>"
claude @args
```

PowerShell execution policy must allow local scripts (`RemoteSigned` or `Unrestricted` for CurrentUser). Check with `Get-ExecutionPolicy -Scope CurrentUser`; if it is `Restricted`, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

## Known Endpoints

These values were verified against official provider docs. Keep this table updated.

| Provider | `ANTHROPIC_BASE_URL` | Key prefix | Typical model names |
|---|---|---|---|
| **z.ai (GLM)** | `https://api.z.ai/api/anthropic` | regular | `glm-5.1` |
| **DeepSeek** | `https://api.deepseek.com/anthropic` | `sk-...` | `deepseek-v4-pro` (Opus/Sonnet), `deepseek-v4-flash` (Haiku) |
| **Alibaba Bailian — Coding Plan (monthly subscription)** | `https://coding.dashscope.aliyuncs.com/apps/anthropic` | **`sk-sp-...`** | `qwen3.6-plus`, `qwen3.6-flash`, `qwen3-coder-next` |
| **Alibaba Bailian — pay-as-you-go** | `https://dashscope.aliyuncs.com/apps/anthropic` | `sk-...` | same as above |
| **Moonshot / Kimi** | `https://api.moonshot.cn/anthropic` | `sk-...` | `kimi-k2-...` (confirm current name from Moonshot docs) |

### Slot-mapping guidance

Claude Code requests different model slots depending on the task. Ask the provider's docs for their recommendation; if none, default to:
- `OPUS` / `SONNET` → the provider's strongest coding model.
- `HAIKU` / `SMALL_FAST` → the provider's cheapest/fastest model (used for summarization, titling, background work).
- `CLAUDE_CODE_SUBAGENT_MODEL` → same as Opus/Sonnet (subagents do heavy work).

### Provider-specific gotchas

- **Alibaba Bailian Coding Plan keys (`sk-sp-...`) MUST use the `coding.dashscope.aliyuncs.com` subdomain.** Mixing a `sk-sp-` key with the generic `dashscope.aliyuncs.com` endpoint (or vice versa) returns 403 invalid-key. The Coding Plan also only works in coding tools (Claude Code, Qwen Code) — `curl` / Postman will be rejected.
- **DeepSeek** recommends `CLAUDE_CODE_EFFORT_LEVEL=max`, `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK=1` for better coding-agent quality. Add these for DeepSeek launchers.
- **z.ai** requires setting every model slot explicitly (Opus/Sonnet/Haiku), otherwise Claude Code may fall back to Anthropic defaults and error out.
- **Model names change fast.** If a request 404s on model-not-found, re-check the provider's current model catalog.

## Verifying the Setup

After installing, have the user:

1. Open a NEW shell window.
2. Run the alias (e.g. `ds`). Claude Code should start; run `/status` inside it to confirm the active endpoint.
3. If it still falls through to Anthropic's official endpoint, it usually means:
   - They reused an old window (env vars not loaded).
   - `~/.bashrc` is not being sourced (check `~/.bash_profile` chains to it).
   - `$PROFILE` path does not match the PowerShell edition in use (Windows PowerShell 5.1 vs PowerShell 7 have different profile paths).

## Removing / Rotating

- Rotate the API key by editing the two launcher files (`.sh` and `.ps1`) — tokens live only there.
- Remove a provider by deleting the two launcher files and the alias/function block in `~/.bashrc` and `$PROFILE`.

## Worked Examples

See the `examples/` directory of this skill's repository for complete sanitized launcher scripts (GLM / DeepSeek / Qwen Coding Plan). Copy the structure, swap in the target provider's env values.
