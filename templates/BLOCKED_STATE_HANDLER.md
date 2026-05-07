# BLOCKED_STATE_HANDLER — Formal Blocker Recovery Procedures

**Purpose**: Comprehensive procedures for recovering from all blocker types without switching blocks.

**Scope**: Code blockers (fixable), external tool blockers (wait/escalate), data blockers (schema/seed), environment blockers (credentials), and unknown blockers (investigate).

---

## Blocker Type Taxonomy

```
BLOCKER ENCOUNTERED
    ↓
TYPE?
    ├─ CODE (fixable by us — test failure, error, missing endpoint)
    ├─ EXTERNAL (tool down/degraded — API 403/500, service unavailable)
    ├─ DATA (missing schema/seed — columns missing, test data not found)
    ├─ ENVIRONMENT (credentials missing/expired — .env.local, tokens)
    └─ UNKNOWN (doesn't fit categories — investigate, escalate)
```

---

## PATH A: Code Blocker (Fixable By Us)

**Symptoms:**
- Test failure with stack trace
- TypeScript compilation error
- Build error (missing file, syntax)
- Logic bug (wrong calculation, missing check)
- Missing API endpoint (404 response)
- Type mismatch (null reference, wrong type)

**Recovery Procedure:**

1. **Read Error Message Carefully**
   - Copy full stack trace
   - Identify file name and line number
   - Note function/method where error occurred
   - Look for "at" lines showing call stack

2. **Identify Root Cause**
   - Null reference? → add null check before use
   - Async/await? → add await keyword or promise chain
   - Type mismatch? → fix type annotation or conversion
   - Missing function? → implement function
   - Wrong parameter? → pass correct parameter
   - Off-by-one? → adjust loop condition or index

3. **Fix Only Allowed Files**
   - Verify file is in ALLOWED FILES list from block definition
   - Do NOT touch forbidden areas (auth, payment, DB)
   - Scope remains locked to current block

4. **Re-Run Failing Test**
   ```bash
   npm test -- --grep "test-name-or-pattern"
   # OR for E2E
   npm run test:e2e -- --grep "test-pattern"
   ```

5. **If PASS → Run QA_GATE (all 5 gates)**
   ```bash
   npm run build
   npm test
   npm run test:e2e
   # Check console for errors
   git diff app/ lib/ | grep -c "lines"  # < 15 files
   ```

6. **If FAIL → Iterate (Max 3 Attempts)**
   - Back to step 1 (read error again)
   - Different root cause? → try different fix
   - Same root cause? → deeper investigation
   - After 3 failed fixes → escalate in STOP_DZIEN

**Example Recovery Flow:**

```
Blocker: E2E test "should add item" times out after 30s
├─ Symptom: timeout in browser
├─ Stack trace: null reference in POST handler

Step 1: Read Error
├─ File: app/api/items/route.ts:24
├─ Error: "Cannot read properties of null (reading 'id')"

Step 2: Identify Root Cause
├─ Item object not created: POST /api/items returns 404
├─ Test expects endpoint to exist
├─ Root cause: handler not implemented

Step 3: Fix Code
├─ Create: app/api/items/route.ts (if missing)
├─ OR: Add POST handler (if file exists)
├─ Add proper request/response handling

Step 4: Re-Test
├─ npm test -- --grep "add item"
├─ Result: ✅ PASS

Step 5: QA_GATE
├─ npm run build → ✅ GREEN
├─ npm test → ✅ ALL PASS
├─ npm run test:e2e → ✅ ALL PASS
├─ Console check → ✅ 0 errors
├─ Code scope → ✅ 3 files touched

Unblock:
├─ .state/blockers.yaml → status: RESOLVED
├─ active_block.status → IN_PROGRESS (continue)
├─ Next block: eligible if QA_GATE passes
```

**Iteration Limits:**
- 3 total attempts max
- If same blocker after 3 fixes → escalate (blocker type: code, requires user assistance)
- Document each iteration in .state/blockers.yaml

---

## PATH B: External Tool Blocker (Not Fixable By Us)

**Symptoms:**
- {{VERCEL_PROJECT}} API returns 403 Forbidden
- GitHub Actions offline (500 error)
- {{PAYMENT_PROVIDER}} webhook timeout (connection refused)
- {{DATABASE_PROVIDER}} connection pool exhausted (too many connections)
- {{MONITORING_PROVIDER}} unavailable (service down)
- Network timeout (request hangs > 30s)

**Diagnosis Procedure:**

