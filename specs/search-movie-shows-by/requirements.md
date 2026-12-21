# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: Search movie shows by keyword within the selected city and date (Feature 10023, User Story AT-11)

## Functional Acceptance Criteria

- [ ] [R1] The system accepts a search term from the customer and returns the matching movie shows (AT-11 AC1)
- [ ] [R2] Search results are restricted to the active city, date, language, format and cinema filters, applied together (AND logic) (AT-11 AC2)
- [ ] [R3] With no filters active, search runs across all available shows
- [ ] [R4] When the search term matches no shows, an empty-state message is shown (AT-11 AC3)
- [ ] [R5] The entered search term stays visible in the search input while the customer refines filters, and results refresh on each filter change or clear (AT-11 AC4)
- [ ] [R6] "Clear all filters" resets the filters and search term; it is disabled when no filter or search term is active
- [ ] [R7] Selecting a show card opens the Show List screen for that movie with the active filters carried over; "Back to results" returns to Browse with filters and the search term preserved
- [ ] [R8] The Show List screen displays each show's showtime, price in ₹, cinema and format, grouped by date, with an empty state when no shows match
- [ ] [R9] Searchable fields beyond movie title, and search ranking and matching behavior: Open Question (see Business Logic section). Do not implement these as assumptions.

## UI Acceptance Criteria

- [ ] [R10] Browse Shows screen includes a labeled "Search shows" input with a leading search icon, a "Search" submit button, and a clear (x) button (accessible name "Clear search") shown only when text is present
- [ ] [R11] Helper text states "Search by movie title"; any other searchable field is not exposed in the UI until the Open Question is resolved
- [ ] [R12] The City, Date, Language, Format and Cinema controls have visible text labels; the select controls default to "All" and Date is a date picker with an accessible text-entry fallback
- [ ] [R13] Each filter control implements default, focus, open and selected states
- [ ] [R14] Active filters appear as removable chips whose remove buttons have the accessible name "Remove filter: [value]"
- [ ] [R15] The results summary (for example, "24 shows found") is announced politely to screen readers
- [ ] [R16] Show cards are displayed in a 3-column grid on desktop (1440px) and 1 column on mobile (390px); each card shows poster placeholder, title, language and format tags, cinema name, next showtime and a "View shows" button
- [ ] [R17] Browse Shows implements these states: default, filtered, search with filters, loading (skeleton cards), empty, search empty, error with "Try again", and unsupported filter value (inline message with icon and text, not color alone)
- [ ] [R18] The empty state shows the heading "No shows match your filters" with a "Clear all filters" button; the search empty state shows "No shows match your search" with the entered term and a "Clear search" button
- [ ] [R19] Show List screen implements default, loading, empty ("No shows available" with "Clear filters" and "Back to results") and error states; rows use a semantic list, table-like on desktop and stacked cards on mobile
- [ ] [R20] Each "Select show" button has the accessible name "Select [time] show at [cinema]"
- [ ] [R21] Separate web and mobile UI implementations are delivered for the filter controls, search input and results, and the show list screen
- [ ] [R22] Filter option values are not hardcoded beyond clearly labeled placeholders marked "Values: To be confirmed" (see Open Questions)
- [ ] [R23] Dates and times display in a human-readable format in the UI, and prices display as ₹ with a single price per show
- [ ] [R24] Screen identifiers follow the `S-` prefix convention (nomenclature.md)

## API and Integration Acceptance Criteria

- [ ] [R25] A show listing query endpoint accepts the city, date, language, format and cinema filters and returns the matching shows
- [ ] [R26] A keyword search operation accepts a search term and is scoped by the active filters
- [ ] [R27] A show list endpoint returns shows for a selected movie with showtime, price (amount plus INR currency), cinema, format, language and city
- [ ] [R28] Dates and times in API requests and responses use ISO 8601 (nomenclature.md)
- [ ] [R29] The API specs are produced and implemented before the UI specs, and the services follow the microservices architecture style
- [ ] [R30] Error responses cover an unsupported filter value and a service failure, and the client can display the error state with "Try again"
- [ ] [R31] Exact endpoint paths, hosts, schemas and service boundaries not stated in the source are marked Validate or left as Open Questions, not invented
- [ ] [R32] Maximum result size and pagination behavior: Open Question. Do not implement as an assumption.

