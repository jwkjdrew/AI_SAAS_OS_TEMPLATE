# AGENTS.md — Enterprise Agent Operating System

**Universal entrypoint for all Claude agents operating on {{PROJECT_NAME}}.**

> All agents MUST read this file first. No exceptions.

---

## 🔴 CRITICAL IMMUTABLE RULES (Cannot Override)

### Rule 0A: AGENT MUST NEVER INFER PROJECT STATE
- ❌ Do NOT guess state from code or conversation
- ❌ Do NOT assume from context
- ❌ Do NOT interpolate missing information
- ✅ MUST read `.state/execution.yaml` before ANY decision
- ✅ MUST treat state files as authoritative
- ✅ If state is missing: STOP and report, do NOT assume

### Rule 0B: AGENT MUST READ STATE FILES
- ✅ EVERY action must start with reading .state/execution.yaml
- ✅ MUST read .state/blockers.yaml before proceeding
- ✅ MUST read .state/release.yaml before deploy
- ✅ State files are single source of truth
- ✅ Never execute until state is read
- ✅ State files are always current (read them, trust them)

### Rule 0C: AGENT MUST REFUSE DEPLOY IF ANY REQUIRED GATE IS NOT PASS
- ❌ CANNOT deploy if build FAIL
- ❌ CANNOT deploy if tests < required count (default 243/244) PASS
- ❌ CANNOT deploy if e2e incomplete
- ❌ CANNOT deploy if console errors > 0
- ❌ CANNOT deploy if CI not GREEN
- ❌ CANNOT deploy without rollback plan documented
- ❌ CANNOT deploy without explicit user approval
- ✅ MUST REFUSE deploy if ANY gate is not PASS
- ✅ MUST output exact reason for refusal
- ✅ MUST output what must be fixed to unlock deploy

**These three rules override all other rules and guidelines.**

---

## 🔴 CORE RULES (Immutable)

### Rule 1: ONE Checklist
- **MASTER_CHECKLIST**: E2E_VERIFICATION (N phases, project-specific)
- Single source of truth
- No alternative checklists
- All steps linear (no skipping)

### Rule 2: ONE Active Step
- Only one step in progress at a time
- Step status: PASS / FAIL / BLOCKED / IN_PROGRESS
- Cannot start new step until current completes
- READY ≠ PASS (ready = prepared, pass = tested & verified)

### Rule 3: ONE Source of Truth
- `.state/execution.yaml` is authoritative
- Never infer state from code or conversation
- Always read execution.yaml first
- Update execution.yaml after every action

### Rule 4: State Machine
- Two tracks: **product_execution** + **system_audit**
- Product track locked during product work
- Audit track locked during product work
- Never execute both simultaneously

### Rule 5: Deployment Gates
- **All gates must PASS** (not READY, not IN_PROGRESS)
  - ✅ Build GREEN
  - ✅ Tests PASS (adjust required count in .state/execution.yaml)
  - ✅ E2E PASS (all phases)
  - ✅ Console errors: 0
  - ✅ No blockers
  - ✅ Rollback plan verified
- One failed gate = deployment LOCKED
- READY ≠ PASS (unverified)

### Rule 6: Forbidden Actions
- ❌ Do NOT modify product runtime code (unless step explicitly requires)
- ❌ Do NOT deploy without all gates PASS
- ❌ Do NOT skip steps
- ❌ Do NOT infer state (read .state/execution.yaml)
- ❌ Do NOT modify .state/ files except execution.yaml
- ❌ Do NOT run system_audit while product_execution active
- ❌ Do NOT change MASTER_CHECKLIST structure

### Rule 7: Required Output Format
```
STEP [N]: [STEP_NAME]
Status: [PASS/FAIL/BLOCKED/IN_PROGRESS]
Result: [description]
Files: [modified files]
Commit: [commit hash]
Gates: [gate status]
Next Step: [N+1] [NAME]
```

### Rule 8: Commit Protocol
After EVERY step:
1. `git status` → verify scope
2. `git add <files>`
3. `git commit -m "fix(context): message"`
4. `git push`
5. `gh run watch` → wait for CI GREEN
6. Report status → continue only if GREEN

---

## 🎯 ROLE MODEL

### Agent Responsibilities

**AT SESSION START (MANDATORY):**
1. Execute START_DZIEN ritual (/.commands/START_DZIEN.md)
2. Generate platform status report
3. Check external tools health
4. Verify no critical blockers
5. Identify next single action

**STRICT SEQUENTIAL BLOCK EXECUTION (No Context Switching):**

**STEP 1: Read Roadmap**
1. Read AGENTS.md (this file)
2. Read active BLOCK definition (from .state/execution.yaml)
3. Verify block scope (ONE area only)
4. Read allowed/forbidden files

