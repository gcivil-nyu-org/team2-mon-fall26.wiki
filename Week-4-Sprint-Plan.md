# Week 4 — Sprint Plan

**Connect NYC · Week 4 · Design and backlog proposal**

[High Level Design](High-Level-Design) · [High Level Analysis](High-Level-Analysis) · [E01](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/1) · [ZenHub Board](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board)

## 1. Sprint goal

Produce the high-level design for one central Epic, **E01 — Finding a Wi-Fi Hotspot**, and groom a feasible set of high-value stories so the team can begin implementation next sprint. Explain the use of UML and agree on a Definition of Done.

## 2. What this work contributes

- A component overview assigns responsibilities to the browser, application, database and external services.
- Two UML sequence diagrams describe search/filter and hotspot-detail interactions, including empty and failure paths.
- A deployment view identifies runtime boundaries and external dependencies.
- Proposed data and API contracts connect the design to the existing E01 stories.
- The story review identifies missing decisions before implementation, rather than leaving search and filtering behavior implicit.

## 3. Existing stories and proposed grooming

The following table maps E01 stories to proposed acceptance-criteria refinements.

| Story | Existing acceptance criteria cover | Proposed clarification / addition |
| --- | --- | --- |
| [US01 / #8 — Interactive map](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/8) | Official hotspots, selectable markers, basic location information. | Allow anonymous access. Define displayed fields, initial view, loading/error behavior and partial-result wording. “Available” means catalogued, not verified working. |
| [US02 / #9 — Location search](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/9) | Enter location/address, show related hotspots, selectable markers and an empty state. | Agree on geocoding provider, landmark support and search bounding box. Distinguish unresolved locations, resolved areas with zero hotspots and provider failures. |
| [US03 / #10 — Area filter](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/10) | Select/change/remove borough or neighborhood; matching markers and empty state. | Validate area vocabulary and neighborhood coverage. Clear an incompatible neighborhood when the borough changes. |
| [US04 / #11 — Provider filter](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/11) | Select/change/remove provider; matching markers and empty state. | Generate options from normalized stored provider values. Define All, missing provider values, combination with other filters and retry behavior. |
| [US05 / #12 — Type filter](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/12) | Select/change/remove type; matching markers and empty state. | Choose the exact source field: Wi-Fi access type versus physical location category. Name the filter accordingly. |

**Shared proposed behavior:** selected categories combine with AND; selection uses a stable hotspot ID; returning from details preserves search state; zero matches is distinct from a failed request. Map/list switching and a full profile need agreed story coverage before they enter the sprint.

**Existing dependencies:** [US16 / #26](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/26) covers official-data administration; [US12 / #22](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/22) covers average rating under E03; [US18 / #28](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/28) covers source labels under E04. Full profile and review-reading integration require additional story coverage.

## 4. Proposed next-sprint backlog

**Candidate sprint goal:** A visitor can open an official NYC hotspot map, filter by provider, and select a hotspot to see its basic information without signing in.

| Proposed order | Candidate | Business value and readiness dependency |
| --- | --- | --- |
| 1 | US01 / #8 | Establishes the core public discovery experience. Requires a reproducible official-data fixture/import and map rendering. |
| 2 | US04 / #11 | Makes the map useful for narrowing choices and exercises the complete UI → API → database path. Requires US01 and agreed provider normalization. |
| Next candidate | US03 / #10 | Adds geographic relevance after validating area fields. |
| Subsequent candidate | US02 / #9 | High user value, but geocoding and geographic search semantics must be settled before committing. Move it earlier if those dependencies are resolved and capacity allows. |
| Subsequent candidate | US05 / #12 | Adds a meaningful preference filter after its vocabulary is agreed. |

This order combines business value with dependency readiness. **The proposed initial slice comprises #8 and #11** and depends on official-data preparation. Full data-administration functionality remains in #26.

**Proposed user journey:** open the map without signing in → view official markers → select a provider → select a marker → read basic information → clear the filter.

### Concrete acceptance checks for the minimum candidate

**US01 additions proposed for agreement:**

1. Given the documented official fixture, an anonymous visitor sees markers for valid-coordinate records in the loaded results.
2. Selecting a marker displays the corresponding stable ID's name, location description and provider, with missing optional fields labeled “Not provided.”
3. The UI identifies the official source and does not describe imported records as live connectivity status.
4. Loading, a legitimate empty dataset and an API failure have distinct messages; Retry preserves the query.
5. The UI makes partial loading explicit if results exceed the agreed page size. Invalid-coordinate records do not produce misleading markers.

**US04 additions proposed for agreement:**

1. Given a fixture with at least two providers, selecting one returns only that provider's records and keeps every result selectable.
2. Changing provider replaces the previous selection; All restores the unfiltered provider set while retaining other active conditions.
3. Options use the agreed canonical provider values. Missing provider metadata appears in All but is not silently assigned to a named provider.
4. When other filters are available, a hotspot must satisfy every selected condition. A zero-match response and service failure produce different UI states.
5. The result count and markers correspond to the current request; a late response to an older selection cannot overwrite newer results.

### Story readiness criteria

- The team agrees on behavior and acceptance criteria, estimates it and identifies an owner.
- Required data, services and dependencies are available or included in the sprint work.
- The story can be demonstrated end to end within the team's capacity.

## 5. Proposed Definition of Done

- Every agreed acceptance criterion is verified and evidence is linked to the story or implementation PR.
- The browser, application and stored data work together in the agreed demo environment.
- Relevant automated checks pass, and a manual end-to-end check verifies the selected user journey and its applicable empty/error states.
- The implementation is reviewed and merged; agreed CI checks pass.
- Setup and data-loading instructions let another teammate reproduce the demo using a documented official fixture.
- Source labels and unknown/missing information are represented honestly. No fabricated ratings or live-availability claims are used.
- Remaining limitations and deferred requirements are recorded; the maintainer updates the board only after verification.

Story completion is assessed individually against these criteria; Epic completion requires all stories in its agreed scope.
