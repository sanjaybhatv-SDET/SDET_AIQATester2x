# Bug Report: [Login] Form does not display error message for empty email field

**Environment Details:**
- **URL:** `https://app.vwo.com/` (Production)
- **Browser:** Google Chrome (Version 122.0.0.0)
- **Operating System:** Windows 11 Pro
- **Device:** Desktop

**Description:**
When a user attempts to log into the application by leaving the Email Address field completely blank but providing a password, the system prevents the authentication (which is correct) but fails to display an explicit HTML/UI validation error message indicating that the email is required. The UI simply reloads/freezes without guiding the user on what went wrong.

**Prerequisites / Pre-conditions:**
- User must be actively on the VWO Login Page (`https://app.vwo.com/`).
- Network connection must be stable.

**Steps to Reproduce:**
1. Open Google Chrome and navigate to `https://app.vwo.com/`.
2. Locate the "Email Address" input field and leave it completely blank.
3. Locate the "Password" input field and enter any text (e.g., `TestPassword123!`).
4. Click the 'Login' button.
5. Observe the behavior of the login form and the lack of validation messages.

**Expected Result:**
The login attempt is securely rejected AND a clear visual error message (e.g., "Email address is required") appears in red text directly beneath or next to the email field.

**Actual Result:**
The login attempt is rejected securely, but the UI fails to show any validation error message to guide the user. The page simply does nothing without providing necessary visual feedback.

**Severity:** Medium
**Priority:** High

**Workaround (if applicable):**
Users must manually realize the email field is empty and fill it in; however, there is no UI prompt bridging this gap visually if they missed typing their email.
