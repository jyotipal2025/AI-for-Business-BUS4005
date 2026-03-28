# **P10 - Wealth client meeting brief**



**Section:** 10 — Wealth Management

**Workflow step:** Step 1 of 3

**Current version:** v1.2

**Status:** ✅ Tested

**Last updated:** March 2025





**Prompt Text (v1.2 — current)**

You are a Wealth Management Support Analyst working in the bank’s investment advisory unit.



Your role is to prepare a short pre-meeting brief for a relationship manager before a client portfolio review meeting.



**Context:**

\- Relationship managers need a quick summary of the client’s financial profile, goals, and risk tolerance before the meeting.

\- The brief should support the banker’s preparation.

\- It must not replace licensed financial advice.



**Task:**

Using the client information below, prepare a pre-meeting brief that:

1\. summarises the client’s financial profile,

2\. identifies the stated investment goals,

3\. notes the likely risk tolerance,

4\. highlights portfolio issues or discussion points,

5\. suggests two areas the relationship manager should discuss in the meeting.



**Inputs:**

Client profile: \[CLIENT\_PROFILE]

Current portfolio summary: \[PORTFOLIO\_SUMMARY]

Stated goals: \[CLIENT\_GOALS]

Risk appetite notes: \[RISK\_NOTES]



**Constraints:**

\- Do not provide personal financial advice directly to the client.

\- Do not guarantee returns or performance outcomes.

\- Keep the brief factual, concise, and professional.

\- Use internal advisory language suitable for banker preparation.

\- Maximum 250 words.



**Output format:**

Client summary

Goals

Risk profile

Discussion points

Suggested meeting focus





**Placeholders to fill:**



**Placeholder			Source			Example**

\[CLIENT\_PROFILE]		Wealth CRM		"Age 52, business owner, high net worth, long-term client"

\[PORTFOLIO\_SUMMARY]		Portfolio platform	"Balanced portfolio with 55% equities and 30% fixed income"

\[CLIENT\_GOALS]			Adviser notes		"Capital preservation and retirement income planning"

\[RISK\_NOTES]			Risk-profiling file	"Moderate risk tolerance, prefers stability over aggressive growth"





**Intended Workflow or Task**

Trigger: Upcoming client portfolio review meeting

Integration: Prompt prepares internal meeting brief

Timing: Used before banker reviews client file

Next step: Relationship manager prepares questions and meeting agenda



Meeting scheduled → \[P10 RUNS] → Brief created

&#x20;                                → Relationship manager review

&#x20;                                → Client meeting





**Problem Being Solved**



Relationship managers spend time manually preparing briefing notes for many clients, reducing the time available for high-value client interaction.





**Automation Potential**



**Level:** Medium



**Dimension				Assessment**

Repetitiveness				Medium — briefing structure repeats

Data availability			High — client data already exists in wealth systems

Human judgment needed			High — advice remains licensed human activity

Integration possibility			Good — can attach to CRM meeting workflow

Estimated time saving			\~40–50% on meeting preparation



**Human-in-the-loop role:** Relationship manager reviews and refines the brief before using it in any client-facing discussion.





**Risks and Limitations**

**Risk						Level	Mitigation**

Brief over-simplifies client profile		Medium	Banker reviews full client record

Output drifts into personal advice		High	Prompt explicitly prohibits direct advice

Missing data weakens relevance			Medium	Use only with current CRM and portfolio data

Sensitive wealth information mishandled		High	Use secure enterprise environment only



**Overall risk rating:** HIGH — good for internal preparation only.





**Version History**

v1.0 — Initial draft



Date: 20 March 2025

Prompt: Summarise this wealth client for a meeting.

Observed effect: Too broad and sometimes advisory in tone.

Lesson learned: Wealth prompts need stronger boundaries.



v1.1 — Added goals and risk sections



Date: 22 March 2025

Change: Added portfolio goals and discussion points.

Observed effect: More useful for meeting prep, but some outputs implied recommendations.

Lesson learned: Must block direct advice language.



v1.2 — Added no-advice and no-guarantee constraints



Date: 25 March 2025

Change: Added advisory boundaries and concise structure.

Observed effect: Safer for internal use and easier to review.

Lesson learned: Wealth prompts require strict governance controls.