1. **Check External Tool Status Page**
   ```
   Vercel: status.vercel.com or https://vercel.com/status
   GitHub: githubstatus.com
   {{PAYMENT_PROVIDER}}: https://status.{{PAYMENT_PROVIDER}}.com
   {{MONITORING_PROVIDER}}: https://status.{{MONITORING_PROVIDER}}.io
   {{DATABASE_PROVIDER}}: provider's incidents/status page
   ```

2. **Check Our Connection**
   ```bash
   # Test endpoint availability
   curl -I https://{{PRODUCTION_URL}}/
   curl -I https://api.github.com
   
   # Check response code and headers
   # 200-299: OK
   # 300-399: Redirect
   # 400-499: Client error (our problem?)
   # 500-599: Server error (their problem)
   ```

3. **Verify Our Credentials**
   ```bash
   cat .env.local | grep {{PAYMENT_PROVIDER}}_SECRET_KEY
   # Should output: {{PAYMENT_PROVIDER}}_SECRET_KEY=sk_test_xxx
   # NOT: empty, "invalid", or "undefined"
   
   # Check .env.example for expected format
   cat .env.example | grep {{PAYMENT_PROVIDER}}_SECRET_KEY
   ```

**Decision Tree:**

### Case 1: Service DOWN (Status Page Shows Outage)

```
Status Page: INCIDENT | MAJOR OUTAGE | DEGRADED
    ↓
Action:
  1. Document blocker:
     .state/blockers.yaml:
       type: external_tool
       status: INVESTIGATING
       description: "{{VERCEL_PROJECT}} API down — ETA from status page: 2h"
  
  2. Update block:
     active_block:
       status: BLOCKED
       blocked_reason: "External service down — waiting for recovery"
       requires_user_action: false
  
  3. Switch to non-dependent work:
     Can I work on other blocks that don't need {{VERCEL_PROJECT}}?
     YES → switch, check status page every 15 min
     NO → escalate to user (2h + waiting)
  
  4. Do NOT retry every minute (wastes time + rate limits)
     
  5. When service recovers:
     Re-run failing operation, verify success, update blocker status
```

### Case 2: Service UP but Request Fails (403, 401, 500, Timeout)

```
Status Page: ALL GREEN
API Response: 403 | 401 | 500 | timeout
    ↓
Root Cause Likely:
  - Credentials expired or rotated
  - Rate limit exceeded (100 req/s typical)
  - Wrong endpoint or deprecated API
  - Authorization token invalid or insufficient scope
  - Request malformed (missing required fields)
  
Investigation:
  1. Verify credentials:
     cat .env.local | grep TOKEN
     Check if recently rotated (ask user)
  
  2. Check rate limits:
     Are we hitting rate limit? (test manually 1-2 requests)
     {{PAYMENT_PROVIDER}} docs: X req/s limit
     {{DATABASE_PROVIDER}} docs: Y queries/s limit
  
  3. Try manual request:
     curl -H "Authorization: Bearer $TOKEN" https://api.example.com/endpoint
     curl -X POST -d "..." https://api.example.com/endpoint
     
  4. Check request format:
     Is payload valid JSON?
     Are all required fields present?
     Are types correct (string vs number)?
  
  5. If still fails:
     Escalate to user (may need credential rotation or support ticket)
```

### Case 3: Service Intermittent (Works Sometimes, Fails Sometimes)

```
Status Page: ALL GREEN
API Responses: sometimes 200, sometimes 500/timeout
    ↓
Root Cause Likely:
  - Service degraded (accepting requests but slow)
  - Our timeout too short (request takes 5s but timeout is 3s)
  - Network flakiness (packets lost, retransmission)
  - Load balancer routing to slow instance
  
Recovery:
  1. Retry with exponential backoff:
     Attempt 1: immediate
     Attempt 2: wait 1s, retry
     Attempt 3: wait 2s, retry
     Attempt 4: wait 4s, retry
     If all 4 fail: escalate
  
  2. Implementation:
     ```javascript
     async function withRetry(fn, maxAttempts = 4) {
       for (let i = 0; i < maxAttempts; i++) {
         try {
           return await fn();
         } catch (e) {
           if (i === maxAttempts - 1) throw e;
           await sleep(Math.pow(2, i) * 1000);
         }
       }
     }
     ```
  
  3. If still fails after 4 attempts:
     Escalate + mark as INVESTIGATING
     Switch to non-dependent work
     Check back in 15 min
```