## Business Logic and Data Acceptance Criteria

- [ ] [R33] Filters are combined with AND logic; no active filters means all available shows are returned
- [ ] [R34] Keyword search is applied on top of the active filters, never across the full unfiltered catalogue
- [ ] [R35] The show data model includes movie, showtime (ISO 8601), price (amount plus INR currency), cinema, format, language and city
- [ ] [R36] The searchable fields beyond movie title and the search ranking and matching behavior (for example, partial or case-insensitive matching) are not implemented until the Open Questions are resolved
- [ ] [R37] The filter option values, price tiers per seat category, and currency rounding rules are not invented; each remains an Open Question until confirmed
- [ ] [R38] An unsupported filter value is rejected with a clear message, without breaking the current results
- [ ] [R39] Empty results, a loading failure and an invalid input are handled without an unhandled error

## Non-Functional Acceptance Criteria

- [ ] [R40] Search input and results meet WCAG 2.1 AA (AT-11 AC5; policies.md rule 5): text contrast of at least 4.5:1, UI component contrast of at least 3:1, a visible focus ring, touch targets of at least 44x44px, and no information conveyed by color alone
- [ ] [R41] All controls are fully keyboard operable (Enter and Space to open selects, arrow keys to navigate options, Esc to close), with a logical tab order of search, filters, clear, results, then cards
- [ ] [R42] The results count and empty-state messages are in a polite live region; focus returns to a sensible element after clearing filters
- [ ] [R43] Poster images have meaningful alt text and decorative images have empty alt text
- [ ] [R44] No payment card data is stored or handled by this feature (policies.md rule 2); booking and seat holds are out of scope
- [ ] [R45] Any personal data handled follows the consent and deletion rules in policies.md rule 4
- [ ] [R46] Every generated file starts with "Namaste Team" and carries a "Confidential" label at the top (policies.md rules 6 and 7)
- [ ] [R47] Every requirement is testable and has an owner (policies.md rule 1); requirement IDs follow `MTB-FR-###`, `MTB-NFR-###` and `MTB-BR-###` (nomenclature.md)
- [ ] [R48] The implementation does not introduce an unrelated domain
- [ ] [R49] Tests or verification steps cover the highest-risk behavior: filter scoping of search results, empty states, retention of the search term across filter changes, and keyboard and screen-reader operation
- [ ] [R50] No test-driven development artifacts are generated for this run, per the source constraint

## Traceability

- [ ] [R51] Every implemented change maps back to AT-11 acceptance criteria, Functional Requirements, or the Design Prompt in the source context
- [ ] [R52] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R53] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R54] Source references cite the Golden Repo files used: policies.md, nomenclature.md and templates/BRD/brd-template.md

## Assumptions

### ASM-1
- [R55] Statement: The browse and search flow is implemented as two screens (Browse Shows, Show List) with search embedded in the Browse Shows screen.
- [R56] Source: Design Prompt in the AT-11 description (Interaction Flow and Screen 1).
- [R57] Rationale: The Design Prompt specifies two screens, and the AT-11 user story does not define a separate search screen.
- [R58] Potential impact: A separate search screen would change the navigation and component structure.
- [R59] Confidence: high
- [R60] Recommended resolution: Confirm with the product owner.

### ASM-2
- [R61] Statement: Results refresh automatically on each filter change, while search runs on explicit submit via the "Search" button.
- [R62] Source: Design Prompt ("results refresh on each change"; "types a term into the search input and submits it").
- [R63] Rationale: The Design Prompt describes automatic refresh for filters and submit-based search.
- [R64] Potential impact: Type-ahead search would change the API call frequency and the UI behavior.
- [R65] Confidence: medium
- [R66] Recommended resolution: Confirm that search runs on submit and not as type-ahead.

## Notes

- [R67] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R68] Open Questions carried from the source (all marked "To be confirmed" and not to be implemented as assumptions): searchable fields beyond movie title, search ranking and matching behavior, filter option values, maximum result size, price tiers per seat category, and currency rounding rules.
- [R69] Mark an item complete only after verifying actual implementation code and behavior.