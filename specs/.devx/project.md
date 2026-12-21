# Astra Test

> Auto-generated project context for AI-assisted development.
> Last updated: 2026-12-21

**Organization:** https://artizent-team-vze17vmy.atlassian.net

## Development Methodology

This project follows **Spec-Driven Development (SDD)**.

Every feature has:
- `specs.md` — Full technical specification
- `requirements.md` — Implementation acceptance checklist
- `prompt.md` — Ready-to-use implementation prompt

## Features (3)

- **Browse and filter movie shows by city, date, language, format and cinema** (1 user stories)
- **Search movie shows by keyword within the selected city and date** (1 user stories)
- **Display show list with showtimes and prices for a selected movie** (1 user stories)

## Getting Started

1. Read this file for project context
2. Check `specs/.devx/workflow.md` for the development workflow
3. Review `specs/.devx/instruction.md` for architecture and multi-repo rules
4. Review `specs/.devx/feature-routing.json` for suggested owning and impacted repos
5. Pick a feature from `specs/.devx/features.json`
6. Open the feature's `prompt.md` and use it with your AI assistant
7. Follow the spec and requirements to implement

## Project Structure

```
specs/
  .devx/
    project.md          ← You are here
    workflow.md          ← Development workflow
    features.json        ← Feature index (machine-readable)
    tracker.json         ← Code-generation execution status
    generation.json      ← Last generation metadata
    feature-routing.json ← Suggested repo routing
    architecture.md      ← System architecture
    init.sh              ← Setup AI tool configs
  <feature-slug>/
    specs.md             ← Technical specification
    requirements.md      ← Implementation acceptance checklist
    prompt.md            ← Implementation prompt
```

## AI Tool Setup

Run the init script to configure your AI tools automatically:

```bash
bash ./specs/.devx/init.sh
```

If you want execute permissions as well:

```bash
  chmod +x ./specs/.devx/init.sh && ./specs/.devx/init.sh
```

The script lists supported AI tools, lets you choose one, and creates only that tool's config files.
