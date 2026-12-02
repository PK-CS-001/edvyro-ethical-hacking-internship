# Executive Summary

## 1. Assessment Overview

A beginner-level web security assessment was conducted against a locally hosted OWASP Juice Shop application as part of the EdVyro Ethical Hacking internship.

The objective was to review selected web security areas, document evidence, identify potential security concerns and recommend improvements.

## 2. Scope

The assessment covered:

- Authentication interfaces
- Anonymous basket access
- Visible input controls
- HTTP security headers on the homepage and product search endpoint

The target was restricted to the local application at `http://127.0.0.1:3000`.

## 3. Key Observations

The assessment identified the following:

- Login and registration interfaces were accessible.
- The anonymous basket page loaded without authentication.
- Customer Feedback exposed several user input controls.
- The inspected HTTP responses included wildcard CORS configuration.
- Content-Security-Policy and Strict-Transport-Security were not observed in the inspected responses.

These observations do not independently establish exploitable vulnerabilities.

## 4. Risk Assessment

No confirmed exploitable vulnerability was established during the limited assessment.

The missing security headers and wildcard CORS configuration are recorded as potential configuration concerns requiring further validation.

No unsupported critical or high-severity ratings have been assigned.

## 5. Recommendations

1. Review and configure an appropriate Content-Security-Policy.
2. Review CORS configuration and restrict origins where appropriate.
3. Maintain appropriate browser security headers.
4. Perform additional controlled validation before assigning vulnerability severity.

## 6. Conclusion

The assessment provided a basic review of selected web security controls within an authorized local training environment.

The report records the evidence collected, identifies areas for improvement and distinguishes observed configuration details from confirmed vulnerabilities.
