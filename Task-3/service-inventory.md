# Service Inventory

## Target Information

| Attribute | Observed Value |
|---|---|
| Target URL | `http://127.0.0.1:3000` |
| Application | OWASP Juice Shop |
| Application Version | 20.5.0 |
| Container Name | `juice-shop` |
| Container ID | `1b4e25ae6a58` |
| Docker Image | `bkimminich/juice-shop` |
| Container Status | Running |
| Protocol | HTTP |
| Host Port | 3000 |
| Container Port | 3000/tcp |
| Host Binding | `127.0.0.1:3000` |

## Port Mapping

The Docker container exposes port 3000 to the host through the loopback interface.

```text
127.0.0.1:3000 -> 3000/tcp
```

This indicates that the published host port is bound to the local machine's loopback interface.

## HTTP Response Analysis

The following command was used to inspect the homepage response headers:

```powershell
curl.exe -I http://127.0.0.1:3000/
```

### Response Status

```text
HTTP/1.1 200 OK
```

### Observed HTTP Headers

| Header | Observed Value |
|---|---|
| Access-Control-Allow-Origin | `*` |
| X-Content-Type-Options | `nosniff` |
| X-Frame-Options | `SAMEORIGIN` |
| Permissions-Policy | `payment=(self)` |
| X-Recruiting | `/#/jobs` |
| Cache-Control | `public, max-age=0` |
| Content-Type | `text/html; charset=UTF-8` |
| Content-Length | `9984` |
| Vary | `Accept-Encoding` |

## Observations

1. The homepage returned HTTP 200 OK.
2. The application responded over HTTP on port 3000.
3. The `Access-Control-Allow-Origin: *` header indicates a wildcard origin policy in the observed response. Its security implications depend on the resource and credential behavior.
4. `X-Content-Type-Options: nosniff` was present.
5. `X-Frame-Options: SAMEORIGIN` was present.
6. The custom `X-Recruiting` header revealed a jobs-related client-side path.
7. No `Server` header was present in the captured response.

## Assessment Limitations

- The application version was identified from the visible application footer.
- The exact server runtime version was not established.
- Only the homepage response headers were inspected.
- No vulnerability was confirmed through these observations.
- Loopback port binding does not establish that container outbound network access is disabled.

## Conclusion

The reconnaissance identified one locally published HTTP service on TCP port 3000. The service responded successfully, and its visible response headers were documented for further review.
