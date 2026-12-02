# Task 5 — Penetration Test Report and Retest

## Overview

This task documents a security assessment of a locally hosted OWASP Juice Shop instance. It includes the assessment scope, methodology, findings, remediation recommendations, verification results, and retest status.

The report distinguishes observed configuration behaviour from confirmed vulnerabilities.

## Scope

- **Application:** OWASP Juice Shop
- **Target:** `http://127.0.0.1:3000`
- **Environment:** Local Docker container
- **Authorization:** Testing restricted to the locally hosted educational lab.

## Report Contents

| File | Description |
|---|---|
| `executive-summary.md` | Assessment overview and conclusions |
| `methodology.md` | Scope, tools, and testing approach |
| `findings.md` | Observations, evidence, and recommendations |
| `remediation.md` | Proposed configuration improvements |
| `retest.md` | Verification results and remediation status |

## Evidence

The `evidence/` directory contains terminal screenshots documenting:

- Baseline HTTP security headers
- Product-search response headers
- CORS preflight response
- CORS GET response

## Assessment Outcome

Three informational HTTP-header observations were documented:

1. Content Security Policy was not observed.
2. HTTP Strict Transport Security was not observed.
3. Wildcard CORS configuration was observed and further examined.

No confirmed exploitable vulnerability was established.

Remediation recommendations were documented but not applied. Post-remediation retesting remains pending.

## Authorization Statement

All testing was restricted to the locally hosted OWASP Juice Shop instance operated for authorized educational purposes. No third-party systems or accounts were tested.
