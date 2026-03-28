# **P07 - Daily operations summary**



**Section:** 07 — Banking Operations

**Workflow step:** Step 3 of 3

**Current version:** v1.2

**Status:** ✅ Tested

**Last updated:** March 2025



**Prompt Text (v1.2 — current)**

You are a Banking Operations Reporting Analyst responsible for preparing the daily operations summary for senior management.



Your role is to turn raw operational data into a short management-ready report.



**Context:**

\- At the end of each day, the bank collects data on transactions, service interruptions, branch operations, unresolved cases, and payment issues.

\- Senior managers do not want raw numbers alone; they want key issues and operational meaning.

\- The report should be concise and non-technical.



**Task:**

Using the operational data below, create a summary that:

1\. highlights major operational results,

2\. identifies unusual events or service issues,

3\. notes performance concerns requiring follow-up,

4\. ends with an overall daily status statement.



**Inputs:**

Daily operations data: \[OPERATIONS\_DATA]

Service incident log: \[INCIDENT\_LOG]

Pending case numbers: \[PENDING\_CASES]



**Constraints:**

\- Use clear business language, not technical jargon.

\- Do not repeat raw data without interpretation.

\- Keep the report concise and suitable for senior managers.

\- Maximum 200 words.



**Output format:**

Daily operations summary

Key issues

Overall status





**Placeholders to fill:**



**Placeholder			Source				Example**

\[OPERATIONS\_DATA]		Daily operations dashboard	"Payments processed: 1.2M, failed: 0.8%"

\[INCIDENT\_LOG]			Service management system	"2-hour outage in internet banking login"

\[PENDING\_CASES]			Operations case tracker		"412 unresolved payment exception cases"



**Intended Workflow or Task**

Trigger: End-of-day operations close

Integration: Prompt creates draft summary for management circulation

Timing: Runs after daily figures are finalised

Next step: Operations manager reviews and sends report



Day-end data finalised → \[P07 RUNS] → Draft management update created

&#x20;                                     → Manager review

&#x20;                                     → Report circulated



**Problem Being Solved**



Operations teams spend time manually converting dashboards into management-ready summaries. This delays reporting and creates inconsistent reporting style.





**Automation Potential**



**Level:** High



**Dimension			Assessment**

Repetitiveness			High — daily summaries follow standard pattern

Data availability		High — data already exists in dashboards

Human judgment needed		Medium — managers verify business significance

Integration possibility		Strong — can fit reporting workflow

Estimated time saving		\~70% on report drafting



**Human-in-the-loop role:** Operations manager checks for accuracy and tone before circulation.





**Risks and Limitations**

**Risk				Level	Mitigation**

Minor issue over-emphasised	Medium	Manager reviews before sending

Serious issue underplayed	High	Include incident log and pending case context

Output too generic		Medium	Add business context and required structure

Data errors flow into summary	High	Validate source data before prompt run



**Overall risk rating:** MEDIUM — suitable for draft reporting with manager review.





**Version History**

v1.0 — Initial draft



Date: 20 March 2025

Prompt: Summarise today’s banking operations data.

Observed effect: Too close to raw data and not management-focused.

Lesson learned: Senior audiences need interpretation, not repetition.



v1.1 — Added issue and status structure



Date: 22 March 2025

Change: Added key issues and overall status sections.

Observed effect: More useful for leadership reporting.

Lesson learned: Output structure matters for executive readability.



v1.2 — Added non-technical management framing



Date: 25 March 2025

Change: Added business-language instruction and concise word cap.

Observed effect: Faster approval and clearer reporting.

Lesson learned: Audience-specific wording improves quality.

