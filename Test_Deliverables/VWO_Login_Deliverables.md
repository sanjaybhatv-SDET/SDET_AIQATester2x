# VWO Login Page - QA Deliverables

**Feature Scope:** `https://app.vwo.com/` Login Page
**Core Requirements:** 
- A valid login attempt must successfully redirect the user to the dashboard.
- An invalid login attempt must NOT redirect the user to the dashboard and must display an appropriate error message.

---

## 1. Test Plan

**Objective:** Validate the authentication flow on the VWO Login Page to ensure secure, reliable, and user-friendly access for valid users while cleanly rejecting invalid attempts.

**Scope:**
- **In Scope:** Authentication functionality (Valid credentials, Invalid credentials, Empty fields, Security edge cases).
- **Out of Scope:** Post-login dashboard functionality, Password reset flow (unless strictly tied to login form validation).

**Strategy:**
- **Manual Testing:** UI validation, basic functional scenarios to ensure seamless redirection and responsive error handling.
- **Security Edge Cases:** Basic injection attempts to ensure robust backend validation.

**Environments:** Chrome, Firefox, Safari, Edge on Windows and macOS.

---

## 2. Test Scenarios

1. **TS01:** Verify successful login with structurally valid and registered credentials.
2. **TS02:** Verify unsuccessful login with a registered email but an incorrect password.
3. **TS03:** Verify unsuccessful login with an unregistered or structurally invalid email format.
4. **TS04:** Verify login behavior when required fields are left completely empty.
5. **TS05:** Verify security against SQL injection or other malicious strings in the email field.

---

## 3. Test Cases

| Test ID | Scenario | Pre-conditions | Test Steps | Expected Result |
|---|---|---|---|---|
| **TC_01** | Valid Login | User has an active, registered account. | 1. Navigate to app.vwo.com<br>2. Enter valid email<br>3. Enter valid password<br>4. Click 'Login' | User is authenticated and successfully redirected to the **dashboard**. |
| **TC_02** | Invalid Password | User has an active, registered account. | 1. Navigate to app.vwo.com<br>2. Enter valid email<br>3. Enter invalid password<br>4. Click 'Login' | Login fails. User remains on login page. An explicit **error message** is displayed. |
| **TC_03** | Invalid Email | - | 1. Navigate to app.vwo.com<br>2. Enter unregistered/invalid email<br>3. Enter any password<br>4. Click 'Login' | Login fails. User remains on login page. An explicit **error message** is displayed. |
| **TC_04** | Empty Fields | - | 1. Navigate to app.vwo.com<br>2. Leave email/password blank<br>3. Click 'Login' | Form submission is prevented entirely. Interactive Validation **error message** (e.g., "required") must be visually displayed. |
| **TC_05** | Basic Security validation | - | 1. Navigate to app.vwo.com<br>2. Enter `admin' OR '1'='1` in email<br>3. Enter any password<br>4. Click 'Login' | System securely rejects the input. Shows standard **error message**. No unauthorized access is granted. |

**Total Number of Test Cases Created:** 5

---

## 4. Sample Bug Report

*(This is a hypothetical defect built based on the expected login behavior)*

**Bug Title:** [Login] Form does not display error message for empty email field.

**Environment:** Google Chrome (v122), Windows 11
**Severity:** Medium
**Priority:** High

**Description:**
When a user attempts to log in by leaving the email field completely blank but providing a password, the system prevents the login but fails to display an explicit HTML/UI validation error message indicating the email is required.

**Steps to Reproduce:**
1. Navigate to `https://app.vwo.com/`
2. Leave the Email Address field blank.
3. Enter any text into the Password field (e.g., `Password123!`).
4. Click the 'Login' button.

**Expected Result:**
The login attempt is rejected AND a clear visual error message (e.g., "Email address is required") appears next to the email field.

**Actual Result:**
The login attempt is rejected, but the UI simply reloads/does nothing without showing any validation error message to guide the user.

---

## 5. Prompt to Generate HTML Report for Test Matrix

*Copy and paste the prompt below into an LLM to generate an interactive HTML report of the Test Execution Matrix above:*

```text
**Role:** You are an Expert QA Automation Architect with deep knowledge of HTML, CSS, and interactive test dashboard design.

**Instructions:** I have a test execution matrix containing 5 manual test cases for the VWO Login Page. Your task is to generate a beautiful, responsive, single-file HTML report that visualizes this test matrix. The report should look strictly professional and corporate, similar to a modern Extent Report. 

**Context:** This report will be shared directly with high-level stakeholders, product managers, and developers. It needs to be polished, easily readable, and include visual metrics.

**Parameters:**
Here is the execution data for the Test Matrix:
1. **TC_01:** Valid Login - **[Pass]**
2. **TC_02:** Invalid Password - **[Pass]**
3. **TC_03:** Invalid Email - **[Pass]**
4. **TC_04:** Empty Fields - **[Fail]** (Bug linked: B-102)
5. **TC_05:** Basic Security validation - **[Pass]**
**Total Executed:** 5 | **Passed:** 4 | **Failed:** 1

**Output Format:**
- Write the entire HTML, beautifully styled CSS, and an embedded summary chart (you can use inline CSS and a CDN script link for Chart.js if needed) within a single HTML code block.
- Include a summary header showing Pass/Fail metrics (e.g., green for pass, red for fail).
- Include a clean, bordered data table displaying the test cases and their execution statuses.

**Tone:** Highly technical, professional, and directly providing the code without any conversational filler text.
```
