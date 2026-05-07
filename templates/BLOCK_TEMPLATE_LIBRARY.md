# BLOCK Template Library

**Struktura:** 5 template types z mandatory sections  
**Użycie:** Copy template → fill blanks → define ACTIVE BLOCK YAML → execute  
**Commit:** Każdy STOP DZIEN zawiera template type w msg: "BLOCK_[N]: [TYPE] — [name]"

---

## TEMPLATE 1: FEATURE BLOCK

Dla nowych funkcji (new features, new domains)

```
BLOCK_[N]: FEATURE — [Feature Name]

SCOPE:
  Domain: [Core Services | Web Frontend | App/Admin | other]
  Description: [one sentence: what feature does]
  Type: [New API endpoints | New Pages | New Database schema | New Integrations]

ALLOWED FILES:
  - app/api/[feature]/* (specific API routes)
  - app/components/[feature]/* (specific components)
  - lib/[module].ts (new module)
  - tests/[feature].spec.ts
  - tests/[feature].e2e.ts
  - prisma/schema.prisma (schema append only)

FORBIDDEN AREAS:
  - app/api/auth/* (read-only)
  - app/api/{{PAYMENT_PROVIDER}}/* (read-only)
  - lib/db.ts (read-only)
  - public/* (read-only)
  - middleware.ts (read-only)

COMPLETION REQUIREMENTS:
  Build: GREEN (no TypeScript errors)
  Unit Tests: [X]/Y PASS
  E2E Tests: [X]/[X] PASS
  Console Errors: 0
  Code Scope: < 15 files
  Deliverable: [specific: "3 API endpoints callable + database migration applied + 5 E2E tests passing"]

DEPENDENCIES:
  - [Previous BLOCK must be COMPLETED]
  - [Data model/schema ready: YES/NO]

BLOCKERS ANTICIPATED:
  - [Known {{PAYMENT_PROVIDER}} timeout? → fallback plan]
  - [Database migration → rollback tested?]
  - [{{DATABASE_PROVIDER}} schema change → downtime? → plan?]

DURATION ESTIMATE: [2-4 hours]

TEST COVERAGE:
  Unit tests: [list 3-5 test scenarios]
  E2E tests: [list 3-5 user flows]
  Console check: [what errors should NOT appear]
```

---

## TEMPLATE 2: BUG BLOCK

Dla critical bugów (same phase, same domain as blocker)

```
BLOCK_[N]: BUG — [Bug Name / Issue ID]

ROOT CAUSE:
  Issue: [what's broken]
  Root cause: [why it broke — code, library version, environment, data]
  Symptom: [what user sees / what test fails]
  Severity: [SEV0=down, SEV1=broken, SEV2=degraded, SEV3=cosmetic]

SCOPE:
  Domain: [same as blocker]
  Files to touch: [list specific files causing issue]
  Forbidden: [do NOT touch other areas]

SOLUTION:
  Fix: [code change needed]
  Verification: [how to verify fix works]
  Regression risk: [could this break other tests?]

COMPLETION REQUIREMENTS:
  Build: GREEN
  Tests: [X]/Y PASS (specifically: broken tests now pass)
  Regressions: None (previous tests still pass)
  Console: 0 errors
  Verification: [manual test + E2E confirms issue resolved]

DURATION ESTIMATE: [30 min - 2 hours]

ROLLBACK PLAN:
  If fix breaks something: git revert [hash] + deploy
```

---

## TEMPLATE 3: DEPLOYMENT BLOCK

Dla staging/production deployment + validation

```
BLOCK_[N]: DEPLOYMENT — [Release Name / Version]

SCOPE:
  Target: [local → staging → production]
  Changes: [summarize feature/bug/refactor shipped]
  Risk level: [LOW | MEDIUM | HIGH]

PRE-DEPLOYMENT:
  ✓ All previous tests PASS
  ✓ No blockers active
  ✓ Feature flags ready (if needed)
  ✓ Rollback plan documented

DEPLOYMENT STEPS:
  1. Build: npm run build (verify GREEN)
  2. Stage: deployment to {{STAGING_URL}}
  3. Smoke Test: [list 5-10 URLs to verify work]
  4. Monitor: [check {{MONITORING_PROVIDER}} for errors]
  5. Verify: [production endpoints return 200]

SMOKE TEST CHECKLIST:
  ✓ Homepage: / → 200
  ✓ Health: /health → 200
  ✓ Auth: /auth → 200 (or redirect if not authed)
  ✓ Protected: /dashboard → redirect (if not authed) or 200
  ✓ API: /api/[critical-endpoint] → callable + returns data
  ✓ {{PAYMENT_PROVIDER}}: /api/payment/checkout → creates session
  ✓ Errors: {{MONITORING_PROVIDER}} dashboard → no new error spikes
  ✓ Console: Browser console → 0 errors in E2E
  ✓ Mobile: 375px viewport → layout responsive
  ✓ Security: HTTPS valid, security headers present

MONITORING (first 5 min):
  - Error rate: < 1%
  - Response time: p99 < 2s
  - Database: connection pool stable
  - {{PAYMENT_PROVIDER}}: webhook delivery successful

ROLLBACK TRIGGER:
  If error rate > 5% for 60s → auto-rollback
  Manual rollback: git revert [hash] + deploy

DURATION ESTIMATE: [1-2 hours]

COMPLETION CONFIRMATION:
  ✓ {{VERCEL_PROJECT}} deployment: READY
  ✓ Smoke tests: 10/10 PASS
  ✓ Monitoring: GREEN
  ✓ Rollback tested: [manual or auto-verified]
```

