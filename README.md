# Cutrix Video Translate — Agent Skill

[![skills.sh](https://skills.sh/b/WallaceRao/cutrix-video-translate)](https://skills.sh/WallaceRao/cutrix-video-translate)

A **skills.sh / ClawHub-compatible skill** that teaches AI agents how to use the official Cutrix Python SDK (`cutrix-video-translate-sdk` on PyPI) for video translation, dubbing, and subtitles. This repo is documentation and agent instructions — not a second implementation of the API.

Official references:

- [skills.sh documentation](https://skills.sh/docs)
- [skills CLI (vercel-labs/skills)](https://github.com/vercel-labs/skills)
- [ClawHub Quickstart — publish a skill](https://docs.openclaw.ai/clawhub/quickstart#publish-a-skill)
- [ClawHub CLI (`clawhub`)](https://docs.openclaw.ai/clawhub/cli)

---

## Install from skills.sh

Install into your project (Cursor, Claude Code, Codex, OpenClaw, and 60+ agents):

```bash
npx skills add WallaceRao/cutrix-video-translate
```

Install globally:

```bash
npx skills add WallaceRao/cutrix-video-translate -g
```

Install to a specific agent:

```bash
npx skills add WallaceRao/cutrix-video-translate -a cursor -y
```

List available skills in this repo:

```bash
npx skills add WallaceRao/cutrix-video-translate --list
```

**How listing works:** skills.sh discovers skills automatically when users run `npx skills add`. There is no separate publish command — push this repo to GitHub and share the install command above. The skill page appears at [skills.sh/WallaceRao/cutrix-video-translate](https://skills.sh/WallaceRao/cutrix-video-translate) after the first install (indexing may take up to ~2 hours).

---

## Publish to Claw Hub（发布到 OpenClaw Hub / ClawHub）

ClawHub is OpenClaw's skill registry. Use `openclaw skills install` to consume skills; use **`clawhub` CLI** to publish your own.

### 1. Prerequisites

1. Register at [clawhub.ai](https://clawhub.ai/) and link your GitHub account.
2. Ensure **`SKILL.md`** exists at the repo root with `metadata.author` set to your ClawHub publisher id.
3. ClawHub skills are published under **MIT-0** per official docs.

### 2. Install `clawhub` CLI

```bash
npm i -g clawhub
# or
pnpm add -g clawhub
```

### 3. Login

```bash
clawhub login
clawhub whoami
```

For headless / CI, create an API token on ClawHub and run:

```bash
clawhub login --token clh_...
```

### 4. Publish this skill

Run from this repo root:

```bash
clawhub skill publish . \
  --slug cutrix-python-sdk \
  --name "Cutrix Python SDK" \
  --version 1.1.4 \
  --changelog "skills.sh compatibility: single-line frontmatter, metadata block, install docs"
```

Notes:

- **`--version`**: semver; keep in sync with `metadata.version` in `SKILL.md`.
- **`--slug`**: Hub identifier (`cutrix-python-sdk`); rename later via `skill rename` if needed.
- **`--changelog`**: one-line release note per publish.

---

## WorkBuddy / 小龙虾生态（国内助手）

Many domestic AI assistants support a Cursor-like skill layout: `SKILL.md` at the folder root plus `README.md`, scripts, and `requirements.txt`.

- Import this repo or zip directly as a skill pack.
- If the product expects skills under `.cursor/skills/<name>/`, copy the whole **`cutrix-video-translate`** folder there.
- Calling the Cutrix API still requires network access to `https://www.cutrix.cc` and a user-provided API key.

---

## Local smoke check

```bash
pip install -r requirements.txt
python scripts/check_install.py
```

Set `CUTRIX_API_KEY` from `.env.example` before making real API calls.

## Repository layout

```
cutrix-video-translate/
├── SKILL.md           # Agent instructions (required)
├── README.md          # Human docs + install/publish guides
├── requirements.txt   # SDK pin for reproducible environments
├── .env.example       # API key template (never commit real keys)
└── scripts/
    └── check_install.py
```

The PyPI package `cutrix-video-translate-sdk` (import `cutrix`) is the runtime dependency. This skill only documents how agents should install and call it.
