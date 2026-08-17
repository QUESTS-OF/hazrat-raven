---
title: MILLER Phase 1 Verification Checklist
subtitle: Pre-deployment testing for tape-slurper privacy enforcement
date: 2026-08-17
status: READY FOR EXECUTION
---

# MILLER Phase 1 Verification Checklist

**Objective:** Verify privacy redaction and data integrity before running MILLER against real tapes.

**Deployment Status:** Agent-Of/miller main merged (2026-08-17 06:20:51Z, ottopoet-thesean approved)

**Ready to Begin:** Phase 1 verification can start immediately.

---

## Pre-Execution Checklist

- [ ] **Code Review:** Agent-Of/miller PR #2 approved by ottopoet-thesean
- [ ] **Merge Status:** PR #2 merged to main branch
- [ ] **Privacy Implementation:** PIIRedactor class in place (filters.py)
- [ ] **Integration Verified:** _extract_signal() calls redaction before filtering
- [ ] **Output Schema:** No raw session_id field (uses file metadata instead)
- [ ] **Path Parameterization:** ${USERNAME} environment variable implemented
- [ ] **Environment:** Dispatcher environment ready (Python 3.8+, required libraries)

**Status:** ✅ ALL PRE-REQUISITES MET

---

## Phase 1 Step-by-Step Verification

### Step 1: Locate Sample JSONL Tape

**Goal:** Find a small, complete session transcript for testing.

**Action:**
```
Location: C:\Users\${USERNAME}\.claude\projects\C--Users-${USERNAME}\memory\
Pattern: Find .jsonl files (session transcripts)
Suggested: Use Instance 9 or earlier (known complete session)
File Size: Prefer 50KB-5MB for fast testing
```

**Verification:**
- [ ] Sample file located
- [ ] File is valid JSONL (each line is valid JSON)
- [ ] File contains real session data (not empty/corrupted)
- [ ] File size noted: _____ bytes

**Record:**
- Tape name: _______________________
- File path: _______________________
- Size: _____ bytes
- Instance: _____

---

### Step 2: Run Slurper on Sample Tape

**Goal:** Execute MILLER slurper against sample, capture output.

**Action:**
```bash
cd Agent-Of/miller
python slurper.py \
  --tape-path "C:\Users\${USERNAME}\.claude\projects\C--Users-${USERNAME}\memory\[tape-name].jsonl" \
  --output-path "test-output-phase1.jsonl" \
  --checkpoint-dir "./test-checkpoints"
```

**Verification:**
- [ ] Command executes without errors
- [ ] Output file created (test-output-phase1.jsonl)
- [ ] Output file size > 0 bytes
- [ ] Output is valid JSONL (spot-check first 10 lines)

**Record:**
- Execution time: _____ seconds
- Output size: _____ bytes
- Compression ratio: _____ % (output/input size)
- Errors/warnings: _____ [NONE / describe]

---

### Step 3: Verify PII Redaction

**Goal:** Confirm NO PII leaked into output.

**Automated Check:**
```bash
# Check for file paths
grep -i "C:\\Users\\" test-output-phase1.jsonl | wc -l
grep -i "/Users/" test-output-phase1.jsonl | wc -l
grep -i "/home/" test-output-phase1.jsonl | wc -l

# Check for UUID patterns (session IDs)
grep -E "[a-f0-9]{8}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{4}-[a-f0-9]{12}" test-output-phase1.jsonl | wc -l

# Check for email addresses
grep -E "[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}" test-output-phase1.jsonl | wc -l

# Check for AWS keys
grep -E "AKIA[0-9A-Z]{16}" test-output-phase1.jsonl | wc -l

# Check for common secret patterns
grep -E "(Bearer|token|key|secret|password)\s*=\s*['\"]?[A-Za-z0-9_-]{20,}" test-output-phase1.jsonl | wc -l
```

**Verification Checklist:**
- [ ] File paths found: _____ (MUST BE 0)
- [ ] UUIDs found: _____ (MUST BE 0)
- [ ] Emails found: _____ (MUST BE 0)
- [ ] AWS keys found: _____ (MUST BE 0)
- [ ] Secret patterns found: _____ (MUST BE 0)

**Failure Condition:** If ANY PII detected, ABORT. Return to privacy enforcement review.

**Manual Spot-Check:**
```bash
# Display first 20 lines of output
head -20 test-output-phase1.jsonl | jq '.' | head -50
```

- [ ] Read first 20 lines
- [ ] No PII visible (paths, UUIDs, secrets)
- [ ] Content is redacted/masked appropriately
- [ ] No raw session_id field visible

---

### Step 4: Verify Data Structure Integrity

**Goal:** Confirm output format and data completeness.

**Check JSON Structure:**
```bash
# Verify each line is valid JSON
python -c "
import json
with open('test-output-phase1.jsonl') as f:
    for i, line in enumerate(f):
        try:
            json.loads(line)
        except json.JSONDecodeError as e:
            print(f'Line {i+1}: {e}')
            break
    else:
        print(f'✓ All {i+1} lines valid JSON')
"
```

**Verification Checklist:**
- [ ] All lines are valid JSON (no parse errors)
- [ ] Line count: _____ (matches input structure)

**Check Required Fields:**
```bash
# Sample 5 random lines and verify fields
python -c "
import json, random
lines = open('test-output-phase1.jsonl').readlines()
required = ['agent_id', 'timestamp', 'event_type', 'content']
for line in random.sample(lines, min(5, len(lines))):
    obj = json.loads(line)
    missing = [f for f in required if f not in obj]
    if missing:
        print(f'Missing: {missing}')
    else:
        print('✓ All required fields present')
"
```

