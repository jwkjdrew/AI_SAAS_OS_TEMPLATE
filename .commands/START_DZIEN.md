# START DZIEN — Daily Startup Ritual

**Purpose**: Session startup verification and platform health check.

**Mandatory**: Every session MUST start with START_DZIEN.

---

## 6-Step Startup Sequence

### STEP 1: Read Core State Files

```bash
# Read authoritative state (NEVER infer)
cat .state/execution.yaml
cat .state/blockers.yaml
cat .state/release.yaml
```

**What to verify:**
- Current track (product_execution vs system_audit)
- Current step + status
- Completed steps list
- Active blockers (if any)
- Deployment state

### STEP 2: Generate Platform Completion Status

Calculate percentage for each area (customize per your project):

```
PLATFORM COMPLETION STATUS:
  Overall {{PROJECT_NAME}}: X%
  ├─ Core Services / API: X%
  ├─ Web Frontend: X%
  ├─ App/Admin: X%
  ├─ Authentication: X%
  ├─ Database: X%
  ├─ Payments ({{PAYMENT_PROVIDER}}): X%
  ├─ Monitoring ({{MONITORING_PROVIDER}}): X%
  ├─ Deployment ({{VERCEL_PROJECT}}): X%
  └─ Workflow / OS: X%
```

**How to calculate:**
```
Percentage = (Completed Features / Total Features) × 100

Example:
  Core Services: 12/15 features = 80%
  Web Frontend: 8/10 features = 80%
  App/Admin: 7/10 features = 70%
  Auth: 5/5 features = 100%
  Database: 3/3 features = 100%
  Overall: (12+8+7+5+3) / (15+10+10+5+3) = 35/43 = 81%
```

### STEP 3: Check External Tools Health

**Vercel ({{VERCEL_PROJECT}}):**
```bash
curl -I https://{{PRODUCTION_URL}}/
# Should return: HTTP/2 200

# Or use CLI:
vercel status
```

**GitHub:**
```bash
git status
git remote -v
# Should show origin correctly configured

# Or use CLI:
gh api repos/{{GITHUB_REPO}} --jq '.name'
```

**{{DATABASE_PROVIDER}}:**
```bash
# Depends on your provider (Neon, Supabase, etc.)
# Verify connection string in .env.local
# Attempt one read query:
npm run db:query "SELECT 1"
```

**{{PAYMENT_PROVIDER}}:**
```bash
# Test API credentials
curl https://api.{{PAYMENT_PROVIDER}}.com/v1/account \
  -H "Authorization: Bearer ${{PAYMENT_PROVIDER | upper}}_SECRET_KEY"
# Should return: 200 with account data
```

**{{MONITORING_PROVIDER}}:**
```bash
# Verify webhook/collector endpoint is accessible
curl https://{{MONITORING_PROVIDER}}-collector.example.com/health
# Should return: 200 or 204
```

### STEP 4: Report Tool Health Status

```
EXTERNAL TOOLS HEALTH:
  ✓ {{VERCEL_PROJECT}} ({{PRODUCTION_URL}}): OPERATIONAL
  ✓ GitHub ({{GITHUB_REPO}}): OPERATIONAL
  ✓ {{DATABASE_PROVIDER}}: OPERATIONAL
  ✓ {{PAYMENT_PROVIDER}}: OPERATIONAL
  ✓ {{MONITORING_PROVIDER}}: OPERATIONAL
```

**Status Levels:**
- ✓ OPERATIONAL — tool responds, no errors
- ⚠ DEGRADED — tool responds but with delays
- ✗ DOWN — tool unreachable or returns errors

### STEP 5: Check for Active Blockers

From `.state/blockers.yaml`:

```yaml
blockers:
  active:
    - id: blocker_001
      status: INVESTIGATING | OPEN | RESOLVED
      severity: SEV0 | SEV1 | SEV2 | SEV3
      type: code | external | data | environment
      description: "..."
```

**If blockers exist:**
- SEV0 (platform down) → STOP: report to user, wait for resolution
- SEV1 (blocks execution) → investigate + escalate in STOP DZIEN
- SEV2 (degraded) → document + continue with non-dependent work
- SEV3 (cosmetic) → continue, fix later

### STEP 6: Classify Work Type + Identify Next Action

