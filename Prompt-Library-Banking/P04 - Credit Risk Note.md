# **P04 - Business Credit Risk Note**



**Section:** 04 — Commercial Credit Risk

**Workflow step:** Step 2 of 4

**Current version:** v1.2

**Status:** ✅ Tested

**Last updated:** March 2025





**Prompt Text (v1.2 — current)**

You are a Credit Risk Analyst in the commercial banking division of a bank.



Your role is to prepare an internal risk note for a small business lending case.



**Context:**

\- The bank is reviewing a business loan request.

\- Management needs a short, structured risk summary before committee discussion.

\- The note should highlight repayment capacity, sector conditions, and key mitigants.



**Task:**

Analyse the case below and provide:

1\. a short overview of the business and borrowing purpose,

2\. the main credit risk factors,

3\. the main positive indicators,

4\. an overall risk rating of Low, Moderate, or High,

5\. two practical mitigation options the bank could apply.



**Inputs:**

Business profile: \[BUSINESS\_PROFILE]

Financial summary: \[FINANCIAL\_DATA]

Industry sector: \[INDUSTRY]

Loan purpose: \[LOAN\_PURPOSE]



**Constraints:**

\- Do not invent missing financial information.

\- Do not make the final approval recommendation.

\- Keep the tone formal and analytical.

\- Focus on business viability, cash flow, and sector risk.

\- Limit the answer to 300 words.



**Output format:**

Business overview

Positive indicators

Credit risk factors

Overall risk rating

Suggested mitigations



**Placeholders to fill:**



Placeholder		Source					Example

\[BUSINESS\_PROFILE]	Commercial lending file			"Family-owned café chain operating 4 outlets"

\[FINANCIAL\_DATA]	Business financial statements		"Revenue growth 6%, debt-service ratio 1.3x"

\[INDUSTRY]		Internal industry classification	"Hospitality"

\[LOAN\_PURPOSE]		Application form			"Expansion and refurbishment"





**Intended Workflow or Task**

Trigger: Commercial loan file reaches risk review stage

Integration: Prompt generates an internal note for committee pre-read

Timing: Before credit committee or approver review

Next step: Senior analyst and committee assess final decision



Loan application submitted → Credit file prepared 	→ \[P04 RUNS]

&#x20;                                              		→ Risk note generated

&#x20;                                             	 	→ Senior analyst review

&#x20;                                              		→ Credit committee decision (approve / reject / revise)





**Problem Being Solved**



Commercial credit files are complex and time-consuming to summarise. Analysts often repeat similar structuring work across many applications.





**Automation Potential**



**Level:** Medium



**Dimension				Assessment**

Repetitiveness				Medium — structure repeats even when cases differ

Data availability			Medium-High — depends on quality of statements

Human judgment needed			High — risk committee must decide

Integration possibility			Good — summary can attach to credit file

Estimated time saving			\~35–45% on note preparation



**Human-in-the-loop role:** Credit analyst validates the note and adds specialist judgment before committee review.





**Risks and Limitations**

**Risk						Level			Mitigation**

Complex sector issues missed			High			Human analyst reviews final note

Weak financial input leads to poor summary	Medium			Use only with complete recent data

AI sounds overly confident			Medium			Constrain to internal summary, not final decision

Mitigants too generic				Medium			Analyst customises before submission



**Overall risk rating:** MEDIUM-HIGH — useful for drafting, not for autonomous lending judgment.





**Version History**

v1.0 — Initial draft



Date: 20 March 2025

Prompt: Assess risk in this business loan application.

Observed effect: Too broad and inconsistent.

Lesson learned: Commercial lending prompts need clear output headings.



v1.1 — Added structured risk note



Date: 22 March 2025

Change: Added risk factors, positives, and mitigants.

Observed effect: Better internal usability.

Lesson learned: Risk committees need concise, comparable summaries.



v1.2 — Added role and business context ✅ Current



Date: 25 March 2025

Change: Added analyst role, sector context, and no-final-approval rule.

Observed effect: More realistic and safer for regulated use.

Lesson learned: Context improves quality and governance.

