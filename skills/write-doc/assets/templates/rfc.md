# <proposed decision or change>

| Field | Value |
| --- | --- |
| Status | Draft / In review / Accepted / Rejected / Implemented / Superseded |
| Owner | <one person> |
| Date | <YYYY-MM-DD> |
| Reviewers and decision-makers | <required people or roles> |
| References | <ticket, PR, data, or previous RFC> |

## Summary and requested decision

<In up to five lines, explain what changes, why now, and what decision reviewers need to make.>

## Context

<Describe the observable problem, available evidence, affected people and systems, and actual constraints. Separate facts from hypotheses.>

## Proposal

<Describe the chosen solution, expected behavior, and scope. State what falls outside the scope when that prevents ambiguity.>

## Impact and risks

<Identify the main benefit, side effects, and worst plausible failure. If the risk is low, explain in one sentence why the change is easy to reverse.>

## Validation

<Describe the test, metric, acceptance check, or observation that will show whether the change worked. Name the person responsible for follow-up if different from the author.>

<!-- Include only if there are two plausible options, an objection, or a precedent. -->
## Alternatives and trade-offs

| Option | Benefits | Costs and risks | Decision rationale |
| --- | --- | --- | --- |
| <chosen option> | <...> | <...> | <...> |
| <alternative> | <...> | <...> | <...> |

<!-- Include only if a contract or compatibility changes. -->
## Contracts and compatibility

<Describe the current and proposed contracts, affected consumers, versioning and deprecation strategy, and compatibility during the transition.>

<!-- Include only if persistent data, a backfill, or a risk of data loss or corruption is involved. -->
## Data migration

<Describe the transformation, sequence, integrity checks, recovery plan, and how to handle coexisting versions.>

<!-- Include only if security, privacy, or compliance is affected. -->
## Security, privacy, and compliance

<Identify changes to threats and trust boundaries, permissions, data collected or retained, controls, and required approvals.>

<!-- Include only if operations or capacity could be affected. -->
## Operations, observability, and capacity

<List health indicators, alerts, expected limits, cost, runbook, and the person or team responsible for operations.>

<!-- Include only if the impact is significant or reversal is nontrivial. -->
## Rollout and rollback

<Describe rollout stages, criteria for proceeding or stopping, how to disable or revert the change, and estimated recovery time.>

<!-- Include only if coordination across stages, teams, or third parties is needed. -->
## Delivery and dependencies

| Stage | Owner | Dependency | Exit criteria |
| --- | --- | --- | --- |
| <stage> | <owner> | <dependency or none> | <evidence> |

<!-- Include only if success depends on a hypothesis or a quantitative outcome. -->
## Metrics and experiment

<Specify the primary metric, baseline, target, time window, guardrails, and the decision to make once results are in.>

<!-- Include only if uncertainty blocks a decision or execution. -->
## Open questions

- <question> — Owner: <person> · Due: <date> · Blocks: decision / implementation

<!-- Add when the review concludes. The accepted document becomes the canonical record. -->
## Decision

<Record who accepted or rejected the proposal on YYYY-MM-DD, the decisive reason, and any conditions.>

<!-- Add only after a material change to the decision or scope. Record the change explicitly. -->
## Change history

- <YYYY-MM-DD> — <change, reason, and author>
