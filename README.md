# Backend & Data Engineering Playbook — Claude Skill

One Claude skill (about 78 KB) built from 15 popular open-source skills: planning, TDD, debugging, verification, code review (giving and receiving), codebase design, domain modeling, API design, security, observability, backend performance, SQL, data validation, data pipelines, and deploy/incident practices.

The skill file is [`backend-data-playbook/SKILL.md`](backend-data-playbook/SKILL.md).

## Install steps

### 1. Get the file
- Open [`backend-data-playbook/SKILL.md`](backend-data-playbook/SKILL.md) on GitHub.
- Click **Raw**, then select all and copy (or use the **Copy raw file** button).
- On your machine, create a folder named `backend-data-playbook` and save the text inside it as `SKILL.md`.
  - The file must start with `---` on the first line (no blank lines or spaces before it).
  - Save it as plain text (UTF-8), not `.txt` or `.docx`.

### 2a. Claude.ai / Claude Desktop
1. Zip the `backend-data-playbook` folder (the zip must contain the folder, with `SKILL.md` inside it).
2. Go to **Settings → Capabilities → Skills** and make sure skills are enabled.
3. Click **Upload skill** and pick the zip.
4. Make sure the skill is switched on.

### 2b. Claude Code
- Just for you: save the file as `~/.claude/skills/backend-data-playbook/SKILL.md`
  - Windows: `%USERPROFILE%\.claude\skills\backend-data-playbook\SKILL.md`
- Shared with your team through a repo: save it as `<repo>/.claude/skills/backend-data-playbook/SKILL.md` and commit it.
- Restart Claude Code. Type `/skills` (or ask "what skills do you have?") to check that it appears.

### 3. Test it
Ask Claude something like "debug this failing test" or "review this SQL query". It should follow the playbook (for example, find the root cause before fixing, or check join grain and NULL handling).

### 4. Make it yours (recommended)
Add a `## 16. Team Standards` section at the end with your team's own rules: logging format, approved libraries, naming conventions, PR checklist, and deployment process.

## Notes
- Check your company's policy on using outside material before installing.
- If the skill doesn't load, check the first 4 lines: `---`, `name: ...`, `description: ...`, `---`.

## Credits
Condensed and adapted from open-source skill collections: superpowers (© 2025 Jesse Vincent, MIT), agent-skills (© 2025 Addy Osmani, MIT), skills-for-real-engineers (© 2026 Matt Pocock, MIT), ponytail (© 2026 DietrichGebert, MIT), and Anthropic's knowledge-work-plugins (engineering and data, Apache-2.0). See the Credits section in `SKILL.md`.
