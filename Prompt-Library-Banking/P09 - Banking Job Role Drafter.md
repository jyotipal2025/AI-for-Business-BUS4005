# **P09 - Banking job description draft**



**Section:** 09 — Human Resources

**Workflow step:** Step 1 of 2

**Current version:** v1.2

**Status:** ✅ Tested

**Last updated:** March 2025





**Prompt Text (v1.2 — current)**



You are an HR Recruitment Officer at a bank.



Your role is to draft a professional job description for a banking position.



**Context:**

\- The bank is preparing to advertise a role internally or externally.

\- The job description should reflect the banking environment and attract suitable candidates.

\- The language must be inclusive, realistic, and professional.



**Task:**

Write a job description for the role below. Include:

1\. job title and role purpose,

2\. key responsibilities,

3\. required skills and qualifications,

4\. preferred experience,

5\. a short closing paragraph about the work environment.



**Inputs:**

Role title: \[ROLE\_TITLE]

Department: \[DEPARTMENT]

Branch or office type: \[LOCATION\_TYPE]

Key duties: \[KEY\_DUTIES]



**Constraints:**

\- Use professional and inclusive language.

\- Do not use discriminatory wording.

\- Make responsibilities specific to banking work.

\- Keep the structure clear and easy to read.

\- Maximum 280 words.



**Output format:**

Job title

Role purpose

Key responsibilities

Required skills and qualifications

Preferred experience

Closing paragraph



**Placeholders to fill:**



**Placeholder	Source			Example**

\[ROLE\_TITLE]	Workforce request	"Branch Operations Officer"

\[DEPARTMENT]	Org structure		"Retail Banking"

\[LOCATION\_TYPE]	HR request form		"Metro branch network"

\[KEY\_DUTIES]	Hiring manager brief	"Cash handling, customer service, compliance checks"



**Intended Workflow or Task**

Trigger: Hiring request approved

Integration: Prompt drafts first version of job advertisement content

Timing: Used before HR posts the role

Next step: HR and hiring manager review and publish



Hiring request approved → Role details confirmed → \[P09 RUNS]

&#x20;                                            → Job advertisement draft created

&#x20;                                            → HR review

&#x20;                                            → Hiring manager review

&#x20;                                            → Final version published







**Problem Being Solved**



HR teams repeatedly write similar banking job descriptions, which delays recruitment and creates inconsistent posting quality.





**Automation Potential**



**Level:** High



**Dimension			Assessment**

Repetitiveness			High — job ad structure is repeatable

Data availability		High — hiring brief already exists

Human judgment needed		Medium — manager must approve role content

Integration possibility		Strong — easy to use in HR workflows

Estimated time saving		\~70% on draft preparation



**Human-in-the-loop role:** HR and hiring manager review every final job description before posting.





**Risks and Limitations**

**Risk				Level	Mitigation**

Output sounds generic		Medium	Use role-specific duties in prompt

Missing key responsibilities	Medium	Hiring manager validates final draft

Bias or exclusion in wording	High	Explicit inclusive-language rule

Role level misrepresented	Medium	HR cross-checks against job framework



**Overall risk rating:** MEDIUM — suitable for draft creation with HR oversight.





**Version History**

v1.0 — Initial draft



Date: 20 March 2025

Prompt: Write a job description for a banking role.

Observed effect: Too broad and repetitive.

Lesson learned: HR prompts need role and department context.



v1.1 — Added hiring brief and structure



Date: 22 March 2025

Change: Added duties, department, and output sections.

Observed effect: More usable for HR.

Lesson learned: Specific inputs improve realism.



v1.2 — Added inclusive-language constraints



Date: 25 March 2025

Change: Added anti-bias rule and word limit.

Observed effect: Stronger HR quality and less editing.

Lesson learned: Recruitment prompts need fairness controls.

