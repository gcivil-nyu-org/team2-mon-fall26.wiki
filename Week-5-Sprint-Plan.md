# Week 5 — Sprint Plan

**Connect NYC · Week 5 · E01 implementation sprint (October 13–19, 2026)**

[Week 4 Sprint Plan](Week-4-Sprint-Plan) · [High Level Design](High-Level-Design) · [Week 5 Retrospective](Week-5-Sprint-Retrospective) · [ZenHub Board](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board)

## 1. Sprint goals

**Sprint goal:** Implement and deploy the full E01 experience. Without signing in, a visitor can browse official NYC hotspot markers, search by location/address or landmark, filter by borough/neighborhood, provider or hotspot type, and open a profile showing official information, existing written reviews and average ratings with clear source labels.

**Next sprint goal:** Let people contribute. A visitor can sign up, log in and log out, and an administrator can sign in to the administrator area. A signed-in user can rate and review a hotspot, edit or delete their own rating or review, and upvote helpful reviews. A signed-out visitor who tries to contribute is asked to sign in first.

## 2. Sprint forecast and results

| Item | Owner | Points | Status |
| --- | --- | --- | --- |
| [US01 / #8 — Interactive map](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/8) | Boqing | 5 | Closed |
| [US02 / #9 — Location search](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/9) | Jiahao | 3 | Closed |
| [US03 / #10 — Borough/neighborhood filter](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/10) | Jiahao | 1 | Closed |
| [US04 / #11 — Provider filter](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/11) | Jiahao | 1 | Closed |
| [US05 / #12 — Hotspot type filter](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/12) | Jiahao | 1 | Closed |
| [US12 / #22 — Average rating](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/22) | Jiahao | 1 | Closed |
| [US31 / #41 — Hotspot profile and existing reviews](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/41) | Boqing | 2 | Closed |
| [#42 — Official data, field mapping and ERD](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/42) | Kavya, Suvan | 2 | Closed |
| [#43 — Acceptance checks and demo verification](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/43) | Xiao Qi | 3 | Closed |

- **Sprint forecast:** 19 points across 7 user stories and 2 support tasks.
- **Points closed:** 16 of 19 points. All 7 user stories (14 points) and the data task are closed; acceptance verification (#43, 3 points) remains open.

The profile also integrates [US18 / #28 — Official/community source labels](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/28), which is tracked under E04 and was delivered in PR #47.

Work was delivered in [PR #47](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/47) (foundation, map, profiles and source labels) and [PR #48](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/48) (search, filters and average-rating checks). 39 automated tests pass against MySQL.

## 3. Next sprint backlog

| Epic | Story | Points |
| --- | --- | --- |
| [E02 — Account Registration & Access](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/2) | [US06 / #16 — Sign up](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/16) | 5 |
| E02 | [US07 / #17 — Log in](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/17) | 2 |
| E02 | [US08 / #18 — Log out](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/18) | 1 |
| E02 | [US09 / #19 — Sign in for contributions](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/19) | 1 |
| E02 | [US10 / #20 — Administrator access](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/20) | 1 |
| [E03 — Rate & Review Hotspots](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/3) | [US11 / #21 — Rate and review a hotspot](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/21) | 5 |
| E03 | [US13 / #23 — Edit my own rating or review](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/23) | 2 |
| E03 | [US14 / #24 — Delete my own rating or review](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/24) | 1 |
| E03 | [US15 / #25 — Upvote helpful reviews](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/25) | 1 |

**Next sprint forecast:** 19 points across 9 stories.

*Arithmetic correction recorded October 26: the nine estimates already listed above sum to 19, not 18. No individual story estimate was changed.*
