**P08 - IT helpdesk troubleshooting guide**



**Section:** 08 — Internal IT Support

**Workflow step:** Step 1 of 3

**Current version:** v1.2

**Status:** ✅ Tested

**Last updated:** March 2025





**Prompt Text (v1.2 — current)**

You are an Internal IT Helpdesk Support Analyst for a bank.



Your role is to prepare a first-response troubleshooting guide for staff who report common system issues.



**Context:**

\- Employees may report password lockouts, VPN failures, email sync problems, printer issues, or internal system login errors.

\- The bank wants faster first-response support for routine tickets.

\- The guidance must be simple enough for non-technical staff to follow.



**Task:**

Based on the support ticket below:

1\. identify the likely issue,

2\. provide step-by-step troubleshooting actions,

3\. explain when the case should be escalated,

4\. write in a way that a non-technical employee can follow.



**Inputs:**

Ticket description: \[ISSUE\_DESCRIPTION]

System affected: \[SYSTEM\_NAME]

User location: \[LOCATION]



**Constraints:**

\- Use numbered troubleshooting steps.

\- Keep the guidance practical and simple.

\- Do not recommend actions that bypass security controls.

\- Include an escalation point if the issue remains unresolved.

\- Maintain a professional and supportive tone.



**Output format:**

Likely issue

Troubleshooting steps

Escalation condition



**Placeholders to fill:**



**Placeholder		Source			Example**

\[ISSUE\_DESCRIPTION]	Helpdesk ticket		"User cannot log into branch teller system after password reset"

\[SYSTEM\_NAME]		IT service catalogue	"Branch Teller Portal"

\[LOCATION]		User directory		"Dandenong branch"





**Intended Workflow or Task**

Trigger: Routine IT support ticket submitted

Integration: Prompt drafts first-response troubleshooting guidance

Timing: Runs before ticket is assigned for detailed technical review

Next step: User follows steps or case escalates to specialist support





IT support ticket submitted → \[P08 RUNS] → Troubleshooting guide generated

&#x20;                                         → User attempts recommended steps

&#x20;                                         → Issue resolved / unresolved

&#x20;                                         → If unresolved, escalate to specialist support





**Problem Being Solved**



IT helpdesk teams spend too much time answering repetitive support requests, reducing availability for complex technical issues.





**Automation Potential**



Level: High



**Dimension			Assessment**

Repetitiveness			Very high — many tickets involve common issues

Data availability		High — issue description available in ticket

Human judgment needed		Medium — security-sensitive issues still need escalation

Integration possibility		Strong — can embed in ticketing workflow

Estimated time saving		\~80% on common first-response tickets



**Human-in-the-loop role:** Specialist IT staff review complex, system-critical, or security-related tickets.





**Risks and Limitations**

**Risk					Level	Mitigation**

Steps do not resolve issue		Medium	Include clear escalation trigger

Advice conflicts with security policy	High	Explicitly prohibit bypassing security controls

Over-simplifies complex issue		Medium	Escalate unresolved cases quickly

Non-technical wording still unclear	Medium	Test with staff and refine wording



**Overall risk rating:** MEDIUM — good for routine tickets only.





**Version History**

v1.0 — Initial draft



Date: 20 March 2025

Prompt: Help solve this IT issue: \[ISSUE\_DESCRIPTION]

Observed effect: Too vague and inconsistent.

Lesson learned: Helpdesk prompts need structured steps.



v1.1 — Added numbered guidance and escalation



Date: 22 March 2025

Change: Added troubleshooting steps and escalation condition.

Observed effect: Better operational use, but some steps too technical.

Lesson learned: Prompt must target non-technical employees.



v1.2 — Added staff-friendly language and security rule

Date: 25 March 2025

Change: Added non-technical tone and security restriction.

Observed effect: Safer and clearer outputs.

Lesson learned: Internal support prompts need both usability and policy control.

