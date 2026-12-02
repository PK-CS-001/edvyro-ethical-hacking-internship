# Penetration Test Report and Retest

**Track:** Ethical Hacking  
**Task:** 5 — Penetration Test Report and Retest  
**Target:** OWASP Juice Shop  
**Environment:** Windows 11, Docker Desktop  
**Target URL:** `http://127.0.0.1:3000`  
**Assessment period:** 1–3 December 2026

## Objective

Prepare a security assessment report for the authorized local OWASP Juice Shop environment, document supported findings, recommend remediation and record retest results.

## Scope

The assessment was restricted to the locally hosted Juice Shop application.

The work builds on the observations collected during Task 4:

- Authentication interface inspection
- Anonymous basket access observation
- Input-handling interface inspection
- HTTP security-header inspection

No public systems or third-party accounts were tested.

## Report Contents

| File | Description |
|---|---|
| `executive-summary.md` | Assessment overview and conclusion |
| `methodology.md` | Scope and testing approach |
| `findings.md` | Findings, risk ratings and evidence |
| `remediation.md` | Recommended security improvements |
| `retest.md` | Verification status and remaining limitations |

## Assessment Conclusion

The previous assessment identified security configuration observations but did not establish a confirmed exploitable vulnerability.

This report distinguishes confirmed findings from potential concerns. Remediation recommendations and retest results are documented without claiming unverified fixes.

## Authorization Statement

I confirm that the target was an intentionally vulnerable OWASP Juice Shop instance running locally under my control. All assessment activities were restricted to this authorized training environment.
