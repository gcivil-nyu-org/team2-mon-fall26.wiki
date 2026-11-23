# Week 10 — Testing Party Review

November 17–23, 2026

We reviewed 22 Testing Party reports covering hotspot discovery, community contributions, moderation, account access, and data persistence. Seventeen reports are completed, two duplicate reports are linked to the neighborhood-filter fix, and three reports record a deployment handoff, an accepted product trade-off, and deferred suggestions.

## Feedback and fixes

| Reported problem | What we changed | Issues |
| --- | --- | --- |
| Searching “City Tech” returned no results, while the provider filter returned 11. | Added provider names to text search. Both methods now return the same 11 hotspots. | [#94](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/94) |
| Users could select a neighborhood outside the chosen borough, producing misleading empty results. | Neighborhood choices now follow the selected borough. Incompatible selections are cleared with an explanation. | [#89](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/89), duplicates [#93](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/93) and [#102](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/102) |
| Shared-location hotspots had indistinguishable labels, and the discussion picker contained thousands of options. | Added location details and record IDs to distinguish hotspots. The discussion picker supports search and pagination while preserving the draft. | [#98](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/98), [#91](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/91), [#101](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/101) |
| Rejected comments lost their text, with the error message outside the visible area. | Preserved the comment or reply and displayed the validation error beside the form. | [#88](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/88) |
| Moderation rejected ordinary text and legitimate library references, while capitalized external domains bypassed filtering. | Improved handling of normal prose, recognized network names, and approved library URLs. External-domain checks handle capitalization consistently. | [#92](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/92), [#99](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/99) |
| Star-only ratings bypassed posting limits and could not be flagged. | Applied posting limits to star-only ratings and made published ratings reportable. Held ratings stay out of public averages. | [#100](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/100) |
| Three newly created accounts could hide another user's review. | Automatic hiding counts reporters whose accounts were at least 24 hours old when they submitted their flags. Every flag still reaches moderators. | [#106](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/106) |
| Visitors could not discover Follow, and an expired Helpful-vote session led to a 405 error after login. | Added a guest Follow entry point and corrected login return destinations so users can return to the hotspot and retry. | [#90](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/90), [#108](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/108) |
| Login allowed repeated failed attempts without a cooldown. | Added a two-minute cooldown after five consecutive failures, enforced by the server across public and administrator login forms. | [#95](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/95) |
| Authors lacked controls to correct or remove their forum content. | Added owner-only editing and confirmed deletion, with existing replies preserved. | [#104](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/104) |
| Important navigation links disappeared on phones. | Made Explore map and About the data reachable at mobile widths, verified at 375 pixels. | [#103](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/103) |
| Restarting the application could overwrite administrator corrections with sample data. | Automatic startup imports seed an empty catalog. Existing corrections and source dates survive restarts. | [#107](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/107) |
| Discussions retained broken links to retired hotspots. | Retained the hotspot name as plain text and marked it as no longer listed. | [#109](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/109) |

## Product decisions and remaining work

Some feedback led to additional capabilities, including a searchable discussion picker and forum author controls. We evaluated the remaining suggestions against the intended product behavior and current scope.

| Feedback | Current decision and reason | Issue |
| --- | --- | --- |
| Production HTTPS and secure cookies | Deployment follow-up remains with a teammate. Application configuration is ready in develop. Production redirects, secure cookies, and browser location access require verification after HTTPS is enabled. | [#97](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/97) |
| Registration reveals whether a username or email is already registered | We retained US06's specific duplicate-field feedback and immediate sign-in after registration. The team accepted the resulting account-existence disclosure for this release. | [#96](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/96) |
| Address prefilling | Deferred as a suggested enhancement. The target screen and expected prefilling behavior need to be specified before implementation. | [#105](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/105) |
| Submitting another review for the same hotspot | The product intentionally keeps one editable review per user per hotspot. Users update their existing review, which maintains one rating contribution per person. | [#105](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/105) |
| Sorting by lowest rating | Accepted and implemented. Unrated hotspots appear after rated hotspots. This part of the combined report has been addressed. | [#105](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/105) |

The HTTPS and account-existence reports identify real security concerns. The HTTPS work awaits deployment, and the registration behavior reflects the team's accepted trade-off.

## Verification and delivery

The combined implementation passed 380 Django tests on MySQL 8.4. The final develop revision is `faafcf1`, and its Travis build passed. Local browser checks covered draft preservation, the searchable hotspot picker, forum author controls, and retired-hotspot links. Integration checks covered borough and neighborhood filtering, guest Follow and its login return path, mobile navigation, the cooldown script, and the protected forum edit route. [Verification build](https://app.travis-ci.com/github/gcivil-nyu-org/team2-mon-fall26/builds/279246746)

The fixes in PRs #111 and #112 are merged into develop and verified on integration. The earlier fixes for #94, #98, #100, and #107 reached production through #114. The next release step is to promote the latest verified develop fixes to production and complete the HTTPS handoff. [PR #111](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/111) · [PR #112](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/112) · [Production release #114](https://github.com/gcivil-nyu-org/team2-mon-fall26/pull/114)

## Testing Party Kudos

Our final Kudos recognize reports with clear reproduction steps, supporting evidence, and a meaningful impact on the product.

| Award | Reporter | Why we selected it |
| --- | --- | --- |
| Best Issue | Team 5 — AleenaBoscoK | Clear screenshots demonstrated that hotspots at the same location had identical labels, making the correct room difficult to select. The report identified useful location details already present in the data and directly improved the core map interaction. [#98 by AleenaBoscoK](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/98) |
| 2nd Best Issue | Team 1 — MeghanaZagabathuni | The tester compared written reviews with star-only ratings and demonstrated a moderation bypass affecting average ratings and sorting. A video and relevant code references made the issue actionable and helped protect community-rating quality. [#100 by MeghanaZagabathuni](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/100) |
| 3rd Best Issue | Team 3 — yuelihe2-svg | The report compared two discovery methods under the same sort order. “City Tech” returned zero search results but eleven provider-filter results. Screenshots and a specific hotspot made the inconsistency easy to reproduce and the correction easy to verify. [#94 by yuelihe2-svg](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/94) |

[Weekly Project Log](Home) · [Class Testing Document](https://docs.google.com/document/d/1RbQKHzmnVlltGw1ojPHgFF4fweVBL6OCjVZ9zQqBzek/edit?usp=sharing)
