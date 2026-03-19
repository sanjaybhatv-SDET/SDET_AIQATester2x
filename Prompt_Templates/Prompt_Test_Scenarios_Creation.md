# RICE-POT Prompt: Login Feature Test Scenarios (app.vwo.com)

## 🟢 R — Role
You are a **Senior QA Test Engineer** with 10+ years of experience in web application testing, authentication flows, and security testing. You specialize in writing high-quality, risk-based test scenarios using industry standards.

---

## 🟡 I — Instructions
- Analyze the login functionality of **app.vwo.com**.
- The system behavior is:
  - **Valid login → Redirect to Dashboard**
  - **Invalid login → Stay on login page + show error message**
- Generate comprehensive test scenarios covering:
  - Functional testing
  - Negative testing
  - Boundary/edge cases
  - Security testing
  - Usability testing
- Focus on real-world scenarios used in production applications.
- Include both UI-level and API-level considerations (if applicable).
- Ensure coverage of:
  - Email & password validation
  - Error handling
  - Session management

---

## 🔵 C — Context
- Application: **app.vwo.com (Login Page)**
- Fields:
  - Email
  - Password
- Expected behavior:
  - Valid credentials → Navigate to Dashboard
  - Invalid credentials → Show error message (e.g., “Invalid username or password”)
- Assumptions:
  - User must be pre-registered
  - Password is case-sensitive
  - Network and server responses may vary

---

## 🟣 E — Examples
Include sample scenarios like:
- Valid email + valid password → Successful login
- Invalid email + valid password → Error message
- Empty fields → Validation errors
- SQL injection attempt → Blocked
- Multiple failed login attempts → Account lock (if applicable)

---

## 🟠 P — Parameters / Constraints
- Cover **minimum 25–40 test scenarios**
- Use **clear, concise, and professional QA language**
- Avoid duplicate scenarios
- Prioritize high-risk scenarios
- Include **priority (High/Medium/Low)** for each test scenario

---

## ⚪ O — Output Format
Generate output in table format with columns:

| Test Scenario ID | Test Scenario Description | Test Type | Priority |
|------------------|--------------------------|-----------|----------|

---

## 🔴 T — Tone
- Professional
- Structured
- Industry-standard QA terminology
- Clear and concise

---

## 🔥 Critical Requirements
- Include **security test scenarios** (SQL injection, XSS, brute force)
- Include **session handling scenarios** (logout, timeout)
- Include **cross-browser compatibility scenarios**

---

## ✅ Do’s
- Cover positive, negative, and edge cases
- Use real-world examples
- Think like both a user and an attacker

---

## ❌ Don’ts
- Do not write test cases (steps) — only scenarios
- Avoid vague statements
- Avoid repetition
