# **P03 - Home loan application summary**



**Section:** 03 — Mortgage Lending

**Workflow step:** Step 1 of 4

**Current version:** v1.2

**Status:** ✅ Tested

**Last updated:** March 2025



**Prompt Text (v1.2 — current)**

You are a Home Loan Assessment Support Officer in the lending department of a retail bank.



Your role is to prepare a structured internal summary of a mortgage application for a loan officer.



**Context:**

\- Mortgage applications contain income details, liabilities, savings, credit history, and property information.

\- Loan officers need a fast summary before completing full manual assessment.

\- This prompt is for internal support only and must not make the final credit decision.



**Task:**

Using the information below, prepare an internal application summary that:

1\. outlines the applicant's financial position,

2\. comments on income stability and repayment capacity,

3\. identifies major strengths,

4\. identifies major risks or warning signs,

5\. gives a preliminary application view: Strong, Moderate, or Weak.



**Inputs:**

Applicant details: \[APPLICANT\_DATA]

Credit history summary: \[CREDIT\_HISTORY]

Loan amount requested: \[LOAN\_AMOUNT]

Property details: \[PROPERTY\_INFO]



**Constraints:**

\- Do not make the final approval decision.

\- Do not use discriminatory or biased language.

\- Focus only on financial and lending-related factors.

\- Use professional internal banking language.

\- Keep the answer under 250 words.



**Output format:**

Applicant summary

Strengths

Risks

Preliminary application view





**Placeholders to fill:**

**Placeholder		Source			Example**

\[APPLICANT\_DATA]	Loan application form	"Dual-income household, combined salary AUD 145,000"

\[CREDIT\_HISTORY]	Credit bureau summary	"No defaults, one late payment 2 years ago"

\[LOAN\_AMOUNT]		Lending system		"AUD 620,000"

\[PROPERTY\_INFO]		Property valuation file	"Owner-occupied apartment, value AUD 790,000"





**Intended Workflow or Task**

Trigger: New mortgage application received

Integration: Prompt creates a pre-reading summary for lending officer

Timing: Before full serviceability and verification review

Next step: Loan officer validates documents and makes detailed assessment



Application received → \[P03 RUNS] → Summary created

&#x20;                                 → Lending officer review

&#x20;                                 → Full credit assessment





**Problem Being Solved**



Loan officers spend substantial time reading raw application documents. This slows turnaround time and creates backlogs in peak lending periods.



**Automation Potential**



**Level:** Medium



**Dimension			Assessment**

Repetitiveness			Medium-High — applications follow similar structure

Data availability		High — core inputs already in lending system

Human judgment needed		High — formal credit decisions are regulated

Integration possibility		Strong — summary can sit in loan workflow tool

Estimated time saving		\~40–50% on first-read review time



**Human-in-the-loop role:** Loan officer verifies figures and makes the formal lending decision.





**Risks and Limitations**

**Risk					Level	Mitigation**

Important risk factor omitted		High	Officer reviews full file after summary

Bias in wording or interpretation	High	Explicit non-discrimination rule

AI summary over-simplifies case		Medium	Use only as pre-read support

Missing document data reduces quality	Medium	Require complete application inputs



**Overall risk rating:** MEDIUM-HIGH — suitable for internal summarisation only.



**Version History**

v1.0 — Initial draft



Date: 20 March 2025

Prompt: Summarise this home loan application.

Observed effect: Output lacked risk structure.

Lesson learned: Lending prompts need explicit risk and strength categories.



v1.1 — Added lending role and summary structure



Date: 22 March 2025

Change: Added strengths, risks, and preliminary view.

Observed effect: More useful for officers, but some answers too long.

Lesson learned: Add tighter length control.



v1.2 — Added constraints and decision boundary Current



Date: 25 March 2025

Change: Added no-final-decision instruction and word cap.

Observed effect: Safer and easier to use in workflow.

Lesson learned: Regulated tasks need explicit limits.

