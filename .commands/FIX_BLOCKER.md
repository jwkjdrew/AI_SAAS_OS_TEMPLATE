# FIX_BLOCKER — Blocker Recovery Procedures

**Purpose**: Recover from blockers without switching blocks.

**When to Use**: When QA_GATE fails OR external tool fails during block execution.

**Key Rule**: NEVER switch blocks. FIX blocker on same block.

---

## Blocker Types

```
BLOCKER ENCOUNTERED
    ↓
TYPE?
    ├─ CODE (fixable by us)
    ├─ EXTERNAL (tool down/degraded)
    ├─ DATA (missing seed/schema)
    ├─ ENVIRONMENT (missing credentials)
    └─ UNKNOWN (investigate)
```

---

## PATH A: Code Blocker (Fixable By Us)

**Symptoms:**
- Test failure + stack trace
- TypeScript error
- Build error
- Logic bug
- Missing endpoint

**Recovery:**
1. Read error message carefully (stack trace, line number, file)
2. Identify root cause:
   - Null reference? → add null check
   - Async/await? → add await or promise chain
   - Type mismatch? → fix type annotation
   - Missing function? → implement it
3. Fix ONLY allowed files (per block definition)
4. Re-run failing test: `npm test [specific-test]`
5. If PASS → run QA_GATE (all 5 gates)
6. If FAIL → iterate (back to step 1)

**Iteration Limit:** 3 attempts (15-20 min)
- If same blocker persists after 3 fixes → escalate in STOP_DZIEN

**Example Flow:**
```
Blocker: E2E test "should add item" → timeout

Diagnosis:
  - Test calls POST /api/items (not implemented)
  - Error: "POST /api/items → 404"

Fix:
  - Create app/api/items/route.ts
  - Add handler POST: create item
  - Test again: npm test -- --grep "add item"

Verify:
  - npm test: PASS
  - npm run test:e2e: PASS
  - npm run build: PASS
  - QA_GATE: ALL PASS

Unblock:
  - Mark: active_block.status = IN_PROGRESS (continue block)
  - .state/blockers.yaml: status = RESOLVED (or remove)
```

---

## PATH B: External Tool Blocker (Not Fixable By Us)

**Symptoms:**
- {{VERCEL_PROJECT}} API 403
- GitHub down (500 error)
- {{PAYMENT_PROVIDER}} webhook timeout
- {{DATABASE_PROVIDER}} connection pool exhausted
- {{MONITORING_PROVIDER}} unavailable

**Diagnosis:**
1. Check external tool status:
   - {{VERCEL_PROJECT}}: status page
   - GitHub: githubstatus.com
   - {{PAYMENT_PROVIDER}}: status.{{PAYMENT_PROVIDER}}.com
   - {{MONITORING_PROVIDER}}: status.{{MONITORING_PROVIDER}}.io
   - {{DATABASE_PROVIDER}}: provider's status page

2. Check our connection:
   ```bash
   curl -I https://{{PRODUCTION_URL}}/
   ```

3. Check our credentials:
   ```bash
   cat .env.local | grep {{PAYMENT_PROVIDER}}
   # Should show valid API key, not empty or "invalid"
   ```

**Decision Tree:**

**Service DOWN (tool status shows outage):**
```
Action:
  → Document: .state/blockers.yaml → "Tool DOWN, ETA: [from status page]"
  → Mark: status = INVESTIGATING
  → Switch: to non-dependent work (docs, refactor, other blocks)
  → Check: status page every 15 min
  → DO NOT: retry every minute (wastes time)
```

**Service UP but request fails (403, 401, timeout):**
```
Root Cause Likely:
  - Credentials expired
  - Rate limit exceeded
  - Wrong endpoint / deprecated API
  - Authorization token invalid

Action:
  → Verify credentials: check .env, confirm tokens not rotated
  → Check rate limits: {{PAYMENT_PROVIDER}}/{{DATABASE_PROVIDER}} typically 100 req/s
  → Try manual request: curl with different params
  → If still fails: escalate to user (may need to rotate credentials)
```

