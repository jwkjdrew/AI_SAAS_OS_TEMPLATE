# {{PROJECT_NAME}} — Agent Operating System

Reusable enterprise AI workflow operating system for SaaS teams.

**What This Is:**
- Complete Brain OS infrastructure (daily rituals, sequential execution, state management)
- 13 template files with 7 configurable placeholders
- 80% reusable (infrastructure/workflow) + 20% customizable (product-specific)
- Ready for multi-agent collaboration with atomic commits and state-driven execution

**What's Included:**
```
AI_SAAS_OS_TEMPLATE/
├── README.md                          (this file)
├── AGENTS.md                          (core rules, state machine, gates)
├── CLAUDE.md                          (project structure reference, working rules)
├── .commands/
│   ├── START_DZIEN.md                (daily startup ritual)
│   ├── STOP_DZIEN.md                 (daily shutdown ritual)
│   ├── QA_GATE.md                    (5 blocking gates)
│   └── FIX_BLOCKER.md                (blocker recovery procedures)
├── .state/
│   ├── execution.template.yaml       (local verification state)
│   ├── blockers.template.yaml        (blocker tracking)
│   └── release.template.yaml         (deployment pipeline)
└── templates/
    ├── BLOCK_TEMPLATE_LIBRARY.md     (5 reusable block types)
    ├── BLOCKED_STATE_HANDLER.md      (formal recovery procedures)
    └── PLATFORM_PROGRESS_REPORT.md   (mandatory session reporting)
```

---

## Quick Start (5 Minutes)

### 1. Copy Template to Your Project
```bash
cp -r AI_SAAS_OS_TEMPLATE/ YOUR_PROJECT_ROOT/
```

### 2. Replace 7 Placeholders

In all files, replace:
```
{{PROJECT_NAME}}        → your-project-name
{{PRODUCTION_URL}}      → https://your-project.vercel.app
{{STAGING_URL}}         → https://staging-your-project.vercel.app
{{GITHUB_REPO}}         → github.com/YOUR_ORG/YOUR_PROJECT
{{VERCEL_PROJECT}}      → your-project-id (from Vercel console)
{{DATABASE_PROVIDER}}   → Neon / Supabase / other
{{PAYMENT_PROVIDER}}    → Stripe / other
{{MONITORING_PROVIDER}} → Sentry / other
```

Quick find-and-replace in VS Code:
```
Ctrl+H (find-replace)
Find: {{PROJECT_NAME}}
Replace: your-project-name
Replace All
```

### 3. Initialize .state/ Directory
```bash
mkdir -p .state/
cp .state/*.template.yaml .state/

# Rename templates to active files:
mv .state/execution.template.yaml .state/execution.yaml
mv .state/blockers.template.yaml .state/blockers.yaml
mv .state/release.template.yaml .state/release.yaml
```

### 4. First Agent Session
```bash
git add .
git commit -m "docs(os): initialize Agent Operating System"
git push

# Then start session:
# User message: START DZIEN
```

---

## Operating Principles

### Daily Rituals (MANDATORY)

**START DZIEN** (Session Start)
- Read execution.yaml + blockers.yaml + release.yaml
- Generate platform status report (10 areas)
- Check external tools health (Vercel/GitHub/{{PAYMENT_PROVIDER}}/{{MONITORING_PROVIDER}}/{{DATABASE_PROVIDER}})
- Identify next single action
- Block dependent work if critical tool DOWN

**STOP DZIEN** (Session End)
- Capture work completed
- Output mandatory numeric report (platform table 10 rows + 12 data points)
- Update state files
- Commit + push
- **Never leave without STOP DZIEN**

### Sequential Block Execution

One active block at a time. Structure:

```
BLOCK_[N]: [TYPE] — [Feature Name]

SCOPE:
  Domain: [Auth | API | Frontend | Admin | other]
  Allowed files: [list]
  Forbidden areas: [list]

COMPLETION:
  Build: GREEN
  Tests: X/X PASS
  Console: 0 errors
  Deliverable: [specific output]
```

