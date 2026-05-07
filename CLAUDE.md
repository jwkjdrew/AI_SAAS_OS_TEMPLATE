# CLAUDE.md — Claude Code Implementation Reference

> ⚠️ **READ AGENTS.md FIRST** — Universal entrypoint for all agents.

This file is Claude Code implementation reference only. For master rules, workflow gating, deployment rules, and state machine, see **AGENTS.md**.

---

## Quick Navigation

- **AGENTS.md** — Universal entrypoint (core rules, state machine, gates)
- **/.commands/** — Daily rituals and workflows
- **.state/** — Execution state files
- **templates/** — Reusable reference documents

---

## Project Structure Reference

{{PROJECT_NAME}} is divided into **3 independent areas** (customize per your project):

1. **Core Services** — Backend/API
   - `app/api/*` — REST API routes
   - `lib/*` — Business logic
   - Authentication, database access

2. **Web Frontend** — Marketing/Public
   - `app/page.tsx`, `app/components/*`
   - Public pages, landing pages
   - Marketing content

3. **App/Admin** — Protected/Dashboard
   - `app/dashboard/*`, `app/admin/*`
   - Authenticated routes
   - User-facing features

---

## Working Rules

### Rule 1: No Mixing Areas in One Block

**❌ DON'T:**
```
BLOCK: Update API endpoint AND fix frontend styles AND improve admin layout
```

**✅ DO:**
```
BLOCK: Add API endpoint (Core Services context)
BLOCK: Fix responsive styles (Web Frontend context)
BLOCK: Improve admin dashboard (App/Admin context)
```

Each block handles ONE area only.

---

### Rule 2: Block Header Format

Every block must start with **explicit context**:

```
BLOCK_[N]: [Feature Name]

Context: Core Services | Web Frontend | App/Admin

Goal: [what this block accomplishes]
```

---

### Rule 3: Small Steps Workflow (Safe Incremental)

1. **Make one change**
   ```bash
   # Edit a single file or make a focused change
   ```

2. **Build locally**
   ```bash
   npm run build
   ```

3. **Check scope**
   ```bash
   git diff --stat
   # Verify only intended files changed
   ```

4. **Test**
   ```bash
   npm test                    # unit tests
   npm run test:e2e           # e2e tests
   ```

5. **Commit with context prefix**
   ```bash
   git commit -m "fix(context): description"
   # Contexts: api, frontend, admin, docs, etc.
   ```

6. **Push**
   ```bash
   git push
   ```

7. **Wait for CI GREEN**
   - Don't start next block until CI passes
   - If build fails: investigate + fix + retry

---

### Rule 4: Protected Files

**NEVER modify** unless the block explicitly requires it:

- ❌ Core authentication logic (unless AUTH block)
- ❌ Database schema (unless SCHEMA block)
- ❌ Middleware (unless MIDDLEWARE block)
- ❌ Environment config (unless ENV block)
- ❌ `next.config.js` (unless build block)
- ❌ `.env*` files (secrets/credentials — never commit)

**If a block needs to touch these**, pause and explain why.

---

### Rule 5: Commit Message Format

Use context prefix in all commits:

```bash
# Core Services (API/backend)
git commit -m "feat(api): add payment endpoint"
git commit -m "fix(api): handle timeout errors"

# Web Frontend (marketing/public pages)
git commit -m "feat(frontend): improve hero section"
git commit -m "fix(frontend): responsive mobile layout"

# App/Admin (protected routes)
git commit -m "feat(admin): add user dashboard"
git commit -m "fix(admin): fix permission check"

# Documentation/Config
git commit -m "docs: update API reference"
git commit -m "chore: update dependencies"
```

---

### Rule 6: Scope Violation Check

After `git diff --stat`, if you see changes outside your block scope:

```bash
# Example — you were fixing API, but README changed:
git diff --stat
# app/api/route.ts     | 20 ++
# lib/db.ts            | 5 ++
# README.md            | 3 ++  ← UNEXPECTED

# Action: STOP
# Don't commit yet. Discard unrelated changes:
git checkout README.md

# Then commit only your changes:
git add app/api/route.ts lib/db.ts
git commit -m "fix(api): ..."
```

---

## Workflow Summary

```
1. Read AGENTS.md (master rules)
2. Read CLAUDE.md (this file — implementation reference)
3. Identify context: Core Services, Web Frontend, or App/Admin
4. Make ONE focused change
5. npm run build ← must pass
6. npm test ← unit tests must pass
7. npm run test:e2e ← e2e tests must pass
8. git diff --stat ← verify scope (< 15 files)
9. git commit -m "fix(context): ..." ← use prefix
10. git push
11. Wait for CI GREEN ✅
12. STOP_DZIEN report
13. Ready for next block
```

---

## Configuration Guide

### 1. Update project name in files
```bash
# Replace {{PROJECT_NAME}} with your project name
# In all .md files and templates

grep -r "{{PROJECT_NAME}}" . | head -20
```

### 2. Customize areas (if different from 3 suggested)
Edit sections under "Project Structure Reference":
```markdown
1. **Your Area 1** — description
2. **Your Area 2** — description
3. **Your Area 3** — description
```

### 3. Adjust test commands
If your project uses different test runners:
```bash
# Default (npm):
npm run build
npm test
npm run test:e2e

# If using yarn/pnpm, update command throughout .md files
```

### 4. Update protected files list
Remove or add files specific to your project:
```markdown
**NEVER modify** unless block explicitly requires it:
- ❌ Your protected file 1
- ❌ Your protected file 2
- ❌ {{ DATABASE_PROVIDER }} credentials
```

---

## Questions?

If unsure:
1. Ask: "Is this Core Services, Web Frontend, or App/Admin?"
2. Ask: "Can I isolate this change?"
3. Ask: "Will this change require touching protected files?"

Default: **one context, one area, one file at a time.**

---

**Last Updated**: {{TEMPLATE_DATE}}
**Status**: ACTIVE