**Service intermittent (works sometimes, fails sometimes):**
```
Root Cause Likely:
  - Service degraded
  - Our timeout too short
  - Network flakiness

Action:
  → Retry 3x with exponential backoff (1s, 2s, 4s)
  → If still fails: escalate + document in blocker
  → Switch: to non-dependent work, check back in 15 min
```

**Document:**
```yaml
blockers:
  active:
    - id: vercel_api_403
      type: external_tool
      severity: SEV1
      description: "{{VERCEL_PROJECT}} API returns 403"
      root_cause: "INVESTIGATING - possible token expiration"
      status: INVESTIGATING
      diagnosis_steps:
        - "Checked status page → all services GREEN"
        - "Verified credentials in .env → valid"
        - "curl to API → HTTP 200"
        - "Deployment request → 403 Forbidden"
      next_action: "Rotate {{VERCEL_PROJECT}}_TOKEN or check rate limits"
      requires_user_action: true
```

**Wait Policy:**
- Tool DOWN → wait 15-30 min, don't block full session
- Tool DEGRADED → retry 3x, then mark INVESTIGATING + wait
- Tool UP but fails → likely our credentials → escalate to user

---

## PATH C: Data Blocker (Missing Seed/Schema)

**Symptoms:**
- "Expected column 'X' in table 'Y'" (schema missing)
- "Seed user not found" (test data missing)
- "Foreign key constraint failed" (related data missing)

**Diagnosis:**
1. Schema missing:
   ```bash
   # Check schema file
   cat prisma/schema.prisma | grep -i "model Thing"
   
   # If missing: add to prisma/schema.prisma
   # Then:
   npx prisma migrate dev --name add_thing
   npx prisma db push
   ```

2. Seed missing:
   ```bash
   # Check seed file
   cat prisma/seed.ts | grep -i "create test user"
   
   # If missing: add to prisma/seed.ts
   # Then:
   npx prisma db seed
   ```

**Recovery:**
```bash
# If schema missing:
  1. Add column to prisma/schema.prisma
  2. npx prisma migrate dev --name add_{{column_name}}
  3. npx prisma db push
  4. Verify: npx prisma db execute "SELECT * FROM {{table}} LIMIT 1"
  5. Re-run test

# If seed missing:
  1. Add seed logic to prisma/seed.ts
  2. npx prisma db seed
  3. Verify: npx prisma studio (or query)
  4. Re-run test

# If both missing:
  1. Schema + migration + seed + test = 10-15 min block
```

**After Fix:**
- Re-run QA_GATE (all 5 gates)
- If test passes → unblock
- If test still fails → may be different blocker (logic error, not data)

---

## PATH D: Environment Blocker (Missing Credentials)

**Symptoms:**
- "process.env.{{PAYMENT_PROVIDER}}_SECRET_KEY is undefined"
- "{{DATABASE_PROVIDER}} config not initialized"
- "{{MONITORING_PROVIDER}}: connection timeout"
- ".env.local missing or invalid"

**Diagnosis:**
1. Check .env.local:
   ```bash
   cat .env.local | grep {{PAYMENT_PROVIDER}}_SECRET_KEY
   # Should output: {{PAYMENT_PROVIDER}}_SECRET_KEY=sk_test_xxx
   ```

2. Check .env.example:
   ```bash
   cat .env.example | grep {{PAYMENT_PROVIDER}}_SECRET_KEY
   # Shows expected format
   ```

3. Check how it's used:
   ```bash
   grep -r "process.env.{{PAYMENT_PROVIDER}}_SECRET_KEY" app/
   # Verify correct usage in code
   ```

