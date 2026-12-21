# Implementation Requirements Checklist

**Purpose**: Provide an implementation acceptance checklist that agents can execute one item at a time.
**Feature**: Display show list with showtimes and prices for a selected movie (Feature 10024, US AT-12)

## Functional Acceptance Criteria

- [ ] [R1] Selecting a movie opens a show list containing only the shows for that selected movie (US AT-12 AC1)
- [ ] [R2] Each show in the list displays its showtime (US AT-12 AC2)
- [ ] [R3] Each show in the list displays its ticket price in INR with the ₹ symbol, for example ₹250, as a single price per show (US AT-12 AC3)
- [ ] [R4] Each show in the list displays its cinema and format so shows can be told apart (US AT-12 AC4)
- [ ] [R5] Active Browse filters (City, Date, Language, Format, Cinema) carry over into the show list and are applied together with AND logic
- [ ] [R6] When the selected movie has no shows for the chosen filters, an empty-state message is displayed instead of an empty list (US AT-12 AC5)
- [ ] [R7] Primary path (shows found), alternate path (shows grouped across multiple dates and cinemas), and failure paths (empty result, load error) are each covered
- [ ] [R8] Selecting a show row's "Select show" action hands off to booking; booking itself is not implemented in this feature

## UI Acceptance Criteria

