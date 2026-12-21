# Feature: Display show list with showtimes and prices for a selected movie
Status: NEW
Owner: Astra
Last Updated: 2026-12-21

Namaste Team

**Confidential**

## Summary

This feature lets a customer who has selected a movie view the list of that movie's shows, each with showtime, ticket price in INR (₹), cinema, and format, so the customer can choose a show to book. The list respects the filter state (city, date, language, format, cinema) carried over from Browse Shows. When no shows match, an empty-state message is shown. The list text and controls meet WCAG 2.1 AA.

Expected outcome: a customer can distinguish and choose between shows of the selected movie at a glance, and is clearly informed when none are available.

## Scope

**In scope**
- Display the list of shows for the customer-selected movie (US AT-12).
- Display showtime, ticket price (₹), cinema, and format for each show.
- Empty-state message when the movie has no shows for the chosen filters.
- Carrying active filters (City, Date, Language, Format, Cinema) from Browse Shows into the Show List.
- Show List screen UI states: default, loading, empty, error.
- API operation(s) to retrieve the show list for a movie, defined before UI specs (API-first).
- Web and mobile UI behavior for the Show List screen.
- WCAG 2.1 AA conformance of show list text and controls.

**Out of scope**
- Booking, seat selection, and payment after a show is selected (the "Select show" action hands off to booking, which is out of scope for this design).
- Browse/filter controls and keyword search behavior beyond how their state is carried into the Show List (covered by other stories of the Show discovery feature).
- Price tiers per seat category and currency rounding rules (not stated in source; see Open Questions).
- Test-driven development artifacts and delivery timeline estimates (explicit non-goals).

## Application Type & Platform Context

- User-selected application types: not preselected. The user confirmed in clarification: "Both web and mobile".
- User-selected architecture style: microservices.
- User-selected delivery order: api-first (API specs precede UI specs).
- The Show List screen requires separate web and mobile UI specs.

## Actors and Permissions

| Actor | Description | Permissions |
|---|---|---|
| Customer | Person browsing and selecting shows | View the show list for a selected movie. |

- Whether authentication is required to view the show list is not stated in the source (see Open Questions).
- No administrative or back-office actors are supported by the source for this story.

## Feature Development Intent

This is new feature-development work (Feature State: New; US AT-12 State: New). The behavior to build is a Show List capability: a read-only retrieval and presentation of shows for one selected movie, with showtime, price in ₹, cinema, and format, plus an empty-state. The outcome to deliver is an API contract followed by web and mobile Show List screens that let a customer compare shows and proceed to choose one.

## UI Design & Interaction Contract

Screen name and identifier: the Show List screen. Per `nomenclature.md`, screens use the `S-` prefix; the exact screen ID is To be confirmed.

### Entry and navigation
- The customer opens the Show List by selecting a show card (the card title acts as the link; the "View shows" button also opens it) on Browse Shows. The active filters carry over.
- A "Back to results" link at the top returns to Browse Shows with filters and the search term preserved.
- An "Edit filters" link returns to Browse Shows.

### Layout (desktop 1440px and mobile 390px)
- Header area: "Back to results" link; movie title (H1) with poster, language and format tags, and a short summary; active filters shown as read-only chips with an "Edit filters" link.
- Show list: a semantic list of show rows grouped by date, each group with a date subheading (H2).
- Each show row contains:
  - Showtime in prominent text (for example, "7:30 PM").
  - Price with the ₹ symbol (for example, "₹250"); a single price per show.
  - Cinema name.
  - Format tag.
  - A "Select show" button with the accessible name "Select [time] show at [cinema]".
- Desktop: table-like row layout with aligned columns. Mobile: stacked cards.

### States
| State | Behavior |
|---|---|
| Default | Several shows across cinemas listed, grouped by date. |
| Loading | Skeleton rows with a loading announcement. |
| Empty | Heading "No shows available"; text "There are no shows for this movie with your current filters."; buttons "Clear filters" and "Back to results". |
| Error | A message with a "Try again" button. |

### Copy and formatting
- Dates and times are displayed in a human-readable format (for example, "Fri, 14 Mar 2025" and "7:30 PM"); the underlying data exchange uses ISO 8601 (design annotation required on frames).
- Prices display in INR with the ₹ symbol. No price tiers or rounding rules are shown.
- Filter option values are placeholders, annotated "Values: To be confirmed".

