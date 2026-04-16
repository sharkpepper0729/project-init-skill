# project-init — Claude Code Project Kickoff Skill

A [Claude Code skill](https://docs.anthropic.com/en/docs/claude-code/skills) that forces the right architecture decisions **before writing a single line of code**.

Type `/project-init` at the start of any new project. Claude will ask 9 targeted questions across 3 rounds, then auto-generate a complete architecture package — tech stack, database schema, directory structure, `.env` template, security checklist, and a ready-to-use `CLAUDE.md`.

---

## The Problem This Solves

Most AI-assisted projects go wrong because the AI starts coding immediately without asking:

- Is this local or public-facing?
- Will there be real users or just you?
- Does this need file uploads, OAuth, or third-party services?

The result: you build with SQLite and local file storage, then realize halfway through you need PostgreSQL and cloud storage. You refactor auth. You rewrite the deployment config. **This skill eliminates that entire class of rework.**

---

## What It Does

### 3-Round Interview

| Round | Questions | Determines |
|-------|-----------|------------|
| **1** | Deployment target, user scale, data sensitivity | Database choice, security level |
| **2** | File uploads, notifications, third-party integrations | Storage solution, service config |
| **3** | Tech preferences, existing accounts, timeline | Stack selection, deployment platform |

### 9-Part Output Package

| # | Output | Description |
|---|--------|-------------|
| 1 | **PRD Summary** | One-paragraph description — confirm Claude understood the project before proceeding |
| 2 | **ADR (Architecture Decision Record)** | Why each technology was chosen, what was rejected and why |
| 3 | **Tech Stack** | Every layer with specific versions and rationale |
| 4 | **Database Schema** | Main tables, fields, types, relationships |
| 5 | **Directory Structure** | Full project skeleton with annotated comments |
| 6 | **`.env` Template** | All environment variables, grouped, with required/optional flags |
| 7 | **Security Checklist** | Tiered by sensitivity level (Low / Medium / High) |
| 8 | **Phase Breakdown** | Phase 1 (MVP) → Phase 2 (Production) → Phase 3 (Hardening) |
| 9 | **Project CLAUDE.md** | Drop-in AI working manual for the new project |

---

## Built-In Anti-Pattern Detection

During the entire project, if Claude detects a mismatch between your answers and the code being written, it will **proactively warn you**:

```
⚠ You said this is a public app, but SQLite is not suitable for cloud deployment
⚠ File uploads to local uploads/ will be lost on cloud restart — use Supabase Storage / S3
⚠ Auth tokens stored in a .json file won't survive Render/Railway restarts
⚠ allow_origins=["*"] must be restricted to your actual domain in production
⚠ Hardcoded localhost URLs in email templates will break in production
⚠ .gitignore inline comments are silently ignored by git — put comments on their own line
```

These warnings were extracted from **real failures** in a production deployment project.

---

## Installation

### One command

```bash
mkdir -p ~/.claude/skills/project-init && \
curl -fsSL https://raw.githubusercontent.com/sharkpepper0729/project-init-skill/main/SKILL.md \
  -o ~/.claude/skills/project-init/SKILL.md
```

Then add the trigger to `~/.claude/CLAUDE.md`:

```markdown
# project-init
- **project-init** (`~/.claude/skills/project-init/SKILL.md`) - Project initialization checklist for new projects. Trigger: `/project-init`
When the user types `/project-init`, invoke the Skill tool with `skill: "project-init"` before doing anything else.

# New Project Rules
When starting ANY new software project, BEFORE writing any code or file structure, MUST ask these 3 questions first:
1. Is this local-only or public-facing?
2. How many users, and is login required?
3. Does this involve sensitive data (PII, payments, compliance)?

Only proceed after receiving answers. These determine: database choice, auth design, security level, file storage, and deployment architecture.
```

### Manual

1. Copy `SKILL.md` to `~/.claude/skills/project-init/SKILL.md`
2. Add the block above to `~/.claude/CLAUDE.md`

---

## Usage

```
/project-init
```

Claude will immediately start the 3-round interview. No arguments needed.

### Example Session

```
User: /project-init

Claude: I need to understand the project before writing any code.
        I'll ask 3 rounds of questions (~5 minutes), then generate your full architecture package.
        Ready? Let's go.

        Q1. Deployment target:
            A) Local only (internal/intranet)
            B) Public internet (domain-accessible)
            C) Local first, then go public

User: B — public internet

Claude: Q2. User scale and login?
            A) Just me, no login needed
            B) Fixed team, simple username/password
            C) Open registration or third-party OAuth

...

[After 3 rounds, Claude outputs all 9 documents]
```

---

## Security Tiers

The skill automatically applies the right level of scrutiny based on your answers:

**Low (local tool, no sensitive data)**
- `.env` in `.gitignore`, no hardcoded passwords

**Medium (public web app)**
- PostgreSQL instead of SQLite
- HTTPS, secure cookies, hashed passwords
- Sessions in DB (not filesystem)
- Files in cloud storage (not local `uploads/`)
- CORS restricted to actual domain
- All URLs via environment variables

**High (PII / payments / compliance)**
- All Medium items +
- Encrypted PII fields
- Sanitized logs
- Data retention policy
- Third-party compliance audit

---

## Background: Why This Skill Exists

This skill was created after a real-world project where the following happened because deployment context wasn't established upfront:

- SQLite had to be migrated to PostgreSQL mid-project
- Local `uploads/` had to be migrated to Supabase Storage
- In-memory auth had to be rebuilt as DB-backed sessions
- MS OAuth tokens stored in `tokens.json` had to be moved to a KV table
- Hardcoded `localhost:3000` URLs had to be replaced across email templates and CORS config
- `.gitignore` inline comments caused `settings.json` to be accidentally committed

Every rule in this skill's security checklist and anti-pattern detector maps directly to one of these failures.

---

## Pair With

- [shark-style-skill](https://github.com/sharkpepper0729/shark-style-skill) — Apply a consistent UI design system once the project structure is set up

---

## License

MIT — use freely in personal and commercial projects.
