# Command Log

## 1. Environment

| Detail | Value |
|---|---|
| Operating System | Windows |
| Shell | PowerShell |
| Container Runtime | Docker |
| Target Application | OWASP Juice Shop |
| Target URL | `http://127.0.0.1:3000` |

All commands were executed against the locally hosted training application.

## 2. Container Verification

**Command:**

```powershell
docker ps --filter "name=juice-shop"
```

**Observed Result:**

```text
CONTAINER ID   IMAGE                   COMMAND                  STATUS         PORTS                      NAMES
1b4e25ae6a58   bkimminich/juice-shop   "/nodejs/bin/node /j…"   Up             127.0.0.1:3000->3000/tcp   juice-shop
```

**Purpose:** Verified that the Juice Shop container was running and identified its published port.

## 3. Port Mapping Verification

**Command:**

```powershell
docker port juice-shop
```

**Observed Result:**

```text
3000/tcp -> 127.0.0.1:3000
```

**Purpose:** Confirmed the host-to-container port mapping.

## 4. HTTP Header Inspection

**Command:**

```powershell
curl.exe -I http://127.0.0.1:3000/
```

**Observed Result:**

```text
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
Permissions-Policy: payment=(self)
X-Recruiting: /#/jobs
Accept-Ranges: bytes
Cache-Control: public, max-age=0
Content-Type: text/html; charset=UTF-8
Content-Length: 9984
Vary: Accept-Encoding
```

**Purpose:** Retrieved the homepage response status and HTTP headers.

## 5. Browser-Based Inspection

The following interfaces were inspected manually through the local browser:

- Product catalogue
- Customer feedback
- Chatbot
- About Us
- Photo Wall
- Search
- Login
- Registration
- Basket
- Help / Score Board

**Purpose:** Recorded visible application routes, interface elements and input controls.

## 6. Scope and Safety

- Target: `127.0.0.1:3000`
- Testing environment: Local Docker container.
- No external systems were scanned.
- No destructive commands or tests were performed.
- No forms were submitted.
- No authentication attempts were made.

## 7. Conclusion

The commands and browser observations established the local application's availability, port mapping, HTTP response characteristics and visible attack surface. The collected information was used to prepare the service inventory, route inventory and preliminary risk hypotheses.
