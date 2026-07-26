# PRD: Momentum Mode

**Author:** Ridima Sinha

- Download pdf here : https://assets.nextleap.app/submissions/NL_momentum_mode1-ab0732aa-f2d2-4730-88d4-bd44d7e57890.pdf
- Working Prototype : https://momentum-memory-mode.lovable.app/matches

## Problem Statement
Conversations on Hinge frequently stall after 2-3 exchanges — only ~14% of matches convert to a first date, and 44% of users cite lack of responsiveness as a top dating challenge. The gap isn't lack of attraction; it's lack of guidance on when/how to move from chat to a real-world meet.

## Goals
- Increase the % of conversations that convert to a real-life meet within 7 days
- Reduce anxiety around "making the ask" (70% of users report feeling unsure how to initiate)
- Preserve Hinge's "designed to be deleted" brand promise by improving actual relationship outcomes, not just engagement

## Non-Goals
- Not attempting to increase raw match volume or swipe engagement
- Not replacing existing safety/verification systems — extends them

## User Personas
- **Efficient Dater** — time-conscious, wants a low-friction, structured path to a confirmed date
- **Fatigued Dater** — burned out from repetitive conversations, wants lower-effort ways to signal genuine interest

## User Stories
- As a user who's had a good early exchange, I want a natural nudge toward planning a meet so I don't have to take the social risk of asking first.
- As a user, I want a mutual, opt-in signal of interest (Compatibility Pulse) so I know it's not one-sided before suggesting a date.
- As a user, I want safety tools (verification tiers, live location share, SOS) integrated into the meet-planning flow so offline meetups feel safer.

## Functional Requirements
| ID | Requirement | Priority |
|---|---|---|
| FR1 | Detect momentum via message frequency/tone after 3+ exchanges | Must |
| FR2 | Trigger contextual Moment-Based Nudges | Must |
| FR3 | Mutual opt-in Compatibility Pulse (Lilac → Silver → Gold) | Must |
| FR4 | Integrated Meet Planner (location + time + consent) | Must |
| FR5 | Tiered safety verification badges | Should |
| FR6 | Live location share + SOS integration for planned meets | Should |
| FR7 | Post-meet Memory Reel | Could |

## Success Metrics
- **North Star Metric:** % of conversations transitioning from chat to meet within 7 days
- Leading: feature activation rate, "Plan a Meet" tap rate, % chats reaching Gold
- Lagging: 7/30-day retention, premium conversion, NPS, post-meet feedback rate

## Risks / Open Questions
- Nudges/gamification could feel manipulative if not carefully designed — needs UX guardrails
- RICE scoring assumptions (impact=9, confidence=0.9) were self-estimated, not validated against Hinge's real usage data — would need actual funnel data to confirm before build
