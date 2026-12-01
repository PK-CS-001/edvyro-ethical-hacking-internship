# Ethical Hacking – Task 2: Legal Scope and Isolated Lab

**Track:** Ethical Hacking  
**Task:** 02 – Legal Scope and Isolated Lab  
**Level:** Beginner  
**Target Application:** OWASP Juice Shop  
**Status:** Completed

## 1. Project Overview

This project establishes a local, controlled cybersecurity practice environment using OWASP Juice Shop and Docker Desktop.

The objective is to create an authorised testing environment, define clear rules of engagement, document its topology, and establish boundaries that prevent testing of systems outside the approved scope.

## 2. Tools and Technologies

| Component | Technology |
|---|---|
| Host operating system | Windows 11 |
| Container platform | Docker Desktop |
| Backend | WSL 2 |
| Training application | OWASP Juice Shop |
| Container name | `juice-shop` |
| Application address | `http://127.0.0.1:3000` |

## 3. Lab Setup

The following steps were completed:

1. Installed Docker Desktop on Windows 11 (x86_64).
2. Verified Docker Engine and Docker Compose through PowerShell.
3. Downloaded the OWASP Juice Shop Docker image.
4. Created and started the Juice Shop container.
5. Published the application on `127.0.0.1:3000`.
6. Opened the application successfully in a web browser.
7. Verified the running container and port mapping.

### Container Configuration

```powershell
docker run -d --name juice-shop -p 127.0.0.1:3000:3000 bkimminich/juice-shop
```

### Verification Commands

```powershell
docker ps
docker port juice-shop
```

The observed port mapping was:

```text
3000/tcp -> 127.0.0.1:3000
```

## 4. Lab Topology

The following diagram represents the local lab architecture.

![OWASP Juice Shop Lab Topology](lab-topology.png)

The Juice Shop application runs inside a Docker container managed by Docker Desktop using WSL 2. The published application port is bound to the host's loopback address (`127.0.0.1`), allowing local browser access without publishing that port on all host network interfaces.

**Network note:** Internet connectivity was used to download the Docker image. This setup does not claim that all container outbound network connectivity is disabled.

## 5. Rules of Engagement

A separate Rules of Engagement document defines the testing boundaries.

See: [Authorised Isolated-Lab Rules of Engagement](RULES-OF-ENGAGEMENT.md)

The key restrictions include:

- Test only the locally operated OWASP Juice Shop instance.
- Do not target public IP addresses or third-party systems.
- Do not perform denial-of-service testing.
- Do not use phishing, malware, persistence or destructive payloads.
- Stop testing if the scope becomes uncertain or unexpected external access occurs.

## 6. Evidence and Verification

Screenshots documenting the lab setup and verification are available in the [`evidence/`](evidence/) directory.

| Screenshot | Description |
|---|---|
| `01-docker-desktop.png` | Docker Desktop interface |
| `02-juice-shop-image-pull.png` | Successful Docker image download |
| `03-container-started.png` | Juice Shop container launch |
| `04-juice-shop-homepage.png` | Application accessible through localhost |
| `05-container-verification.png` | Running container and port verification |

## 7. Outcome

The local OWASP Juice Shop training environment was successfully established and verified.

The project includes:

- A working local training application.
- A documented lab topology.
- Written Rules of Engagement.
- Supporting setup and verification screenshots.

This environment provides a controlled foundation for authorised, non-destructive web application security learning.

## 8. Authorisation

All planned testing is restricted to the local training application operated by me. No third-party systems are included in the authorised scope.

**Project author:** Y.V. Phani Krishna  
**Date:** 1 December 2026
