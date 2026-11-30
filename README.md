# AgentConfig (`.gemini`)

*Read this in [Bahasa Indonesia](README.id.md).*

This repository stores shared global Antigravity **Rules** and **Skills** so every project follows the same engineering, API, and UI/UX standards across the team.

## Folder Layout

- `config/rules/`: Global rules (`always_on` and `model_decision`) covering git workflow, backend and data standards, REST API design, SQL migrations, UI/UX standards, writing style, and agent delegation.
- `config/skills/`: Global skills loaded when needed, including `api-test-collection`, `backend-feature-docs`, `frontend-feature-docs`, `strategy-handoff-breakdown`, and our customized `swarm` skill.

## Setup on Your Machine

1. Clone this repository to a local folder (for example, `~/Documents/MyProject/AgentConfig/.gemini`):

   ```bash
   git clone git@github.com:KangAbbad/.gemini.git ~/Documents/MyProject/AgentConfig/.gemini
   ```

2. Make sure `~/.gemini/config` exists. If you already have `rules` or `skills` folders there, back them up first:

   ```bash
   mkdir -p ~/.gemini/config
   ```

3. Link `config/rules` and `config/skills` into `~/.gemini/config/`:

   ```bash
   ln -sfn ~/Documents/MyProject/AgentConfig/.gemini/config/rules ~/.gemini/config/rules
   ln -sfn ~/Documents/MyProject/AgentConfig/.gemini/config/skills ~/.gemini/config/skills
   ```

4. Confirm both symlinks point to the repository folders:

   ```bash
   ls -ld ~/.gemini/config/rules ~/.gemini/config/skills
   ```

## Installing `antislop` (by miqdadbadjuber)

The `antislop` plugin ([miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop)) is installed per machine inside `~/.gemini/config/plugins/`.

1. Run the official installer and choose **Antigravity** at global scope:

   ```bash
   npx antislop-ai
   ```

2. Set the default `antislop` mode to `during` so the rules apply automatically without asking at the start of every session:

   ```bash
   mkdir -p ~/.config/antislop
   echo '{"mode":"during"}' > ~/.config/antislop/settings.json
   ```

## Included Rules and Skills

### Rules (`config/rules/`)

| File | Trigger | Purpose |
| :--- | :--- | :--- |
| `engineering-workflow.md` | `always_on` | Git flow (`staging` to `main` PR), research, live staging CRUD, quality gates |
| `human-writing-style.md` | `always_on` | Clear, natural prose for user replies and docs |
| `product-copy.md` | `always_on` | Product-facing interface copy guidelines |
| `reactive-delegation.md` | `always_on` | Non-blocking subagent and swarm coordination |
| `backend-data-standards.md` | `model_decision` | RBAC/RLS, activity logs, JWKS, Cloudflare R2 and WebP, query efficiency |
| `rest-api-design.md` | `model_decision` | REST contracts, Zod validation, DTOs, identifier priority, idempotency |
| `sql-migrations.md` | `model_decision` | Idempotent SQL migrations, indexes, soft deletes, and multi-tenant RLS |
| `ui-ux-standards.md` | `model_decision` | Design system, `antislop`, UI library components, Zero CLS, Web Vitals, WCAG |

### Skills (`config/skills/`)

- `api-test-collection`: Build and maintain Bruno and Hoppscotch API test collections.
- `backend-feature-docs`: Document backend features from existing code.
- `frontend-feature-docs`: Document frontend features from existing code.
- `mvp-migrate`: Safely migrate an existing repository to the `fullstack-mvp-starter` architecture with non-destructive data preservation and parity checks.
- `strategy-handoff-breakdown`: Break technical plans into small parallel tasks under `docs/handoff/`.
- `swarm`: Run parallel multi-agent work through a shared message board.

## Keeping Things in Sync

- **Get updates from the team:** Run `git pull` in this repository. Changes take effect right away through the symlinks.
- **Share your updates:** Commit changes in `config/rules/` or `config/skills/` and push to `origin/main`. Keep machine-local or sensitive files (`config.json`, `mcp_config.json`) out of this repository.
