# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: Browse and filter movie shows by city, date, language, format and cinema (Feature 10022; User Story AT-10)

## Functional Acceptance Criteria

- [ ] [R1] The browse screen lists all available movie shows by default, with no filter required
- [ ] [R2] The customer can filter shows by city, date, language, format and cinema
- [ ] [R3] When multiple filters are selected, they are applied together (AND logic) and only shows matching all of them are returned
- [ ] [R4] When no filters are active, all available shows are returned
- [ ] [R5] Results refresh whenever the customer changes a filter
- [ ] [R6] Results refresh whenever the customer clears a single filter or uses "Clear all filters"
- [ ] [R7] An empty-state message is shown when no shows match the selected filters ("No shows match your filters"), with a "Clear all filters" action
- [ ] [R8] Selecting a show card opens the Show List screen for that movie, with the active filters carried over
- [ ] [R9] Back navigation from the Show List screen returns to Browse with the filters and search term preserved
- [ ] [R10] Primary path (filter and view results), alternate path (clear filters, combine filters), and failure paths (empty result, error with "Try again", unsupported filter value) are all covered
- [ ] [R11] Keyword search and show list behavior are implemented only to the extent needed by this story's flow; no behavior is invented beyond the source (see Open Questions below)

## UI Acceptance Criteria

- [ ] [R12] Browse Shows screen has an H1 "Browse Shows" and a results summary line (for example, "24 shows found") announced politely to screen readers
- [ ] [R13] Filter panel contains five visibly labeled controls (City, Date, Language, Format, Cinema); City, Language, Format and Cinema are selects defaulting to "All", and Date is a date picker with an accessible text-entry fallback
- [ ] [R14] Each filter control implements default, focus, open and selected states
- [ ] [R15] "Clear all filters" button is disabled when no filters or search term are active
- [ ] [R16] Active filters appear as removable chips; each chip's remove button has the accessible name "Remove filter: [value]"
- [ ] [R17] Show cards display poster placeholder, movie title, language and format tags, cinema name, next showtime and a "View shows" button; the whole card is focusable and the title acts as the link
- [ ] [R18] Results grid is 3 columns on desktop (1440px) and 1 column on mobile (390px)
- [ ] [R19] On mobile, filters are in a collapsible "Filters" panel with an "Apply" button and a badge showing the number of active filters
- [ ] [R20] Separate web and mobile UI implementations exist for the filter controls and the show list screen, as clarified by the user (both platforms)
- [ ] [R21] Browse states are implemented: default, filtered, loading (skeleton cards with loading announcement), empty, error (inline message with "Try again"), and unsupported filter value (inline error under the affected control with icon and text, not color alone)
- [ ] [R22] Show List screen shows "Back to results" link, movie title (H1), active filters as read-only chips, and an "Edit filters" link back to Browse
- [ ] [R23] Show List rows are a semantic list grouped by date with H2 date subheadings; each row shows showtime, price in ₹, cinema name, format tag, and a "Select show" button with the accessible name "Select [time] show at [cinema]"
- [ ] [R24] Show List states are implemented: default, loading (skeleton rows), empty ("No shows available" with "Clear filters" and "Back to results" buttons), and error ("Try again")
- [ ] [R25] Filter option values are rendered from the confirmed value source only; no filter option values are invented (see Open Questions)
- [ ] [R26] Existing design-system and local UI conventions are followed, including a single accent color and an 8px spacing scale

## API and Integration Acceptance Criteria

- [ ] [R27] A show listing query operation accepts optional filters for city, date, language, format and cinema and returns only shows matching all supplied filters
- [ ] [R28] The listing response carries, per show: movie, showtime, price (amount plus INR currency), cinema, format, language and city
- [ ] [R29] Dates and times in the API contract follow ISO 8601
- [ ] [R30] An unsupported filter value returns a clear, structured error that the UI can display beneath the affected control
- [ ] [R31] The API and services follow the selected microservices architecture style, and API specs are delivered before UI work (API-first)
- [ ] [R32] Exact endpoint paths, hosts, request/response schemas and service boundaries are not implemented from assumption; they follow specs.md or remain Validate / Open Questions
- [ ] [R33] Any pre-existing contracts touched by this feature remain backward-compatible unless specs.md explicitly requires a breaking change

