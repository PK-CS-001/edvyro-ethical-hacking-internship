# Task 3: Local Reconnaissance and Attack Surface Map

## Objective
This task documents the observable attack surface of a locally hosted OWASP Juice Shop application through non-destructive reconnaissance.

## Scope
- **Target:** http://127.0.0.1:3000
- **Application:** OWASP Juice Shop
- **Docker container:** juice-shop
- **Docker image:** bkimminich/juice-shop
- **Host port:** 127.0.0.1:3000
- **Container port:** 3000/tcp

All observations were performed against the local training environment. No third-party systems were targeted.

## Activities Performed
1. Verified the Docker container and local port mapping.
2. Inspected the application's HTTP response headers.
3. Identified the application version displayed in its footer.
4. Documented visible application routes and input controls.
5. Identified potential security review areas.
6. Prepared a service inventory and attack-surface map.

## Key Observations
- The application was accessible through HTTP on port 3000.
- The homepage returned HTTP 200 OK.
- The visible application version was 20.5.0.
- The host port was bound to the loopback interface.
- Multiple user-facing interfaces, including login, registration, feedback, search and chatbot, were observed.
- A wildcard CORS response header was present. Its security impact was not established.

## Repository Contents
- `service-inventory.md` — Service and HTTP header observations.
- `route-input-inventory.md` — Observed routes and visible controls.
- `risk-hypotheses.md` — Potential security review areas.
- `command-log.md` — Commands used during reconnaissance.
- `attack-surface-map.png` — Visual representation of the observed application surface.
- `evidence/` — Supporting screenshots.

## Limitations
This was a limited manual reconnaissance exercise, not a complete penetration test or source-code audit. Potential risks are documented as hypotheses and are not confirmed vulnerabilities.

## Conclusion
The reconnaissance established the local application boundary, documented the observed HTTP service and identified the principal visible application surfaces for further authorized security review.