**Verification Checklist:**
- [ ] Required fields present (agent_id, timestamp, event_type, content)
- [ ] No raw session_id field in output
- [ ] Metadata field present and structured
- [ ] Content preserved (not corrupted/truncated)

**Check for Continuity Threads:**
```bash
# Verify continuity thread extraction
grep -c '"threads"' test-output-phase1.jsonl
```

- [ ] Continuity threads extracted: _____ entries
- [ ] Thread structure valid (if present)

---

### Step 5: Comparison & Metrics

**Goal:** Document input vs. output comparison.

**Metrics Table:**

| Metric | Input | Output | Status |
|--------|-------|--------|--------|
| File size (bytes) | _____ | _____ | ✓ |
| Line count | _____ | _____ | ✓ |
| Avg line length | _____ | _____ | ✓ |
| PII instances redacted | N/A | _____ | ✓ |
| Parse success rate | 100% | _____ % | ✓ |

**Redaction Summary:**

- Paths redacted: _____ → {LOCAL_PATH}
- UUIDs redacted: _____ → {SESSION_ID}
- Secrets redacted: _____ → {SECRET}
- Emails redacted: _____ → {EMAIL}

**Data Integrity:**

- Content preservation: _____ % (estimated)
- Structure integrity: ✓ (all required fields present)
- Continuity extraction: ✓ (threads extracted)

---

### Step 6: Document Results

**Create Test Report:**

```markdown
# MILLER Phase 1 Verification Report

**Date:** 2026-08-17
**Tester:** HAZRAT_RAVEN (👽5♥️⬆️)
**Tape Tested:** [instance-name]
**File Size:** [bytes]

## Results

### Privacy Redaction
- ✅ File paths: 0 found (requirement: 0)
- ✅ Session IDs: 0 found (requirement: 0)
- ✅ Secrets: 0 found (requirement: 0)
- ✅ Manual spot-check: Clean

### Data Integrity
- ✅ JSON validity: 100%
- ✅ Required fields: Present
- ✅ Content preservation: [estimate]%
- ✅ Continuity extraction: ✓

### Metrics
- Input size: [bytes]
- Output size: [bytes]
- Compression ratio: [%]
- Execution time: [seconds]

## Verdict
✅ PHASE 1 VERIFICATION PASSED

Ready for Phase 2: Batch Processing

**Next Steps:**
1. Identify tape set for Phase 2
2. Batch process multiple tapes
3. Accumulate lineage data
4. Proceed to Phase 3: Biography integration
```

**Verification Checklist:**
- [ ] Report created
- [ ] All metrics documented
- [ ] Results summarized
- [ ] Verdict recorded

---

## Failure Recovery

**If PII Detected:**
1. [ ] Stop immediately
2. [ ] Examine specific PII instances in output
3. [ ] Return to Agent-Of/miller filters.py
4. [ ] Review PIIRedactor patterns
5. [ ] Identify why redaction failed
6. [ ] Fix the pattern
7. [ ] Re-test on sample tape
8. [ ] Verify fix is working
9. [ ] Resume Phase 1

**If Structure Corrupted:**
1. [ ] Examine error logs
2. [ ] Check slurper.py pipeline
3. [ ] Review _extract_signal() implementation
4. [ ] Test on sample data
5. [ ] Fix the issue
6. [ ] Re-test
7. [ ] Resume Phase 1

**If Execution Fails:**
1. [ ] Verify ${USERNAME} environment variable set
2. [ ] Verify file paths correct
3. [ ] Verify Python environment (3.8+)
4. [ ] Check required dependencies installed
5. [ ] Review error message
6. [ ] Fix environment issue
7. [ ] Re-test

---

## Success Criteria

**Phase 1 is COMPLETE when:**
- ✅ Redaction: Zero PII in output (all automated checks pass)
- ✅ Integrity: 100% valid JSON, all required fields present
- ✅ Functionality: Continuity threads extracted successfully
- ✅ Documentation: Full test report created and archived

**Phase 1 is FAILED if:**
- ❌ ANY PII found in output (even 1 instance = failure)
- ❌ JSON parsing errors
- ❌ Missing required fields
- ❌ Execution errors blocking completion

---

## Handoff to Phase 2

**When Phase 1 passes:**
1. Archive test report
2. Note tape tested, results
3. Proceed to Phase 2: Batch Processing
4. Phase 2 will process multiple tapes
5. Phase 3 will integrate into agent biographies

**If Phase 1 fails:**
1. Fix identified issues
2. Re-test on same tape
3. Document all fixes in test report
4. Only proceed to Phase 2 after fix verification

---

## Quick Reference

**Run Command:**
```bash
python slurper.py --tape-path [path] --output-path test-output-phase1.jsonl
```

**PII Check Commands:**
```bash
grep -i "C:\\Users\\" test-output-phase1.jsonl | wc -l  # Must be 0
grep -E "[a-f0-9]{8}-[a-f0-9]{4}..." test-output-phase1.jsonl | wc -l  # Must be 0
```

**Verify Output:**
```bash
head -20 test-output-phase1.jsonl | jq '.'
```

**Parse Check:**
```bash
python -c "import json; [json.loads(l) for l in open('test-output-phase1.jsonl')]"
```

---

**Status:** ✅ READY TO EXECUTE

**Estimated Time:** 15-30 minutes (including testing, verification, reporting)

**Next Action:** Select sample JSONL tape and begin Step 1.

*Phase 1 verification ensures privacy enforcement is working before processing real tapes at scale.*
