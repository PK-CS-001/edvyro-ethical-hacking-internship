# Remediation Recommendations

## 1. Overview

The assessment identified three informational HTTP-header observations. No exploitable vulnerability was confirmed.

The following recommendations describe possible improvements to the application's security configuration. They were not applied during this assessment.

## 2. Content Security Policy

**Related observation:** Content Security Policy Not Observed

**Recommendation:**

- Review the application's required scripts, styles, images, and other resources.
- Define a Content Security Policy that permits only necessary resources.
- Test the policy in a controlled environment before enforcing it.
- Review browser console reports for blocked resources.

**Expected outcome:** Additional browser-enforced restrictions on resource loading and execution.

**Status:** Proposed; not implemented.

## 3. HTTP Strict Transport Security

**Related observation:** HTTP Strict Transport Security Not Observed

**Recommendation:**

- Confirm that the production application is served entirely over HTTPS.
- Configure HSTS at the HTTPS server or reverse-proxy layer where appropriate.
- Select policy settings according to deployment requirements.
- Do not enable HSTS for the HTTP-only local assessment environment.

**Expected outcome:** Browsers can be instructed to use secure connections for future visits to the HTTPS deployment.

**Status:** Proposed; not implemented.

## 4. Cross-Origin Resource Sharing

**Related observation:** Wildcard CORS Configuration

**Recommendation:**

- Identify which application resources require cross-origin access.
- Replace unrestricted wildcard access with an explicit origin allowlist where appropriate.
- Review credential-related CORS settings separately.
- Verify that legitimate application functionality continues to work.

**Expected outcome:** Cross-origin access is restricted to the origins required by the application.

**Status:** Proposed; not implemented.

## 5. Remediation Summary

| Observation | Recommended action | Status |
|---|---|---|
| CSP not observed | Configure an appropriate CSP | Proposed |
| HSTS not observed | Evaluate HSTS for HTTPS deployment | Proposed |
| Wildcard CORS | Review and restrict permitted origins | Proposed |

## 6. Conclusion

The recommendations provide a remediation plan for the observations recorded during the assessment. No application or server configuration was modified.

Implementation and post-remediation verification remain future activities.
