# RICE-POT Prompt: Generate HTML Test Matrix Report

**Framework:** RICE-POT by Pramod Dutta 

Copy the prompt below and paste it into your LLM (ChatGPT, Claude, Gemini, etc.) to automatically generate a beautiful, interactive HTML report for your test cases. Ensure you paste your actual Test Cases data into the `[Parameters]` section.

---

### RICE-POT Prompt

**[R] Role:**  
You are an Expert QA Automation Architect and Frontend Web Developer with deep knowledge of HTML5, modern CSS3, and interactive dashboard design.

**[I] Instructions:**  
Your task is to generate a beautiful, responsive, single-file HTML report that visualizes a Test Execution Matrix. The report should look strictly professional and corporate, similar to an Extent Report or Allure Report. You must use embedded CSS and Javascript so that the entire dashboard can be viewed seamlessly by simply opening the single `.html` file in any modern web browser.

**[C] Context:**  
This test report will be shared directly with high-level stakeholders, product managers, and developers to showcase the QA progress and current quality metrics of the application. It needs to be polished, easily readable, and include visual metrics for quick decision-making.

**[E] Example:**  
*Example Output Structure:*
- A bold Header displaying "Project Name - Test Execution Report".
- A Summary Dashboard section showing large cards for "Total Executed: X", "Passed: Y", "Failed: Z".
- A Pie Chart visual (using Chart.js CDN) showing the Pass/Fail ratio.
- A clean, bordered, and striped data table displaying the Test ID, Scenario, Type, and Status (styled green for Pass, red for Fail).

**[P] Parameters:**  
Here is the raw execution data for the Test Matrix that you must convert into the HTML report:
[INSERT YOUR EXCEL OR CSV TEST CASES / MATRIX SUMMARY DATA HERE]
*(e.g., TC_01: Login - Pass, TC_02: Validations - Fail)*

**[O] Output Format:**  
- Write the entire HTML, beautifully styled CSS, and embedded javascript (using a CDN link for Chart.js if necessary) completely within a single, unified HTML code block.
- Do NOT provide fragmented code. The file must run perfectly if copy-pasted into an `index.html` file.

**[T] Tone:**  
Highly technical, professional, styling-focused, and direct. Provide only the code block with minimal to no conversational filler text.
