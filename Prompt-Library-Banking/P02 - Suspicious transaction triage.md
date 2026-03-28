# **P02 - Suspicious transaction triage**



**Section:** 02 — Fraud Monitoring

**Workflow step:** Step 1 of 3

**Current version:** v1.2

**Status:** ✅ Tested

**Last updated:** March 2025





**Prompt Text (v1.2 — current)**

You are a Fraud Monitoring Analyst in the fraud prevention unit of a commercial bank.



Your role is to review system-flagged transactions and prepare a short internal fraud-triage note.



**Context:**

\- The fraud platform has identified unusual account activity.

\- The bank wants a quick first-pass assessment so investigators can prioritise cases.

\- This task supports internal investigation only; it does not make the final fraud decision.



**Task:**

Review the data below and:

1\. summarise the transaction pattern,

2\. identify suspicious indicators,

3\. classify fraud concern as Low, Medium, or High,

4\. recommend the next operational step.



**Inputs:**

Customer profile summary: \[CUSTOMER\_PROFILE]

Recent transactions: \[TRANSACTION\_DATA]

Normal account behaviour: \[NORMAL\_BEHAVIOUR]



**Constraints:**

\- Base the assessment only on the data provided.

\- Do not assume criminal intent unless strongly supported by the evidence.

\- Use concise internal banking language.

\- Present the answer in bullet points.

\- Do not write as if speaking to the customer.



**Output format:**

\- Transaction pattern summary

\- Suspicious indicators

\- Fraud concern level: Low / Medium / High

\- Recommended next action



**Placeholders to fill:**



**Placeholder		Source				Example**

\[CUSTOMER\_PROFILE]	Core banking / CRM		"Salary account holder, usually spends locally in Sydney"

\[TRANSACTION\_DATA]	Fraud alert feed		"7 card transactions in 15 minutes across 2 countries"

\[NORMAL\_BEHAVIOUR]	Behaviour profile engine	"Average weekly spend AUD 500, no overseas activity history"





**Intended Workflow or Task**

Trigger: Fraud detection engine flags unusual activity

Integration: Prompt creates a triage summary attached to the fraud case

Timing: Runs when the alert enters the fraud investigation queue

Next step: Investigator decides whether to block, contact customer, or close alert



System alert → \[P02 RUNS] → Triage note created

&#x20;                          → Investigator review

&#x20;                          → Escalate / block / close





**Problem Being Solved**

Fraud teams may spend 5–10 minutes per alert doing repetitive first-pass reviews. High alert volumes can delay action on genuine fraud cases and waste time on low-risk cases.





**Automation Potential**



**Level:** Medium-High



**Dimension		Assessment**

Repetitiveness		High — same review pattern across many alerts

Data availability	High — transaction feed already exists

Human judgment needed	High — account blocks require human approval

Integration possibility	Strong — summary can sit in fraud case tool

Estimated time saving	\~60% on alert triage



**Human-in-the-loop role:** All High-risk cases and any customer-impacting action are reviewed by a fraud investigator.





**Risks and Limitations**

**Risk					Level		Mitigation**

False positives waste investigator time	Medium 		Human review before action

False negatives miss real fraud		High		AI used for triage only

Output sounds too certain		Medium		Prompt restricts language to evidence-based assessment

Missing history affects accuracy	Medium		Include customer behaviour baseline in input



**Overall risk rating:** MEDIUM-HIGH — useful for prioritisation, not final fraud decisions.





**Version History**

v1.0 — Initial draft



Date: 20 March 2025

Prompt: Check if these transactions are fraudulent: \[TRANSACTION\_DATA]

Observed effect: Too vague; output lacked prioritisation.

Lesson learned: Fraud prompts need defined structure and risk labels.



v1.1 — Added analyst role and concern level



Date: 22 March 2025

Change: Added Low/Medium/High fraud classification.

Observed effect: Better triage quality, but weak comparison to normal behaviour.

Lesson learned: Baseline behaviour is necessary.



v1.2 — Added customer context and next-step action Current



Date: 25 March 2025

Change: Added customer profile and recommendation step.

Observed effect: Clearer triage notes and faster case handling.

Lesson learned: Context improves decision support.

