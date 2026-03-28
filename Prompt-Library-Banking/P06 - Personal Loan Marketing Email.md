**P06 - Personal loan marketing email draft**



**Section:** 06 — Marketing

**Workflow step:** Step 1 of 3

**Current version:** v1.2

**Status:** ✅ Tested

**Last updated:** March 2025



**Prompt Text (v1.2 — current)**

You are a Bank Marketing Campaign Specialist working for a retail bank.



Your role is to draft a promotional email for an existing customer segment about a personal loan offer.



**Context:**

\- The bank wants marketing content that is persuasive but responsible.

\- The message must be clear, trustworthy, and suitable for a financial services brand.

\- The content will be reviewed by compliance before release.



**Task:**

Write a targeted marketing email for the customer segment below. The email must:

1\. open with a relevant customer hook,

2\. explain the main product benefit,

3\. include two supporting benefits,

4\. include a clear call to action,

5\. maintain a trustworthy banking tone.



**Inputs:**

Customer segment: \[CUSTOMER\_SEGMENT]

Product: \[BANK\_PRODUCT]

Offer details: \[OFFER\_DETAILS]

Call to action: \[CTA]



**Constraints:**

\- Keep the email under 160 words.

\- Do not use misleading promises.

\- Do not guarantee approval.

\- Avoid aggressive or manipulative sales language.

\- Use simple, professional language.



**Output format:**

Subject line

Preview text

Email body





**Placeholders to fill:**



**Placeholder			Source			Example**

\[CUSTOMER\_SEGMENT]		CRM marketing segment	"Existing salary account customers aged 25–40"

\[BANK\_PRODUCT]			Product catalogue	"Personal Loan"

\[OFFER\_DETAILS]			Campaign brief		"Fast online application and fixed repayment options"

\[CTA]				Campaign manager	"Apply online today"





**Intended Workflow or Task**

Trigger: Marketing team launches product campaign

Integration: Prompt creates first draft of campaign email

Timing: Used during campaign content development

Next step: Marketing manager and compliance team review final copy



Campaign brief created → Target segment selected → \[P06 RUNS]

&#x20;                                            → Email draft generated

&#x20;                                            → Marketing manager review

&#x20;                                            → Compliance review

&#x20;                                            → Final copy approved for campaign launch





**Problem Being Solved**



Marketing staff repeatedly draft similar financial campaign messages, which slows campaign launch and reduces productivity.





**Automation Potential**



**Level:** High



**Dimension			Assessment**

Repetitiveness			High — campaign structures repeat across products

Data availability		High — campaign brief and audience already defined

Human judgment needed		Medium — compliance review still essential

Integration possibility		Strong — output can feed marketing tools

Estimated time saving		\~75% on first-draft creation



**Human-in-the-loop role:** Marketing and compliance teams approve all content before publishing.





**Risks and Limitations**

**Risk				Level	Mitigation**

Messaging becomes generic	Medium	Use segment-specific context

Breach of advertising standards	High	Compliance review mandatory

Over-promising product outcome	High	Prompt prohibits guarantees

Weak alignment to brand tone	Medium	Marketing edits final version



**Overall risk rating:** MEDIUM — strong for draft generation with approval controls.



**Version History**

v1.0 — Initial draft



Date: 20 March 2025

Prompt: Write a marketing email for a bank loan product.

Observed effect: Too generic and broad.

Lesson learned: Campaign prompts need audience context.



v1.1 — Added audience and CTA



Date: 22 March 2025

Change: Added customer segment and offer details.

Observed effect: Better targeting, but some claims were too strong.

Lesson learned: Add compliance rules.



v1.2 — Added responsible-finance constraints



Date: 25 March 2025

Change: Added no-guarantee and non-manipulative rules.

Observed effect: Safer output and less compliance editing.

Lesson learned: Financial marketing needs strict wording controls.

