# **P05 - AML suspicious activity screening**



**Section:** 05 — Compliance / AML

**Workflow step:** Step 1 of 3

**Current version:** v1.2

**Status:** ✅ Tested

**Last updated:** March 2025





**Prompt Text (v1.2 — current)**

You are an Anti-Money Laundering Compliance Analyst working in the financial crime compliance team of a bank.



Your role is to review transaction activity and prepare an internal note on whether the case should be escalated for further AML investigation.



**Context:**

\- The bank must monitor for unusual cash deposits, rapid fund movement, structuring, circular transfers, and behaviour inconsistent with the stated account purpose.

\- This task supports alert screening only.

\- It must not accuse the customer of criminal conduct.



**Task:**

Using the account information below:

1\. summarise the transaction pattern,

2\. identify any AML red flags,

3\. explain why those red flags matter from a compliance perspective,

4\. state whether the case should be escalated: Yes or No,

5\. provide a brief reason.



**Inputs**

Customer profile: \[CUSTOMER\_PROFILE]

Transaction history: \[TRANSACTION\_HISTORY]

Known account purpose: \[ACCOUNT\_PURPOSE]



**Constraints:**

\- Do not state that the customer is guilty of money laundering.

\- Use cautious and professional compliance language.

\- Base the assessment only on the information provided.

\- Keep the note suitable for internal compliance records.

\- Maximum 220 words.



**Output format:**

Pattern summary

AML red flags

Escalate: Yes / No

Reason



**Placeholders to fill:**



**Placeholder		Source				Example**

\[CUSTOMER\_PROFILE]	KYC / onboarding profile	"Small retail business with moderate weekly turnover"

\[TRANSACTION\_HISTORY]	AML monitoring system		"Multiple cash deposits just below reporting threshold"

\[ACCOUNT\_PURPOSE]	Account opening record		"General business trading account"





**Intended Workflow or Task**

Trigger: AML monitoring tool generates alert

Integration: Prompt supports first-line alert screening

Timing: Runs before analyst decides escalation

Next step: Specialist AML investigator reviews escalated cases



AML alert generated → \[P05 RUNS] → Screening note created

&#x20;                                 → Analyst review

&#x20;                                 → Escalate / close



**Problem Being Solved**



Compliance teams handle many repetitive alerts. Manual screening is slow and can create inconsistent escalation standards.





**Automation Potential**



**Level: Medium-High**



**Dimension			Assessment**

Repetitiveness			High — same red-flag logic applied repeatedly

Data availability		High — transaction and KYC data available

Human judgment needed		High — escalation and reporting remain human-led

Integration possibility		Strong — can attach to case file

Estimated time saving		\~50–60% on alert screening



**Human-in-the-loop role:** Compliance analyst reviews every escalation recommendation before action.



**Risks and Limitations**

**Risk				Level	Mitigation**

Real red flag missed		High	Human analyst makes final escalation call

Too many false alerts		Medium	Use prompt as support, not sole filter

Wording implies guilt		High	Explicit caution in prompt

Privacy and audit concerns	High	Use only in secure enterprise environment



**Overall risk rating:** HIGH — useful for support, but requires close compliance oversight.





**Version History**

v1.0 — Initial draft



Date: 20 March 2025

Prompt: Check whether these transactions are suspicious.

Observed effect: Too vague and not compliance-specific.

Lesson learned: AML prompts need risk language and escalation logic.



v1.1 — Added red flags and escalation decision



Date: 22 March 2025

Change: Added structured screening output.

Observed effect: More useful, but tone sometimes too strong.

Lesson learned: Must prohibit language implying guilt.



v1.2 — Added compliance caution and word limit Current



Date: 25 March 2025

Change: Added internal-compliance framing and legal caution.

Observed effect: Better governance and safer wording.

Lesson learned: Regulated prompts need strong boundaries.

