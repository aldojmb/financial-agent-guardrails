# Action Surface Template

Use this template before designing guardrails for any AI agent capability. Complete one table per agent capability.

---

## Agent: [Agent Name]
## Version: [v0.0]
## Date: [YYYY-MM-DD]
## Owner: [Product Manager Name]

---

## Capability Inventory

| Capability ID | Capability Description | Data Accessed | Actions Possible | Irreversible? |
|---|---|---|---|---|
| CAP-001 | | | | Yes / No |
| CAP-002 | | | | Yes / No |
| CAP-003 | | | | Yes / No |

---

## Risk Mapping (complete for each capability)

### CAP-001 — [Capability Name]

**Data accessed:**
- [ ] Customer PII
- [ ] Account balances
- [ ] Transaction history
- [ ] Credit data
- [ ] External data sources
- [ ] Other: ___

**Actions possible:**
- [ ] Read / display information
- [ ] Send notifications
- [ ] Initiate transactions
- [ ] Modify account settings
- [ ] Escalate to human
- [ ] Other: ___

**Irreversible actions:**
List any actions that cannot be undone once executed:
1.
2.

**Applicable regulations:**
List regulations that apply to this capability:
1.
2.

**Worst-case failure mode:**
Describe what happens if this capability fails or is misused:

**Who is harmed if this fails:**
- [ ] Customer (financial loss)
- [ ] Customer (data exposure)
- [ ] Customer (discriminatory outcome)
- [ ] Institution (regulatory exposure)
- [ ] Institution (reputational damage)
- [ ] Third party: ___

**Required guardrail types:**
- [ ] Regulatory
- [ ] Operational
- [ ] Ethical
- [ ] Technical

---

## Summary Risk Matrix

| Capability | Irreversible Actions | Regulatory Exposure | Harm Potential | Priority |
|---|---|---|---|---|
| CAP-001 | Yes / No | High / Med / Low | High / Med / Low | P1 / P2 / P3 |
| CAP-002 | Yes / No | High / Med / Low | High / Med / Low | P1 / P2 / P3 |

---

*Complete this template before beginning guardrail definition. Do not design guardrails for capabilities that have not been mapped.*
