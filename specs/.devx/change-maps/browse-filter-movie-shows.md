# Change Map - Browse and filter movie shows by city, date, language, format and cinema

> Advisory implementation map for IDE code generation. Verify all paths and ownership in the actual workspace before editing.

- Feature slug: `browse-filter-movie-shows`
- Suggested owner repo type: `api`
- Impacted repo types: `api`, `ui`, `worker`, `shared-lib`
- Confidence: 0.55

## Read First

- `specs/.devx/project-context.md`
- `specs/.devx/current-state.md`
- `specs/.devx/implementation-check.md`
- `specs/.devx/change-maps/browse-filter-movie-shows.md`
- `specs/.devx/guidance/golden-repo-guidelines.md`
- `specs/browse-filter-movie-shows/specs.md`
- `specs/browse-filter-movie-shows/requirements.md`
- `specs/browse-filter-movie-shows/prompt.md`

## Candidate Areas

- UI screens/components
- API routes/services
- Data model/persistence
- Authentication/authorization
- Background work/events
- Tests

## Existing Code Search Hints

- Search the discovered workspace for existing ui screens/components before creating new code.
- Search the discovered workspace for existing api routes/services before creating new code.
- Search the discovered workspace for existing data model/persistence before creating new code.
- Search the discovered workspace for existing authentication/authorization before creating new code.
- Search the discovered workspace for existing background work/events before creating new code.
- Search the discovered workspace for existing tests before creating new code.

## Tests To Inspect

- Existing unit tests near candidate implementation files
- Existing integration/API tests for related routes or services
- Existing UI/e2e tests for related screens or flows

## Constraints

- Verify every suggested path in the actual IDE workspace before editing.
- Prefer extending existing modules over creating parallel implementations.
- Existing code patterns override generic guidance when they conflict.
- Do not create a new repo or major folder structure unless the spec explicitly requires it.

## Routing Rationale

- Specs home defaults to the api repo because delivery order is API-first.
- Feature includes both UI and backend signals, so the api repo is the default owner and the other side is marked as impacted.
