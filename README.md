# Claude Code Multi-Model Launcher

A [Claude Code](https://claude.com/claude-code) skill that configures third-party LLM backends (GLM / DeepSeek / Qwen / Kimi / ...) as one-command launchers.

After installing this skill, you can tell Claude Code things like *"给我加一个 DeepSeek 启动器，key 是 xxx"* or *"add Qwen with this key"* and it will:

1. Create per-provider launcher scripts at `~/.claude/claude-<alias>.sh` and `~/.claude/claude-<alias>.ps1`
2. Append matching shell aliases to `~/.bashrc` and the PowerShell profile
3. Hand you a one-word command (`glm`, `ds`, `qwen`, ...) to start Claude Code with that backend

No more hunting for the right `ANTHROPIC_BASE_URL` in each provider's docs.

## Why

Claude Code reads `ANTHROPIC_BASE_URL`, `ANTHROPIC_AUTH_TOKEN`, and `ANTHROPIC_MODEL` at startup. Many Chinese providers (Zhipu, DeepSeek, Alibaba Bailian, Moonshot) ship Anthropic-compatible endpoints, so Claude Code can drive their models natively — you just have to set the env vars correctly. This skill captures the correct values and patterns so Claude Code can do the setup itself.

## Install

```bash
git clone https://github.com/Frog1205/claude-code-model-launcher ~/.claude/skills/claude-model-launcher
```

Claude Code auto-discovers skills under `~/.claude/skills/` on the next session.

## Usage

Open Claude Code and say what you want:

- `帮我配一个 DeepSeek 启动器，key 是 sk-xxx`
- `Add a GLM launcher with this key: ...`
- `给 Claude Code 接入通义千问`

Claude Code will check the **Known Endpoints** table in the skill, write the launcher files, wire up aliases, and tell you to open a new shell window to test.

After setup, launch:

```bash
glm        # Zhipu GLM via z.ai
ds         # DeepSeek
qwen       # Alibaba Qwen (Coding Plan or pay-as-you-go)
```
<img width="1419" height="546" alt="image" src="https://github.com/user-attachments/assets/5632af1f-e334-4ada-82bd-5b9b8adb4033" />
<img width="1450" height="554" alt="image" src="https://github.com/user-attachments/assets/a11cd785-1101-4b17-a305-71658e55e401" />
<img width="1445" height="566" alt="image" src="https://github.com/user-attachments/assets/4a1cfc7f-1ddf-4e94-b2dd-908aa8ff29ea" />


## Supported Providers

| Provider | Endpoint | Notes |
|---|---|---|
| **z.ai (GLM)** | `https://api.z.ai/api/anthropic` | `glm-5.1` |
| **DeepSeek** | `https://api.deepseek.com/anthropic` | `deepseek-v4-pro` / `deepseek-v4-flash` |
| **Alibaba Bailian — Coding Plan** | `https://coding.dashscope.aliyuncs.com/apps/anthropic` | **Key must start with `sk-sp-`** |
| **Alibaba Bailian — pay-as-you-go** | `https://dashscope.aliyuncs.com/apps/anthropic` | Regular `sk-` key |
| **Moonshot / Kimi** | `https://api.moonshot.cn/anthropic` | `kimi-k2-...` |

Custom providers work too — as long as the endpoint speaks the Anthropic API protocol, point this skill at the doc URL and it will extract the right values.

## Known Gotchas

- **Alibaba Coding Plan key (`sk-sp-...`) ≠ regular Bailian key.** The two use different endpoints (`coding.dashscope...` vs `dashscope...`). Mixing them returns `403 invalid api-key`.
- **New shell window required after install.** Aliases and PowerShell functions don't load into already-open sessions.
- **PowerShell execution policy.** If `Get-ExecutionPolicy -Scope CurrentUser` returns `Restricted`, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.
- **Windows PowerShell 5.1 vs PowerShell 7** use different `$PROFILE` paths. Use the right one for whichever shell you actually launch.

## Manual Install (without Claude Code)

If you don't want Claude Code to do the setup, copy a file from `examples/` into `~/.claude/`, edit the API key, and add the alias yourself.

**Bash / Git Bash / zsh:**
```bash
cp examples/claude-deepseek.sh.example ~/.claude/claude-deepseek.sh
chmod +x ~/.claude/claude-deepseek.sh
# edit the file, replace <YOUR_API_KEY>
echo "alias ds='~/.claude/claude-deepseek.sh'" >> ~/.bashrc
```

**PowerShell:**
```powershell
Copy-Item examples/claude-deepseek.ps1.example "$env:USERPROFILE\.claude\claude-deepseek.ps1"
# edit the file, replace <YOUR_API_KEY>
Add-Content $PROFILE 'function ds { & "$env:USERPROFILE\.claude\claude-deepseek.ps1" @args }'
```

Then open a new shell and run `ds`.

## Contributing

Endpoints and model names change. If a provider listing here is stale, open a PR updating `SKILL.md` → `Known Endpoints` and the `README.md` table.

To add a new provider: add a row to both tables, and if the provider has any non-obvious traps (special key prefix, region-specific endpoint, required env vars) document it under **Provider-specific gotchas** in `SKILL.md`.

## License

[MIT](LICENSE)
