# NIST CSF 2.0 Gap Assessment: Cascade Goods

This is a practice project where I assess the security of a small company using the [NIST Cybersecurity Framework 2.0](https://nvlpubs.nist.gov/nistpubs/CSWP/NIST.CSWP.29.pdf), find the gaps, and turn the important ones into risks with a plan to fix them.

**Cascade Goods is made up.** No real company, systems or data were assessed, and the findings are scenarios I created to show how I work.

## The company

Cascade Goods is a 50-person online retailer. It uses cloud email and file storage, a hosted web store, an outside payment processor, staff laptops and one part-time IT contractor.

## What's in this repository

| File | What it is |
|---|---|
| `nist-csf-gap-assessment.xlsx` | The company setup, the gap assessment and the risk register |
| `RUNBOOK.md` | The steps I follow to run the assessment |

## Scope and results

I assessed six CSF outcomes across three functions: Govern, Identify and Protect. Detect, Respond and Recover are outside the scope of this assessment.

Each outcome gets a current and a target score: 0 is not done, 1 is partly done, 2 is mostly done and documented, and 3 is fully done and reviewed regularly. This is my own scale for the exercise, not the CSF Tiers.

| CSF ID | Area | Current | Target | Gap |
|---|---|---|---|---|
| ID.RA-01 | Finding and recording vulnerabilities | 0 | 3 | 3 |
| GV.RM-02 | Risk appetite and tolerance | 0 | 2 | 2 |
| PR.AA-05 | Least privilege and access reviews | 1 | 3 | 2 |
| PR.PS-02 | Software maintenance and replacement | 2 | 3 | 1 |
| GV.OC-03 | Legal, regulatory and contract duties | 3 | 3 | 0 |
| ID.AM-01 | Hardware inventory | 3 | 3 | 0 |

## Top risks

| Risk | Summary | Score | Rating |
|---|---|---|---|
| R-03 | Known vulnerabilities go unnoticed or unfixed, which could let an attacker compromise systems holding customer data | 16 | High |
| R-01 | Former staff keep access because offboarding is manual, which could expose customer data | 12 | Medium |
| R-02 | Three staff laptops run unsupported Windows 10 without Extended Security Updates, so unpatched flaws could be exploited | 12 | Medium |
| R-04 | Without an approved risk appetite, serious risks may be accepted informally or left unfixed | 12 | Medium |

Score is likelihood (1 to 5) multiplied by impact (1 to 5). 15 or more is High, 8 to 14 is Medium, and under 8 is Low.

## What this shows

- Choosing relevant CSF outcomes for a small business
- Comparing where things are with where they should be
- Writing risks as cause and effect, then rating them
- Proposing fixes that a small team could realistically do