**Document in .state/blockers.yaml:**

```yaml
blockers:
  active:
    - id: "external_blocker_vercel_api"
      type: "external_tool"
      severity: "SEV1"  # API down = blocks deployment
      status: "INVESTIGATING"
      description: "{{VERCEL_PROJECT}} API returns 403 Forbidden on deployment request"
      timestamp: "2026-05-07T10:00:00Z"
      diagnosis_steps:
        - "Checked status.vercel.com → all services GREEN"
        - "Verified credentials in .env.local → token valid (sk_...)"
        - "curl to deployment API → HTTP 200"
        - "CLI deployment → 403 Forbidden with message: 'Invalid team ID'"
      root_cause: "INVESTIGATING — possible token scope issue or team ID mismatch"
      attempted_fixes:
        - "Verified .env.local has correct token"
        - "Checked token creation date — 3 months old, might be expired"
      next_action: "User should: rotate {{VERCEL_PROJECT}}_TOKEN or verify team ID in .env"
      requires_user_action: true
      escalated_to_user: false
```

**Wait Policy:**
- Tool DOWN (status page shows incident) → wait 15-30 min, don't block entire session
- Tool DEGRADED (intermittent failures) → retry 3x with backoff, then wait 15 min, check again
- Tool UP but fails (403/401) → likely our credentials → escalate to user immediately (they need to rotate token)

---

## PATH C: Data Blocker (Missing Schema/Seed)

**Symptoms:**
- "Expected column 'X' in table 'Y'" → column doesn't exist
- "Seed user not found" → test user not created
- "Foreign key constraint failed" → referenced record missing
- "Prisma client error: column not found" → schema mismatch

**Recovery Procedure:**

1. **Schema Missing (Column/Table)**
   ```bash
   # Check if column exists
   cat prisma/schema.prisma | grep -i "model Thing"
   # If missing → need to add to schema
   
   # Check what model we're missing
   npx prisma db execute "SELECT * FROM information_schema.columns WHERE table_name = 'thing'" 
   # If empty → table doesn't exist
   ```

2. **Fix Schema**
   ```bash
   # Add column to prisma/schema.prisma:
   model Thing {
     id           Int     @id @default(autoincrement())
     name         String
     newColumn    String  @default("default-value")  // ADD THIS
   }
   
   # Create migration
   npx prisma migrate dev --name add_new_column
   # Review generated migration in prisma/migrations/[timestamp]_add_new_column/migration.sql
   
   # Apply to database
   npx prisma db push
   
   # Verify
   npx prisma db execute "SELECT column_name FROM information_schema.columns WHERE table_name = 'thing'"
   ```

3. **Seed Missing (Test Data)**
   ```bash
   # Check seed file
   cat prisma/seed.ts | grep -i "create test user"
   # If missing → need to add seed
   
   # Add to prisma/seed.ts:
   const testUser = await prisma.user.create({
     data: {
       email: "test@example.com",
       name: "Test User"
     }
   });
   
   # Run seed
   npx prisma db seed
   
   # Verify
   npx prisma studio  # Open UI
   # OR query manually
   npx prisma db execute "SELECT * FROM user WHERE email = 'test@example.com'"
   ```

4. **Both Missing (Schema + Seed)**
   ```bash
   # Takes 10-15 min total:
   # 1. Add schema to prisma/schema.prisma (2 min)
   # 2. Create migration (2 min)
   # 3. Apply schema (3 min)
   # 4. Add seed logic (2 min)
   # 5. Run seed (2 min)
   # 6. Re-run test (2 min)
   # 7. Verify QA_GATE (2 min)
   ```

**After Fix:**
```bash
# Re-run failing test
npm test -- --grep "test-that-needs-data"
# Should PASS

# Run QA_GATE (all 5 gates)
npm run build
npm test
npm run test:e2e
# All should be GREEN

# Update blocker
.state/blockers.yaml: status = RESOLVED
```

---

## PATH D: Environment Blocker (Missing Credentials)

**Symptoms:**
- "process.env.{{PAYMENT_PROVIDER}}_SECRET_KEY is undefined"
- "{{DATABASE_PROVIDER}} config not initialized"
- "{{MONITORING_PROVIDER}}: connection timeout"
- ".env.local missing or has wrong permissions"

**Recovery Procedure:**

1. **Check .env.local Exists**
   ```bash
   ls -la .env.local
   # If: "cannot access" → file missing
   
   cat .env.local | head -5
   # Check file is readable (not corrupted)
   ```

