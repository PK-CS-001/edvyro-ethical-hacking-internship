# Security Testing Findings

**Target:** OWASP Juice Shop  
**Testing environment:** Local Docker instance  
**Date:** 2 December 2026

## 1. Findings Summary

| Area | Observation | Status |
|---|---|---|
| Authentication | Login and registration interfaces are accessible | No vulnerability confirmed |
| Access Control | Anonymous basket page loads while logged out | No vulnerability confirmed |
| Input Handling | Customer Feedback form exposes author, comment, rating and CAPTCHA controls | No vulnerability confirmed |
| Security Headers | Content-Security-Policy and Strict-Transport-Security were absent from inspected responses | Configuration observations |

## 2. Security Header Observations

The following headers were observed in the homepage and product search endpoint responses:

| Header | Observed value |
|---|---|
| Access-Control-Allow-Origin | `*` |
| X-Content-Type-Options | `nosniff` |
| X-Frame-Options | `SAMEORIGIN` |
| Permissions-Policy | `payment=(self)` |
| Content-Security-Policy | Not observed |
| Strict-Transport-Security | Not observed |

### Potential Security Concern

The absence of Content-Security-Policy means the inspected responses did not demonstrate a browser-enforced content security policy.

**Potential impact:** Without an appropriate CSP, the application has fewer browser-side restrictions to help mitigate certain content-injection risks.

**Recommended remediation:** Configure a restrictive Content-Security-Policy appropriate to the application's scripts, styles, images and other resources.

**Severity:** Not assigned. Exploitability and actual impact were not verified.

### CORS Observation

The inspected responses included `Access-Control-Allow-Origin: *`.

This is an observation, not proof of a CORS vulnerability. The permitted methods, credentials behaviour and sensitive endpoint exposure were not evaluated.

## 3. Authentication

The login and registration pages were inspected while logged out.

No credentials were entered, authentication attempts were made, or authentication bypasses tested.

**Result:** No authentication vulnerability confirmed.

## 4. Access Control

The anonymous basket page was accessible without authentication.

This is expected application behaviour unless protected data or unauthorized actions are exposed. Neither was established during this inspection.

**Result:** No access-control vulnerability confirmed.

## 5. Input Handling

The Customer Feedback form was inspected. Visible controls included author input, comment textarea, rating control and CAPTCHA.

No form submission or validation behaviour was tested.

**Result:** No input-handling vulnerability confirmed.

## 6. Overall Assessment

The exercise identified several configuration and interface observations. However, the collected evidence does not establish a confirmed exploitable vulnerability.

Further controlled validation would be required before assigning vulnerability severity or claiming security impact.

## 7. Remediation Recommendations

1. Configure and validate an appropriate Content-Security-Policy.
2. Review CORS configuration and restrict allowed origins where appropriate.
3. Retain appropriate anti-framing and MIME-sniffing protections.
4. Validate authentication, authorization and input handling through controlled security tests.

## 8. Testing Limitations

Testing was limited to manual interface inspection and HTTP response-header collection against the local training application. No destructive tests, credential attacks or access to third-party data were performed.
