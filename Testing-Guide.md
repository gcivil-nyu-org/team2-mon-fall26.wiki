# Connect NYC — Testing Guide

**Prepared for the testing party · November 16, 2026**

[Production application](http://connectnyc-production.eba-is8zkwpz.us-east-2.elasticbeanstalk.com/) · [Project Status](Project-Status) · [Week 9 Results](Week-9-Sprint-Plan)

The team's **Testing Document.pdf** is complete and contains **59 manual test scenarios**, each with an action and expected outcome. The table below summarizes its coverage. Test accounts are distributed separately for the classroom session; credentials are not included in this public Wiki.

## Scenario coverage

| Area | Related Stories | Scenarios | Main checks |
| --- | --- | ---: | --- |
| Finding a Wi-Fi hotspot | E01 US01–US05, US31; US12, US18 | 10 | Map selection, shared coordinates, text search/no matches, filters/clearing, profiles, no ratings, official/community labels. |
| Account registration and access | E02 US06–US10 | 11 | Registration validation, login/logout, anonymous browsing, contribution sign-in and administrator permissions. |
| Hotspot ratings and reviews | E03 US11–US15 | 10 | Create, prevent duplicates, averages, edit/delete ownership, cancel deletion, helpful vote add/remove and self-vote rejection. |
| Official hotspot data | E04 US16–US17 | 4 | Valid/invalid CSV import, editing, and retirement while preserving contributions. |
| Moderation | E05 US19–US21 | 7 | Review queue/log, flag reasons, invalid/self/duplicate flags, removal and dismissal. |
| Availability and reliability | E06 US22–US24 | 4 | Working/Unavailable reports, recency, sufficient/insufficient evidence and sorting. |
| Following hotspots | E07 US25–US26 | 4 | Follow/unfollow, sign-in, personal list, navigation and empty state. |
| Notifications | E07 US27 | 2 | Notification delivery, unread/read behavior, target navigation and preferences. |
| Discussion forum | E08 US28–US30 | 7 | Public browsing, topic creation, active-hotspot references, comments/replies, sign-in and helpful votes. |
| **Total** | **All eight Epics** | **59** | **Prepared scenarios, not a claimed pass count.** |

## Environment and current release

- On November 16, public production map and forum pages returned HTTP 200; the hotspot API returned 3,319 records. `/inbox/` redirected an anonymous visitor to the login page.
- US27 was promoted to main through PR #78 on November 9. The PDF's earlier note that production promotion is pending is superseded by this update. End-to-end notification testing still requires a signed-in test session and an eligible event from another contributor.
- Map clustering (PR #82) and forum moderation (PR #83) reached main through PR #85. Main `66c8c12` also includes the PR #86 asset-test repair; build #77 passes 294 tests. Production now serves the clustering script and stylesheet. Execute the supplemental cases on the production release and record actual outcomes.
- Use designated test records for administrator import, retirement and content-removal scenarios. Keep ordinary project contributions intact.

## Supplemental cases for this week's changes

These six cases supplement the original 59-scenario document and cover the newly merged increment. They do not introduce additional product requirements.

| ID | Action | Expected outcome |
| --- | --- | --- |
| W9-01 | Open the full map, select a numbered cluster, zoom in/out, then apply a borough or provider filter. | All plotted locations participate in clustering; nearby markers group at wider zoom levels and become individually accessible as the view expands. After filtering, only matching locations appear in the clusters. |
| W9-02 | Choose a hotspot from the result selector, then test records sharing coordinates. Open a hotspot profile. | The selected pin is revealed, each shared-location record remains selectable, and the profile retains its single marker. |
| W9-03 | Submit forum content that triggers a configured hold; view it as its author and another user. | The author sees its held state, other users cannot read it, and an administrator can inspect it in the shared queue. |
| W9-04 | Flag another user's forum post/comment/reply; try a self-flag and a duplicate. | Valid flags reach E05; invalid attempts are rejected. The same reporting policy applies across content types. |
| W9-05 | On designated test content, approve held content, dismiss flags and remove a violation as an administrator. | Visibility follows the decision, affected-child warnings appear when relevant, and decisions are recorded in the moderation log. |
| W9-06 | Approve a held discussion linked to a followed hotspot, then repeat the approval path where available. | Followers are notified only after publication and do not receive duplicate announcements; notification links reach the discussion. |

## Record execution results

The PDF is a preparation guide. It does not contain a completed Pass/Fail record. For each executed scenario, record the actual result using the following fields; leave unexecuted cases as **Not run**.

| Scenario | Environment / version | Tester and date | Actual result | Status | Defect / follow-up |
| --- | --- | --- | --- | --- | --- |
| Scenario title or W9 ID | Production or named test build | — | — | Not run | — |

Use **Pass**, **Fail**, **Blocked** or **Not run**. Defects should identify the affected feature, steps to reproduce, expected versus actual behavior and severity. Retest fixes before the final handoff.