**Recovery:**
```bash
# If variable missing from .env.local:
  1. Add: {{PAYMENT_PROVIDER}}_SECRET_KEY=sk_test_xxx
  2. Restart dev server: npm run dev
  3. Re-run test

# If variable present but wrong format:
  1. Verify format matches .env.example
  2. Check for: newlines, quotes, special chars
  3. Update .env.local with correct value
  4. Restart dev server

# If token expired:
  1. Request new token from user ({{PAYMENT_PROVIDER}}/{{DATABASE_PROVIDER}}/{{MONITORING_PROVIDER}})
  2. Update .env.local
  3. Restart dev server
  4. Re-run test

# CRITICAL:
  - NEVER commit .env.local to git
  - Use: git rm --cached .env.local
  - Verify: .gitignore includes .env.local
```

---

## PATH UNKNOWN: Investigate (Max 30 Min)

**Symptoms:** Error doesn't fit code/external/data/environment categories.

**Procedure:**
1. Read error message 3x carefully
2. Search codebase: `grep -r "error message"`
3. Check recent commits: `git log --oneline -10`
4. Check {{DATABASE_PROVIDER}} logs / {{MONITORING_PROVIDER}} logs
5. Try minimal reproduction: create test case that fails
6. If no progress after 30 min → escalate to user

**Document:**
```yaml
blockers:
  active:
    - id: unknown_blocker_001
      type: unknown
      severity: SEV1 | SEV2 | SEV3
      description: "[exact error message]"
      investigation_steps:
        - "[step 1 taken]"
        - "[step 2 taken]"
        - "[step 3 taken]"
      hypothesis: "[best guess at root cause]"
      next_action: "user investigation / external escalation"
```

---

## Escalation (2+ Hours Blocked)

**If blocker unresolved after:**
- 3 FIX attempts (code blocker)
- 2 retries (external tool)
- 30 min investigation (unknown blocker)

**Escalation Procedure:**

1. Document blocker thoroughly:
   ```yaml
   .state/blockers.yaml:
     - diagnosis_steps: [all steps taken]
     - investigation_log: [findings]
     - requires_user_action: true
     - estimated_fix_time_minutes: X
   ```

2. Update active_block:
   ```yaml
   status: BLOCKED
   blocked_reason: "[specific issue]"
   blocked_since: "ISO8601_timestamp"
   requires_user_action: true
   ```

3. Commit WIP:
   ```bash
   git add .state/blockers.yaml .state/execution.yaml
   git commit -m "BLOCK_[N]: BLOCKED on blocker_id — awaiting user action
   
   Diagnosis:
     [steps taken]
     [root cause or unknown]
   
   Next action:
     User provides: [missing token | restart tool | approval]
   
   Co-Authored-By: Claude Haiku 4.5 <noreply@anthropic.com>"
   git push
   ```

4. STOP_DZIEN report:
   - Document blocker
   - Output escalation summary
   - Mark: "awaiting user action"

5. Wait for user to resolve + respond

---

## NEVER DO (Anti-Patterns)

```
❌ DO NOT: Switch blocks while current block BLOCKED
   (Follow: FIX → verify QA_GATE → then next block)

❌ DO NOT: Retry external API every 30 seconds
   (Resource waste. Retry 3x with backoff, then wait 15 min)

❌ DO NOT: Ignore escalation limit
   (If 2h blocked → escalate. Don't wait 5h for user)

❌ DO NOT: Modify forbidden areas while fixing blocker
   (Scope still locked. Only touch allowed files)

❌ DO NOT: Commit WIP without documenting blocker
   (.state/blockers.yaml MUST be updated before commit)

❌ DO NOT: Continue work around the blocker
   (E.g., "I'll implement B while A is blocked")
   (Sequential execution means: block A DONE or escalated, then B)

❌ DO NOT: Lose sight of the blocker
   (Document it. Track it. Escalate it. Don't let it disappear)
```

---

**Recovery Duration**: 30 min - 2 hours (max)  
**Escalation**: After 3 attempts or 2 hours blocked  
**Output**: .state/blockers.yaml + STOP_DZIEN report with escalation summary
