# Week 4 — Sprint Plan

**Connect NYC · Week 4 · Design and backlog proposal**

[High Level Design](High-Level-Design) · [High Level Analysis](High-Level-Analysis) · [E01](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/1) · [ZenHub Board](https://app.zenhub.com/workspaces/team2-mon-fall26-6abac04191c8f10036678597/board)

## 1. Sprint goal

Produce the high-level design for one central Epic, **E01 — Finding a Wi-Fi Hotspot**, and groom a feasible set of high-value stories so the team can begin implementation next sprint. Explain the use of UML and agree on a Definition of Done.

## 2. What this work contributes

- A component overview assigns responsibilities to the browser, application, database and external services.
- Two UML sequence diagrams describe search/filter and hotspot-detail interactions, including no-match and no-rating outcomes.
- A deployment view identifies runtime boundaries and external dependencies.
- Data responsibilities and logical read interfaces connect the design to the existing E01 stories.
- The story review identifies missing decisions before implementation, rather than leaving search and filtering behavior implicit.

## 3. Existing stories and implementation dependencies

The following table maps E01 stories to their existing scope and implementation dependencies.

| Story | Existing acceptance criteria cover | Implementation dependency |
| --- | --- | --- |
| [US01 / #8 — Interactive map](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/8) | Official hotspots, selectable markers and basic location information. | Official data and map rendering. Anonymous access is covered by #19. |
| [US02 / #9 — Location search](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/9) | Enter location/address, show related hotspots and their locations, and show a no-results message. | Location matching; E01 also includes landmark search. |
| [US03 / #10 — Area filter](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/10) | Select/change/remove borough or neighborhood; matching markers and a no-results message. | Geographic field mapping and neighborhood coverage. |
| [US04 / #11 — Provider filter](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/11) | Select/change/remove provider; matching markers and a no-results message. | Provider data mapping and the map display from #8. |
| [US05 / #12 — Type filter](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/12) | Select/change/remove type; matching markers and a no-results message. | A clear mapping between the user-facing type and its official source field. |

**Existing dependencies:** [US16 / #26](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/26) supplies official records. Hotspot profiles and existing review reading are included in E01; [US09 / #19](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/19) defines public access, [US12 / #22](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/22) defines average ratings, and [US18 / #28](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/28) defines source labels.

## 4. Proposed next-sprint backlog

**Candidate sprint goal:** A visitor can open an official NYC hotspot map, filter by provider, and select a hotspot to see its basic information without signing in.

| Proposed order | Candidate | Business value and readiness dependency |
| --- | --- | --- |
| 1 | US01 / #8 | Establishes the core public discovery experience. Requires a reproducible official-data fixture/import and map rendering. |
| 2 | US04 / #11 | Makes the map useful for narrowing choices and exercises the complete UI → API → database path. Requires US01 and agreed provider normalization. |
| Next candidate | US03 / #10 | Adds geographic relevance after validating area fields. |
| Subsequent candidate | US02 / #9 | High user value; readiness depends on the location-matching implementation. Priority can increase when that dependency and team capacity allow. |
| Subsequent candidate | US05 / #12 | Adds a meaningful preference filter after its vocabulary is agreed. |

This order combines business value with dependency readiness. **The proposed initial slice comprises #8 and #11** and depends on official-data preparation. Full data-administration functionality remains in #26. The design describes the broader E01 profile-reading flow; the proposed #8/#11 increment focuses on the map, provider filter and basic marker information.

**Proposed user journey:** open the map without signing in → view official markers → select a provider → select a marker → read basic information → clear the filter.

### Acceptance checks from existing requirements

**US01 / #8:**

1. The map displays hotspot locations from the official NYC Wi-Fi dataset.
2. Each hotspot has a selectable marker.
3. Selecting a marker displays that hotspot's basic location information.
4. Visitors can browse the map without signing in, as specified by #19.

**US04 / #11:**

1. The user can select a Wi-Fi provider.
2. Only hotspots matching that provider are displayed.
3. Matching hotspots remain selectable markers.
4. The user can change or remove the provider filter.
5. A message appears when no hotspots match the selected provider.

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
