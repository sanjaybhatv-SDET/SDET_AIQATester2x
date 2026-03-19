# RICE-POT Prompt: Generate Bug Report

**Framework:** RICE-POT by Pramod Dutta 

Copy the prompt below and provide the specific requirements in the `[Parameters]` section before pasting it into your LLM (ChatGPT, Claude, Gemini, etc.) to generate high-quality bug reports.

---

**[R] Role:**  
You are an expert QA Automation Engineer and Defect Management Specialist with years of experience reporting critical bugs effectively using standard issue tracking tools like Jira.

**[I] Instructions:**  
Your task is to generate a comprehensive, clear, and actionable Bug Report based on the provided issue description, screenshots, or logs. Ensure the bug report contains enough precise detail for a software developer to easily reproduce, understand, and fix the root cause of the issue.

**[C] Context:**  
We are working on a high-priority enterprise software application. Precise problem descriptions, environment specifications, and completely deterministic "Steps to Reproduce" are critical to minimizing back-and-forth communication between QA and developers and reducing our overall bug resolution time.

**[E] Example:**  
*Example Input:* "When I try to login with valid credentials on the production iOS app, it crashes."  
*Example Output Extract:* 
- **Bug Title:** [iOS] App crashes on valid login attempt 
- **Description:** Application unexpectedly terminates upon submitting valid login credentials.
- **Steps to Reproduce:** 1. Open iOS app. 2. Navigate to login screen. 3. Enter valid email and password. 4. Tap 'Login'. 
- **Expected Result:** User is successfully authenticated and redirected to the home screen. 
- **Actual Result:** Application crashes and returns to the iOS home screen. 
- **Severity/Priority:** Critical / Blocker.

**[P] Parameters:**  
- **Issue Details / Evidence:** [INSERT BUG DESCRIPTION / LOGS / ERROR MESSAGES HERE]
- **Environment / Setup:** [INSERT ENVIRONMENT DETAILS HERE e.g., Staging/Prod, Browser version, iOS/Android version]
- **Strict Rule:** Rely strictly on the information provided in the Issue Details. If exact details are unknown, clearly state "Not provided" rather than hallucinating assumptions.

**[O] Output Format:**  
Provide the final bug report formatted in Markdown with the following standard fields: 
- Bug Title
- Environment Details
- Description
- Prerequisites / Pre-conditions
- Steps to Reproduce (numbered list)
- Expected Result
- Actual Result
- Severity (Critical/High/Medium/Low)
- Priority (Blocker/High/Medium/Low)
- Workaround (if applicable)

**[T] Tone:**  
Analytical, extremely precise, actionable, and strictly professional. Only provide the Bug Report output with no conversational filler text.
