# Authorised Isolated-Lab Rules of Engagement

**Project:** Ethical Hacking – Task 2: Legal Scope and Isolated Lab  
**Target:** OWASP Juice Shop  
**Environment:** Windows 11 + Docker Desktop (WSL 2)  
**Application URL:** `http://127.0.0.1:3000`  
**Container name:** `juice-shop`  
**Port binding:** `127.0.0.1:3000 → 3000/tcp`

## 1. Purpose

This document establishes the legal scope, boundaries and safety requirements for beginner-level security testing in a locally hosted OWASP Juice Shop environment.

## 2. Authorised Scope

Testing is restricted to:

- The OWASP Juice Shop container installed and operated locally by me.
- The application accessible at `http://127.0.0.1:3000`.
- The Docker container named `juice-shop`.
- Manual browser-based inspection and controlled, non-destructive testing within the training application.

No other system is included in this authorisation.

## 3. Permitted Activities

- Manual application navigation and inspection.
- Reviewing application behaviour and security-related responses.
- Using low-rate testing methods strictly within the local application.
- Recording screenshots and evidence using non-sensitive demonstration data.
- Documenting findings, potential impact and remediation recommendations.

## 4. Prohibited Activities

The following are strictly prohibited:

- Testing public IP addresses, external websites or third-party systems.
- Testing EdVyro infrastructure or other students' systems.
- Denial-of-service testing or excessive automated requests.
- Credential stuffing, phishing or social engineering.
- Malware deployment, persistence or destructive payloads.
- Accessing, copying or publishing real personal information or secrets.
- Testing any target outside the scope defined in this document.

## 5. Isolation and Network Boundaries

The application is published on the host using the loopback address `127.0.0.1` and port `3000`.

This restricts the published application port to local-machine access rather than exposing it on all host network interfaces.

The Docker image was downloaded using an internet connection. Runtime outbound connectivity is not assumed to be disabled. No external targets will be tested.

## 6. Stop Conditions

Testing must stop immediately if:

- The application becomes unstable or unavailable.
- Unexpected access to external systems is encountered.
- The activity appears to affect systems outside the authorised scope.
- Real personal information or sensitive data is encountered.
- The scope or authorisation becomes uncertain.

## 7. Evidence and Reporting

Evidence will be limited to screenshots, application behaviour and non-sensitive demonstration data.

Each finding will follow this structure:

Scope → Methodology → Finding Title → Affected Component → Evidence → Impact → Reproducible Steps → Remediation → Retest Result.

## 8. Authorisation Statement

I confirm that I installed and operate the local OWASP Juice Shop training environment used for this exercise. I will conduct activities only within the scope defined in this document and will not test systems without ownership or explicit authorisation.

**Name:** Y.V. Phani Krishna

**Date:** 1 December 2026

**Signature:** Yellapragada Venkata Phani Krishna

**Status:** Personal rules of engagement for an authorised local training lab.