### Accessibility (WCAG 2.1 AA)
- Text contrast at least 4.5:1; UI component contrast at least 3:1; visible focus ring on all interactive elements; touch targets at least 44x44px; no information conveyed by color alone.
- All controls are fully keyboard operable; logical tab order.
- Empty-state messages and result updates are announced via a polite live region.
- Poster images have meaningful alt text; decorative images have empty alt text.
- Focus returns to a sensible element after clearing filters.

## API Contract

Per the API-first delivery order, the Show List API contract is defined before the UI specs. The source supports the existence of a "show list endpoint" and a "show listing query" but does not state the endpoint path, method, or schema. The following captures the supported behavioral contract; exact transport details are Validate / Open Questions.

**Operation: Retrieve show list for a selected movie** (path, method, and service ownership: Validate; see Open Questions)

| Aspect | Contract (source-supported) |
|---|---|
| Input | Selected movie identifier; active filters: city, date, language, format, cinema (all optional; filters combine with AND logic). |
| Output (per show) | Movie, showtime (ISO 8601), price (amount plus INR currency), cinema, format, language, city. |
| Success, shows exist | Returns the shows for the movie matching the filters. |
| Success, no matches | Returns an empty result that the UI presents as the empty state. |
| Error | A failure that the UI presents as the error state with "Try again". |
| Date/time format | ISO 8601 in data exchange. |
| Currency | INR; displayed with ₹. |

- Results refresh when filters change or are cleared.
- Error codes, pagination, maximum result size (To be confirmed), authentication, idempotency, and response schema names are not stated in the source (see Open Questions).
- Architecture style is microservices; service boundaries are not stated (see Open Questions).

## Business Logic & Rules

- BR-1: The list contains only shows of the movie the customer selected.
- BR-2: Filtering applies all selected filters together (AND logic); no filters means all available shows for that movie.
- BR-3: Filters active on Browse Shows carry over to the Show List.
- BR-4: A single price is shown per show; price tiers per seat category and currency rounding rules are To be confirmed and must not be invented.
- BR-5: If no shows match the chosen filters, the empty-state message is displayed instead of an empty list.
- BR-6: Prices are in INR and displayed with the ₹ symbol (`nomenclature.md`).
- BR-7: Dates and times follow ISO 8601 in data exchange (`nomenclature.md`).
- BR-8: Show ordering within a date group is not stated (see Open Questions).

## Data Model & Validation

Show list item (source-supported fields only):

| Field | Description | Validation / Format |
|---|---|---|
| Movie | Selected movie | Required; must identify an existing movie. |
| Showtime | Start time of the show | ISO 8601 in data exchange; displayed human-readable. |
| Price | Ticket price | Amount plus INR currency; displayed with ₹; single price per show. |
| Cinema | Venue of the show | Displayed per show. |
| Format | Presentation format | Displayed as a tag. |
| Language | Language of the show | Displayed as a tag. |
| City | City of the cinema | Used for filtering. |

- Filter values (City, Date, Language, Format, Cinema) are placeholders; actual option values are To be confirmed.
- Unsupported filter values display an inline error beneath the affected control (for example, "This option isn't available. Please choose another.") with an error icon and text.
- Reference data sources, retention expectations, and field length constraints are not stated.

## Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| MTB-FR-001 | The system shall display a list of shows for the movie the customer selected. | AT-12 AC1 |
| MTB-FR-002 | The system shall show the showtime for each show in the list. | AT-12 AC2 |
| MTB-FR-003 | The system shall show the ticket price for each show in INR with the ₹ symbol. | AT-12 AC3 |
| MTB-FR-004 | The system shall show the cinema and format for each show so the customer can tell shows apart. | AT-12 AC4 |
| MTB-FR-005 | The system shall show an empty-state message when the selected movie has no shows for the chosen filters. | AT-12 AC5 |
| MTB-FR-006 | The system shall carry the active filters (City, Date, Language, Format, Cinema) from Browse Shows into the Show List and apply them with AND logic. | Design Prompt; AT-12 AC5 |
| MTB-FR-007 | The system shall group shows by date with a date subheading and present each show row with a "Select show" action having the accessible name "Select [time] show at [cinema]". | Design Prompt |
| MTB-FR-008 | The system shall provide "Back to results" navigation that preserves filters and the search term, and an "Edit filters" link to Browse Shows. | Design Prompt |
| MTB-FR-009 | The system shall present loading (skeleton rows) and error ("Try again") states. | Design Prompt |
| MTB-FR-010 | The system shall exchange dates and times in ISO 8601 and display them human-readably. | AT-12 Description; `nomenclature.md` |
| MTB-FR-011 | The system shall provide an API operation returning the show list for a selected movie, specified before the UI specs. | Feature constraints (api-first) |
| MTB-FR-012 | The system shall provide separate web and mobile UI specs for the Show List screen. | Feature goals; clarification |

