# Feature: Search movie shows by keyword within the selected city and date
Status: NEW
Owner: Astra
Last Updated: 2026-12-21

## Summary

Customers browsing movie shows need to find a specific movie quickly without manually scanning every card. This feature lets a customer enter a keyword and receive matching movie shows, scoped to the filters already active on the Browse Shows screen (city, date, language, format and cinema). The entered search term remains visible while the customer refines filters, an empty-state message is shown when nothing matches, and the search input and results meet WCAG 2.1 AA. Search is part of the unified discovery flow: browse and filter, then search within the filtered results, then open a movie's show list.

Searchable fields beyond movie title, search ranking, and matching behaviour are **To be confirmed**, as the source does not specify them.

## Scope

**In scope**
- Accepting a search term from the customer and returning matching movie shows (US AT-11).
- Restricting search results to the active city, date, language, format and cinema filters.
- Empty-state behaviour when the search term matches no shows.
- Keeping the entered search term visible while filters are refined.
- Search input and results accessibility to WCAG 2.1 AA.
- API contract for keyword search (delivered before UI specs, per API-first delivery order).
- UI behaviour for the search input and results on both web and mobile.

**Out of scope**
- Test-driven development artifacts (explicit non-goal).
- Product delivery timeline estimates (explicit non-goal).
- Booking, seat selection and payment (the flow exits to booking, which is out of scope).
- Defining filter option values, maximum result size, search ranking and matching rules, and searchable fields beyond movie title (all **To be confirmed**).

## Application Type & Platform Context

- User-selected application types: none preselected; the user clarified during checkup that UI specs are required for **both web and mobile**.
- User-selected architecture style: **microservices**.
- User-selected delivery order: **api-first** (API specs precede UI specs).
- Heuristic hint (non-normative): mixed. This is not treated as source-backed evidence.
- Separate web and mobile UI specs are required for the search input and results.

## Actors and Permissions

| Actor | Description | Permissions |
|---|---|---|
| Customer | End user discovering movie shows | May search and filter shows and view results. No sign-in requirement is stated in the source. |

- Whether an anonymous (not signed-in) customer may search is not stated; see Open Questions.
- No administrative or back-office actors are described for this feature.

## Feature Development Intent

This is new feature-development work (Feature State: New). The deliverable is keyword search over the show catalogue, composed with the existing browse/filter state, so that a customer can narrow results by entering a term. The outcome is a customer who can find relevant shows faster, with predictable behaviour when filters change or nothing matches, delivered through an API contract first and then through web and mobile UI.

## UI Design & Interaction Contract

Source: the Design Prompt attached to US AT-11. Screen identifiers follow the Golden Repo `S-` prefix convention; specific screen ids are **To be confirmed**.

**Browse Shows screen (search-related elements)**
- Page title (H1): "Browse Shows".
- Search bar at the top of the content area:
  - Text input with the visible label "Search shows" and a leading search icon (no placeholder-only labelling).
  - "Search" submit button.
  - Clear (x) button inside the input, shown only when text is present, with the accessible name "Clear search".
  - Helper text: "Search by movie title" (other searchable fields: To be confirmed).
- The entered term remains visible in the input while filters change.
- Search is submitted by the customer (type a term, then submit); whether search also triggers while typing is not specified.

**Filter interaction relevant to search**
- Filters: City, Date, Language, Format, Cinema; all select controls default to "All"; Date is a date picker with an accessible text-entry fallback.
- Results refresh on each filter change; "Clear all filters" resets filters. It is disabled when no filters or search term are active.
- Active filters appear as removable chips; each chip's remove button has the accessible name "Remove filter: [value]".
- Mobile: collapsible "Filters" panel with an "Apply" button and an active-filter-count badge.

**Results area**
- Results summary line (for example, "24 shows found") announced politely to screen readers.
- Show card grid: 3 columns on desktop (1440px), 1 column on mobile (390px). Each card has a poster placeholder, movie title, language and format tags, cinema name, next showtime, and a "View shows" button. The whole card is focusable and the title acts as the link.