## Business Logic and Data Acceptance Criteria

- [ ] [R34] Filter combination logic is AND across all selected filters; unselected filters ("All") impose no restriction
- [ ] [R35] Prices are displayed in INR with the ₹ symbol (for example, ₹250), showing a single price per show with no invented price tiers or rounding rules
- [ ] [R36] Human-readable date/time formats are used on screen (for example, "Fri, 14 Mar 2025", "7:30 PM") while underlying data exchange uses ISO 8601
- [ ] [R37] The maximum result size is not hard-coded or invented; it is handled per the confirmed value (see Open Questions)
- [ ] [R38] Empty results are handled as a normal state, not an error
- [ ] [R39] Filter state (city, date, language, format, cinema) persists across the Browse and Show List screens during the flow
- [ ] [R40] Data-fetch failures surface the error state with a retry action rather than failing silently

## Non-Functional Acceptance Criteria

- [ ] [R41] All customer-facing text and controls meet WCAG 2.1 AA (policies.md): text contrast of at least 4.5:1, UI component contrast of at least 3:1, visible focus ring, touch targets of at least 44x44px, and no information conveyed by color alone
- [ ] [R42] All form controls have visible text labels, not placeholder-only labels
- [ ] [R43] All controls are fully keyboard operable (Enter and Space open selects, arrow keys navigate options, Esc closes) with a logical tab order: search, filters, clear, results, cards
- [ ] [R44] Results count and empty-state messages sit in a polite live region
- [ ] [R45] Poster images have meaningful alt text and decorative images have empty alt text
- [ ] [R46] After clearing filters, focus returns to a sensible element
- [ ] [R47] Golden Repo terminology and conventions apply where this feature touches them: dates ISO 8601, currency INR shown as ₹, screen ids with the `S-` prefix, and requirement ids `MTB-FR-###`, `MTB-NFR-###`, `MTB-BR-###` (nomenclature.md)
- [ ] [R48] Every requirement implemented is testable and has an owner (policies.md)
- [ ] [R49] Generated files comply with the Golden Repo file-labeling policies in policies.md: each file starts with the required greeting line and carries the required confidentiality label as written there
- [ ] [R50] The implementation does not introduce an unrelated domain (for example, seat holds, payment card handling and booking are out of scope for this feature)
- [ ] [R51] Tests or verification steps cover the highest-risk behavior: AND-combined filtering, filter clearing and refresh, empty state, unsupported filter value, error/retry, and accessibility checks

## Traceability

- [ ] [R52] Every implemented change maps back to specs.md Functional Requirements, Acceptance Scenarios, or Traceability Matrix entries
- [ ] [R53] Each of the six AT-10 acceptance criteria (list shows, filter by five dimensions, combined filters, refresh on change/clear, empty-state message, WCAG 2.1 AA) maps to at least one implemented and verified behavior
- [ ] [R54] Every non-blocking Open Question that was implemented has a recorded decision plus a one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R55] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)

## Open Questions (do not implement as assumptions)

- [ ] [R56] OQ-1: Specific filter option values (cities, languages, formats, cinemas, date range) are "To be confirmed" in the source; do not hard-code or invent them. Use the confirmed values source, or the labeled placeholders annotated "Values: To be confirmed"
- [ ] [R57] OQ-2: The maximum result size is "To be confirmed" in the source; do not invent a limit, paging behavior or truncation rule
- [ ] [R58] OQ-3: Searchable fields beyond movie title, search ranking and matching rules are "To be confirmed"; do not invent them
- [ ] [R59] OQ-4: Price tiers per seat category and currency rounding rules are "To be confirmed"; do not invent them

## Assumptions

- [R60] (none)

## Notes

- [R61] Never resolve an Open Question silently. In an unattended run, record the chosen assumption plus rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R62] Mark an item complete only after verifying actual implementation code and behavior.
- [R63] Source References: policies.md (WCAG 2.1 AA, testable requirements with owners, file labeling), nomenclature.md (ISO 8601, ₹, `S-` screen ids, requirement ids), README.md (programme context: Online Movie Tickets Booking, project code MTB).