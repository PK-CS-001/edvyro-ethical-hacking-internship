# Findings Register

## Assessment Result

No confirmed exploitable vulnerabilities were established during this assessment.

The checks were limited to manual interface inspection and HTTP response-header review. Findings below are recorded as observations, not confirmed security vulnerabilities.

## Observation 1: Content Security Policy Not Observed

- **Affected component:** Homepage HTTP response
- **Risk rating:** Informational — not rated as a confirmed vulnerability
- **Evidence:** The inspected response did not include a `Content-Security-Policy` header.
- **Potential impact:** Without an appropriate Content Security Policy, the application has fewer browser-enforced restrictions on the sources from which content may load or execute.
- **Root cause:** A CSP header was not present in the inspected response. The intended application security policy was not independently verified.
- **Recommendation:** Review the application's content requirements and configure a restrictive CSP that permits only necessary resources.
- **Status:** Observation; remediation not applied.

## Observation 2: HTTP Strict Transport Security Not Observed

- **Affected component:** Homepage HTTP response
- **Risk rating:** Informational — not rated as a confirmed vulnerability
- **Evidence:** The inspected response did not include a `Strict-Transport-Security` header.
- **Potential impact:** For an application deployed over HTTPS, the absence of HSTS means browsers are not instructed by this header to prefer secure connections on future visits.
- **Root cause:** The header was not present in the inspected response.
- **Recommendation:** If the application is deployed over HTTPS, evaluate enabling HSTS with an appropriate policy. HSTS should not be enabled for the HTTP-only local lab.
- **Status:** Observation; remediation not applied.

## Observation 3: Wildcard CORS Header

- **Affected component:** Homepage and product-search responses
- **Risk rating:** Informational — not rated as a confirmed vulnerability
- **Evidence:** The inspected responses included `Access-Control-Allow-Origin: *`.
- **Potential impact:** A wildcard origin allows browser-based cross-origin access to resources covered by that response. Whether this creates a security risk depends on the resources exposed and the application's authentication and data-handling design.
- **Root cause:** The inspected responses used a wildcard allowed-origin value.
- **Recommendation:** Review which resources require cross-origin access. Restrict allowed origins where appropriate.
- **Status:** Observation; no exploitability established.

## Areas Reviewed Without Confirmed Findings

- **Authentication:** Login and registration interfaces were inspected. No authentication bypass was established.
- **Access control:** The anonymous basket interface was inspected. No unauthorized access to another user's data was established.
- **Input handling:** The customer feedback, search, and chatbot interfaces were inspected. No input-handling vulnerability was confirmed.

## Conclusion

The available evidence supports recording three informational configuration observations. It does not support assigning a vulnerability severity or claiming that an exploitable security issue was confirmed.