**States (separate frames)**
- Default: all shows, no filters active.
- Filtered: active filters and chips visible.
- Search + filters: search term visible and results narrowed.
- Loading: skeleton cards with a loading announcement.
- Empty (filters): heading "No shows match your filters", text "Try changing or clearing your filters or search term", and a "Clear all filters" button.
- Search empty: heading "No shows match your search", showing the entered term, with a "Clear search" button.
- Error: inline error message with a "Try again" button.
- Unsupported filter value: inline error beneath the affected control, for example "This option isn't available. Please choose another.", with an error icon and text (not colour alone).

**Accessibility (WCAG 2.1 AA, per Golden Repo policy 5 and AC 5)**
- Text contrast of at least 4.5:1; UI component contrast of at least 3:1; visible focus ring on all interactive elements; touch targets of at least 44x44px; no information conveyed by colour alone.
- Logical tab order: search, filters, clear, results, then cards. Fully keyboard operable.
- Results count and empty-state messages sit in a polite live region.
- Poster images have meaningful alt text; decorative images have empty alt text.
- Focus returns to a sensible element after clearing filters.

**Visual conventions**
- Prices display in INR with the ₹ symbol (for example, ₹250); dates and times are human-readable (for example, "Fri, 14 Mar 2025", "7:30 PM") with ISO 8601 used for data exchange.
- Filter option values are placeholders annotated "Values: To be confirmed".
- Clean neutral style, a single accent colour, and an 8px spacing scale.

**Back navigation:** from the Show List screen, "Back to results" returns to Browse with filters and the search term preserved.

## API Contract

The source requires API specs for show listing query and keyword search before UI specs, but does not define endpoints, methods, schemas or error codes. Concrete values are **To be confirmed** and listed under Open Questions. Source-supported behavioural contract:

**Keyword search operation (logical contract, no endpoint path asserted)**
- Input:
  - Search term (customer-entered text).
  - Active filters: city, date, language, format, cinema (all optional; absence of a filter means "All").
- Output: the list of movie shows matching the term within the active filters. Each show exposes: movie, showtime (ISO 8601), price (amount plus INR currency), cinema, format, language, city.
- Behaviour:
  - Filters combine with AND logic; no filters means all available shows.
  - Search results are always scoped to the active filters.
  - A term matching no shows returns an empty result, not an error.
  - An unsupported filter value results in a clear validation error attributable to the affected filter.
- Errors: a general failure must be surfaceable to the UI as an error state with a retry; specific status codes and error schema are **To be confirmed**.
- Permissions, idempotency, pagination, and maximum result size: **To be confirmed**.

## Business Logic & Rules

- BR-1: Search is scoped by the currently active city, date and other filters (language, format, cinema). Filters apply together (AND logic).
- BR-2: With no filters active, search runs across all available shows.
- BR-3: The search term persists (remains visible in the input) while the customer changes or clears filters.
- BR-4: A term that matches no shows produces the "No shows match your search" empty state with the entered term shown and a "Clear search" action.
- BR-5: Results refresh whenever a filter changes or is cleared.
- BR-6: Searching by movie title is supported; other searchable fields, matching behaviour (for example, case sensitivity, partial or fuzzy match), and ranking/ordering are **To be confirmed**.
- BR-7: A show price is a single price per show in ₹; price tiers per seat category and currency rounding rules are **To be confirmed**.

## Data Model & Validation

Source-supported show data fields: movie, showtime (ISO 8601), price (amount plus INR currency), cinema, format, language, city.

Search request data:
- Search term: free text; minimum/maximum length, trimming, whitespace-only handling, special-character handling: **To be confirmed**.
- Filters: city, date, language, format, cinema. Allowed option values: **To be confirmed**.

