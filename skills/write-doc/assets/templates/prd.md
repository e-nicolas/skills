# <problem to solve or desired outcome>

| Field | Value |
| --- | --- |
| Status | Draft / In review / Accepted / Rejected / In development / Launched / Superseded |
| Owner | <one person> |
| Date | <YYYY-MM-DD> |
| Reviewers and decision-makers | <required people or roles> |
| References | <discovery notes, interviews, data, tickets, or a previous RFC or PRD> |

## Summary and requested decision

<In up to five lines, explain the problem, who faces it, the proposal, why now, and what reviewers should decide (approve, adjust scope, or decline).>

## Problem and evidence

<Describe a concrete situation where a user gets stuck today. Identify the user, their goal, what happens, and what it costs. Beside each claim, cite the source (interview, data, ticket, or test) and how many customers or cases it covers. Separate facts from hypotheses.>

## Proposal and scope

<Describe what users will be able to do in terms of behavior they can observe. Estimate how much time and staffing the problem warrants. Explain what readers might expect in scope that will wait until later and why.>

## Expected outcome

<Before delivery, define the primary metric, baseline, target, and time window. Identify a guardrail metric and how much variation is acceptable. Distinguish observed values (with sources), proposed targets (with who confirms them), and missing data (to be measured).>

## Risks and assumptions

<Identify assumptions that could invalidate the proposal. Do customers want it (value)? Can they use it (usability)? Can we build it (technical feasibility)? Can the business sustain it (cost, legal, operations, sales)? For each, give existing evidence or a planned test. If the risk is low, explain in one sentence why reversing course is inexpensive.>

<!-- Include only if there are two plausible options, an objection, or a precedent. Keeping things as they are is an option. -->
## Alternatives and trade-offs

| Option | Benefits | Costs and risks | Decision rationale |
| --- | --- | --- | --- |
| <chosen option> | <...> | <...> | <...> |
| <alternative or status quo> | <...> | <...> | <...> |

<!-- Include only if there are multiple user profiles or the document will become a plan, RFC, or tickets. -->
## User stories

<Number stories in priority order. Each story delivers value and can be demonstrated independently.>

1. As a <user profile>, I want <action> so that <outcome>.

<!-- Include only if the document will serve as the basis for an RFC, tickets, or delivery acceptance. -->
## Requirements and acceptance criteria

<Use one behavior per row, with a stable ID and the story it supports, if any. Describe how to verify it using Given <situation>, When <action>, Then <outcome>. Include edge cases and failures that change the behavior.>

| ID | Requirement | Story | Acceptance criterion |
| --- | --- | --- | --- |
| R1 | <the system must ...> | <number or —> | <given ..., when ..., then ...> |

<!-- Include only if a rule outside the team constrains the solution, such as a legal, privacy, compliance, accessibility, performance, platform, or contractual requirement. -->
## Product constraints

<State each constraint as a verifiable condition, with its source and approver.>

<!-- Include only for a new product, a large investment, or a disputed priority. -->
## Opportunity size

<Estimate how many customers face the problem, the value of solving it (revenue, retention, avoided cost), and the cost of waiting one quarter. Base the calculation on this proposal and cite a source for each number.>

<!-- Include only if the riskiest assumption remains untested. -->
## Validation plan

<Describe the smallest test that could confirm or disprove the assumption. Specify what to do, with whom, which result means proceed, and which means stop.>

<!-- Include only if feasibility or technical design affects the decision. -->
## Questions for the RFC

<Phrase each item as a question and identify the requirement or behavior that prompted it. Leave the answer and solution design to the RFC.>

- <question> — Requirement: <ID or behavior> · RFC: <link when available>

<!-- Include only if other teams need to act (support, sales, marketing, legal, operations) or a date has been promised. -->
## Launch and dependencies

| Stage | Owner | Dependency | Exit criteria |
| --- | --- | --- | --- |
| <stage> | <owner> | <dependency or none> | <evidence> |

<!-- Include only if uncertainty blocks a decision or execution. -->
## Open questions

- <question> — Owner: <person> · Due: <date> · Blocks: decision / delivery

<!-- Add when the review concludes. The accepted document becomes the canonical record. -->
## Decision

<Record who accepted or rejected the proposal on YYYY-MM-DD, the decisive reason, and any conditions.>

<!-- Add only after a material change to the decision or scope. Record the change explicitly. -->
## Change history

- <YYYY-MM-DD> — <change, reason, and author>