---

## TEMPLATE 4: REFACTOR BLOCK

Dla code cleanup, type fixes, tech debt (zero functional changes)

```
BLOCK_[N]: REFACTOR — [Category / Problem Area]

SCOPE:
  Target: [e.g., "Linting errors → 0", "TypeScript types → strict", "Dead code removal"]
  Impact: [zero functional changes (golden path unchanged)]
  Risk: [LOW (pure code cleanup)]

WHAT TO CLEAN:
  - [specific linting errors: list rule IDs]
  - [specific TypeScript issues: file paths]
  - [specific unused code: function/component names]
  - [specific architecture debt: pattern to modernize]

WHAT NOT TO TOUCH:
  - Logic (if statements, loops, functions)
  - Database (schema, migrations)
  - API contracts (request/response shapes)
  - Routes (URLs, redirects)

COMPLETION REQUIREMENTS:
  Build: GREEN
  Unit tests: Y/Y PASS (same as before, no loss)
  E2E tests: [all] PASS (same as before)
  Console: 0 errors (same as before)
  Code: [specific metric] → [target]
    Examples: "ESLint: 289 errors → 0", "TS: 5 any types → 0"

VERIFICATION:
  Functional test: [run through 2-3 golden paths manually]
  Git diff: [verify: changes are cosmetic only]
  Test comparison: [previous tests still pass]

DURATION ESTIMATE: [1-3 hours]

SUCCESS CRITERIA:
  ✓ Metric improved ([errors/dead-code/types])
  ✓ No new test failures
  ✓ Golden paths still work
  ✓ Build time: same or faster
```

---

## TEMPLATE 5: MONITORING BLOCK

Dla observability, metrics, alerting (performance, errors, incidents)

```
BLOCK_[N]: MONITORING — [Service / Metric]

SCOPE:
  Target: [{{MONITORING_PROVIDER}} | Grafana | Analytics | Slack alerts | Database metrics]
  Goal: [setup dashboard | add metric | create alert | fix integration]
  Type: [error tracking | performance | usage | incident response]

WHAT TO ADD:
  - [metric name: "signup_conversion"]
  - [alert rule: "error_rate > 5% for 60s"]
  - [dashboard: "Production Overview"]
  - [integration: "Slack #alerts"]

COMPLETION REQUIREMENTS:
  Setup: [tool configured + credentials valid]
  Test: [send test event → verify appears in dashboard]
  Dashboard: [metrics visible + readable]
  Alert: [trigger rule + Slack message sent]
  Documentation: [where to find dashboard, how to interpret metrics]

DATA POINTS TO TRACK:
  - [e.g., error_rate, response_time_p99, database_connections, payment_success_rate]
  - [e.g., signup_funnel, feature_flag_exposure, user_session_duration]

VERIFICATION:
  Manual: [open dashboard, verify metrics render]
  Integration: [send test event, check alert fires]
  Documentation: [link to dashboard in logs]

DURATION ESTIMATE: [1-3 hours]

SUCCESS CRITERIA:
  ✓ [Metric/Alert] operational
  ✓ Dashboard visible + understandable
  ✓ Test event verified
  ✓ Team can access + interpret data
```

---

## USAGE RULES

1. **Copy Relevant Template** → Based on task type (feature / bug / deployment / refactor / monitoring)

2. **Fill All Sections** → No blanks (use "N/A" if not applicable)

3. **Create ACTIVE BLOCK YAML** → From template info (scope, allowed/forbidden, completion requirements)

4. **Execute with QA_GATE** → All 5 gates MUST PASS

5. **Document in STOP DZIEN** → Include template type in commit msg

6. **Update DAILY_CONTEXT** → Session summary references which template was used

---

## QUICK REFERENCE

| Type | Typical Duration | Risk | QA Focus |
|---|---|---|---|
| FEATURE | 2-4 hours | MEDIUM | New tests PASS, no regressions |
| BUG | 30 min - 2h | MEDIUM | Broken tests now PASS |
| DEPLOYMENT | 1-2 hours | HIGH | Smoke tests + monitoring |
| REFACTOR | 1-3 hours | LOW | Metric improved, tests unchanged |
| MONITORING | 1-3 hours | LOW | Tool operational, data visible |

---

**Template Type:** Reference Library dla wszystkich bloków  
**Usage:** Select template based on BLOCK type  
**Duration:** 15-30 min per block planning