Validation:
- A filter value that is not supported produces an inline error beneath the affected control with the text "This option isn't available. Please choose another." and an error icon.
- Dates exchange in ISO 8601; display is human-readable.
- Currency is INR, displayed with ₹.
- No retention or storage requirement for search terms is stated; see Open Questions.

## Functional Requirements

Requirement ids follow the Golden Repo `MTB-FR-###` convention (`nomenclature.md`). Each requirement is testable and its owner is **To be confirmed** (Golden Repo `policies.md` requires every requirement to carry an owner; no owner is given in the source).

| ID | Requirement | Owner |
|---|---|---|
| MTB-FR-001 | The system shall accept a search term entered by the customer in the "Search shows" input and return the movie shows matching that term. | To be confirmed |
| MTB-FR-002 | The system shall restrict search results to the active city, date, language, format and cinema filters, combining them with AND logic. | To be confirmed |
| MTB-FR-003 | The system shall display the search-empty state, with the heading "No shows match your search" and the entered term, when the term matches no shows, and shall offer a "Clear search" action. | To be confirmed |
| MTB-FR-004 | The system shall keep the entered search term visible in the search input while the customer changes, applies or clears filters. | To be confirmed |
| MTB-FR-005 | The system shall refresh results whenever a filter changes or is cleared, retaining the active search term. | To be confirmed |
| MTB-FR-006 | The system shall show a clear (x) control with the accessible name "Clear search" only when text is present in the search input; activating it clears the term. | To be confirmed |
| MTB-FR-007 | The system shall announce the results count (for example, "24 shows found") to assistive technology via a polite live region. | To be confirmed |
| MTB-FR-008 | The system shall display loading, error (with "Try again") and unsupported-filter-value states for the search and results experience. | To be confirmed |
| MTB-FR-009 | The system shall preserve the search term and active filters when the customer navigates to the Show List and returns via "Back to results". | To be confirmed |
| MTB-FR-010 | The system shall expose a keyword search API accepting a search term and the active filters and returning matching shows with movie, showtime, price (INR), cinema, format, language and city. | To be confirmed |
| MTB-FR-011 | The system shall support searching by movie title; additional searchable fields, matching and ranking are To be confirmed. | To be confirmed |
| MTB-FR-012 | The system shall deliver equivalent search behaviour on web and mobile, with separate UI specs for each platform. | To be confirmed |

## Non-Functional Requirements

| ID | Requirement | Owner |
|---|---|---|
| MTB-NFR-001 | The search input, results, empty states and error states shall meet WCAG 2.1 AA (Golden Repo `policies.md`, rule 5; AC 5): contrast of at least 4.5:1 for text and 3:1 for UI components, visible focus, touch targets of at least 44x44px, no colour-only information, full keyboard operability, and polite live-region announcements. | To be confirmed |
| MTB-NFR-002 | Customer-facing text shall follow the Golden Repo currency and date conventions: INR shown as ₹; dates exchanged in ISO 8601 (`nomenclature.md`). | To be confirmed |
| MTB-NFR-003 | The search UI shall be responsive, with desktop (1440px) and mobile (390px) layouts. | To be confirmed |
| MTB-NFR-004 | Search performance targets (latency, throughput), availability, observability and logging: not stated in the source; **To be confirmed**. | To be confirmed |
| MTB-NFR-005 | Search terms, if logged or stored, shall comply with the Golden Repo personal data policy (Digital Personal Data Protection Act) where they constitute personal data; whether terms are logged is **To be confirmed**. | To be confirmed |

## Applicable Engineering Guidance

Non-normative engineering guidance selected with this job. It does not constitute Functional or Non-Functional Requirements.