Examples in `templates/BLOCK_TEMPLATE_LIBRARY.md`:
- FEATURE BLOCK (new features)
- BUG BLOCK (critical bugs)
- DEPLOYMENT BLOCK (staging/production)
- REFACTOR BLOCK (code cleanup)
- MONITORING BLOCK (observability)

### 5 Blocking Gates (QA_GATE)

Before committing each block:

1. **Build Gate** — `npm run build` → GREEN
2. **Unit Tests** — `npm test` → 243/244 PASS (customize count for your project)
3. **E2E Tests** — `npm run test:e2e` → all PASS
4. **Console Errors** — 0 errors (no warnings, no hydration mismatches)
5. **Code Scope** — < 15 files modified (prevents scope creep)

If any gate FAIL → FIX_BLOCKER on same block (never switch blocks).

### State-Driven Execution

`.state/execution.yaml` is authoritative. Never infer state.

```yaml
project:
  name: {{PROJECT_NAME}}

tracks:
  product_execution:
    status: IN_PROGRESS | COMPLETE
    current_step: 1-N
    completed_steps: [1,2,3,...]
    
  system_audit:
    status: WAITING | IN_PROGRESS | COMPLETE

gates:
  build: { status: PASS | FAIL }
  unit_tests: { status: PASS, count: "243/244" }
  e2e: { status: PASS, passed: 10, total: 10 }
  console_errors: { status: PASS, count: 0 }
  github_actions: { status: GREEN | RED }

deployment:
  allowed: true | false
  reason: string
```

---

## Common Workflows

### Starting a New Feature Block

```bash
# 1. Read state
cat .state/execution.yaml

# 2. Select next block from BLOCK_TEMPLATE_LIBRARY.md
# 3. Define BLOCK scope (allowed/forbidden files)
# 4. Update .state/execution.yaml with BLOCK metadata
# 5. Execute block (code/tests/verification)
# 6. Run QA_GATE
# 7. Commit + Push
# 8. STOP DZIEN report
```

### Blocking on External Tool (Blocker)

```bash
# 1. Encounter problem (e.g., Vercel API 403)
# 2. Identify blocker type (code vs external vs data vs environment)
# 3. Read templates/BLOCKED_STATE_HANDLER.md
# 4. Execute recovery procedure (PATH A-D)
# 5. If blocked > 2h → escalate to user

# Update execution.yaml:
blockers:
  active:
    - id: vercel_api_403
      type: external
      status: INVESTIGATING
      description: "..."
```

### Handling Test Failures

```bash
# 1. npm test → FAIL
# 2. Read error + line number
# 3. Fix code (allowed files only)
# 4. npm test → PASS
# 5. QA_GATE all 5 gates
# 6. Commit + Push

# If > 3 attempts → escalate in STOP DZIEN report
```

---

## Customization Guide

### Change Test Count
Edit `.state/execution.template.yaml`:
```yaml
unit_tests:
  count: "243/244"  # Change to your target count
```

### Add/Remove Platform Areas
Edit `templates/PLATFORM_PROGRESS_REPORT.md`:
```
PLATFORM COMPLETION STATUS:
  Overall {{PROJECT_NAME}}: X%
  ├─ Area 1: X%
  ├─ Area 2: X%    # Remove or add
  └─ Area N: X%
```

### Customize BLOCK Domains
Edit `templates/BLOCK_TEMPLATE_LIBRARY.md`:
```
Domain: [Auth | API | Frontend | Admin | YourDomain]
```

### External Tools
Edit `.commands/START_DZIEN.md`:
```bash
# Change tools from Vercel/GitHub/{{PAYMENT_PROVIDER}} to your stack
```

---

## Safety Guarantees

**3 Immutable Rules (Cannot Override):**

1. **Rule 0A** — Never infer state. Always read `.state/execution.yaml`.
2. **Rule 0B** — Read state files before ANY decision.
3. **Rule 0C** — Refuse deploy if ANY gate is not PASS.

