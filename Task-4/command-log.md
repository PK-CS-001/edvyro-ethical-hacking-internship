# Command Log

**Target:** Local OWASP Juice Shop  
**Date:** 2 December 2026

## 1. Container Status

Command:

```powershell
docker ps --filter "name=juice-shop"
```

Observed result:

- Container: `juice-shop`
- Image: `bkimminich/juice-shop`
- Status: Running
- Port mapping: `127.0.0.1:3000 -> 3000/tcp`

## 2. Homepage Response Headers

Command:

```powershell
curl.exe -I http://127.0.0.1:3000/
```

Observed result:

- HTTP status: `200 OK`
- `Access-Control-Allow-Origin: *`
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: SAMEORIGIN`
- `Permissions-Policy: payment=(self)`
- Content-Security-Policy: Not observed
- Strict-Transport-Security: Not observed

## 3. Product Search Response Headers

Command:

```powershell
curl.exe -I "http://127.0.0.1:3000/rest/products/search?q=test"
```

Observed result:

- HTTP status: `200 OK`
- `Access-Control-Allow-Origin: *`
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: SAMEORIGIN`
- `Permissions-Policy: payment=(self)`
- Content type: `application/json`

## 4. Notes

All commands were executed against the local training application. No public IP addresses or third-party systems were targeted.

The header observations are documented in `findings.md`.