- `policies.md`: general policies of the Golden Repo (testable requirements with owners; WCAG 2.1 AA for customer-facing text; personal data handling; document labelling and heading conventions). Non-normative engineering guidance.
- `nomenclature.md`: id and naming conventions (`MTB-FR-###`, `MTB-NFR-###`, `MTB-BR-###`, `S-` screen prefix, ISO 8601 dates, ₹ currency). Non-normative engineering guidance.
- `templates/BRD/brd-template.md`: BRD section outline (purpose and scope; objectives; stakeholders; functional and non-functional requirements; constraints and assumptions; dependencies; open questions). Non-normative engineering guidance.
- `README.md`: programme context (Online Movie Tickets Booking, project code `MTB`; dummy data for testing). Non-normative engineering guidance.

Golden Repo policies not applicable to this feature (payment card tokenisation, 8-minute seat hold, personal-data deletion timelines) are not applied, as search does not touch payments, seat holds or customer account data.

Note: `policies.md` contains document-level conventions (labelling documents as Confidential, and starting generated files with a greeting). These are authoring conventions for the Golden Repo documents themselves, not feature requirements. The service-added file metadata governs this document's header, so they are recorded here for the service and not applied to the spec body.

## Acceptance Scenarios

**AS-1: Search returns matching shows (AC 1)**
- Given the customer is on Browse Shows with no filters active
- When the customer enters a movie title in "Search shows" and submits
- Then the system returns the movie shows matching the term and shows the results count.

**AS-2: Search is scoped by active filters (AC 2)**
- Given the customer has selected a City, Date, Language, Format and Cinema
- When the customer submits a search term
- Then only shows matching the term and all active filters are returned.

**AS-3: Search with partial filters**
- Given only City and Date are selected and other filters are "All"
- When the customer submits a search term
- Then results are limited to the selected city and date, and unconstrained by language, format and cinema.

**AS-4: Empty state for no match (AC 3)**
- Given the customer enters a term that matches no shows within the active filters
- When the search is submitted
- Then the heading "No shows match your search" appears with the entered term, and a "Clear search" button is offered.

**AS-5: Search term persists while refining filters (AC 4)**
- Given the customer has submitted a search term and sees results
- When the customer changes or clears a filter
- Then the search term remains visible in the input and the results refresh within the new filter set.

**AS-6: Clear search**
- Given the search input contains text
- When the customer activates the "Clear search" control
- Then the input is cleared and results return to the filter-only set, with focus returned to a sensible element.

**AS-7: Accessibility of search (AC 5)**
- Given a keyboard-only or screen-reader customer
- When the customer navigates the search input, filters and results
- Then all controls are operable by keyboard, focus is visible, the results count and empty-state messages are announced politely, and contrast and target-size criteria of WCAG 2.1 AA are met.

**AS-8: Error and retry**
- Given the search request fails
- When the error is returned
- Then an inline error with a "Try again" button is shown, and activating it re-issues the search with the retained term and filters.

**AS-9: Unsupported filter value**
- Given a filter holds a value that is not supported
- When results are requested
- Then an inline error with an icon and text "This option isn't available. Please choose another." appears beneath the affected control.

**AS-10: Loading state**
- Given a search is in progress
- When results have not yet returned
- Then skeleton cards and a loading announcement are shown.

**AS-11: Navigation round trip**
- Given the customer searched and opened a movie's Show List
- When the customer selects "Back to results"
- Then Browse Shows reappears with the search term and filters preserved.