**Work Classification:**
```
IF all tools OPERATIONAL AND no SEV0/SEV1 blockers:
  → FEATURE: proceed with next planned block
  → BUG: proceed with fix block
  → DEPLOYMENT: proceed with deploy block
  
IF any tool DEGRADED:
  → MONITORING: check monitoring systems
  → WAIT: choose non-dependent work (docs, refactor, testing)
  
IF tool DOWN or SEV0 blocker:
  → BLOCKED: cannot proceed
  → OUTPUT: "✗ BLOCKED: [reason]"
  → SUGGEST: non-dependent work alternatives
  → DO NOT START new block
```

---

## START DZIEN REPORT Template

```
═══════════════════════════════════════════════════════════════
START DZIEN REPORT — {{DATE}} {{TIME}}
═══════════════════════════════════════════════════════════════

PROJECT: {{PROJECT_NAME}}
State file: .state/execution.yaml ✓ (read)
Branch: {{GIT_BRANCH}} ({{GIT_COMMIT_SHORT}})

───────────────────────────────────────────────────────────────
PLATFORM COMPLETION STATUS:
───────────────────────────────────────────────────────────────

Overall {{PROJECT_NAME}}: X%
  ├─ Core Services / API: X%
  ├─ Web Frontend: X%
  ├─ App/Admin: X%
  ├─ Authentication: X%
  ├─ Database: X%
  ├─ {{PAYMENT_PROVIDER}}: X%
  ├─ {{MONITORING_PROVIDER}}: X%
  ├─ {{VERCEL_PROJECT}}: X%
  └─ Workflow / OS: X%

───────────────────────────────────────────────────────────────
EXTERNAL TOOLS HEALTH:
───────────────────────────────────────────────────────────────

✓ {{VERCEL_PROJECT}}: OPERATIONAL
✓ GitHub: OPERATIONAL
✓ {{DATABASE_PROVIDER}}: OPERATIONAL
✓ {{PAYMENT_PROVIDER}}: OPERATIONAL
✓ {{MONITORING_PROVIDER}}: OPERATIONAL

───────────────────────────────────────────────────────────────
ACTIVE BLOCKERS:
───────────────────────────────────────────────────────────────

None (platform healthy)

───────────────────────────────────────────────────────────────
WORK CLASSIFICATION:
───────────────────────────────────────────────────────────────

Status: ✓ READY TO PROCEED
Next Action: [BLOCK_N: FEATURE / BUG / DEPLOYMENT / REFACTOR / MONITORING]
Dependencies: None

═══════════════════════════════════════════════════════════════
✓ START DZIEN COMPLETE — Ready to execute next block
═══════════════════════════════════════════════════════════════
```

---

## If Tools Are DOWN

```
═══════════════════════════════════════════════════════════════
✗ START DZIEN REPORT — BLOCKED
═══════════════════════════════════════════════════════════════

Status: ✗ BLOCKED: {{VERCEL_PROJECT}} unavailable

External Tools Health:
  ✗ {{VERCEL_PROJECT}}: DOWN (API 503 Service Unavailable)
  ✓ GitHub: OPERATIONAL
  ✓ {{DATABASE_PROVIDER}}: OPERATIONAL
  ✓ {{PAYMENT_PROVIDER}}: OPERATIONAL
  ✓ {{MONITORING_PROVIDER}}: OPERATIONAL

Affected Blocks:
  ✗ DEPLOYMENT blocks (cannot deploy)
  ✓ FEATURE blocks (non-deployment work can continue)

Alternative Work Available:
  ✓ BLOCK_X: REFACTOR — code cleanup / linting
  ✓ BLOCK_Y: MONITORING — improve alerting
  ✓ Documentation updates
  ✓ Test coverage improvements

Tool Status Link: https://{{VERCEL_PROJECT}}.status.page/
Estimated Recovery: Check status page every 15 min

Action: Wait for tool recovery OR proceed with non-dependent work
Do NOT start deployment blocks until {{VERCEL_PROJECT}} OPERATIONAL
═══════════════════════════════════════════════════════════════
```

---

## Blocking Rules

**NEVER proceed if:**
- ❌ Tool status unknown (always check, don't assume)
- ❌ SEV0 blocker active (platform down)
- ❌ SEV1 blocker active without escalation plan
- ❌ Git repo in broken state (uncommitted changes from previous session)
- ❌ Previous STOP DZIEN not completed

**ALWAYS proceed if:**
- ✅ All tools OPERATIONAL
- ✅ All SEV0/SEV1 blockers resolved or escalated
- ✅ Git repo clean
- ✅ Previous session STOP DZIEN completed

---

**Ritual**: START DZIEN  
**Frequency**: Every session start  
**Duration**: 3-5 minutes  
**Output**: Mandatory START DZIEN REPORT (shows platform health + work classification)
