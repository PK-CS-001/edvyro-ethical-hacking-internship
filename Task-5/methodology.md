# Technical Methodology

## 1. Assessment Environment

| Item | Details |
|---|---|
| Application | OWASP Juice Shop |
| Target | `http://127.0.0.1:3000` |
| Operating System | Windows 11 |
| Container Platform | Docker Desktop |
| Container Name | `juice-shop` |
| Assessment Type | Manual Web Security Review |

Testing was restricted to the locally hosted application.

## 2. Assessment Scope

The assessment covered:

- Authentication interface inspection
- Anonymous access and access-control observations
- Input interface inspection
- HTTP security-header review
- Cross-Origin Resource Sharing (CORS) response behaviour

## 3. Testing Activities

### 3.1 Interface Inspection

The login and registration interfaces were inspected while logged out. The anonymous basket interface and customer feedback, search, and chatbot interfaces were also reviewed.

No authentication bypass, unauthorized access to another user's information, or input-handling vulnerability was established.

### 3.2 HTTP Security Headers

The following endpoints were inspected using `curl.exe -I`:

- `/`
- `/rest/products/search?q=test`

Both returned HTTP 200 OK.

The responses included `X-Content-Type-Options: nosniff` and `X-Frame-Options: SAMEORIGIN`. A Content Security Policy and Strict Transport Security header were not observed.

### 3.3 CORS Preflight Inspection

A preflight request was sent to the product-search endpoint using:

- Origin: `http://example.test`
- Requested method: `GET`
- Requested header: `Content-Type`

The server returned HTTP 204 No Content and advertised wildcard origin access, allowed methods, and the requested header.

### 3.4 CORS GET Inspection

A GET request was sent to the product-search endpoint with the origin `http://example.test`.

The server returned HTTP 200 OK and public product catalogue data. The response included `Access-Control-Allow-Origin: *`. An `Access-Control-Allow-Credentials` header was not observed.

This establishes permissive cross-origin response headers for the tested public endpoint. It does not establish access to private user data or an exploitable vulnerability.

## 4. Evidence Collection

Terminal output was captured for the following checks:

1. Homepage security-header baseline.
2. Product-search security-header response.
3. CORS preflight response.
4. CORS GET response.

Evidence files are stored in the `evidence/` directory:

- `01-security-headers-baseline.png`
- `02-product-search-headers.png`
- `03-cors-preflight-response.png`
- `04-cors-get-response.png`

## 5. Limitations

- No credential guessing or authentication bypass attempts.
- No access to other users' private information.
- No destructive or denial-of-service testing.
- No automated vulnerability scanning.
- No payload-based input validation testing.
- No source-code review.
- No remediation changes applied to the application.

## 6. Assessment Approach

Testing used manual inspection and low-impact HTTP requests against the authorized local lab. Observations were recorded separately from confirmed vulnerabilities, and no unverified security impact was presented as established fact.