**AS-12: Platform parity**
- Given the customer uses either web or mobile
- When performing any of the scenarios above
- Then the behaviour is equivalent, within the platform-specific layout (3-column grid on desktop, 1 column and collapsible filter panel on mobile).

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| US AT-11 / AC 1 | MTB-FR-001, MTB-FR-010, MTB-FR-011 | System accepts a search term and returns matching movie shows | AS-1 |
| US AT-11 / AC 2 | MTB-FR-002, MTB-FR-005 | Results restricted to selected city, date, language, format and cinema filters | AS-2, AS-3 |
| US AT-11 / AC 3 | MTB-FR-003 | Empty-state message when the term matches no shows | AS-4 |
| US AT-11 / AC 4 | MTB-FR-004, MTB-FR-005, MTB-FR-009 | Entered search term stays visible while filters are refined | AS-5, AS-11 |
| US AT-11 / AC 5 | MTB-NFR-001, MTB-FR-006, MTB-FR-007 | Search input and results meet WCAG 2.1 AA | AS-6, AS-7 |
| US AT-11 / Description | MTB-FR-008 | Loading, error and unsupported-filter states | AS-8, AS-9, AS-10 |
| Feature 10023 / Clarification | MTB-FR-012, MTB-NFR-003 | Both web and mobile UI specs | AS-12 |
| Golden Repo `policies.md` (rule 5) | MTB-NFR-001 | Customer-facing text meets WCAG 2.1 AA | AS-7 |
| Golden Repo `nomenclature.md` | MTB-NFR-002 | ISO 8601 dates; INR shown as ₹ | AS-1, AS-2 |

## Open Questions

1. **Searchable fields:** Which fields beyond movie title are searchable (for example, cinema name, language, genre, cast)? The UI helper text currently states "Search by movie title".
2. **Matching behaviour:** Is matching case-insensitive, partial/substring, prefix, or fuzzy? How are diacritics, punctuation and multi-word terms handled?
3. **Ranking and ordering:** How are search results ordered (relevance, showtime, alphabetical)?
4. **Search trigger:** Is search submit-only, or does it also run as the customer types (live or debounced)? Is the Enter key a submit?
5. **Term constraints:** Minimum and maximum term length; handling of empty, whitespace-only and special-character terms.
6. **Filter option values:** The allowed values for City, Date (range limits, past dates), Language, Format and Cinema, and how Date defaults are chosen (the story title refers to "the selected city and date").
7. **Result size and paging:** Maximum result size, pagination or infinite scroll, and the behaviour when results exceed the maximum.
8. **API details:** Endpoint paths, HTTP methods, request/response schemas, error codes and error schema, ownership of the search service within the microservices architecture, and whether keyword search extends the show-listing query or is a separate endpoint.
9. **Authentication:** Whether anonymous (not signed-in) customers may search, and any rate limiting or abuse protection.
10. **Idempotency and caching:** Caching expectations and consistency of results with show-listing data.
11. **Search term logging:** Whether search terms are logged or retained for analytics, and if so, retention and consent under the personal data policy.
12. **Performance and availability targets:** Latency, throughput and availability expectations for search.
13. **Screen identifiers:** `S-` ids for Browse Shows and Show List, plus requirement owners required by Golden Repo policy 1.
14. **Price tiers and rounding:** Price tiers per seat category and currency rounding rules (relevant to the price displayed in results).
15. **Empty-state precedence:** When both filters and a term yield no results, which message is shown ("No shows match your filters" or "No shows match your search")?
16. **Document conventions:** `policies.md` contains authoring conventions (labelling documents as Confidential, and starting generated files with a greeting). Should these be applied by the service when composing the final spec header?

## Source References

- Feature: 10023, "Search movie shows by keyword within the selected city and date" (state: New; architecture: microservices; delivery order: api-first).
- User story: US AT-11, "Search movie shows by keyword within the selected city and date", including its five Acceptance Criteria, description and Design Prompt (Movie Show Discovery).
- User clarification from checkup: both web and mobile.
- Project feedback knowledge: mark unavailable information as "To be confirmed" and do not invent values (knowledge f97c00b9-520c-4934-b4b0-9715747d15ec).
- Golden Repo files used:
  - `policies.md` (testable requirements with owners; WCAG 2.1 AA; personal data policy)
  - `nomenclature.md` (requirement id conventions; `S-` screen prefix; ISO 8601 dates; ₹ currency)
  - `templates/BRD/brd-template.md` (BRD section outline)
  - `README.md` (programme context)
- BRD references: no separate BRD document ids were provided in the source context.