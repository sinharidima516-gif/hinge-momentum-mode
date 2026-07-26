# PRD: Momentum Mode

**Author:** Ridima Sinha
**Status:** Draft
**Last updated:** _(fill in)_

## Problem Statement
_(1-2 sentences — restate from README in PRD form)_

## Goals
- _(e.g. Increase reply rate within 48h of stalled conversation)_
- _(e.g. Reduce post-match churn without feeling intrusive)_

## Non-Goals
- _(What this feature explicitly does NOT try to solve)_

## User Personas
- _(e.g. "Active but shy" — matches often, replies rarely without a prompt)_

## User Stories
- As a user whose conversation has stalled, I want a low-effort way to re-engage so that I don't lose the connection.
- As a user, I want icebreaker suggestions relevant to my match's profile so that they don't feel generic or spammy.

## Functional Requirements
| ID | Requirement | Priority |
|---|---|---|
| FR1 | Detect stalled conversations (no reply in 24-48h) | Must |
| FR2 | Generate contextual icebreaker based on shared interests | Must |
| FR3 | Allow user to dismiss/mute nudges | Must |
| FR4 | Rate-limit nudges to avoid spam perception | Should |

## Acceptance Criteria
- _(Given/When/Then format for each FR above)_

## Success Metrics
- Reply rate within 48h of nudge: target +X%
- Opt-out/mute rate: target <X% (guardrail metric)

## Risks / Open Questions
- Risk of nudges feeling intrusive or artificial
- Need to define "stalled" threshold via data, not guesswork
