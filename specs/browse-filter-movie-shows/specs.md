# Feature: Browse and filter movie shows by city, date, language, format and cinema
Status: NEW
Owner: Astra
Last Updated: 2026-12-21

Namaste Team

**Confidential**

## Summary

Customers need to find movie shows relevant to them without scanning every available show. This feature lets a customer browse available movie shows and narrow them by **city, date, language, format and cinema**. Selected filters combine (AND logic), and the results refresh whenever a filter changes or is cleared. When nothing matches, the customer sees an empty-state message. The Browse Shows screen is part of a unified discovery flow (browse and filter, search within filtered results, open a movie's show list) in which the active filter state carries through every step.

Expected outcome: a customer can reach a relevant, filtered list of shows in a few interactions on both web and mobile, with customer-facing text and controls meeting WCAG 2.1 AA.

This spec covers user story **AT-10**. Related discovery capabilities (keyword search, show list with showtimes and prices) appear here only where they affect the browse/filter contract, because the shared filter state carries across them.

## Scope

**In scope**
- Listing available movie shows on the Browse Shows screen, with all shows loaded by default and no filter required.
- Filtering by City, Date, Language, Format and Cinema, individually or in combination.
- Refreshing results when a filter changes or is cleared, plus a "Clear all filters" action.
- Empty-state behavior when no shows match the active filters.
- Retaining the active filter state when navigating forward to the Show List screen and back.
- API contract for the show listing query with filters (delivered before UI, per API-first order).
- UI behavior for the filter controls and browse results on **both web and mobile**.
- WCAG 2.1 AA conformance of browse and filter controls and text.

**Out of scope**
- Booking, seat selection, checkout and payment (the customer proceeds to booking after choosing a show; that flow is out of scope).
- Test-driven development artifacts.
- Delivery timeline estimates.
- Definition of specific filter option values and maximum result size (To be confirmed; see Open Questions).
- Full definition of keyword search ranking and matching, and Show List screen detail, which belong to sibling stories of the Show discovery feature. They are referenced here only for shared filter-state behavior.

## Application Type & Platform Context

- User-selected architecture style: **microservices**.
- User-selected delivery order: **api-first** (API specs precede UI specs).
- Application types: none were preselected in job settings. The user clarified in the checkup that the UI is required for **both web and mobile**. A heuristic hint suggested "mixed", which is non-normative and not treated as source evidence.
- Separate web and mobile UI specs are required for the filter controls and browse results. Layout references: desktop 1440px and mobile 390px.

## Actors and Permissions

| Actor | Description | Permissions / Constraints |
|---|---|---|
| Customer | End user browsing and filtering shows | Can browse, filter, clear filters and open a show list. |

- Whether browsing requires authentication is not stated in the source (see Open Questions).
- No administrator or back-office actors are supported by this source.

## Feature Development Intent

This is new feature-development work (Feature State: New, Story State: New). The delivered behavior must let a customer discover shows through combinable filters, with results that update on every filter change and a clear empty state when nothing matches. The API contract is defined first and the web and mobile UI specs consume it. The outcome is a browse experience where the filter state is the single source of truth carried into search and show-list steps.

## UI Design & Interaction Contract

The Browse Shows screen follows the design prompt for story AT-10. Screen identifiers should use the `S-` prefix per `nomenclature.md`; exact screen IDs are To be confirmed.

### Screen: Browse Shows

**Header:** Application name and page title (H1) "Browse Shows".

**Filter panel**
- Five labeled controls: **City, Date, Language, Format, Cinema**.
- City, Language, Format and Cinema are select dropdowns with default option "All". Date is a date picker with an accessible text-entry fallback.
- Each control exposes default, focus, open and selected states.
- All controls have visible text labels (not placeholder-only).
- "Clear all filters" text button, disabled when no filters or search term are active.
- Active filters appear as removable chips below the panel. Each chip's remove button has the accessible name "Remove filter: [value]".
- **Desktop:** filters are a horizontal row.
- **Mobile:** filters sit in a collapsible "Filters" panel with an "Apply" button inside the panel and a badge on the "Filters" button showing the number of active filters.

**Search bar (shared context only):** a labeled "Search shows" input sits above the filters; the entered term stays visible while filters change. Detailed search behavior belongs to the search story.

**Results area**
- Results summary line (e.g., "24 shows found") announced politely to screen readers.
- Grid of show cards: 3 columns on desktop, 1 column on mobile. Each card contains a poster placeholder, movie title, language and format tags, cinema name, next showtime and a "View shows" button. The whole card is focusable and the title acts as the link.

**Required states (separate frames)**
| State | Behavior |
|---|---|
| Default | All shows listed, no filters active. |
| Filtered | Active filters and chips visible, results narrowed. |
| Loading | Skeleton cards with a loading announcement. |
| Empty (filters) | Heading "No shows match your filters"; supporting text "Try changing or clearing your filters or search term"; a "Clear all filters" button. |
| Error | Inline error message with a "Try again" button. |
| Unsupported filter value | Inline error beneath the affected control, e.g., "This option isn't available. Please choose another.", shown with an error icon and text (not color alone). |

**Navigation:** selecting a show card opens the Show List screen for that movie with active filters carried over. Back navigation from Show List returns to Browse with filters and search term preserved.

### Accessibility (WCAG 2.1 AA)
- Text contrast at least 4.5:1; UI component contrast at least 3:1.
- Visible focus ring on all interactive elements.
- Touch targets at least 44x44px.
- No information conveyed by color alone.
- Logical tab order: search, filters, clear, results, then cards.
- Full keyboard operability (Enter/Space opens selects, arrow keys navigate options, Esc closes).
- Results count and empty-state messages are in a polite live region.
- Decorative images use empty alt text; poster images have meaningful alt text.
- Focus returns to a sensible element after clearing filters.

### Display formats
- Dates shown human-readable (e.g., "Fri, 14 Mar 2025") and times as "7:30 PM"; underlying data exchange uses ISO 8601.
- Prices shown in INR with the ₹ symbol (e.g., ₹250); a single price per show.

## API Contract

The source specifies that API specs for the show listing query are produced before UI specs. It does **not** specify endpoint paths, HTTP methods, schemas, pagination or error codes. The following states only the **behavioral contract** supported by the source; concrete endpoint definitions are Open Questions.

**Operation: List/query shows with filters**
- **Inputs (filter criteria):** city, date, language, format, cinema. Every filter is optional; omitting all filters returns all available shows.
- **Date input/output format:** ISO 8601.
- **Filter semantics:** all supplied filters are combined with AND logic; only shows matching every supplied filter are returned.
- **Output (per show, as needed for the Browse card):** movie, showtime (ISO 8601), cinema, format, language, city. Price (amount plus INR currency) is part of the show data model per the design notes.
- **Result when no shows match:** a successful response containing zero shows, which the client renders as the empty state (not an error).
- **Unsupported filter value:** the system must signal that the provided value is not supported so the client can show the inline "This option isn't available" message. Exact status code and error body are To be confirmed.
- **Errors:** a failure must be distinguishable from an empty result so the client can render the Error state with "Try again".
- **Idempotency:** the listing query is a read operation; repeated identical queries return equivalent results absent data changes.
- **Authorization:** not stated (see Open Questions).

Keyword search and the movie show-list endpoint are separate API operations in the wider feature. They must accept the same filter state so search stays scoped to active filters. Their details are out of scope here.

## Business Logic & Rules

- **BR-1:** With no filters selected, the system returns all available shows.
- **BR-2:** Multiple selected filters are applied together (AND). Only shows matching all selected filters are returned.
- **BR-3:** Changing or clearing any filter refreshes the results to reflect the new filter state.
- **BR-4:** "Clear all filters" resets City, Date, Language, Format and Cinema to their defaults (and clears the search term per the design flow).
- **BR-5:** When no shows match, the system displays an empty-state message with a clear-filters action rather than a blank or error view.
- **BR-6:** The active filter state persists when the customer navigates to the Show List screen and back.
- **BR-7:** Keyword search (sibling story) is scoped by the currently active city, date and other filters.
- **BR-8:** Where information is not available in the source (e.g., filter option values, maximum result size), it is marked "To be confirmed" and not invented.

## Data Model & Validation

**Show discovery data (fields supported by the source):** movie, showtime (ISO 8601), price (amount plus INR currency), cinema, format, language, city.

**Filter state:** city, date, language, format, cinema. Each is optional, with default "All".

**Validation**
- Dates use ISO 8601 in data exchange.
- Currency is INR, displayed as ₹.
- A filter value outside the supported set is rejected with an inline, text-based error message.
- Filter option value sets: **To be confirmed**.
- Maximum result size: **To be confirmed**.
- Searchable fields beyond movie title, ranking and matching: **To be confirmed**.

## Functional Requirements

Requirement IDs follow the `MTB-FR-###` convention from `nomenclature.md`. Each requirement must be testable and carry an owner (per `policies.md`); owners are To be confirmed.

| ID | Requirement | Owner |
|---|---|---|
| MTB-FR-001 | The system shall list available movie shows to the customer on the Browse Shows screen, loading all shows by default with no filter required. | To be confirmed |
| MTB-FR-002 | The system shall allow the customer to filter shows by city. | To be confirmed |
| MTB-FR-003 | The system shall allow the customer to filter shows by date. | To be confirmed |
| MTB-FR-004 | The system shall allow the customer to filter shows by language. | To be confirmed |
| MTB-FR-005 | The system shall allow the customer to filter shows by format. | To be confirmed |
| MTB-FR-006 | The system shall allow the customer to filter shows by cinema. | To be confirmed |
| MTB-FR-007 | The system shall apply multiple selected filters together and return only shows that match all of them. | To be confirmed |
| MTB-FR-008 | The system shall refresh the results when the customer changes or clears a filter. | To be confirmed |
| MTB-FR-009 | The system shall provide a "Clear all filters" action that resets all filters, disabled when no filters or search term are active. | To be confirmed |
| MTB-FR-010 | The system shall display active filters as removable chips with accessible remove buttons. | To be confirmed |
| MTB-FR-011 | The system shall show an empty-state message with a clear-filters action when no shows match the selected filters. | To be confirmed |
| MTB-FR-012 | The system shall display loading, error and unsupported-filter-value states as defined in the UI contract. | To be confirmed |
| MTB-FR-013 | The system shall preserve active filters when navigating to the Show List screen and back. | To be confirmed |
| MTB-FR-014 | The system shall expose a show listing query that accepts the five filters and returns matching shows, delivered before the UI specs. | To be confirmed |
| MTB-FR-015 | The system shall provide separate web and mobile UI specifications for the filter controls and browse results. | To be confirmed |

## Non-Functional Requirements

| ID | Requirement | Owner |
|---|---|---|
| MTB-NFR-001 | Browse and filter controls and customer-facing text shall meet WCAG 2.1 AA (contrast, focus visibility, touch target size, keyboard operability, non-color-only information). | To be confirmed |
| MTB-NFR-002 | Dates in data exchange shall follow ISO 8601; currency shall be INR displayed as ₹. | To be confirmed |
| MTB-NFR-003 | Results count and empty-state messages shall be announced to assistive technology via a polite live region. | To be confirmed |
| MTB-NFR-004 | The layout shall be responsive, with defined desktop (1440px) and mobile (390px) layouts. | To be confirmed |
| MTB-NFR-005 | Performance, availability and scalability targets: **To be confirmed** (not stated in the source). | To be confirmed |

## Applicable Engineering Guidance

The following items are non-normative engineering guidance and do not create requirements:

- **Non-normative engineering guidance, `nomenclature.md`:** use requirement IDs `MTB-FR-###` / `MTB-NFR-###` / `MTB-BR-###`; screens use the `S-` prefix; epics `E1`, features `F1.1`, stories `S1.1.1`; dates ISO 8601; currency INR shown as ₹.
- **Non-normative engineering guidance, `policies.md`:** every requirement must be testable and carry an owner; customer-facing text must meet WCAG 2.1 AA. Other policies in the file (payment card tokenisation, 8-minute seat hold, personal data handling) do not apply to browse and filter and are not applied here.
- **Non-normative engineering guidance, `templates/BRD/brd-template.md`:** BRD section order (Purpose and scope through Open questions) is available for BRD artifacts and is not applied to this spec's structure.

## Acceptance Scenarios

**Scenario 1: Browse shows by default**
- Given the customer opens the Browse Shows screen
- When the screen loads
- Then all available shows are listed and no filter is required

**Scenario 2: Filter by a single attribute**
- Given the Browse Shows screen is displayed
- When the customer selects a city
- Then only shows in that city are listed and a chip for the selection appears

**Scenario 3: Combine multiple filters**
- Given the customer has selected a city and a language
- When the customer also selects a format
- Then only shows matching city, language and format are returned

**Scenario 4: Change a filter**
- Given filters are applied
- When the customer changes the date
- Then the results refresh to match the new filter set

**Scenario 5: Clear a filter**
- Given a filter chip is active
- When the customer removes the chip
- Then the results refresh without that filter

**Scenario 6: Clear all filters**
- Given multiple filters are active
- When the customer chooses "Clear all filters"
- Then all filters reset to "All" and the full show list is displayed

**Scenario 7: No matching shows**
- Given the customer selects a filter combination with no matching shows
- When the results refresh
- Then the message "No shows match your filters" appears with a "Clear all filters" button

**Scenario 8: Unsupported filter value**
- Given a filter value that is not supported
- When the customer submits it
- Then an inline text error "This option isn't available. Please choose another." appears beneath the control, with an error icon

**Scenario 9: Service error**
- Given the show listing request fails
- When the results area attempts to load
- Then an inline error message with a "Try again" button is shown instead of results or the empty state

**Scenario 10: Loading state**
- Given a results request is in progress
- When the results are not yet available
- Then skeleton cards and a loading announcement are shown

**Scenario 11: Filters preserved across navigation**
- Given the customer has active filters
- When the customer opens a show card and then chooses "Back to results"
- Then Browse is shown with the same filters applied

**Scenario 12: Keyboard and screen-reader operation**
- Given the customer uses only a keyboard and a screen reader
- When the customer operates the filters and clears them
- Then all controls are reachable and operable, the results count is announced politely, and focus returns to a sensible element after clearing

**Scenario 13 (mobile): Filter panel**
- Given the customer is on a 390px viewport
- When the customer opens the collapsible "Filters" panel and applies selections with "Apply"
- Then the results refresh and the "Filters" button badge shows the number of active filters

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AT-10 | MTB-FR-001 List available shows by default | System lists available movie shows to the customer on the browse screen | Scenario 1 |
| AT-10 | MTB-FR-002..006 Filter by city, date, language, format, cinema | System allows the customer to filter shows by city, date, language, format and cinema | Scenarios 2, 4 |
| AT-10 | MTB-FR-007 Combine filters (AND) | System applies multiple selected filters together and returns only shows that match all of them | Scenario 3 |
| AT-10 | MTB-FR-008, MTB-FR-009, MTB-FR-010 Refresh on change/clear | System refreshes the results when the customer changes or clears a filter | Scenarios 4, 5, 6 |
| AT-10 | MTB-FR-011 Empty state | System shows an empty-state message when no shows match the selected filters | Scenario 7 |
| AT-10 | MTB-FR-012 Loading, error, unsupported-value states | Design prompt state frames (supports the criteria above) | Scenarios 8, 9, 10 |
| AT-10 | MTB-FR-013 Preserve filters across navigation | Design prompt interaction flow (supports the criteria above) | Scenario 11 |
| AT-10 | MTB-FR-014 Show listing query API | Supports all functional criteria; API-first delivery constraint | Scenarios 1 to 8 (via API) |
| AT-10 | MTB-FR-015 Separate web and mobile UI specs | User clarification: both web and mobile | Scenario 13 and Scenarios 1 to 12 on both platforms |
| AT-10 | MTB-NFR-001 WCAG 2.1 AA | Browse and filter controls and text meet WCAG 2.1 AA | Scenario 12 |
| AT-10 | MTB-NFR-002 ISO 8601 and INR | Description: dates ISO 8601 in data exchange | API contract validation |

## Open Questions

1. **Filter option values:** What are the allowed values for City, Language, Format and Cinema, and where does each list come from? (Source marks them "To be confirmed".)
2. **Maximum result size:** What is the maximum number of shows returned, and is pagination or infinite scroll required?
3. **API definition:** What are the endpoint paths, HTTP methods, request and response schemas, error codes and status codes for the show listing query? None are stated in the source.
4. **Authentication:** Does browsing require a signed-in customer, or is it public?
5. **Filter dependencies:** Are filters dependent (e.g., Cinema options limited by selected City), or independent?
6. **Date filter semantics:** Is Date a single day or a range? What is the default (all dates or today)? How are past dates handled?
7. **Sort order:** What is the default ordering of shows in results?
8. **Search interaction:** Which fields does keyword search cover beyond movie title, and what are the matching and ranking rules? (Only the scoping rule to active filters is stated.)
9. **Price display:** Are price tiers by seat category or rounding rules required? (The design uses a single price per show; tiers and rounding are To be confirmed.)
10. **Requirement owners:** Who owns each requirement, as required by policy that every requirement carries an owner?
11. **Screen IDs:** What are the `S-` screen identifiers for Browse Shows and Show List?
12. **Non-functional targets:** What are the response time, availability and concurrency targets for the listing query?
13. **Analytics and observability:** Are any analytics events or logging requirements needed for filter usage? (None stated.)
14. **Localization:** Are languages beyond English required for customer-facing text?
15. **Document labeling and title conventions:** Policies in `policies.md` ask for the generated document to begin with "Namaste Team" and be labeled Confidential. These are reflected at the top of this spec. Confirm whether the downstream metadata block added by the service should preserve them.

## Source References

- **Feature:** 10022: Browse and filter movie shows by city, date, language, format and cinema
- **User story:** AT-10: Browse and filter movie shows by city, date, language, format and cinema (acceptance criteria and design prompt, including the unified interaction flow, Browse Shows and Show List screen definitions, and accessibility annotations)
- **User clarification (checkup):** Both web and mobile
- **Job settings:** Architecture style: microservices; delivery order: api-first
- **Golden Repo files used:**
  - `policies.md` (testable requirements with owners; WCAG 2.1 AA for customer-facing text; document header and labeling conventions)
  - `nomenclature.md` (requirement ID formats, `S-` screen prefix, ISO 8601 dates, INR shown as ₹)
  - `templates/BRD/brd-template.md` (BRD section order, referenced as non-normative guidance)
  - `README.md` (programme context: Online Movie Tickets Booking, project code `MTB`)
- **Project feedback knowledge:** unavailable details such as dates and figures are marked "To be confirmed" and not invented