# OWASP Web Testing Lab

**Track:** Ethical Hacking  
**Task:** 4 — OWASP Web Testing Lab  
**Target:** OWASP Juice Shop  
**Environment:** Windows 11, Docker Desktop  
**Scope:** Local instance at `127.0.0.1:3000`

## Objective

Evaluate selected web security areas in an authorized OWASP Juice Shop training environment.

## Testing Areas

1. **Authentication:** Inspected the login and registration interfaces.
2. **Access Control:** Confirmed that the anonymous basket page loads while logged out.
3. **Input Handling:** Inspected the Customer Feedback form and its visible input controls without submitting data.
4. **Security Headers:** Inspected HTTP response headers from the homepage and product search endpoint.

## Methodology

Testing was limited to manual inspection and HTTP header requests against the locally hosted application.

No third-party systems, accounts or personal data were accessed. No destructive tests or credential attempts were performed.

## Evidence

Screenshots and supporting evidence are stored in the `evidence/` directory.

## Findings

See `findings.md` for documented observations, security implications and recommended improvements.

Only issues supported by collected evidence are classified as findings. Unverified concerns are identified separately.

## Authorization

I confirm that the target was an intentionally vulnerable OWASP Juice Shop instance running locally under my control. All testing was restricted to this authorized environment.
