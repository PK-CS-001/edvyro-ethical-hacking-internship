# Route and Input Inventory

## Overview

This document records the application routes and visible input controls identified during manual inspection of the local OWASP Juice Shop instance.

Only visible interfaces and controls were documented. No forms were submitted, login attempts were made, or chatbot prompts entered.

## Observed Routes

| No. | Route / Interface | Visible Elements |
|---|---|---|
| 1 | Homepage / Product Catalogue | Product listings, prices, stock labels |
| 2 | `#/contact` | Customer feedback form |
| 3 | `#/chatbot` | Chat input, suggestion and help controls |
| 4 | `#/about` | Corporate information, review carousel, links |
| 5 | `#/photo-wall` | Image gallery and hashtags |
| 6 | `#/search` | Search input and clear control |
| 7 | `#/login` | Email, password, remember-me option |
| 8 | `#/register` | Registration and security-question fields |
| 9 | `#/basket` | Basket summary and total price |
| 10 | Help / Score Board | Help interface and score board entry |

## Input and Interface Details

### 1. Product Catalogue
- Displays 46 products.
- Product names and prices are visible.
- Stock indicators such as "Only 1 left" and "Sold Out" are displayed.

**Potential review area:** Server-side validation of product prices, stock quantities and basket calculations.

### 2. Customer Feedback — `#/contact`
- Author text input.
- Comment textarea with a 160-character limit.
- Five-star rating slider.
- Arithmetic CAPTCHA.
- Feedback result area.

**Potential review area:** Input validation, output encoding and server-side validation of submitted feedback.

### 3. Chatbot — `#/chatbot`
- Text input labelled for questions.
- Send control.
- "Get a suggestion" control.
- "Get help" control.

**Potential review area:** Input handling, output rendering and appropriate restrictions on chatbot functionality.

### 4. About Us — `#/about`
- Corporate history and policy information.
- Terms of Use link pointing to `/ftp/legal.md`.
- Review carousel.
- Partially masked email address.
- Social media icons.

**Potential review area:** Safe rendering of displayed content and appropriate information exposure.

### 5. Photo Wall — `#/photo-wall`
- Image gallery.
- Two-column image layout.
- Hashtags including `#zatschi` and `#whoneedsfourlegs`.
- One image appeared broken during inspection.
- No upload control was visible.

**Potential review area:** Image resource handling and information displayed through gallery content.

### 6. Search — `#/search`
- Text input.
- Search icon.
- Clear or close control.

**Potential review area:** Search input validation and safe handling of displayed search results.

### 7. Login — `#/login`
- Email field.
- Password field.
- Password visibility toggle.
- Forgot password link.
- Remember me option.
- Passkey and Google login options.
- Registration link.

**Potential review area:** Authentication workflow, session handling and account recovery controls.

### 8. Registration — `#/register`
- Email field.
- Password field.
- Repeat password field.
- Security question selector.
- Security answer field.
- Visible password length guidance of 5–40 characters.

**Potential review area:** Input validation, password policy enforcement and security-question handling.

### 9. Basket — `#/basket`
- Anonymous basket view.
- Total price displayed as 0.
- Bonus points displayed as 0.
- Empty basket state.

**Potential review area:** Server-side validation of basket contents, prices and calculated totals.

### 10. Help / Score Board
- Help interface and score board entry were visible.
- A displayed hint referred to opening browser DevTools using F12.

**Potential review area:** Review of publicly exposed application information and client-side resources.

## Additional Observations

- The response header `X-Recruiting` referenced `/#/jobs`.
- A GitHub redirect link was visible in the application menu.
- The jobs route was not independently inspected.

## Limitations

This inventory represents visible application surfaces identified during manual browsing. It does not establish that the listed areas contain vulnerabilities. No forms were submitted and no authentication or challenge exploitation was performed.

## Conclusion

The application exposes several user-facing interfaces involving authentication, registration, search, feedback, chatbot interaction, product browsing and basket management. These interfaces form the primary areas identified for further authorized security review.
