# STOP DZIEN — Daily Shutdown Ritual

**Purpose**: Session completion, platform state capture, and mandatory reporting.

**Mandatory**: Every session MUST end with STOP_DZIEN before leaving.

---

## 7-Step Shutdown Sequence

### STEP 1: Capture Work Completed

What was accomplished in this session?

```
WORK COMPLETED:
  ✓ [BLOCK_N]: [Feature/Bug/Deployment/Refactor/Monitoring] — [description]
  ✓ [BLOCK_M]: [description] (if multiple blocks)
  
Commits:
  - [hash]: [commit message]
  - [hash]: [commit message]
```

### STEP 2: Update Platform Percentages

Re-calculate completion status (copy from START_DZIEN):

```
PLATFORM COMPLETION STATUS:
  Overall {{PROJECT_NAME}}: X% → X% (delta: +X%)
  ├─ Core Services: X% → X%
  ├─ Web Frontend: X% → X%
  ├─ App/Admin: X% → X%
  ├─ Auth: X% → X%
  ├─ Database: X% → X%
  ├─ {{PAYMENT_PROVIDER}}: X% → X%
  ├─ {{MONITORING_PROVIDER}}: X% → X%
  ├─ {{VERCEL_PROJECT}}: X% → X%
  └─ Workflow/OS: X% → X%
```

### STEP 3: Report QA_GATE Status

From recent build + test run:

```
BUILD STATUS:
  ✓ npm run build: PASS (0 errors)
  
UNIT TESTS:
  ✓ npm test: PASS (X/Y tests)
  
E2E TESTS:
  ✓ npm run test:e2e: PASS (all phases completed)
  
CONSOLE ERRORS:
  ✓ Browser console: 0 errors, 0 warnings
  
CODE SCOPE:
  ✓ git diff --stat: Z files changed (< 15 file limit)
  
GITHUB ACTIONS:
  ✓ CI/CD pipeline: GREEN ✓
```

### STEP 4: Document Blockers (If Any)

From `.state/blockers.yaml`:

```
BLOCKERS:
  None (session clean) OR
  
  Active:
    - ID: blocker_001
      Status: INVESTIGATING | ESCALATED
      Severity: SEV1 | SEV2 | SEV3
      Description: [what's blocked]
      Duration: X hours
      Next: [user action needed]
```

### STEP 5: Report Code vs External Issues

```
ISSUES CLASSIFICATION:

Code Issues (fixable by agent):
  [list of bugs fixed / refactors completed]
  
External Tool Issues (blocker):
  [list of external tools that failed + status]
  
Data Issues (missing seed/schema):
  [list of data problems encountered]
  
Environment Issues (missing credentials):
  [list of env variable problems]
```

### STEP 6: Generate Mandatory Report (12 Data Points)

**REQUIRED** 12 data points per session:

1. **Phase** → current execution phase name
2. **Blocker** → active blocker ID or "None"
3. **Build Status** → PASS / FAIL
4. **Unit Tests** → X/Y PASS
5. **E2E Tests** → all PASS / N PASS / FAIL
6. **GitHub Actions** → GREEN / RED / IN_PROGRESS
7. **{{VERCEL_PROJECT}}** → OPERATIONAL / DEGRADED / DOWN
8. **Production Status** → DEPLOYED / READY / LOCKED
9. **Git Status** → all changes committed + pushed
10. **Console Errors** → 0 / X errors
11. **Next Tools** → [list of next 3 planned blocks/tools]
12. **Session Metrics** → duration, commits, files changed

### STEP 7: Validation Checklist (Before Output)

```
✓ .state/execution.yaml read
✓ All tests passed (or failures documented)
✓ No uncommitted changes (git status clean)
✓ All commits pushed (git push succeeded)
✓ Platform completion percentages updated
✓ Blockers documented (or none)
✓ 12 required data points captured
✓ STOP_DZIEN report ready for output
✓ No secrets in commit messages
✓ Git branch clean (no dangling commits)
```

---

## STOP DZIEN REPORT Template

