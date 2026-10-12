# High Level Design

**Connect NYC · Week 4 · E01 — Finding a Wi-Fi Hotspot**  
**Status:** Proposed design for team review, prepared October 12, 2026. The diagrams describe intended behavior, not deployed functionality. Framework, hosting, estimates and sprint commitments require team agreement.

This design turns the public hotspot-discovery journey into component responsibilities, interactions and data contracts. The first implementation should let a visitor find an official hotspot and inspect its basic information without creating an account.

[High Level Analysis](High-Level-Analysis) · [E01 Epic](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/1) · [Week 4 — Sprint Plan](Week-4-Sprint-Plan)

## 1. Scope and story traceability

| Existing story | Design coverage |
| --- | --- |
| [US01 / #8 — Interactive map](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/8) | Load official records, render selectable markers, open basic hotspot information. |
| [US02 / #9 — Location search](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/9) | Resolve an address or landmark to a search area, then retrieve matching hotspots. |
| [US03 / #10 — Borough or neighborhood](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/10) | Apply normalized area filters and show an explicit empty state. |
| [US04 / #11 — Provider](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/11) | Select, combine and clear provider filters. |
| [US05 / #12 — Hotspot type](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/12) | Filter on an agreed source field and vocabulary. |

**Integration and story coverage:** full hotspot profiles and reading existing reviews need clearer E01 story coverage. Average ratings already have [US12 / #22 under E03](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/22), and source labels have [US18 / #28 under E04](https://github.com/gcivil-nyu-org/team2-mon-fall26/issues/28); link their E01 integration criteria rather than creating duplicate stories. A map/list switch and restoring search state are proposed interaction refinements; they must be added to acceptance criteria before they become a sprint commitment.

**Outside this design:** registration, review creation/editing/deletion, moderation, availability reports, reliability scoring, favorites, notifications and configurable nearby-radius search. E04 supplies official records; E03 owns community contributions. Their internals are not designed here.

“Listed in the official dataset” does **not** mean “currently working.” Discovery must not imply a live availability check.

## 2. Architecture and component responsibilities

Use one web application and one relational database for the initial implementation. The discovery API, location resolver and data access layer are modules of that application, not separate microservices. Exact framework and hosting choices remain open.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#ffffff','primaryTextColor':'#000000','primaryBorderColor':'#000000','lineColor':'#000000','secondaryColor':'#ffffff','tertiaryColor':'#ffffff','clusterBkg':'#ffffff','clusterBorder':'#000000','edgeLabelBackground':'#ffffff'}}}%%
flowchart TB
    UI["Browser UI\nMap, results, filters and profile"]
    API["Discovery API\nValidate and coordinate reads"]
    DB[("Relational database\nOfficial hotspots + existing reviews")]
    GEO["Location resolver module"]
    EXT["External geocoding service\nProvider to be selected"]
    TILE["External map tile service"]
    IMPORT["Official-data import\nE04 dependency"]
    NYC["NYC Open Data"]
    UI -->|HTTPS: search and details| API
    UI -->|Base map only| TILE
    API -->|Read records| DB
    API --> GEO
    GEO -->|Resolve submitted location| EXT
    NYC -->|Controlled import| IMPORT
    IMPORT -->|Validated records| DB
    classDef mono fill:#fff,stroke:#000,color:#000;
    class UI,API,DB,GEO,EXT,TILE,IMPORT,NYC mono;
```

*Figure 1: Component overview, expressed as a Mermaid flowchart. The UML sequence diagrams below specify the interactions.*

| Component | Responsibility |
| --- | --- |
| Browser UI | Own the active query, filters, selected hotspot and view mode; render loading, success, empty and error states. |
| Discovery API | Validate public read requests, apply consistent filters and return official fields separately from community fields. |
| Location resolver | Translate user-entered addresses/landmarks into candidate locations and map areas; isolate provider-specific responses. |
| Data access layer | Query imported hotspot records, apply all selected filters, paginate results and read details by stable ID. |
| Relational database | Store hotspot records with source identity and import time; retain existing E03 review data when available. |
| External map tiles | Supply the visual base map. Tile availability does not determine whether hotspot records exist. |
| E04 import dependency | Load a validated official snapshot before the discovery demo; refresh outside the visitor search request. |

Searches read the local database. They do not download the entire NYC dataset on every interaction. The first demo may use a documented official-data fixture; that does not complete the administrative import Epic.

## 3. User interaction and state

1. A visitor opens the map without signing in. The UI requests hotspots and available filter values.
2. The visitor enters a location or changes a filter. An explicit Search/Apply action starts a request and resets pagination.
3. Location search shows candidates when the address is ambiguous. Selecting a candidate establishes a search bounding box. The map and results then share the same query and hotspot IDs.
4. Selecting a result or marker highlights that hotspot and opens its profile. Back to results restores the query, filters, loaded page and map position.
5. Reset clears the location, filters and selection, then reloads the initial NYC view.

**Proposed search semantics:** a location resolves to a map bounding box. Results are inside that box, not distance-ranked and not guaranteed to be within a circular radius. A point-only geocoder result uses a configured default viewport; its size and user-facing wording must be agreed before US02 is ready. The initial map must show the search area clearly. Panning alone does not silently change the active search.

Filter categories combine with **AND**. Each category initially accepts one value or “All.” A neighborhood selection is cleared if it conflicts with a newly selected borough. Missing optional metadata is displayed as “Not provided”; it is not guessed.

The proposed results API uses pages of 100 records, ordered by stable hotspot ID. Map and list show the same loaded records. “Showing X of Y” and a Load more control make partial loading explicit. A new query clears both views and ignores late responses from an older query. These limits are design defaults, not measured performance claims.

| Situation | UI behavior |
| --- | --- |
| Request running | Display loading feedback; do not label earlier results as matches for the new query. |
| Valid query with no hotspots | Show “No hotspots found” and Reset filters / Change location actions. |
| Location cannot be resolved | Show “Location not found”; preserve text for correction. This differs from a resolved area containing no hotspots. |
| Data service fails | Show “Unable to load hotspots” and Retry; retain query and filters. |
| Map tiles fail | Show a map-unavailable message; retain the accessible results list if that refinement is included. |
| Review integration is available but has zero visible reviews | Show “No reviews yet”; never use a zero-star rating or a fabricated availability score. |
| Profile request fails | Keep the results state and provide Retry / Back to results. |

## 4. UML sequence — search and filter

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#ffffff','primaryTextColor':'#000000','primaryBorderColor':'#000000','lineColor':'#000000','actorBkg':'#ffffff','actorBorder':'#000000','actorTextColor':'#000000','actorLineColor':'#000000','signalColor':'#000000','signalTextColor':'#000000','labelBoxBkgColor':'#ffffff','labelBoxBorderColor':'#000000','labelTextColor':'#000000','loopTextColor':'#000000','noteBkgColor':'#ffffff','noteBorderColor':'#000000','noteTextColor':'#000000','activationBkgColor':'#ffffff','activationBorderColor':'#000000'}}}%%
sequenceDiagram
    actor U as Visitor
    participant UI as Browser UI
    participant API as Discovery API
    participant GEO as Location resolver
    participant DB as Database
    U->>UI: Enter location or change filters
    UI->>UI: Keep query state and show loading
    opt A new location was entered
        UI->>API: GET /api/locations?q=...
        API->>GEO: Resolve location through provider
        GEO-->>API: Candidates, no match, or failure
        API-->>UI: 200 candidates or 503 error
        UI->>U: Show choices or location feedback
        Note over U,UI: Visitor selects a candidate when needed
    end
    opt No unresolved location or resolver error
        UI->>API: GET /api/hotspots?bbox=... and filters
        API->>API: Validate filters and pagination
        alt Invalid request
            API-->>UI: 400 validation error
            UI-->>U: Explain input problem and retain state
        else Valid request
            API->>DB: Read matching page and total count
            alt Database read succeeds
                DB-->>API: Rows and total (possibly zero)
                API-->>UI: 200 items, total and next_offset
                UI-->>U: Matching markers/results or empty state
            else Data service unavailable
                DB-->>API: Read failure
                API-->>UI: 503 service error
                UI-->>U: Retry message and retain state
            end
        end
    end
```

*Figure 2: US01–US05 share a discovery read path. The resolver is used only for a new location query; the database supplies hotspot records. Its provider call is encapsulated in the resolver module shown in Figure 1.*

## 5. UML sequence — view hotspot details

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#ffffff','primaryTextColor':'#000000','primaryBorderColor':'#000000','lineColor':'#000000','actorBkg':'#ffffff','actorBorder':'#000000','actorTextColor':'#000000','actorLineColor':'#000000','signalColor':'#000000','signalTextColor':'#000000','labelBoxBkgColor':'#ffffff','labelBoxBorderColor':'#000000','labelTextColor':'#000000','loopTextColor':'#000000','noteBkgColor':'#ffffff','noteBorderColor':'#000000','noteTextColor':'#000000','activationBkgColor':'#ffffff','activationBorderColor':'#000000'}}}%%
sequenceDiagram
    actor U as Visitor
    participant UI as Browser UI
    participant API as Discovery API
    participant DB as Database
    U->>UI: Select marker or result
    UI->>UI: Save search state and selected ID
    UI->>API: GET /api/hotspots/{id}
    API->>DB: Read official hotspot by stable ID
    alt Hotspot exists
        DB-->>API: Official record and provenance
        opt E03 read integration is available
            API->>DB: Read visible rating summary and review count
            DB-->>API: Summary or no reviews
        end
        API-->>UI: 200 official and community sections
        UI-->>U: Show labeled information or no-review state
    else Hotspot does not exist
        DB-->>API: No matching record
        API-->>UI: 404 hotspot not found
        UI-->>U: Explain and offer Back to results
    else Data service unavailable
        DB-->>API: Read failure
        API-->>UI: 503 service error
        UI-->>U: Retry or Back to results
    end
    U->>UI: Back to results
    UI->>UI: Restore filters, results and map position
```

*Figure 3: Basic marker information is covered by US01. The full profile and community-read integration need additional acceptance criteria/story coverage. Browsing does not require E02 login. If the review module is not integrated, label that section unavailable in the demo instead of claiming there are no reviews. Review creation and management stay in E03.*

## 6. Data design and source transparency

The official source is [NYC Wi-Fi Hotspot Locations](https://data.cityofnewyork.us/City-Government/NYC-Wi-Fi-Hotspot-Locations/yjub-udmw/data). Source metadata distinguishes Wi-Fi **Type** from **Location_T**, the physical location category. US05 must choose which meaning its filter uses before implementation. Display labels must match that decision.

| Proposed stored field | Purpose and rule |
| --- | --- |
| `id` | Stable internal hotspot identifier used by markers, details and review references. |
| `source_dataset`, `source_record_id` | Preserve official record identity; enforce uniqueness of the pair after validating the source key. |
| `name`, `location_text` | Display name and source location description; a location description is not necessarily a postal address. |
| `latitude`, `longitude` | Valid coordinates are required for a map marker; quarantine invalid rows during import. |
| `borough`, `provider` | Normalize values while preserving source identity; build filter choices from stored data. |
| `wifi_access_type`, `location_type` | Keep access type and physical location type separate; do not collapse them into one ambiguous field. |
| `neighborhood` | Nullable; confirm the source field or documented geographic enrichment before promising neighborhood filtering. |
| `source_updated_at`, `imported_at` | Source update time only when supplied; import time is our snapshot time, not a live connectivity check. |

Existing reviews, when integrated, refer to `hotspot_id`. The profile computes the visible review count and average rating through the E03 read contract. With zero reviews, the average is `null`. Moderated/deleted reviews are excluded according to E03/E05 rules. Source identity changes and retirement policy remain E04 decisions; discovery does not delete records.

The public UI groups official fields and community feedback separately. Neither a recent import nor a high rating proves that a hotspot is currently online.

## 7. Proposed read API contracts

These contracts guide implementation; these endpoints do not yet exist in the repository.

| Endpoint | Input | Successful response |
| --- | --- | --- |
| `GET /api/locations` | `q`: trimmed address/landmark text, 1–200 characters | `200 {candidates:[{label, latitude, longitude, bbox}]}`; an empty array means unresolved location. |
| `GET /api/hotspots` | Optional `bbox=west,south,east,north`, `borough`, `neighborhood`, `provider`, `hotspot_type`; `limit` 1–100, `offset` >= 0 | `200 {items:[...], total, next_offset}`; zero matches is a successful empty response. |
| `GET /api/hotspot-filters` | No required input | Distinct borough, neighborhood, provider and agreed type options from imported data. |
| `GET /api/hotspots/{id}` | Stable hotspot ID | Official record plus `community_status` (`available` or `not_integrated`) and rating summary when available. |
| `GET /api/hotspots/{id}/reviews` | `limit` 1–100, `offset` >= 0 | Existing visible reviews and count; proposed E03 integration, not part of the first demo commitment. |

`items` include ID, display name, location text, coordinates, normalized filter values and source attribution. Pagination has stable ID ordering. `next_offset` is `null` when all matching records have been returned. Initial queries without a bounding box search the imported NYC catalog. Filter values come from the filter endpoint; malformed bounds, unknown filter values and invalid pagination return `400`.

Use `404` for a missing hotspot and `503` for unavailable data/geocoding services. A review endpoint not yet integrated returns an explicit unavailable response, not a fabricated empty list. Error payloads follow `{error:{code,message}}`; do not expose database errors or provider credentials. Validate inputs on the server and use parameterized queries/ORM operations. Keep provider secrets server-side and apply provider-approved limits before enabling location search.

## 8. Deployment view

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#ffffff','primaryTextColor':'#000000','primaryBorderColor':'#000000','lineColor':'#000000','secondaryColor':'#ffffff','tertiaryColor':'#ffffff','clusterBkg':'#ffffff','clusterBorder':'#000000','edgeLabelBackground':'#ffffff'}}}%%
flowchart LR
    subgraph CLIENT["User device"]
        WEB["Browser\nMap and discovery interface"]
    end
    subgraph HOST["Application hosting environment - proposed"]
        APP["Single web application\nUI assets + discovery API + resolver"]
        STORE[("Persistent relational database")]
        JOB["Controlled import command\nE04 dependency"]
        APP -->|Private connection| STORE
        JOB --> STORE
    end
    subgraph EXTERNAL["External services"]
        MAP["Map tile provider"]
        GEOCODE["Geocoding provider"]
        DATA["NYC Open Data"]
    end
    WEB -->|HTTPS| APP
    WEB -->|HTTPS tiles| MAP
    APP -->|HTTPS location lookup| GEOCODE
    JOB -->|HTTPS fetch| DATA
    classDef mono fill:#fff,stroke:#000,color:#000;
    class WEB,APP,STORE,JOB,MAP,GEOCODE,DATA mono;
```

*Figure 4: Deployment view with nodes grouped by runtime location. Mermaid flowchart notation is used rather than claiming this is a strict UML deployment model.*

The browser does not connect directly to the database. Application configuration holds database and provider credentials outside source control. Development and demo environments use separate configuration and data. A controlled import precedes the demo; automatic refresh scheduling is not required for the initial E01 slice. Hosting provider, framework, database product and geocoding/tile providers remain team decisions. No deployment is claimed by this diagram.

## 9. Why these diagrams

- **UML sequence diagrams** make request order, component responsibility and success/error branches explicit. They directly support search and profile acceptance checks.
- **Component overview** explains responsibilities and external dependencies without committing to a framework prematurely.
- **Deployment view** explains runtime boundaries and network connections needed for the next sprint.
- **No separate activity diagram in this version:** the numbered user flow, state table and sequence alternatives already cover the selected journey. Add one if team discussion reveals a branching workflow that these views do not explain clearly.
- **No detailed class diagram yet:** the field table and API contracts describe the necessary data boundary without inventing a full implementation model.

All diagrams use a black-and-white style for readability and consistency with the project Wiki.

## 10. Implementation readiness and remaining decisions

The current repository has no application implementation to constrain the stack. This document is a proposal, not evidence that functionality is done.

Before coding, agree on:

1. A frontend/backend framework, database and demo host.
2. A validated official fixture/import contract with E04, including stable source identity and handling missing coordinates.
3. The meaning of “hotspot type,” borough normalization and neighborhood coverage.
4. Geocoding provider, search-area default, ambiguous results and service limits for US02.
5. Story coverage for full profiles, map/list interaction and reading reviews, plus integration criteria with existing rating story #22 and source-label story #28.
6. The shared Definition of Done, estimates, owners and a feasible sprint commitment.

The [Week 4 Sprint Plan](Week-4-Sprint-Plan) contains story-specific grooming recommendations, a proposed minimal demo, Definition of Done and the required presentation sequence. These decisions should be discussed as a team before the backlog is described as agreed or ready.
