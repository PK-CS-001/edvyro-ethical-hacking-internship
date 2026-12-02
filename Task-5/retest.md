# Remediation and Retest Appendix

## 1. Retest Overview

The assessment identified three informational HTTP-header observations. Additional verification checks were performed against the local OWASP Juice Shop instance.

No remediation changes were applied to the application. Therefore, the checks below establish the current behaviour, not successful remediation.

## 2. Verification Results

| Check | Expected observation | Actual result | Status |
|---|---|---|---|
| Homepage headers | Review security headers | CSP and HSTS not observed | Recorded |
| Product-search headers | Review endpoint headers | CSP and HSTS not observed | Recorded |
| CORS preflight | Inspect cross-origin policy | HTTP 204; wildcard origin advertised | Recorded |
| CORS GET | Inspect actual response | HTTP 200; wildcard origin and public catalogue data returned | Recorded |

## 3. Evidence

The following terminal screenshots document the verification:

- `01-security-headers-baseline.png`
- `02-product-search-headers.png`
- `03-cors-preflight-response.png`
- `04-cors-get-response.png`

All evidence was collected from the authorized local target.

## 4. Remediation Recommendations

The following actions remain proposed:

1. Configure an appropriate Content Security Policy after reviewing application resource requirements.
2. Evaluate HSTS for an HTTPS production deployment.
3. Review CORS requirements and restrict permitted origins where appropriate.

No server or application configuration was changed during this assessment.

## 5. Retest Status

| Observation | Remediation applied | Retest after remediation |
|---|---|---|
| CSP not observed | No | Pending |
| HSTS not observed | No | Pending |
| Wildcard CORS | No | Pending |

**Overall status:** Baseline verification completed. Remediation proposed but not applied. Post-remediation retesting remains pending.

## 6. Authorization Statement

Testing was restricted to the locally hosted OWASP Juice Shop instance at `http://127.0.0.1:3000`, operated for authorized educational purposes.

No third-party systems or accounts were tested. No destructive testing or unauthorized access to private user information was performed.
