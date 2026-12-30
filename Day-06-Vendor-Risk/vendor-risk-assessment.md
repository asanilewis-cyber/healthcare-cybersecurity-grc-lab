# Day 6 - Third-Party Vendor Risk Assessment

## Risk Scoring Methodology

Risk Score = Likelihood x Impact

- Likelihood: 1 (Rare) to 5 (Very Likely)
- Impact: 1 (Minimal) to 5 (Severe)
- Low Risk: 1-4
- Medium Risk: 5-9
- High Risk: 10-25

## Preliminary Inherent Risk Assessment

| Vendor ID | Potential Risk | Likelihood | Impact | Score | Rating |
|---|---|---:|---:|---:|---|
| V001 | Patient data exposure | 3 | 5 | 15 | High |
| V002 | Data loss or unauthorized access | 3 | 5 | 15 | High |
| V003 | Unauthorized privileged access | 4 | 5 | 20 | High |
| V004 | Patient privacy breach | 3 | 4 | 12 | High |
| V005 | Business information exposure | 2 | 2 | 4 | Low |

## Assessment Findings

V003 requires priority review because of its administrative access.

All scores are simulated preliminary estimates.
Vendor security controls must be evaluated before
determining residual risk.