2. **Verify Variable Format**
   ```bash
   cat .env.local | grep {{PAYMENT_PROVIDER}}_SECRET_KEY
   # Should output: {{PAYMENT_PROVIDER}}_SECRET_KEY=sk_test_abc123xyz
   
   # Common mistakes:
   # ❌ PAYMENT_SECRET=sk_test_  (incomplete value)
   # ❌ PAYMENT_SECRET = sk_test  (spaces around =)
   # ❌ PAYMENT_SECRET=sk_test\n  (newline at end)
   # ✅ PAYMENT_SECRET=sk_test_abc123xyz  (correct)
   ```

3. **Check Expected Format**
   ```bash
   cat .env.example | grep {{PAYMENT_PROVIDER}}_SECRET_KEY
   # Shows what format is expected
   ```

4. **Add Missing Variable**
   ```bash
   # If variable missing from .env.local:
   echo "{{PAYMENT_PROVIDER}}_SECRET_KEY=sk_test_xxx" >> .env.local
   
   # CRITICAL: .env.local must NOT be committed
   git status | grep .env.local
   # Should show: nothing (already in .gitignore)
   
   # If not ignored:
   git rm --cached .env.local
   # Add to .gitignore if missing
   ```

5. **Restart Dev Server**
   ```bash
   # Kill existing process (Ctrl+C)
   # Restart
   npm run dev
   # Verify process started: should see port 3000 listening
   ```

6. **Re-Run Test**
   ```bash
   npm test -- --grep "uses-payment-provider"
   # Should PASS
   ```

7. **Token Rotation (If Expired)**
   ```
   Process:
   1. User provides new token (from {{PAYMENT_PROVIDER}}/{{DATABASE_PROVIDER}}/{{MONITORING_PROVIDER}})
   2. Update .env.local with new value
   3. Restart dev server
   4. Re-run test
   5. Verify in test/manual request
   
   Do NOT commit .env.local
   Do NOT paste token in code comments
   Do NOT log token in console
   ```

**CRITICAL SECURITY RULES:**
- NEVER commit .env.local to git
- NEVER paste credentials in code, commits, or pull requests
- NEVER log credentials to console or logs
- NEVER share credentials in unencrypted messages
- Always use: `git rm --cached .env.local` if accidentally committed
- Always verify: .gitignore includes .env.local

---

## PATH UNKNOWN: Investigate (Max 30 Minutes)

**Symptoms:** Error doesn't clearly fit any of the above categories.

**Procedure:**

1. **Read Error Message 3x Carefully**
   - First read: get general understanding
   - Second read: identify specific error code/type
   - Third read: find file/line numbers and function names

2. **Search Codebase for Error**
   ```bash
   grep -r "error message text" app/ lib/
   # Find where error might be generated
   
   grep -r "Cannot find X" .
   # Look for similar patterns
   ```

3. **Check Recent Commits**
   ```bash
   git log --oneline -20
   # Did something change that could cause this?
   
   git log -p --follow app/path/file.ts
   # Trace changes to specific file
   ```

4. **Check External Logs**
   ```bash
   # {{DATABASE_PROVIDER}} logs (if applicable)
   # {{MONITORING_PROVIDER}} error dashboard (if applicable)
   # Browser console (F12)
   # Server logs (npm run dev output)
   ```

5. **Try Minimal Reproduction**
   ```bash
   # Create simplest test case that fails
   # Example: E2E test with just one action
   npm test -- --grep "minimal-repro"
   # Does it still fail? If yes, root cause is isolated
   ```

6. **If No Progress After 30 Min**
   → Escalate to user with full investigation details

**Document as Unknown Blocker:**

```yaml
blockers:
  active:
    - id: "unknown_blocker_001"
      type: "unknown"
      severity: "SEV2"
      status: "INVESTIGATING"
      description: "[EXACT error message from stack trace]"
      investigation_steps:
        - "Read error 3x: [finding]"
        - "Searched codebase: [what found]"
        - "Checked recent commits: [what changed]"
        - "Created minimal reproduction: [result]"
        - "Checked external logs: [findings]"
      hypothesis: "[best guess at root cause based on investigation]"
      next_action: "User investigation / submit support ticket to {{DATABASE_PROVIDER}}"
      requires_user_action: true
```

---

## Escalation Procedure (2+ Hours Blocked)

**Trigger Conditions:**
- 3+ failed code fixes on same blocker
- External tool DOWN for 30+ minutes
- 30 min investigation with no progress on UNKNOWN blocker
- Credentials needed but user unavailable

