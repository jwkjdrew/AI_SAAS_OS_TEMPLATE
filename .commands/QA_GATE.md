# QA_GATE — 5 Blocking Quality Gates

**Purpose**: Verify block quality before commit. One FAIL = block STOPS.

**When to Run**: After completing code + tests, before `git commit`.

---

## 5 Blocking Gates

### Gate 1: Build Gate ✅

**Command:**
```bash
npm run build
```

**Verification:**
- ✅ No compile errors
- ✅ No TypeScript errors
- ✅ No missing dependencies
- ✅ All imports resolved
- ✅ Build output created

**If FAIL:**
```bash
# Read error message
npm run build 2>&1 | grep -i "error"

# Fix the error (TypeScript type, missing import, etc)
# Edit the offending file
# Retry: npm run build
```

**Status:**
- PASS → proceed to Gate 2
- FAIL → FIX_BLOCKER (stay on same block)

---

### Gate 2: Unit Tests Gate ✅

**Command:**
```bash
npm test
```

**Verification:**
- ✅ All unit tests PASS
- ✅ Test count: X/Y PASS (default: 243/244 or customize for your project)
- ✅ No skipped/pending tests
- ✅ No test timeout errors

**If FAIL:**
```bash
# Identify failing tests
npm test -- --listTests | grep FAIL

# Run specific test
npm test -- path/to/test.spec.ts

# Fix the test or the code
# Retry: npm test
```

**Status:**
- PASS (243/244 or your target) → proceed to Gate 3
- FAIL → FIX_BLOCKER

---

### Gate 3: E2E Tests Gate ✅

**Command:**
```bash
npm run test:e2e
# or
npx playwright test
```

**Verification:**
- ✅ All E2E tests PASS
- ✅ No flaky/intermittent failures
- ✅ All phases complete (if applicable)
- ✅ Screenshot/video evidence (if enabled)

**If FAIL:**
```bash
# Run specific E2E test
npm run test:e2e -- --grep "test name"

# Check browser logs
# Fix the code (not the test)
# Retry: npm run test:e2e
```

**Status:**
- PASS (all tests) → proceed to Gate 4
- FAIL → FIX_BLOCKER

---

### Gate 4: Console Errors Gate ✅

**Verification:**
During E2E tests, browser console must show:
- ✅ 0 errors
- ✅ 0 unhandled exceptions
- ✅ 0 hydration mismatches
- ✅ 0 network 4xx/5xx errors (expected)

**How to Check:**
```bash
# During E2E test run, monitor browser console
# Or check E2E test logs:
npx playwright test --reporter=html
# Open: playwright-report/index.html
# Review console logs per test
```

**If FAIL:**
```bash
# Identify console error source
# Edit code to fix
# Verify with: npm run dev
# Then retry QA_GATE
```

**Status:**
- PASS (0 console errors) → proceed to Gate 5
- FAIL → FIX_BLOCKER

---

### Gate 5: Code Scope Gate ✅

**Command:**
```bash
git diff --stat
```

**Verification:**
- ✅ Files changed: < 15 files (prevents scope creep)
- ✅ Changes are focused (one domain, one feature)
- ✅ No accidental modifications
- ✅ No protected files modified (unless required by block)

**If FAIL:**
```bash
# Review what files changed
git diff --stat

# If accidental changes:
git checkout path/to/unrelated/file

# If scope too broad:
# Block is out of scope → escalate
# Should have been split into multiple blocks
```

**Status:**
- PASS (< 15 files, focused) → ALL GATES PASS ✅
- FAIL → STOP (scope violation)

---

## QA_GATE Execution Flow

```
BLOCK COMPLETE (code written, tests run locally)
     ↓
RUN GATE 1: Build
  ├─ PASS → continue
  └─ FAIL → FIX_BLOCKER (step 3)
     ↓
RUN GATE 2: Unit Tests
  ├─ PASS → continue
  └─ FAIL → FIX_BLOCKER (step 3)
     ↓
RUN GATE 3: E2E Tests
  ├─ PASS → continue
  └─ FAIL → FIX_BLOCKER (step 3)
     ↓
RUN GATE 4: Console Errors
  ├─ PASS → continue
  └─ FAIL → FIX_BLOCKER (step 3)
     ↓
RUN GATE 5: Code Scope
  ├─ PASS → ALL GATES ✅ PASS
  └─ FAIL → scope error → escalate
     ↓
ALL GATES PASS
     ↓
COMMIT + PUSH
     ↓
STOP_DZIEN REPORT
```

---

## FIX_BLOCKER (If Any Gate FAILS)

**Do NOT skip QA_GATE or work around failures.**

**Procedure:**
1. Note which gate failed
2. Read the error message (don't ignore it)
3. Fix ONLY allowed files (per block definition)
4. Re-run that gate + all previous gates
5. If PASS → continue to next gate
6. If FAIL → repeat step 2-5
7. If 3+ attempts → escalate in STOP_DZIEN

**Example:**
```
Gate 2 FAILS (unit test for /api/payment fails)
  └─ Read error: "POST /api/payment returns 500"
  └─ Edit: app/api/payment/route.ts
  └─ Re-run: npm test
  └─ If PASS → retry Gate 3
  └─ If FAIL → try again (max 3 attempts)
  └─ If still FAIL → document in STOP_DZIEN
```

---

## QA_GATE Checklist

Before `git commit`, verify all 5 gates:

```
QA_GATE VERIFICATION CHECKLIST

Before Commit:
  ☐ Gate 1: npm run build → PASS (0 errors)
  ☐ Gate 2: npm test → PASS (X/Y tests)
  ☐ Gate 3: npm run test:e2e → PASS (all phases)
  ☐ Gate 4: Console check → 0 errors
  ☐ Gate 5: git diff --stat → < 15 files

After Commit:
  ☐ git push succeeded
  ☐ CI pipeline GREEN (wait for GitHub Actions)
  ☐ Ready for STOP_DZIEN report

If ALL gates PASS:
  ☐ Commit message: fix(context): [description]
  ☐ Co-Authored-By footer: Claude Haiku 4.5 <noreply@anthropic.com>
  ☐ Push to origin/main
  ☐ Wait for CI GREEN
  ☐ Output STOP_DZIEN report
```

---

## Automation Suggestion

Add to your `package.json` for automated QA_GATE:

```json
{
  "scripts": {
    "test": "vitest",
    "test:e2e": "playwright test",
    "test:all": "npm run build && npm test && npm run test:e2e",
    "qa-gate": "npm run test:all && echo '✅ All QA gates PASS'"
  }
}
```

Then run:
```bash
npm run qa-gate
```

---

**Gate Duration**: 5-15 minutes per block  
**Frequency**: Before every commit  
**Requirement**: ALL 5 gates MUST PASS (one FAIL = BLOCK STOPPED)  
**Escalation**: If 3+ gate failures → escalate in STOP_DZIEN