- [ ] [R9] Show List screen is implemented for both web and mobile as separate UI specs, per user clarification "Both web and mobile"
- [ ] [R10] Desktop (1440px) and mobile (390px) layouts are implemented
- [ ] [R11] Header area shows a "Back to results" link, the movie title as H1, poster, language and format tags, and a short summary
- [ ] [R12] "Back to results" returns to Browse with filters and search term preserved
- [ ] [R13] Active filters are summarized as read-only chips with an "Edit filters" link back to Browse
- [ ] [R14] Shows are rendered as a semantic list, grouped by date, with an H2 date subheading per group
- [ ] [R15] Each show row contains showtime, ₹ price, cinema name, format tag, and a "Select show" button with accessible name "Select [time] show at [cinema]"
- [ ] [R16] Desktop uses an aligned, table-like row layout; mobile uses stacked cards
- [ ] [R17] Separate frames/states are implemented: Default, Loading (skeleton rows), Empty, and Error
- [ ] [R18] Empty state shows the heading "No shows available", the text "There are no shows for this movie with your current filters.", and "Clear filters" and "Back to results" buttons
- [ ] [R19] Error state shows a message with a "Try again" action
- [ ] [R20] Dates and times are shown in a human-readable format (for example "Fri, 14 Mar 2025" and "7:30 PM")
- [ ] [R21] Reusable components are used or built: Show row, Format and language tag, Empty-state block, Loading skeleton, Inline error message
- [ ] [R22] Visual style is clean and neutral with a single accent color and an 8px spacing scale
- [ ] [R23] WCAG 2.1 AA is met (US AT-12 AC6; policies.md #5): text contrast of at least 4.5:1, UI component contrast of at least 3:1, visible focus ring on all interactive elements, touch targets of at least 44x44px, and no information conveyed by color alone
- [ ] [R24] All controls are fully keyboard operable, with a logical tab order
- [ ] [R25] Empty-state and results messages are announced through a polite live region
- [ ] [R26] Decorative images use empty alt text and poster images have meaningful alt text
- [ ] [R27] Focus is returned to a sensible element after clearing filters
- [ ] [R28] Price tiers per seat category and currency rounding rules are NOT displayed or invented; see Open Questions in specs.md (price tiers and rounding are "To be confirmed")

## API and Integration Acceptance Criteria

- [ ] [R29] An API operation returning the show list for a selected movie is implemented as a microservice, delivered before the UI per the API-first order
- [ ] [R30] The operation accepts the selected movie and the active filters (City, Date, Language, Format, Cinema) as inputs
- [ ] [R31] The response includes per show: movie, showtime, price (amount plus INR currency), cinema, format, language, and city
- [ ] [R32] Showtime values in data exchange follow ISO 8601 (nomenclature.md; US AT-12 description)
- [ ] [R33] Price values are returned as an amount plus INR currency, with the ₹ symbol applied only at presentation
- [ ] [R34] An empty result is returned as a successful empty list, not as an error, so the UI can render the empty state
- [ ] [R35] Error responses cover at least an unsupported filter value and a service failure, and the UI maps them to the inline error and Error states
- [ ] [R36] Exact endpoint paths, hosts, schemas, pagination, and maximum result size are NOT implemented as assumptions; they remain Open Questions (maximum result size is "To be confirmed")
- [ ] [R37] Filter option values (City, Language, Format, Cinema) are NOT invented; the UI uses labeled placeholders annotated "Values: To be confirmed" until confirmed
- [ ] [R38] Authentication and permission requirements for the show list operation are NOT implemented as assumptions; they remain an Open Question unless stated in specs.md

## Business Logic and Data Acceptance Criteria

- [ ] [R39] Filtering applies all selected filters together (AND logic); no filters returns all available shows for the selected movie
- [ ] [R40] The result list refreshes whenever a filter changes or is cleared
- [ ] [R41] Show data model includes movie, showtime (ISO 8601), price (amount plus INR currency), cinema, format, language, and city
- [ ] [R42] Each show has a single price; per-seat-category pricing is not modeled (price tiers are "To be confirmed")
- [ ] [R43] Currency rounding behavior is NOT implemented as an assumption (rounding rules are "To be confirmed")
- [ ] [R44] Shows are grouped by date for display; the ordering within a group (for example by showtime) is not specified in the source and must be confirmed rather than assumed
- [ ] [R45] Edge cases are covered: movie with no shows, filters that exclude all shows, unsupported filter value, and a service error during load

## Non-Functional Acceptance Criteria

- [ ] [R46] Customer-facing text meets WCAG 2.1 AA (policies.md #5)
- [ ] [R47] Requirement ids follow the nomenclature (`MTB-FR-001`, `MTB-NFR-001`, `MTB-BR-001`), screens use the `S-` prefix, and every requirement is testable and has an owner (nomenclature.md; policies.md #1)
- [ ] [R48] Any spec file generated for this feature begins with "Namaste Team" and is labeled Confidential at the start of the file (policies.md #6 and #7), preserving the source wording where it is misspelled
- [ ] [R49] Payment card data is not handled or stored in this feature; no payment data appears in the show list (policies.md #2)
- [ ] [R50] Seat-hold behavior (8-minute maximum, policies.md #3) is out of scope here and not implemented by this feature
- [ ] [R51] Personal data handling follows the Digital Personal Data Protection Act where applicable (policies.md #4); no personal data is introduced by the show list
- [ ] [R52] Information not stated in the source is marked "To be confirmed" and not invented (project feedback knowledge)
- [ ] [R53] The implementation stays within the cinema-ticket-booking (CineBook / MTB) domain and does not introduce an unrelated domain
- [ ] [R54] No TDD artifacts are produced in this run, per the stated constraints
- [ ] [R55] Verification steps cover the highest-risk behavior: ₹ price rendering, filter carry-over, empty state, ISO 8601 data exchange, and WCAG 2.1 AA checks (keyboard, contrast, focus, live region)
- [ ] [R56] Performance, reliability, and observability targets are NOT implemented as assumptions; no thresholds are stated in the source (see Assumptions)

## Traceability

- [ ] [R57] Every implemented change maps back to specs.md Functional Requirements, Acceptance Scenarios, or Traceability Matrix entries
- [ ] [R58] Each US AT-12 acceptance criterion (AC1 to AC6) is traceable to at least one implemented behavior and one verification step
- [ ] [R59] Every non-blocking Open Question that was implemented has a recorded decision + one-line rationale in specs/<slug>/assumptions.md (no Open Question is silently assumed)
- [ ] [R60] No BLOCKING Open Question was implemented as an assumption (a feature with an unresolved blocking question is held at needs-clarification, not completed)
- [ ] [R61] Source References cite the Golden Repo files used: policies.md, nomenclature.md, templates/BRD/brd-template.md

## Assumptions

### ASM-1
- [R62] Statement: Shows within each date group are expected to be listed in chronological order of showtime.
- [R63] Source: Inferred from the date-grouped list described in the Design Prompt; the source does not state the sort order.
- [R64] Rationale: Customers scanning showtimes expect chronological order, and it keeps the list predictable and testable.
- [R65] Potential impact: A different intended ordering (for example by cinema or price) would require changing the list and its tests.
- [R66] Confidence: medium
- [R67] Recommended resolution: Confirm the intended ordering with the product owner and record it in specs.md.

### ASM-2
- [R68] Statement: The Show List screen is entered from a show card on Browse Shows, with the movie identified by the selected card.
- [R69] Source: Inferred from the Interaction Flow ("Select movie: The customer selects a show card, which opens the Show List screen for that movie").
- [R70] Rationale: Needed to define how the selected movie reaches the show list operation; the source does not state the identifier or the mechanism.
- [R71] Potential impact: A different entry route (for example deep link or direct URL) would require additional handling of missing or invalid movie selection.
- [R72] Confidence: medium
- [R73] Recommended resolution: Confirm the movie identifier and entry routes, including behavior for an invalid or unknown movie.

## Notes

- [R74] Never resolve an Open Question silently. In an unattended run, record the chosen assumption + rationale in specs/<slug>/assumptions.md; blocking questions must instead hold the feature at needs-clarification.
- [R75] Mark an item complete only after verifying actual implementation code and behavior.
- [R76] Unresolved source details that must not be implemented as assumptions: price tiers per seat category, currency rounding rules, filter option values, maximum result size, and exact API endpoint and schema details.
- [R77] API specs are generated before UI specs (API-first), and UI specs are produced separately for web and mobile.