```
═══════════════════════════════════════════════════════════════
STOP DZIEN REPORT — {{DATE}} {{TIME}}
═══════════════════════════════════════════════════════════════

PROJECT: {{PROJECT_NAME}}
Session Duration: X hours Y minutes
Branch: {{GIT_BRANCH}} ({{GIT_COMMIT_SHORT}})

───────────────────────────────────────────────────────────────
WORK COMPLETED THIS SESSION:
───────────────────────────────────────────────────────────────

✓ BLOCK_[N]: [TYPE] — [description]
  Commits: [hash1], [hash2]
  Files: X files changed
  
(repeat for each block completed)

───────────────────────────────────────────────────────────────
PLATFORM COMPLETION STATUS:
───────────────────────────────────────────────────────────────

Overall {{PROJECT_NAME}}: X% (START) → X% (STOP) [+X%]
  ├─ Core Services: X% → X% [+X%]
  ├─ Web Frontend: X% → X% [+X%]
  ├─ App/Admin: X% → X% [+X%]
  ├─ Auth: X% → X% [+X%]
  ├─ Database: X% → X% [+X%]
  ├─ {{PAYMENT_PROVIDER}}: X% → X% [+X%]
  ├─ {{MONITORING_PROVIDER}}: X% → X% [+X%]
  ├─ {{VERCEL_PROJECT}}: X% → X% [+X%]
  └─ Workflow/OS: X% → X% [+X%]

───────────────────────────────────────────────────────────────
QUALITY GATES (12 Required Data Points):
───────────────────────────────────────────────────────────────

 1. Phase: [execution phase name]
 2. Blocker: None (or blocker_XXX)
 3. Build: ✓ PASS (0 errors)
 4. Unit Tests: ✓ X/Y PASS
 5. E2E Tests: ✓ all PASS
 6. GitHub Actions: ✓ GREEN
 7. {{VERCEL_PROJECT}}: ✓ OPERATIONAL
 8. Production: ✓ DEPLOYED (or READY)
 9. Git: ✓ all pushed (no uncommitted)
10. Console Errors: ✓ 0 errors
11. Next Blocks: BLOCK_N, BLOCK_M, BLOCK_O
12. Session: 4h 30m, 3 commits, 28 files

───────────────────────────────────────────────────────────────
ACTIVE BLOCKERS:
───────────────────────────────────────────────────────────────

None (session complete) OR
  - blocker_001: [SEV1] [description] [duration]
  - blocker_002: [SEV2] [description] [duration]

───────────────────────────────────────────────────────────────
ISSUES CLASSIFICATION:
───────────────────────────────────────────────────────────────

Code Issues (fixed): [list]
External Issues (waiting): [list]
Data Issues (resolved): [list]
Env Issues (resolved): [list]

───────────────────────────────────────────────────────────────
GIT SUMMARY:
───────────────────────────────────────────────────────────────

Commits: [hash1] [hash2] [hash3]
Files: 28 changed, X insertions, Y deletions
Status: ✓ git push succeeded
Ahead of main: 0 commits (up to date)

───────────────────────────────────────────────────────────────
NEXT SESSION RECOMMENDATION:
───────────────────────────────────────────────────────────────

Next Blocks (ready to start):
  ☐ BLOCK_[N]: [TYPE] — [description]
  ☐ BLOCK_[M]: [TYPE] — [description]
  ☐ BLOCK_[O]: [TYPE] — [description]

Blockers to resolve:
  [list any pending blockers + action items]

═══════════════════════════════════════════════════════════════
✓ STOP DZIEN COMPLETE — Session successfully closed
═══════════════════════════════════════════════════════════════
```

---

## If Session Has Blockers

```
═══════════════════════════════════════════════════════════════
STOP DZIEN REPORT — BLOCKED
═══════════════════════════════════════════════════════════════

Status: ⚠ BLOCKED (1 active blocker)

Active Blocker:
  ID: blocker_001
  Type: external_tool
  Severity: SEV1 (blocks execution)
  Description: {{VERCEL_PROJECT}} API 403 on deployment
  Duration: 45 minutes
  Root Cause: INVESTIGATING
  Status: Escalated to user
  
Investigation Steps:
  ✓ Checked {{VERCEL_PROJECT}} status page → GREEN
  ✓ Verified credentials in .env.local → valid
  ✓ Tested connection: curl {{PRODUCTION_URL}} → 200 OK
  ✗ Deployment request: POST /v13/deployments → 403 Forbidden
  ✗ Retry attempt #2: same 403 error
  ✗ Retry attempt #3: same 403 error

Current Block: BLOCK_N: DEPLOYMENT — [name] (BLOCKED status)
Previous Blocks: BLOCK_[1..N-1] (all PASS)

Next Steps:
  ☐ User rotates {{VERCEL_PROJECT}} token in .env
  ☐ Agent retries deployment
  ☐ If still fails → investigate rate limits or quota

DO NOT START another block until blocker resolved
═══════════════════════════════════════════════════════════════
```

---

## Blocking Rules

**CANNOT end session without:**
- ❌ Uncommitted changes (must git add + commit)
- ❌ Unpushed commits (must git push)
- ❌ Incomplete QA_GATE (must pass all 5 gates)
- ❌ Missing 12 data points in report

**ALWAYS end session with:**
- ✅ STOP_DZIEN report output
- ✅ All 12 data points captured
- ✅ State files updated
- ✅ Commit + push completed
- ✅ Next block identified

---

**Ritual**: STOP DZIEN  
**Frequency**: Every session end  
**Duration**: 5-10 minutes  
**Output**: Mandatory STOP DZIEN REPORT with 12 required data points  
**Deliverable**: Closed session, clean state, documented blockers, next action identified
