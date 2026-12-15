# whw-skills

Personal collection of reusable **Google Antigravity** plugins and cross-tool **Agent Skills**, structured as both a native Antigravity plugin (`plugin.json` + `skills/`) and a standard `skills/<name>/SKILL.md` repository.

## Included Skills

| Skill | Summary | Platforms |
| :--- | :--- | :--- |
| [`codex-delegator`](./skills/codex-delegator/SKILL.md) | 3-mode delegation protocol (`Execute`, `Review`, `Discussion`) for OpenAI Codex CLI (dynamic latest visible Astra model at `xhigh` reasoning, isolation mechanics, reactive watchdog, and objective verification oracles) | Windows (`pwsh`), macOS, Linux (`bash`/`zsh`) |

---

## Installation & Multi-Machine Sync

### Option 1: Direct Git Clone into Antigravity Plugins (Recommended for Multi-Machine Sync)

Antigravity automatically discovers plugins placed under `~/.gemini/config/plugins/`. Cloning directly lets you keep every machine in sync with a single `git pull`:

**macOS / Linux:**
```bash
git clone https://github.com/ndwuhuangwei/whw-skills.git ~/.gemini/config/plugins/whw-skills
```
Update later:
```bash
git -C ~/.gemini/config/plugins/whw-skills pull
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/ndwuhuangwei/whw-skills.git "$env:USERPROFILE\.gemini\config\plugins\whw-skills"
```
Update later:
```powershell
git -C "$env:USERPROFILE\.gemini\config\plugins\whw-skills" pull
```

> [!TIP]
> Avoid keeping a second loose copy of the same skill in `~/.gemini/config/skills/` on the same machine — loose skills take precedence over plugin-bundled skills and will cause split-brain drift.

### Option 2: One-Command Install via Antigravity CLI (`agy`)

```bash
agy plugin install https://github.com/ndwuhuangwei/whw-skills
```

*(Note: `agy plugin install <url>` installs a snapshot copy. Re-run install to pick up upstream changes, or use Option 1 if you want `git pull` updates.)*

### Option 3: Register Only the `skills/` Directory (`skills.json` or Cross-Tool Use)

If you prefer keeping the repository in a custom path (or sharing skills with other tools that follow the `skills/<name>/SKILL.md` layout):

1. Clone this repository anywhere (e.g., `~/repos/whw-skills`).
2. Add an entry to `~/.gemini/config/skills.json`:
   ```json
   {
     "entries": [
       { "path": "~/repos/whw-skills/skills" }
     ]
   }
   ```

---

## Prerequisites (`codex-delegator`)

- **OpenAI Codex CLI** (`@openai/codex`) installed and authenticated (`codex login`)
- **Windows**: PowerShell (`pwsh`)
- **macOS / Linux**: `bash` or `zsh` and `python3` (used to parse `codex debug models` and `events.jsonl` without extra dependencies)

## Local Validation

```bash
agy plugin validate --strict .
```

## License

[MIT](./LICENSE)
