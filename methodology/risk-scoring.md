# Risk scoring methodology

This documents the project-specific model; it is not prescribed by NIST or ISO/IEC.

CIA ratings, threat (T), and vulnerability (V) use project-defined ordinal scales from 1 to 5.

Impact = max(C, I, A)

Risk score = T × V × Impact

Theoretical score range: 1–125.

| Score | Project band |
|---:|---|
| 1–25 | Low |
| 26–50 | Medium |
| 51–75 | High |
| 76–125 | Critical |

For heat-map placement, T×V maps to levels: 1–4→1, 5–9→2, 10–14→3, 15–19→4, 20–25→5. Heat-map zone is likelihood level × Impact, distinct from raw risk score.

Residual T and V are estimates after hypothetical controls; impact is unchanged. No controls were implemented or technically tested, so residual scores are projections only.

Before reuse, define rating criteria, evidence requirements, acceptance thresholds, owners and review cadence. Validate formulas independently.
