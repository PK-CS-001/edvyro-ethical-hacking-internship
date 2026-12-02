# Remediation Recommendations

## Overview

The assessment did not confirm any exploitable vulnerabilities. The following recommendations address the informational HTTP-header observations recorded in the findings register.

No changes were made to the Juice Shop application or its server configuration during this assessment.

## 1. Content Security Policy

**Related observation:** Content Security Policy Not Observed

**Recommendation:**

- Review the application's required scripts, styles, images, and other resources.
- Define a Content Security Policy that permits only the resources the application needs.
- Test the policy in a controlled environment before enforcing it.
- Monitor browser console reports for blocked resources and adjust the policy carefully.

**Expected outcome:** Additional browser-side restrictions on where application resources can be loaded from and executed.

## 2. HTTP Strict Transport Security

**Related observation:** HTTP Strict Transport Security Not Observed

**Recommendation:**

- Confirm that the production application is served entirely over HTTPS.
- Configure HSTS at the HTTPS server or reverse-proxy layer where appropriate.
- Select policy settings according to the deployment requirements.
- Do not enable HSTS for the HTTP-only local assessment environment.

**Expected outcome:** Browsers can be instructed to use secure connections for future visits to the HTTPS deployment.

## 3. Cross-Origin Resource Sharing

**Related observation:** Wildcard CORS Header

**Recommendation:**

- Identify which application resources genuinely require cross-origin access.
- Replace unrestricted wildcard access with an explicit allowlist where appropriate.
- Review credential-related CORS settings separately.
- Verify that the resulting policy supports legitimate application functionality.

**Expected outcome:** Cross-origin access is limited to the origins required by the application.

## Remediation Status

| Observation | Action taken | Status |
|---|---|---|
| CSP header not observed | Configuration recommendation documented | Proposed |
| HSTS header not observed | HTTPS deployment recommendation documented | Proposed |
| Wildcard CORS header | Origin-restriction recommendation documented | Proposed |

## Conclusion

These are proposed improvements, not completed fixes. The assessment environment was left unchanged. A separate controlled configuration and verification exercise would be required before any item could be marked as remediated.