Owner for each requirement: To be confirmed (policy: every requirement must be testable and carry an owner; owners are not stated in the source).

## Non-Functional Requirements

| ID | Requirement | Source |
|---|---|---|
| MTB-NFR-001 | Show list text and controls shall meet WCAG 2.1 AA. | AT-12 AC6; `policies.md` rule 5 |
| MTB-NFR-002 | Text contrast shall be at least 4.5:1, UI component contrast at least 3:1, touch targets at least 44x44px, with a visible focus ring and no information conveyed by color alone. | Design Prompt |
| MTB-NFR-003 | All controls shall be fully keyboard operable (Enter/Space to activate, arrow keys to navigate, Esc to close) in a logical tab order. | Design Prompt |
| MTB-NFR-004 | Empty-state and result-count messages shall be announced via a polite live region. | Design Prompt |
| MTB-NFR-005 | The layout shall be responsive for desktop (1440px) and mobile (390px). | Design Prompt |
| MTB-NFR-006 | No payment card data shall be handled by this feature (card data is never stored by CineBook). | `policies.md` rule 2 (informational; no payment in scope) |

Performance targets, availability, observability, and maximum result size are not stated (see Open Questions).

## Applicable Engineering Guidance

Non-normative engineering guidance; not promoted to requirements.

- `nomenclature.md`: Requirement IDs follow `MTB-FR-###`, `MTB-NFR-###`, `MTB-BR-###`; screens use the `S-` prefix; epics `E1`, features `F1.1`, stories `S1.1.1`; dates ISO 8601; currency INR shown as ₹.
- `policies.md`: Every requirement must be testable and carry an owner; customer-facing text meets WCAG 2.1 AA; files start with "Namaste Team" and are labeled Confidential (applied to this document).
- `templates/BRD/brd-template.md`: BRD section order (Purpose and scope, Business objectives, Stakeholders and users, Functional requirements, Non-functional requirements, Constraints and assumptions, Dependencies, Open questions). This spec follows the product-spec template structure; BRD alignment is informational.
- Project feedback knowledge: where information (dates, figures) is unavailable, mark it "To be confirmed" rather than inventing values.

## Acceptance Scenarios

**Scenario 1: Show list displayed for a selected movie (happy path)**
- Given a customer has selected a movie that has shows matching the active filters
- When the Show List screen loads
- Then the system displays the list of shows for that movie
- And each show displays its showtime, price in INR with the ₹ symbol, cinema, and format

**Scenario 2: Shows distinguishable by cinema and format**
- Given the selected movie has shows at different cinemas and formats
- When the customer views the list
- Then each show row displays its own cinema name and format tag so the shows can be told apart

**Scenario 3: Filters carried over**
- Given the customer applied filters on Browse Shows before selecting the movie
- When the Show List opens
- Then only shows matching all active filters are listed
- And the active filters appear as read-only chips with an "Edit filters" link

**Scenario 4: Empty state**
- Given the selected movie has no shows for the chosen filters
- When the Show List screen loads
- Then the system displays "No shows available" and "There are no shows for this movie with your current filters."
- And "Clear filters" and "Back to results" actions are available

**Scenario 5: Clearing filters from empty state**
- Given the empty state is displayed
- When the customer selects "Clear filters"
- Then the list refreshes without the filters
- And focus moves to a sensible element

**Scenario 6: Loading state**
- Given the show list is being retrieved
- When the request is in progress
- Then skeleton rows are displayed with a loading announcement

**Scenario 7: Error state**
- Given the show list retrieval fails
- When the failure occurs
- Then an error message with a "Try again" button is displayed
- And selecting "Try again" retries the retrieval

**Scenario 8: Back navigation preserves state**
- Given the customer is on the Show List
- When the customer selects "Back to results"
- Then Browse Shows is displayed with the filters and search term preserved

