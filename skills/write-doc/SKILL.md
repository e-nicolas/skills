---
name: write-doc
description: Transform product memos, PRDs, discovery notes, tickets, raw requirements, Notion content, or free-form input into a pragmatic document, such as an RFC (technical memo) or a PRD (product requirements). Use when asked to create, draft, convert, improve, or review an RFC, technical memo, PRD or another document type registered in this skill.
argument-hint: "[rfc|prd] [lite|medium|full]"
---

# Write Doc

Build the smallest document that makes the decision understandable,
reviewable and safe.

Use the user's requested language for the interview and document, including headings and labels. Default to Brazilian Portuguese (pt-BR).

## Intensity

Intensity controls evidence, review and artifact depth.

| Level | What changes |
|-------|------------|
| **lite (Default)** | produce the minimum decision-complete artifact. Expand only for material gaps. |
| **medium** | validate material claims, compare viable alternatives and examine relevant risks. |
| **full** | seek counter-evidence, failure modes, operational consequences and independent critique. |

Each level sets the scope of the interview, the template, the writing and the verification:

| | lite | medium | full |
|---|---|---|---|
| **Interview tree** | the problem, the decision asked and the scope. Details of the solution follow your recommended answer and are registered as assumptions. | every decision behind the template sections that apply. | the whole tree, plus questions that seek counter-evidence. |
| **Interview ends when** | all core sections can be written from the available input and explicitly marked assumptions. | the frontier is empty for the sections that apply. | the frontier is empty. |
| **Template** | core sections; a conditional section only when its trigger is evident. | core sections and every conditional section whose trigger applies; always "Alternatives and trade-offs". | same as medium; always the sections the document type lists for full. |
| **Writing** | a few lines per section. | a paragraph or a table per section, with the evidence beside each claim. | same as medium, plus the counter-evidence found and what it changed. |
| **Verification** | rely on the input and session context without active lookup. Mark unverified claims as hypotheses. | check material claims against code, data or documentation. | seek counter-evidence and get an independent critique from a sub-agent. |

If sub-agents are unavailable, perform permitted lookups directly and replace independent critique with an explicitly labeled self-review.

## Validate claims (Pragmatic)

Treat the user's terms, conclusions, and claims as hypotheses; restate the problem in neutral, testable terms.
Build responses based on explicit evidence, code, documentation, data, or logic; call out assumptions, uncertainties, and pending validations.

## Document types

Each type is a template registered here. **rfc** is the default.

| Type | Template | Interview focus | Always in full |
|------|----------|-----------------|----------------|
| **rfc** | `assets/templates/rfc.md` | solution, technical risk and the decision the reviewers take. | the worst plausible failure and "Rollout and rollback". |
| **prd** | `assets/templates/prd.md` | problem, evidence, expected result and scope. Questions about how to build it are registered in "Questions for the RFC". | the riskiest assumption with its test, in "Validation plan". |

The template is the guide of the session: the text inside each section says what the section answers, so it is also what you ask the user. The comment above a conditional section is its trigger, but **the chosen intensity overrides template triggers**.

## Methodology

**For review-only requests, skip the interview and leave the document unchanged. Apply the chosen intensity, template and Pragmatic rules. Report findings by severity with suggested fixes, then stop.**

1. Follow `references/interview-me.md`, but **the chosen intensity overrides Grilling on what to ask, what to verify and when to stop**. Before the first round, mark as settled what the input already decides, including existing documents.
2. **Save the draft throughout the interview. Grilling's confirmation requirement applies only to finalization.** Use the document type's template, recording each decision at the user-provided path or `<type>-<slug>.md` in the working directory.
3. Draft and update the document following `references/write.md`. Preserve decisions, constraints, exclusions and uncertainty.

The document is done when the user confirms the shared understanding, every core section is filled and each conditional section is either filled or removed.
