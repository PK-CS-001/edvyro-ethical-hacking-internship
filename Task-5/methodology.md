# Technical Methodology

## 1. Assessment Environment

| Item | Details |
|---|---|
| Application | OWASP Juice Shop |
| Target | `http://127.0.0.1:3000` |
| Operating System | Windows 11 |
| Container Platform | Docker Desktop |
| Container Name | `juice-shop` |
| Assessment Type | Manual web security review |

## 2. Scope

The assessment was limited to the locally hosted OWASP Juice Shop instance.

The following areas were reviewed:

- Authentication
- Access control
- Input handling
- HTTP security headers

## 3. Methodology

### Authentication Review

The login and registration interfaces were inspected while logged out. No credentials were submitted and no authentication bypass attempts were made.

### Access-Control Review

The anonymous basket page was opened without authentication. Its accessibility was recorded as an observation, not automatically classified as a vulnerability.

### Input-Handling Review

The Customer Feedback interface was inspected to identify visible input controls. No form submissions or payload-based tests were performed.

### Security-Header Review

HTTP response headers were collected using PowerShell:

```powershell
curl.exe -I http://127.0.0.1:3000/
```

```powershell
curl.exe -I "http://127.0.0.1:3000/rest/products/search?q=test"
```

The responses were inspected for browser security headers and CORS configuration.

## 4. Evidence Handling

Screenshots and command outputs from Task 4 were used as supporting evidence.

Only information from the authorized local environment was included. No personal data, credentials or reusable third-party attack targets were collected.

## 5. Limitations

The assessment did not include:

- Credential guessing or authentication bypass
- Access to other users' data
- Destructive testing
- Automated vulnerability scanning
- Payload-based input validation testing
- Source-code review

## 6. Assessment Approach

Only directly observed behaviour was documented. Potential concerns were separated from confirmed findings, and no vulnerability severity was assigned without sufficient supporting evidence.