**8 Anti-Chaos Rules:**
- No context switching between blocks
- No parallel execution
- No scope creep
- Automatic domain freeze during blocks
- No unrelated debugging
- No skipping QA_GATE
- No multi-file explosion (< 15 files per block)
- No leaving mid-block (STOP DZIEN mandatory)

---

## For Multi-Agent Teams

**Key Principles:**
- Each agent reads AGENTS.md first (universal entrypoint)
- Sequential execution prevents race conditions
- State files are single source of truth
- Atomic commits with context (fix(domain): message)
- Co-Authored-By footer for transparency
- No agent modifies .state/ except execution.yaml

**Example Handoff:**
```bash
# Agent 1 completes BLOCK_5
git commit -m "feat(api): add payment endpoint

Closes BLOCK_5. All gates PASS (243/244 tests, 0 console errors).
Ready for BLOCK_6.

Co-Authored-By: Claude Haiku 4.5 <noreply@anthropic.com>"

git push

# Agent 2 starts next session
# User: "START DZIEN"
# Agent 2 reads state → sees BLOCK_5 COMPLETE
# Agent 2 proceeds to BLOCK_6
```

---

## Files Reference

| File | Purpose | Customization |
|---|---|---|
| AGENTS.md | Core rules, state machine, gates | Replace OperaBridge with {{PROJECT_NAME}}, remove phase roadmaps |
| CLAUDE.md | Project structure, working rules | Adapt to your module structure |
| .commands/START_DZIEN.md | Daily startup ritual | Customize external tools health checks |
| .commands/STOP_DZIEN.md | Daily shutdown ritual | Adjust platform areas in report template |
| .commands/QA_GATE.md | 5 blocking gates | Adjust test count from 243/244 to your target |
| .commands/FIX_BLOCKER.md | Blocker recovery | Remove Stripe/Sentry-specific examples, use {{PAYMENT_PROVIDER}}/{{MONITORING_PROVIDER}} |
| .state/execution.template.yaml | Local verification state | No changes needed (just copy to .state/execution.yaml) |
| .state/blockers.template.yaml | Blocker tracking | No changes needed |
| .state/release.template.yaml | Deployment pipeline | Update URLs from template URLs to {{PRODUCTION_URL}}/{{STAGING_URL}} |
| templates/BLOCK_TEMPLATE_LIBRARY.md | 5 block types | Keep as-is (generic domains) |
| templates/BLOCKED_STATE_HANDLER.md | Recovery procedures | Replace tool-specific examples (Vercel/Stripe → {{VERCEL_PROJECT}}/{{PAYMENT_PROVIDER}}) |
| templates/PLATFORM_PROGRESS_REPORT.md | Session reporting | Customize 10 platform areas per your project |

---

## Troubleshooting

**Q: Agent skipped a step without reading state.**
A: Violation of Rule 0A. Agent MUST read `.state/execution.yaml` before ANY decision. Re-run with START DZIEN.

**Q: Can we deploy without all gates PASS?**
A: No. Rule 0C is immutable. All gates MUST PASS. Use BLOCKED_STATE_HANDLER.md to recover blockers.

**Q: What if external tool ({{PAYMENT_PROVIDER}}) is DOWN?**
A: See `.commands/FIX_BLOCKER.md` → PATH B (External Tool Blocker). Mark in execution.yaml, switch to non-dependent work (docs/refactor), check tool status page every 15 min.

**Q: How to handle test failures?**
A: See AGENTS.md → STEP 4 "Build + Test + Verify". Fix only allowed files, re-run tests, run QA_GATE. Max 3 attempts, then escalate.

---

## Version

**AI SaaS OS Template — v1.0**
- Extracted from OperaBridge Alfa (production-validated)
- 13 files, 7 placeholders, 80% reusable
- Supports up to 5+ concurrent agents
- No breaking changes to architecture between projects

---

**Ready to launch. First step: replace placeholders + git push.**
