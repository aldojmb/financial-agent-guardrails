# Guardrail Audit Checklist

**Agent:** [Agent Name]
**Audit Date:** [YYYY-MM-DD]
**Auditor:** [Name, Role]
**Audit Type:** Quarterly / Triggered (reason: ___)

---

## 1. Registry Completeness

- [ ] All production guardrails are listed in the registry
- [ ] No guardrails are implemented in code but missing from the registry
- [ ] All guardrails have assigned owners (product + compliance + engineering)
- [ ] All guardrails have a last_reviewed date within their defined cadence

**Gaps identified:**

---

## 2. Regulatory Currency

For each regulatory guardrail:

- [ ] Compliance references have been verified as current
- [ ] No relevant regulations have been updated since last review
- [ ] Legal/compliance team has signed off on current guardrail definitions

**Changes required:**

---

## 3. Action Surface Changes

Since last audit, has any of the following changed?

- [ ] New agent capabilities added
- [ ] Existing capabilities modified
- [ ] Downstream APIs or data sources changed
- [ ] Agent deployed to new channels or user segments
- [ ] Underlying model updated or replaced

**If yes — new guardrails required:**

---

## 4. Failure Log Review

- [ ] All failure logs from the audit period have been reviewed
- [ ] Recurring failure patterns have been identified
- [ ] Guardrail bypasses have been investigated and resolved
- [ ] False positive rate is within acceptable threshold

**Failure log summary:**
- Total activations this period:
- Bypass incidents:
- False positives:
- Open investigations:

---

## 5. Test Coverage

- [ ] All guardrails have documented test cases
- [ ] Happy path tests pass
- [ ] Adversarial tests pass
- [ ] Edge case tests pass
- [ ] New adversarial patterns from the period have been added to test suite

**Coverage gaps:**

---

## 6. Conflict Detection

- [ ] All guardrails have been run against the shared edge case scenario set
- [ ] No conflicting guardrail outputs identified
- [ ] Any previously identified conflicts have been resolved

**Conflicts identified this period:**

---

## 7. Ownership Verification

- [ ] All ownership assignments are current (no role changes since last review)
- [ ] Escalation paths are valid and tested
- [ ] On-call coverage exists for critical guardrail failures

---

## Audit Summary

| Category | Status | Action Required |
|---|---|---|
| Registry Completeness | ✅ / ⚠️ / ❌ | |
| Regulatory Currency | ✅ / ⚠️ / ❌ | |
| Action Surface Changes | ✅ / ⚠️ / ❌ | |
| Failure Log Review | ✅ / ⚠️ / ❌ | |
| Test Coverage | ✅ / ⚠️ / ❌ | |
| Conflict Detection | ✅ / ⚠️ / ❌ | |
| Ownership Verification | ✅ / ⚠️ / ❌ | |

**Overall audit status:** PASS / PASS WITH CONDITIONS / FAIL

**Next audit date:** [YYYY-MM-DD]

**Signatures:**
- Product Owner: _______________
- Compliance Officer: _______________
- Engineering Lead: _______________