**Escalation Steps:**

1. **Document Blocker Thoroughly**
   ```yaml
   .state/blockers.yaml:
     - id: blocker_[timestamp]
     - type: [code | external_tool | data | environment | unknown]
     - severity: [SEV0 | SEV1 | SEV2 | SEV3]
     - status: ESCALATED
     - description: [exact issue]
     - diagnosis_steps: [all steps taken]
     - attempted_fixes: [all attempts, results]
     - root_cause: [determined or "unknown"]
     - requires_user_action: true
   ```

2. **Update Active Block**
   ```yaml
   active_block:
     status: BLOCKED
     blocked_reason: "[specific issue and why blocked]"
     blocked_since: "2026-05-07T10:30:00Z"
     blocked_duration_minutes: 125
     requires_user_action: true
     escalation_needed: true
   ```

3. **Commit Work-in-Progress**
   ```bash
   git add .state/blockers.yaml .state/execution.yaml app/ lib/
   git commit -m "BLOCK_[N]: BLOCKED on blocker_id — awaiting user action
   
   Blocker Type: [code | external | data | environment | unknown]
   
   Diagnosis:
     [investigation steps taken]
     [findings]
     [root cause or unknown]
   
   Attempted Fixes:
     [fix 1: result]
     [fix 2: result]
     [fix 3: result]
   
   Next Action:
     User provides: [missing token | restart tool | approval | fix code]
   
   Co-Authored-By: Claude {{MODEL}} <noreply@anthropic.com>"
   
   git push
   ```

4. **STOP_DZIEN Report**
   - Document blocker in section "Blockers Encountered This Session"
   - Mark active_block.status: BLOCKED
   - Output escalation summary with all investigation details
   - Specify what user action is needed

5. **Wait for User**
   - Do NOT continue other work on same block
   - Do NOT switch to new block
   - Do NOT retry blocker
   - Wait for user response

---

## NEVER DO (Anti-Patterns)

```
❌ DO NOT: Switch blocks while current block is BLOCKED
   → Violates sequential execution
   → Breaks state machine expectations
   → Only way to switch: user approval + new block definition

❌ DO NOT: Retry external API every 30 seconds
   → Wastes resources
   → May trigger rate limits (worse)
   → Instead: retry 3x with backoff, then wait 15 min

❌ DO NOT: Ignore escalation limits
   → If 2h blocked → escalate immediately
   → Don't wait 5-6 hours for user to notice
   → Commitment: escalate transparently

❌ DO NOT: Modify forbidden areas while fixing blocker
   → Scope still locked to current block
   → Only touch ALLOWED FILES
   → If need to touch forbidden → must be different block

❌ DO NOT: Commit WIP without documenting blocker
   → .state/blockers.yaml MUST be updated BEFORE commit
   → Include diagnosis_steps, attempted_fixes, requires_user_action
   → Next agent needs to understand what's blocked and why

❌ DO NOT: Continue work around blocker
   → Example: "I'll implement Feature B while Feature A is blocked"
   → Sequential execution means: block A is DONE or ESCALATED, then block B
   → No workarounds, no parallel work

❌ DO NOT: Lose sight of blocker
   → Document it immediately in .state/blockers.yaml
   → Track it in STOP_DZIEN report
   → Escalate when limits reached
   → Don't let it disappear silently
```

---

## Summary Table

| Blocker Type | Detection | Recovery | Max Duration | Escalate After |
|---|---|---|---|---|
| **Code** | Build error, test failure, stack trace | Read error → identify cause → fix → test → QA_GATE | 15-20 min | 3 failed fixes |
| **External** | API 403/500, service down, timeout | Check status page → verify credentials → retry 3x → wait | 30-45 min | 30+ min DOWN, immediate if 403 |
| **Data** | Column missing, seed not found, FK error | Add schema/seed → migrate → seed → test | 10-15 min | After full procedure fails |
| **Environment** | Undefined env var, connection error | Check .env.local → add/update variable → restart → test | 5-10 min | If token rotation needed |
| **Unknown** | Error doesn't fit categories | Read 3x → grep → check commits → check logs → reproduce | 30 min max | After 30 min investigation |

**Recovery Duration**: 30 min - 2 hours (max)  
**Escalation**: After 3 attempts (code), 30 min (external), 30 min (unknown)  
**Output**: .state/blockers.yaml + STOP_DZIEN report with escalation summary