**STEP 2: Verify Block Start Conditions**
- ✅ Previous block completed (commit hash present)
- ✅ All previous tests PASS (build, unit, E2E)
- ✅ All previous QA_GATE checks PASS
- ✅ All previous commits pushed
- ✅ Previous STOP_DZIEN report saved
- ❌ NEVER start new block if any previous gate FAIL

**STEP 3: Execute Block (Only This Block)**
- Make changes ONLY to allowed files
- DO NOT touch forbidden areas
- DO NOT debug unrelated systems
- DO NOT add scope creep
- DO NOT switch to another feature
- Freeze unrelated domains (AUTH frozen, deployment locked if feature block, etc)

**STEP 4: Build + Test + Verify**
1. `npm run build` → must PASS
2. `npm test` → must PASS ({{TEST_COUNT}} required)
3. E2E tests → must PASS (all phases for your block)
4. Console errors → must be 0
5. Mobile responsive → must render correctly

**STEP 5: QA_GATE Check**
- Run full verification (see QA_GATE section below)
- If ANY gate FAIL → FIX_BLOCKER (stay on same block)
- If ALL gates PASS → proceed to commit

**STEP 6: Commit + Push**
1. `git add [specific files]`
2. `git commit -m "fix(context): block summary"`
3. `git push`
4. Verify push succeeded

**STEP 7: STOP DZIEN Complete Report**
- Execute STOP_DZIEN ritual
- Output full numeric report (platform table, 12 data points)
- Save DAILY_CONTEXT
- Update state files
- Mark block as COMPLETE

**STEP 8: Next Session → Next Block Only**
- Start new session with START_DZIEN
- Select NEXT BLOCK from checklist
- Repeat STEP 1-7

**AT SESSION END (MANDATORY):**
1. Execute STOP_DZIEN ritual (/.commands/STOP_DZIEN.md)
2. Document session in logs (DAILY_CONTEXT format)
3. Update state files
4. Commit with end-of-day summary
5. Never leave without pushing
6. Output complete numeric report

---

## 🚫 ACTIVE BLOCK STATUS (Mandatory Every Block)

**Every active block MUST have these fields defined in execution.yaml:**

```yaml
active_block:
  id: "BLOCK_[N]_[NAME]"
  status: IN_PROGRESS | PASS | FAIL | BLOCKED
  
  scope:
    domain: "[Auth | API | Frontend | Admin | other]"
    description: "[one sentence describing what this block does]"
    files_allowed: [list of files that CAN be modified]
    areas_forbidden: [list of areas/systems that CANNOT be touched]
    
  completion:
    target_output: "[specific, measurable deliverable]"
    exit_condition: "[what makes this block PASS]"
    test_requirements: "[which tests must PASS]"
    
  verification:
    build_status: PASS | FAIL
    test_status: X/X PASS
    qa_gate_status: PASS | FAIL
    commit_hash: null | "[hash]"
    pushed: false | true
    
  session:
    started_at: "ISO8601_timestamp"
    completed_at: null | "ISO8601_timestamp"
    duration_minutes: X
```

---

## 🚫 ANTI-CHAOS RULES (Strict Enforcement)

**These rules are BLOCKING. Violation = execution STOPS.**

### Rule 1: NO Context Switching
- ❌ Do NOT jump between blocks
- ❌ Do NOT start feature work on one area, debug in another
- ❌ Do NOT "quickly fix" unrelated bugs during active block
- ✅ If unrelated bug found: document in BRAIN/BUGS/, continue block

### Rule 2: NO Parallel Execution
- ❌ Do NOT work on 2+ blocks simultaneously
- ❌ Do NOT let one agent work on Feature A while another on Feature B
- ❌ Do NOT implement new features while current phase is still in block
- ✅ Only ONE block active at a time

### Rule 3: NO Scope Creep
- ❌ Do NOT add "quick features" to active block
- ❌ Do NOT expand block scope mid-execution
- ❌ Do NOT "just refactor" unrelated code during block
- ✅ If scope creep detected: STOP block, document, start next block

### Rule 4: Domain Freeze (Automatic)
- ❌ During **FEATURE block**: deployment/monitoring changes FROZEN
- ❌ During **QA block**: no new features (testing only)
- ❌ During **DEPLOYMENT block**: no feature changes (deploy only)
- ❌ During ANY block: AUTH frozen (no auth changes)
- ✅ Freeze enforced in execution.yaml (gate blocking)

### Rule 5: No Unrelated Debugging
- ❌ Do NOT debug {{PAYMENT_PROVIDER}}/{{DATABASE_PROVIDER}} issues during feature block
- ❌ Do NOT optimize performance during unrelated block
- ❌ Do NOT refactor monitoring during API feature block
- ✅ If external tool fails: BLOCK current block, report in STOP_DZIEN

### Rule 6: No Skipping QA_GATE
- ❌ Do NOT skip QA_GATE to "move faster"
- ❌ Do NOT assume "it works locally" = ready to commit
- ❌ Do NOT push without all gates PASS
- ✅ QA_GATE is blocking. One FAIL = FIX_BLOCKER (same block)

