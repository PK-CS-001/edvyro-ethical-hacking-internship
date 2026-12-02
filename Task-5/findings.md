# Findings Register

## Assessment Result

No confirmed exploitable vulnerabilities were established during this assessment.

Three informational HTTP-header observations were recorded. Additional CORS checks were performed to verify the behaviour of the public product-search endpoint.

## Observation 1: Content Security Policy Not Observed

- **Affected component:** Homepage HTTP response
- **Risk rating:** Informational — not rated as a confirmed vulnerability
- **Evidence:** `01-security-headers-baseline.png`
- **Observation:** The inspected response did not include a `Content-Security-Policy` header.
- **Potential impact:** Without an appropriate CSP, fewer browser-enforced restrictions are available for controlling resource loading and execution.
- **Recommendation:** Review application resource requirements and configure an appropriate CSP.
- **Status:** Observed; remediation not applied.

## Observation 2: HTTP Strict Transport Security Not Observed

- **Affected component:** Homepage HTTP response
- **Risk rating:** Informational — not rated as a confirmed vulnerability
- **Evidence:** `01-security-headers-baseline.png`
- **Observation:** The inspected response did not include a `Strict-Transport-Security` header.
- **Potential impact:** An HTTPS deployment without HSTS does not provide this additional browser-enforced secure-connection policy.
- **Recommendation:** Evaluate HSTS for an HTTPS production deployment. Do not enable it for the HTTP-only local lab.
- **Status:** Observed; remediation not applied.

## Observation 3: Wildcard CORS Configuration

- **Affected component:** Homepage and product-search endpoint
- **Risk rating:** Informational — not rated as a confirmed vulnerability
- **Evidence:**
  - `02-product-search-headers.png`
  - `03-cors-preflight-response.png`
  - `04-cors-get-response.png`
- **Observation:** The inspected responses included `Access-Control-Allow-Origin: *`.
- **Preflight result:** HTTP 204 No Content. The response advertised allowed methods and the requested `Content-Type` header.
- **GET result:** HTTP 200 OK. The response returned public product catalogue data.
- **Additional observation:** `Access-Control-Allow-Credentials` was not observed in the GET response.
- **Potential impact:** Wildcard CORS permits cross-origin browser access to resources covered by the policy. The security implications depend on the sensitivity of the exposed resources and the application's authentication design.
- **Recommendation:** Review the application's cross-origin requirements and restrict permitted origins where appropriate.
- **Status:** Observed and further examined; no exploitable vulnerability established.

## Areas Reviewed Without Confirmed Findings

- **Authentication:** Login and registration interfaces were inspected. No authentication bypass was established.
- **Access control:** The anonymous basket interface was inspected. No unauthorized access to another user's data was established.
- **Input handling:** Customer feedback, search, and chatbot interfaces were inspected. No input-handling vulnerability was confirmed.

## Conclusion

The assessment established three informational configuration observations. The additional CORS checks confirmed wildcard-origin behaviour on the tested public endpoint, but did not demonstrate unauthorized access to private information.

No vulnerability severity has been assigned because the available evidence does not establish an exploitable security issue.
