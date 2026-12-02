# Testing Methodology

## 1. Scope

- **Application:** OWASP Juice Shop
- **Target:** `http://127.0.0.1:3000`
- **Deployment:** Local Docker container
- **Testing date:** 2 December 2026
- **Authorization:** Locally owned training environment

## 2. Testing Approach

Testing was performed manually using the browser and PowerShell.

### Authentication

- Opened the login page.
- Inspected the available authentication fields.
- Inspected the registration interface.
- No credentials were submitted.

### Access Control

- Accessed the basket page while logged out.
- Confirmed that the anonymous basket page loaded.
- No attempt was made to access another user's information.

### Input Handling

- Inspected the Customer Feedback form.
- Identified the author, comment, rating and CAPTCHA controls.
- No form submissions or payload testing were performed.

### Security Headers

Collected response headers using:

```powershell
curl.exe -I http://127.0.0.1:3000/
```

And:

```powershell
curl.exe -I "http://127.0.0.1:3000/rest/products/search?q=test"
```

Both requests returned HTTP 200 OK.

## 3. Evidence Collection

Screenshots were collected for the login, registration, anonymous basket, Customer Feedback, Search and Chatbot interfaces.

HTTP response headers were recorded from PowerShell.

## 4. Limitations

The exercise did not include authentication bypass testing, access to protected user data, automated scanning, destructive testing or payload-based input validation.

Only directly observed behaviour was documented.

## 5. Conclusion

The exercise provided a basic review of authentication interfaces, anonymous access, visible input controls and HTTP security headers within the authorized local training environment.