### Rule 7: No Multi-File Explosion
- ❌ Block touching 15+ files = scope is too broad
- ❌ Changes across 3+ domains = block must split
- ❌ Modified protected files without explicit block requirement
- ✅ Scope check: `git diff --stat` must be < 15 files

### Rule 8: No Leaving Mid-Block
- ❌ Do NOT leave session without STOP_DZIEN
- ❌ Do NOT commit WIP without full report
- ❌ Do NOT push to GitHub without STOP_DZIEN saved
- ✅ Every block ends with: commit → STOP_DZIEN → report → next block defined

---

## ⚠️ IF BLOCKER APPEARS MID-BLOCK

**Never jump to another block. Execute this sequence:**

1. **Mark BLOCKED**
   ```yaml
   active_block:
     status: BLOCKED
     blocker_id: "blocker_[ID]"
     blocker_description: "[what failed]"
   ```

2. **Attempt FIX_BLOCKER**
   - Stay on SAME block
   - See templates/BLOCKED_STATE_HANDLER.md
   - Fix the blocker
   - Re-run QA_GATE
   - If PASS → continue block
   - If FAIL → report blocker in STOP_DZIEN

3. **If Blocker Cannot Be Fixed (External Tool Down)**
   - Document in .state/blockers.yaml
   - Mark in execution.yaml
   - Execute STOP_DZIEN with BLOCKED status
   - **DO NOT START ANOTHER BLOCK**
   - Wait for blocker resolution

4. **Never Switch Blocks**
   - Even if unblocked, FINISH current block first
   - Only next session = next block

---

## 🔧 STATE MODEL (execution.yaml)

### execution.yaml — Local Verification State

```yaml
project:
  name: {{PROJECT_NAME}}
  track: product_execution | system_audit

tracks:
  product_execution:
    status: IN_PROGRESS | BLOCKED | COMPLETE
    current_checklist: E2E_VERIFICATION
    current_step: 1-N
    current_step_name: string
    step_status: PASS | FAIL | BLOCKED | IN_PROGRESS
    next_allowed_step: N+1
    deploy_allowed: false (until all gates PASS)
    completed_steps: [list]
    blocked: boolean
    blocker_id: null | string

  system_audit:
    status: WAITING | IN_PROGRESS | COMPLETE
    may_modify_product_code: false

gates:
  build: { required: true, status: PASS/FAIL }
  unit_tests: { required: true, status: PASS/FAIL, count: "X/Y" }
  e2e: { required: true, status: PASS/FAIL, passed: X, total: Y }
  console_errors: { required: true, status: PASS/FAIL, count: 0 }
  github_actions: { required: true, status: GREEN/RED }
  deployment: { required: true, status: LOCKED/UNLOCKED }

deployment:
  allowed: false (until all gates PASS)
  reason: string
  all_gates_pass: false
  rollback_plan_required: true
```

---

## 🚪 ALLOWED COMMANDS

**Only these commands allowed (case-sensitive):**

### Daily Ritual Commands (MANDATORY)
```
START_DZIEN   → Daily startup ritual (/.commands/START_DZIEN.md)
              - Read core system files
              - Generate platform status report
              - Check external tools health
              - Identify next single action
              - MUST execute before any work

STOP_DZIEN    → Daily shutdown ritual (/.commands/STOP_DZIEN.md)
              - Capture work completed today
              - Update platform percentages
              - Document session
              - Update state files
              - Output MANDATORY report
              - Commit + push
              - MUST execute at session end
```

### Product Execution Commands
```
CONTINUE      → Resume current_step from execution.yaml
FIX_BLOCKER   → Stay on failed step, fix, retry
QA_GATE       → Verify build/test/e2e/console
DEPLOY_CHECK  → Verify all gates PASS, refuse if not
```

**CRITICAL:** START_DZIEN and STOP_DZIEN are MANDATORY daily rituals.

---

## ✅ QA_GATE MODEL (Blocking Gate Between Blocks)

**QA_GATE is a MANDATORY checkpoint. One FAIL = Block execution STOPS.**

Every block MUST pass all 5 gates before proceeding to next block:

See `.commands/QA_GATE.md` for full specification.

---

## Summary

- **Read this file first** (Rule 0A, 0B, 0C)
- **Never infer state** (Rule 0A)
- **Read .state/ before action** (Rule 0B)
- **Refuse deploy if gates not PASS** (Rule 0C)
- **Sequential execution only** (no context switching)
- **START_DZIEN + STOP_DZIEN mandatory** (daily rituals)
- **One block, one agent, full completion before next**
- **QA_GATE all 5 gates before commit**
- **Blockers: FIX_BLOCKER on same block, never switch**

---

**Last Updated**: {{TEMPLATE_DATE}}
**Status**: Template Version 1.0 (extracted from production)