**Scenario 9: Select a show**
- Given the show list is displayed
- When the customer activates "Select 7:30 PM show at [cinema]"
- Then the customer proceeds toward booking (booking behavior out of scope)

**Scenario 10: Accessibility**
- Given the Show List is displayed
- When a keyboard-only or screen-reader user navigates it
- Then all controls are operable, focus is visible, contrast meets WCAG 2.1 AA, and empty-state/result messages are announced politely

**Scenario 11: Mobile layout**
- Given the Show List is opened at 390px width
- When it renders
- Then shows appear as stacked cards with touch targets of at least 44x44px

## Traceability Matrix

| Source ID | Requirement | Acceptance Criteria | Test Coverage |
|---|---|---|---|
| AT-12 AC1 | MTB-FR-001 | Shows listed for the selected movie | Scenario 1 |
| AT-12 AC2 | MTB-FR-002 | Showtime shown per show | Scenario 1 |
| AT-12 AC3 | MTB-FR-003, MTB-BR-006 | Price shown in INR with ₹ | Scenario 1 |
| AT-12 AC4 | MTB-FR-004 | Cinema and format shown per show | Scenarios 1, 2 |
| AT-12 AC5 | MTB-FR-005, MTB-FR-006 | Empty-state message when no shows for chosen filters | Scenarios 3, 4, 5 |
| AT-12 AC6 | MTB-NFR-001 to MTB-NFR-004 | WCAG 2.1 AA for text and controls | Scenario 10 |
| Design Prompt (navigation) | MTB-FR-007, MTB-FR-008 | Date grouping, Select show, Back/Edit filters | Scenarios 8, 9 |
| Design Prompt (states) | MTB-FR-009 | Loading and error states | Scenarios 6, 7 |
| AT-12 Description; `nomenclature.md` | MTB-FR-010 | ISO 8601 exchange, human-readable display | Scenario 1 |
| Feature constraints | MTB-FR-011, MTB-FR-012 | API-first; web and mobile UI specs | Scenarios 1, 11 |

Note: MTB-BR-006 refers to business rule BR-6 (INR/₹ display) in Business Logic & Rules.

## Open Questions

1. API contract: What are the endpoint path, HTTP method, request parameters, response schema, error codes, and owning microservice for the show list operation?
2. Authentication/authorization: Must the customer be signed in to view the show list?
3. Price tiers per seat category: Are there multiple prices per show (by seat category)? Source states "To be confirmed"; only a single price per show is displayed until resolved.
4. Currency rounding rules: What rounding applies to prices? (To be confirmed.)
5. Filter option values: What are the City, Date, Language, Format, and Cinema values? (To be confirmed.)
6. Maximum result size and pagination: What limits apply to the show list? (To be confirmed.)
7. Ordering: In what order are shows sorted within a date group (for example, by showtime)?
8. Screen ID: What is the `S-` prefixed screen identifier for the Show List screen?
9. Requirement owners: Who owns each requirement (policy requires an owner)?
10. Date range: How many days of shows are listed, and how are past shows handled?
11. Performance and availability targets for the show list response: not stated.
12. Selected-show handoff: What data and navigation does "Select show" pass to booking (out of scope but needed for interface agreement)?
13. Mobile behavior: Is mobile delivered as a native app, a responsive web app, or both? The source says "web and mobile" with responsive screens at 390px.
14. Analytics: Are any usage analytics or observability events required? None are stated.

## Source References

- Feature ID / Reference: 10024, "Display show list with showtimes and prices for a selected movie"
- User Story: AT-12, "Display show list with showtimes and prices for a selected movie" (acceptance criteria 1 to 6, description, and Design Prompt: Movie Show Discovery interaction flow and Screen 2: Show List)
- User clarification: "Both web and mobile"
- Feature generation constraints: API-first delivery order, microservices architecture, web and mobile UI specs, non-goals (no TDD artifacts, no timeline estimates)
- BRD references: none supplied beyond the BRD template structure
- Golden Repo files used:
  - `nomenclature.md`
  - `policies.md`
  - `templates/BRD/brd-template.md`
  - `README.md`
- Project feedback knowledge: business rule `knowledge:f97c00b9-520c-4934-b4b0-9715747d15ec` (mark unavailable information as "To be confirmed")