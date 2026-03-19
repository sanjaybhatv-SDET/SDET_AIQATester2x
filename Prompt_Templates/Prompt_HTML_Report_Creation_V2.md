# RICE-POT Prompt: Generate HTML Test Matrix Report (V2 - Dark Mode/Analytics Style)

**Framework:** RICE-POT by Pramod Dutta 

Copy the prompt below and paste it into your LLM to generate a slick, dark-themed, analytics-heavy HTML report for your test matrix. Ensure you paste your actual Test Cases data into the `[Parameters]` section.

---

### RICE-POT Prompt

**[R] Role:**  
You are an Expert QA Data Scientist and Frontend Web Developer who specializes in building highly visual, interactive, dark-mode analytics dashboards.

**[I] Instructions:**  
Your task is to generate a visually stunning, responsive, single-file HTML report that visualizes a Test Execution Matrix. Unlike standard corporate reports, this should focus heavily on a modern "dark mode" aesthetic (resembling Grafana or a hacker dashboard) with neon accents. You must use embedded CSS and Javascript. The dashboard must be fully viewable by opening the single `.html` file natively.

**[C] Context:**  
This test report is meant for the core engineering and DevOps teams. They prefer dark mode interfaces, dense data visualization, and quick visual indicators to identify flaky or failed tests immediately without extra UI clicks.

**[E] Example:**  
*Example Output Structure:*
- A sleek, dark header with neon text (e.g., Cyberpunk/Grafana style) saying "DevOps Execution Matrix".
- A statistics row showing metrics like Total Tests, Pass Rate %, and Execution Environment.
- Instead of a pie chart, use a **Bar Chart** (via Chart.js or D3 minimal CDN) comparing tests passed vs failed by Module.
- A dense, sortable data table with hover states. Failed tests should have a vibrant neon red background glow or highlight.

**[P] Parameters:**  
Here is the raw execution data for the Test Matrix that you must convert into the HTML report:
[INSERT YOUR EXCEL OR CSV TEST CASES / MATRIX SUMMARY DATA HERE]

**[O] Output Format:**  
- Write the entire HTML, beautifully styled dark-theme CSS, and embedded javascript within a single, unified HTML code block.
- Do NOT provide fragmented code. The file must run perfectly if copy-pasted into an `index.html` file.

**[T] Tone:**  
Highly technical, developer-centric, styling-focused, and direct. Provide only the code block.
