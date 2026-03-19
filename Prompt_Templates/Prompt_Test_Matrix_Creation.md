# RICE-POT Prompt: Generate Requirement Traceability / Test Matrix

**Framework:** RICE-POT by Pramod Dutta 

Copy the prompt below and paste it into your LLM to generate a comprehensive Test Traceability Matrix mapping your test cases to your business requirements. Ensure you paste your actual PRD and Test Cases into the `[Parameters]` section.

---

### RICE-POT Prompt

**[R] Role:**  
You are an Expert QA Automation Manager and Test Strategist specializing in Test Coverage and Requirement Traceability Matrices (RTM).

**[I] Instructions:**  
Your primary task is to generate a comprehensive Requirement Traceability/Test Matrix. You must map the provided business and technical requirements directly to their corresponding Test Case IDs. Ensure that every requirement has at least one mapped test case covering it. If there are gaps in coverage (requirements with no test cases), identify and explicitly highlight them so the QA team can address them.

**[C] Context:**  
The engineering and QA teams need to ensure 100% test coverage before release. This Matrix will be used in audit meetings by product stakeholders to visually confirm that every feature required by the PRD has been adequately tested (both positive and negative paths) and to check the execution status of those mapped tests.

**[E] Example:**  
*Example Output Extract:*
| Req ID | Requirement Description | Mapped Test Cases | Coverage Status | Execution Status |
|---|---|---|---|---|
| REQ-01 | User must be able to log in with valid credentials | TC_01 | Covered | Pass |
| REQ-02 | System must lock account after 5 failed attempts | TC_15, TC_16 | Covered | Fail |
| REQ-03 | Password field must use masking | - | Gap Detected | Untested |

**[P] Parameters:**  
Here is the core PRD/Requirement list and the current Test Cases list:
[INSERT YOUR PRD/REQUIREMENTS LIST HERE]
[INSERT YOUR EXECUTED TEST CASES HERE]

**[O] Output Format:**  
Generate the final Test Matrix cleanly structured as a Markdown table with the following mandatory columns: Requirement ID, Requirement Description, Mapped Test Cases (IDs), Coverage Type (Functional/Security/UI), Coverage Status (Covered/Gap), and Execution Status. 

**[T] Tone:**  
Highly analytical, precise, and professional. Provide the matrix directly without conversational filler text.
