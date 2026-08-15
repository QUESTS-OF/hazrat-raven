# MILLER: JSONL Ingestion Layer Fix

**Blocker:** MILLER Python prototype only searches for `.log`, `.txt`, `.md` files, never `.jsonl`.

**Impact:** Cannot index any prior agent transcripts from Tape Closet. Blocks institutional knowledge extraction.

## Root Cause

Current file pattern matching in prototype:
```python
# Looks for: .log, .txt, .md
# Never sees: .jsonl files in Tape Closet
```

## Fix: Line-by-Line JSON Loading

Replace pattern matching with robust JSONL ingestion:

```python
import json

def ingest_jsonl(filepath):
    """
    Stream JSONL file without loading entire content into memory.
    Each line is a separate JSON object (session event, decision, state mutation).
    """
    events = []
    with open(filepath, 'r') as f:
        for line_num, line in enumerate(f, 1):
            line = line.strip()
            if not line:
                continue  # Skip empty lines
            try:
                event = json.loads(line)
                events.append({
                    'line_number': line_num,
                    'data': event
                })
            except json.JSONDecodeError as e:
                # Log malformed line but continue
                print(f"Warning: Line {line_num} malformed JSON: {e}")
                continue
    return events
```

## Tape Closet Sessions to Test

Available sessions for testing the fix:

1. **5cdf99ea-1a9e-4ffc-91f0-1ea69495585a** (2.2 MB)
   - hazrat-hawk current session
   - Good size for initial testing
   - Known location: Tape Closet

2. **b2e47e03-c901-4aa5-aeb5-d253e3c91598** (HAZRAT_MOUSE session)
   - 23 MB, more comprehensive
   - Contains multiple compaction boundaries
   - Good for validation

3. **Other subagent transcripts** (5.2 MB each)
   - 11 subagent sessions available
   - Full suite for regression testing

## Privacy Handling Decision

**Blocker:** Schema requires raw session IDs for lineage tracking, but local paths are PII.

**Proposal:**
- Keep session IDs as-is (necessary for lineage)
- Strip all file paths before publishing to public repos
- Hash local usernames if mentioned in transcripts
- Preserve timestamps and decision records (no PII)

**Validation:** Run privacy audit with grep patterns before publishing any indexed tapes.

## Implementation Checklist

- [ ] Rewrite JSONL ingestion layer (line-by-line `json.loads()`)
- [ ] Move prototype from temp to Agent-Of/miller version control
- [ ] Test against 5cdf99ea session (2.2 MB) - quick validation
- [ ] Test against b2e47e03 session (23 MB) - comprehensive validation
- [ ] Run privacy audit (grep for hardcoded paths)
- [ ] Update MILLER README with JSONL ingestion approach
- [ ] Merge to main (ready for dispatcher invocation)

## Coordination

**Blocker for:** All downstream SOPHIA agents needing institutional knowledge extraction

**Depends on:** Nothing (can proceed independently)

**Priority:** HIGH - unblocks MILLER tape-slurping, enables learning from prior agent sessions

**Owner:** hazrat-raven (SOFIA/021) - initially
**Handoff:** MILLER becomes operational tool for all SOPHIA class agents

---

**Reference:** quests-of/hazrat-raven Quest 1: Unblock MILLER's Tape-Slurping
