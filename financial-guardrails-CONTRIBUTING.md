# Contributing to the Financial Agent Guardrails Playbook

This playbook is built from production experience. Contributions that add real-world depth — new regulatory references, domain adaptations, failure patterns, or template improvements — are welcome.

---

## What kinds of contributions are useful

**Regulatory additions**
The current framework covers Basel III/IV, MiFID II, GDPR, TILA, CFPB, FCA Consumer Duty, and PCI DSS. Contributions that add guardrail patterns for other jurisdictions (DORA, RBI, FINMA, BACEN, CNBV, etc.) with accurate compliance references are valuable.

**Domain adaptations**
The framework was developed in retail and transactional banking. Adaptations for wealth management, insurance, lending, or payments that refine the taxonomy or design process for those contexts are welcome.

**Failure patterns**
Documented examples of guardrail failures in production — what broke, at which layer, and what the resolution was. Anonymized or synthesized cases are acceptable.

**Template improvements**
If you've used these templates in a real deployment and found gaps, submit a PR with the improvement and a brief explanation of what it solves.

**Translations**
Translations of the README into other languages go in `/translations/README.[lang].md` (e.g., `/translations/README.es.md`).

---

## What to avoid

- Guardrail definitions based on demos or theoretical scenarios without production grounding
- Regulatory references that have not been verified against current regulation text
- Contributions that weaken the framework's emphasis on auditability and compliance ownership
- Marketing or vendor-specific content

---

## How to contribute

1. Fork the repo
2. Create a branch: `git checkout -b your-contribution-name`
3. Make your changes
4. Open a pull request with a clear description of what you're adding, why it matters, and — if applicable — the production context it comes from

For significant structural changes (new guardrail types, revised design process steps), open an issue first.

---

## A note on regulatory accuracy

This playbook is referenced by practitioners making real product decisions. Regulatory references must be accurate and current. If you are not certain a reference is correct, flag it in your PR rather than presenting it as verified.

---

## Citation

If you build on this framework in research, a product, or a publication:

```
Macías, Aldo J. (2025). Financial Agent Guardrails Playbook: A framework for
designing, implementing, and auditing guardrails in AI agents deployed in
regulated banking and fintech environments.
https://github.com/aldojmb/financial-agent-guardrails
```

---

## Contact

Aldo J. Macías — [linkedin.com/in/aldojmacias](https://linkedin.com/in/aldojmacias) · [aldojm.com](https://aldojm.com)
