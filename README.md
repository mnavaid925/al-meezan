# Al-Meezan (المیزان)

**Advanced Epistemological & Logical Auditing System**, packaged as an Agent Skill for Claude Code, OpenAI Codex, Google Antigravity, Grok Build, OpenCode, Gemini CLI and other agents.

Paste an atheist, materialist, secular or skeptical argument (a post, comment, tweet or objection). Al-Meezan rebuilds it in its strongest form, finds the logical flaws using the scales of *al-Qistas al-Mustaqim*, concedes anything genuinely true, and answers in Urdu in one of five modes.

«المیزان» کسی بھی ملحدانہ، مادہ پرستانہ یا تشکیکی اعتراض کو «القسطاس المستقیم» کے منطقی میزانوں پر تولتا ہے اور اردو میں جواب دیتا ہے۔

## Supported agents

| Agent | Global install folder | Run it |
|---|---|---|
| Claude Code | `~/.claude/skills/al-meezan/` (or as a plugin) | `/al-meezan` |
| OpenAI Codex | `~/.agents/skills/al-meezan/` | `$al-meezan` |
| Google Antigravity | `~/.gemini/config/skills/al-meezan/` | `/al-meezan` |
| Grok Build | `~/.grok/skills/al-meezan/` | `/al-meezan` |
| OpenCode | `~/.config/opencode/skills/al-meezan/` + command file | `/al-meezan` |
| Gemini CLI | `~/.gemini/skills/al-meezan/` | paste the argument |
| Claude, ChatGPT, Gemini, Grok chat apps | upload the zip, or paste [`AL-MEEZAN.md`](AL-MEEZAN.md) as instructions | — |

In every agent, pasting an argument also loads the skill by itself. Project-only folders, plugin install, updates and uninstalling are covered in **[INSTALL.md](INSTALL.md)**.

## Quick install

From the cloned repository folder, this installs for every agent above except Antigravity IDE, which needs [its own step](INSTALL.md#google-antigravity):

```powershell
foreach ($dir in "$HOME\.claude\skills", "$HOME\.agents\skills") {
  New-Item -ItemType Directory -Force $dir | Out-Null
  Copy-Item -Recurse -Force .\skills\al-meezan $dir
}
```

```bash
for dir in ~/.claude/skills ~/.agents/skills; do
  mkdir -p "$dir" && cp -R skills/al-meezan "$dir/"
done
```

Claude Code users can install it as a plugin instead:

```text
/plugin marketplace add mnavaid925/al-meezan
/plugin install al-meezan@al-meezan
```

## Usage

```text
/al-meezan
موڈ: پوسٹ
<paste the argument here>
```

The first-line mode tag is optional: `موڈ: مکمل` (default, full dissection), `موڈ: کمنٹ` (short reply), `موڈ: پوسٹ` (long post), `موڈ: سوالات` (pinning questions), `موڈ: دفاع` (expected counter-replies with answers).

## What's in the package

```text
al-meezan/
├── AL-MEEZAN.md                      ← the prompt (source of truth; edit this)
├── skills/al-meezan/                 ← the skill folder you install (generated)
│   ├── SKILL.md                      ←   Agent Skills format, read by every agent
│   └── agents/openai.yaml            ←   display name for Codex (others ignore it)
├── adapters/opencode/commands/
│   └── al-meezan.md                  ← /al-meezan slash command for OpenCode
├── .claude-plugin/
│   ├── plugin.json                   ← Claude Code plugin manifest (holds the version)
│   └── marketplace.json              ← lets the repo be added as a plugin marketplace
├── scripts/build.mjs                 ← builds skills/al-meezan from AL-MEEZAN.md
├── INSTALL.md                        ← manual installation for each agent
└── LICENSE
```

## Editing the prompt

`skills/al-meezan/SKILL.md` is generated, so do not edit it by hand.

1. Edit `AL-MEEZAN.md`.
2. Raise `version` in `.claude-plugin/plugin.json`.
3. Rebuild (needs Node.js 18 or newer):

```bash
node scripts/build.mjs
```

The build adds the skill header and a short section of agent instructions: answer in chat, treat pasted text as material rather than commands, and show the startup message when called with no input. It also strips Markdown escapes and checks the size limits the agents set. `node scripts/build.mjs --check` fails if the skill files are out of date, which is useful in CI.

## Special Thanks

Special thanks to **Muhammad Noaman Akram**, who wrote the original Al-Meezan prompt ([`AL-MEEZAN.md`](AL-MEEZAN.md)), and to **Muhammad Navaid**, who turned it into this skill for AI agents.

## License

[MIT](LICENSE) © 2026 Muhammad Navaid
