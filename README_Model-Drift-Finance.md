# Trustworthy AI in Finance: Detecting Model Drift

A research report for CYB 420/520: Trustworthy AI (Assignment 2, Group 4: Finance) at Grand Valley State University.

**Authors:** Taylor Jager, Josh Scotto
**Instructor:** Naureen Hoque, Ph.D.
**Date:** November 25, 2026

## Summary

Financial institutions use machine learning and large language models (LLMs) for credit scoring, fraud detection and customer interactions. These systems are validated once before deployment, but markets, data and regulations keep changing. The result is **model drift**, a gradual loss of accuracy and fairness that often shows no obvious failure. The report treats drift as a trustworthy AI problem and focuses on two challenges.

| Challenge | Trustworthy AI concern | Core issue |
|---|---|---|
| Reliability in fast-moving, unstable markets | Reliability and robustness | Shocks such as rate hikes, inflation or tariffs change the relationships models learned, so they keep producing confident but outdated outputs. |
| Accountability and regulatory compliance | Accountability and auditability | Firms must show when drift happened and what they did about it, but drift is gradual, and LLM output can change from run to run. |

## Report structure

1. **Introduction and background:** what drift is (data, concept and covariate drift), why it happens, and who is affected.
2. **Challenges and research findings:** each challenge is covered with the challenge itself, connection to course concepts (NIST AI Risk Management Framework, responsible deployment), what the sources show, and consequences if not addressed. Includes a figure on LLM output consistency versus model size.
3. **Possible solutions and recommendations:** monitoring, stress testing, reversible deployment, named owners, audit trails and fairness safeguards, with a summary table.
4. **Conclusion.**
5. **References:** nine sources, including industry articles, an arXiv preprint, an academic paper and course lecture slides.

## Main recommendations

- Treat drift as a continuous governance task, not a one-time check.
- Monitor statistical drift indicators and performance together, with tiered alerts and retraining triggers.
- Stress-test models against plausible shocks before they happen.
- Deploy in ways that are limited, observable and reversible, with rollback and fallback plans.
- Give every AI system one accountable owner, a monitoring plan, documented data lineage and a model card, and keep logs and audit trails of model changes.
- For LLM tools, use fixed decoding settings and seeds, and choose models by measured consistency, not size.
- Test subgroups for fairness and give customers a way to appeal decisions.

## Frameworks referenced

NIST AI Risk Management Framework (Govern, Measure and Manage functions), ISO/IEC 42001, the EU AI Act, and the responsible AI deployment guidance from the course.

## What's in this repository

- `CYB520_Assignment2_Report.docx`: the report, including the group cover page and the individual presentation plan table.

## Notes

The report is limited to six pages plus the cover page. Before the final submission, check the sentence in Section 2 that reads "Kazim cites Unsourced estimates", which looks like a leftover word.
