# **P01 - Complaint response draft**



**Section:** 01 — Retail Banking Customer Service

**Workflow step:** Step 2 of 3

**Current version:** v1.2

**Status: ✅** Tested

**Last updated:** March 2025



**Prompt Text (v1.2 — current)**

You are a Retail Banking Customer Service Resolution Officer working for a mid-sized commercial bank.



Your role is to draft a first-response email to a customer who has submitted a complaint.



**Context:**

\- The complaint may relate to delayed transfers, failed card payments, account access problems, incorrect fees, or poor branch service.

\- The purpose of this email is to acknowledge the issue, reassure the customer, and explain the next step in a professional banking tone.

\- This is a regulated customer communication, so the wording must be careful, factual, and respectful.



**Task:**

Using the complaint details below, write a response email that:

1\. acknowledges the customer’s concern,

2\. apologises for the inconvenience,

3\. summarises the issue in simple language,

4\. explains the next action the bank will take,

5\. gives the expected review timeframe,

6\. closes professionally.



**Inputs:**

Complaint details: \[COMPLAINT\_TEXT]

Customer name: \[CUSTOMER\_NAME]

Case reference: \[CASE\_ID]

Review timeframe: \[TIMEFRAME]



**Constraints:**

\- Keep the email between 140 and 190 words.

\- Do not admit legal liability.

\- Do not invent facts that are not in the complaint record.

\- Use plain English suitable for a general banking customer.

\- Maintain a calm, empathetic, and professional tone.



**Output format:**

Subject line

Email body



**Placeholders to fill:**

Placeholder		Source				Example

\[COMPLAINT\_TEXT]	CRM complaint record		"My debit card was charged twice at an ATM and I still have not received a reversal."

\[CUSTOMER\_NAME]		Customer profile		"A. Khan"

\[CASE\_ID]		Complaint management system	"CMP-20481"

\[TIMEFRAME]		Service standard		"within 3 business days"



**Intended Workflow or Task**

Trigger: Complaint logged through branch, call centre, website, or banking app

Integration: Prompt generates a first-draft customer reply for staff review

Timing: Runs immediately after complaint classification

Next step: Service officer checks accuracy and sends the approved response



Complaint logged → \[P01 RUNS] → Draft response created

&#x20;                              → Staff review

&#x20;                              → Approved email sent to customer



**Problem Being Solved**



Customer service staff often spend 8–12 minutes per complaint drafting first-response emails manually.



At high complaint volumes, this creates delays, inconsistent tone, and slower acknowledgement times, which can reduce customer trust and increase follow-up contacts.





**Automation Potential**



**Level:** High



**Dimension		Assessment**

Repetitiveness		High — complaint acknowledgements follow a repeatable structure

Data availability	High — complaint text and customer details already exist in CRM

Human judgment needed	Medium — sensitive complaints still need manual review

Integration possibility	Strong — can plug into CRM workflow as a draft-generation step

Estimated time saving	\~70% reduction in drafting time



**Human-in-the-loop role:** Every message is reviewed before sending. Legal, fraud, and hardship complaints are escalated.





**Risks and Limitations**



**Risk					Level		Mitigation**

Response sounds generic or robotic	Medium		Add role, tone, and context constraints

AI implies liability or compensation	High		Explicit instruction not to admit liability

Missing details lead to vague response	Medium		Staff must verify before sending

Sensitive issue handled poorly	High	Escalate 	high-risk complaints to specialist staff



**Overall risk rating:** MEDIUM — appropriate for assisted drafting, not full autonomous sending.



**Version History**

v1.0 — Initial draft



Date: 20 March 2025

Prompt: Write a reply to this customer complaint: \[COMPLAINT\_TEXT]

Observed effect: Output was too generic and lacked clear process steps.

Lesson learned: Complaint prompts need stronger role and workflow context.



v1.1 — Added role, tone, and timeline



Date: 22 March 2025

Change: Added customer-service role and response structure.

Observed effect: Better tone, but some outputs were too long.

Lesson learned: Add word limit and compliance constraints.



v1.2 — Added compliance and output structure Current



Date: 25 March 2025

Change: Added no-liability rule, fixed output format, and word range.

Observed effect: Drafts became shorter, safer, and easier to approve.

Lesson learned: Clear constraints improve consistency.

