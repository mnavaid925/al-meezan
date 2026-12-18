# Manual installation

Al-Meezan ships as one **Agent Skill**: the folder [`skills/al-meezan/`](skills/al-meezan/). It holds a `SKILL.md` file and a small metadata file. Every agent below reads this same folder. Only the place you copy it to differs.

Each step gives commands for **Windows PowerShell** and for **macOS / Linux**. `~` means your home folder: `C:\Users\<you>` on Windows, which PowerShell calls `$HOME`.

- [1. Get the files](#1-get-the-files)
- [2. Fastest: install for every agent at once](#2-fastest-install-for-every-agent-at-once)
- [3. Install for one agent](#3-install-for-one-agent): [Claude Code](#claude-code) · [OpenAI Codex](#openai-codex) · [Google Antigravity](#google-antigravity) · [Grok Build](#grok-build) · [OpenCode](#opencode) · [Gemini CLI](#gemini-cli) · [Other agents](#other-agent-skills-compatible-tools) · [Chat apps](#chat-apps-without-a-skills-folder)
- [4. Use it](#4-use-it)
- [5. Update](#5-update)
- [6. Uninstall](#6-uninstall)
- [7. Troubleshooting](#7-troubleshooting)

---

## 1. Get the files

Clone the repository:

```bash
git clone https://github.com/mnavaid925/al-meezan.git
cd al-meezan
```

Or, on GitHub, click **Code → Download ZIP**, extract it, and open a terminal inside the extracted folder (named `al-meezan-main`).

**Run every command below from that folder.**

> The folder must keep its name, and `SKILL.md` must sit directly inside it: `…/skills/al-meezan/SKILL.md`. Never copy the outer `al-meezan-main` folder into a skills directory.

---

## 2. Fastest: install for every agent at once

This copies the skill into the two folders that most agents read:

- `~/.claude/skills/` → Claude Code (OpenCode and Grok Build read it too)
- `~/.agents/skills/` → the shared folder: OpenAI Codex, OpenCode, Gemini CLI, Grok Build and the Antigravity app

**Windows PowerShell**

```powershell
foreach ($dir in "$HOME\.claude\skills", "$HOME\.agents\skills") {
  New-Item -ItemType Directory -Force $dir | Out-Null
  Copy-Item -Recurse -Force .\skills\al-meezan $dir
}
```

**macOS / Linux**

```bash
for dir in ~/.claude/skills ~/.agents/skills; do
  mkdir -p "$dir" && cp -R skills/al-meezan "$dir/"
done
```

Then restart your agent, or start a new session.

Notes:

- **Antigravity IDE** also needs its own folder. Run the [Antigravity step](#google-antigravity) as well.
- **OpenCode:** to get a `/al-meezan` slash command, add the [OpenCode command file](#opencode).
- An agent that reads both folders (for example Grok Build) may list the skill twice. That is harmless. To avoid it, use the one-agent steps below instead.

---

## 3. Install for one agent

### Claude Code

**Option A: copy the folder (personal, all projects)**

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force .\skills\al-meezan "$HOME\.claude\skills"
```

```bash
mkdir -p ~/.claude/skills && cp -R skills/al-meezan ~/.claude/skills/
```

For one project only, copy it into `<your-project>/.claude/skills/` instead.

**Option B: install as a plugin**

Run inside Claude Code:

```text
/plugin marketplace add mnavaid925/al-meezan
/plugin install al-meezan@al-meezan
```

Or run from a terminal:

```bash
claude plugin marketplace add mnavaid925/al-meezan
claude plugin install al-meezan@al-meezan
```

To install from your local copy instead of GitHub, give the folder path: `claude plugin marketplace add C:\path\to\al-meezan`.

Plugin skills carry the plugin's name, so you run this one as `/al-meezan:al-meezan`. Choose Option A **or** B, not both, or the skill shows up twice.

**Check:** start a new session and type `/`. `al-meezan` appears in the menu.
**Use:** `/al-meezan` followed by the text, or just paste the argument.

---

### OpenAI Codex

Covers the Codex CLI, the IDE extension and the Codex app.

```powershell
New-Item -ItemType Directory -Force "$HOME\.agents\skills" | Out-Null
Copy-Item -Recurse -Force .\skills\al-meezan "$HOME\.agents\skills"
```

```bash
mkdir -p ~/.agents/skills && cp -R skills/al-meezan ~/.agents/skills/
```

For one repository only, copy it into `<repo>/.agents/skills/`.

**Older Codex versions** read `~/.codex/skills/` instead. If `/skills` does not list `al-meezan` after a restart, copy the folder to `~/.codex/skills/` (PowerShell: `$HOME\.codex\skills`).

**Check:** run `/skills`.
**Use:** type `$al-meezan` followed by the text. The Codex CLI picks skills mainly by their name, so call it by name with `$al-meezan` for reliable results.

---

### Google Antigravity

**Global (all workspaces), app and IDE:**

```powershell
New-Item -ItemType Directory -Force "$HOME\.gemini\config\skills" | Out-Null
Copy-Item -Recurse -Force .\skills\al-meezan "$HOME\.gemini\config\skills"
```

```bash
mkdir -p ~/.gemini/config/skills && cp -R skills/al-meezan ~/.gemini/config/skills/
```

- Older IDE builds read `~/.gemini/antigravity/skills/`, which still works.
- **Antigravity CLI** reads `~/.gemini/antigravity-cli/skills/` (or `~/.gemini/skills/`).
- **One workspace only:** copy into `<workspace>/.agents/skills/`. The older `.agent/skills/` also works.

**Use:** `/al-meezan` followed by the text. In the CLI, run `/skills reload` to pick it up without restarting.

Antigravity cuts off skill files larger than 24,000 bytes. This one is about 20 KB, and the build script refuses to produce a larger one.

---

### Grok Build

```powershell
New-Item -ItemType Directory -Force "$HOME\.grok\skills" | Out-Null
Copy-Item -Recurse -Force .\skills\al-meezan "$HOME\.grok\skills"
```

```bash
mkdir -p ~/.grok/skills && cp -R skills/al-meezan ~/.grok/skills/
```

For one project only, copy it into `<project>/.grok/skills/`.

Grok Build also reads Claude Code skills and plugins, and the shared `~/.agents/skills/` folder. If you already installed for Claude Code or Codex, check first: it may already be there.

**Check:** start a new session and run `/skills`.
**Use:** `/al-meezan` followed by the text.

---

### OpenCode

**1. The skill:**

```powershell
New-Item -ItemType Directory -Force "$HOME\.config\opencode\skills" | Out-Null
Copy-Item -Recurse -Force .\skills\al-meezan "$HOME\.config\opencode\skills"
```

```bash
mkdir -p ~/.config/opencode/skills && cp -R skills/al-meezan ~/.config/opencode/skills/
```

For one project only, copy it into `<project>/.opencode/skills/`. OpenCode also reads `~/.claude/skills/` and `~/.agents/skills/`, so an install for Claude Code or Codex already works here.

**2. The `/al-meezan` slash command (optional but recommended):**

```powershell
New-Item -ItemType Directory -Force "$HOME\.config\opencode\commands" | Out-Null
Copy-Item -Force .\adapters\opencode\commands\al-meezan.md "$HOME\.config\opencode\commands"
```

```bash
mkdir -p ~/.config/opencode/commands && cp adapters/opencode/commands/al-meezan.md ~/.config/opencode/commands/
```

**Use:** `/al-meezan` followed by the text, or mention `@al-meezan` in your message. If your OpenCode permissions deny skills, allow the `al-meezan` skill.

---

### Gemini CLI

```powershell
New-Item -ItemType Directory -Force "$HOME\.gemini\skills" | Out-Null
Copy-Item -Recurse -Force .\skills\al-meezan "$HOME\.gemini\skills"
```

```bash
mkdir -p ~/.gemini/skills && cp -R skills/al-meezan ~/.gemini/skills/
```

`~/.agents/skills/` works as well. For one project only, use `<project>/.gemini/skills/`.

Skills need a recent Gemini CLI. If `/skills` is an unknown command, update first: `npm install -g @google/gemini-cli@latest`.

**Check:** `/skills list` (or `/skills reload` after copying).
**Use:** paste the argument. Gemini CLI asks before it activates a skill; approve it.

---

### Other Agent Skills compatible tools

`SKILL.md` follows the open Agent Skills format. Many tools read the shared `~/.agents/skills/` folder, which the [fastest install](#2-fastest-install-for-every-agent-at-once) already covers. For any other tool, copy `skills/al-meezan` into that tool's skills folder.

---

### Chat apps without a skills folder

**Claude (web and desktop):** zip the skill folder, then upload the zip in Claude's Skills settings. The zip must contain the `al-meezan` folder at its top level.

```powershell
Compress-Archive -Path .\skills\al-meezan -DestinationPath .\al-meezan.zip -Force
```

```bash
(cd skills && zip -r ../al-meezan.zip al-meezan)
```

**ChatGPT, Gemini, Grok, Claude Projects and others:** paste the contents of [`AL-MEEZAN.md`](AL-MEEZAN.md) as the project, GPT or Gem instructions. Some apps limit instructions to fewer characters than this prompt has (about 17,000). In that case, upload `AL-MEEZAN.md` as a knowledge file and set the instructions to: `Follow AL-MEEZAN.md for every message.`

---

## 4. Use it

Paste an argument, and the agent loads Al-Meezan by itself when the text matches. To be sure it runs, call it by name: `/al-meezan` in most agents, `$al-meezan` in Codex.

Put an optional mode tag on the first line:

```text
/al-meezan
موڈ: کمنٹ
<paste the post or comment here>
```

| Mode tag | Output |
|---|---|
| `موڈ: مکمل` (default) | Full dissection: skeleton of the argument, 3–5 fatal flaws, checkmate dilemma, three pinning questions |
| `موڈ: کمنٹ` | Ready-to-post Facebook/X reply, 120–180 words |
| `موڈ: پوسٹ` | Long Facebook post, 700–1,000 words |
| `موڈ: سوالات` | 3–5 Socratic questions, each with its purpose |
| `موڈ: دفاع` | The three strongest counter-replies to expect, with answers |

Invoked with nothing to audit, it replies with its two-line startup message.

---

## 5. Update

Get the new version (`git pull`, or download the ZIP again), then run the same copy command. It overwrites the old files.

**Optional: link instead of copy.** A link makes every `git pull` apply at once. Delete any existing copy first, then:

```powershell
New-Item -ItemType Junction -Path "$HOME\.claude\skills\al-meezan" -Target "$PWD\skills\al-meezan"
```

```bash
ln -s "$PWD/skills/al-meezan" ~/.claude/skills/al-meezan
```

Change the target folder for other agents. A Windows junction needs no administrator rights. If an agent does not list a linked skill, copy the folder instead.

---

## 6. Uninstall

Delete the `al-meezan` folder from each skills directory you copied it to, for example:

```powershell
Remove-Item -Recurse -Force "$HOME\.claude\skills\al-meezan"
```

```bash
rm -rf ~/.claude/skills/al-meezan
```

If you installed a **link**, remove only the link: `cmd /c rmdir "$HOME\.claude\skills\al-meezan"` on Windows, or `rm ~/.claude/skills/al-meezan` on macOS/Linux. This leaves your cloned files alone.

Claude Code plugin: `/plugin uninstall al-meezan@al-meezan`.

---

## 7. Troubleshooting

| Problem | Fix |
|---|---|
| The skill is not listed | Check the path is exactly `…/skills/al-meezan/SKILL.md`, with no extra `al-meezan-main` or second `al-meezan` folder in between. Then restart the agent or open a new session. |
| Codex does not use it | Call it by name with `$al-meezan`. On older versions, also copy it to `~/.codex/skills/`. |
| It shows up twice | You installed it in two folders that one agent reads. Delete one copy. |
| The agent edits files instead of answering | Start with the slash command. The skill tells the agent to answer in the chat only. |
| Urdu looks broken in the terminal | Terminals display right-to-left text poorly. Read the reply in the agent's app or IDE panel, or use a terminal font with Arabic-script glyphs. |
