# Artist Portfolio MVP

## Purpose

A small, spec-first pilot for Devin to generate frontend, backend, and tests using the existing Angular + Java Team Harness. Keep implementation focused on the agreed MVP to limit token and ACU consumption.

## Documentation

- [MVP requirements](01-mvp-requirements.md): product scope, content model, and exclusions.
- [Development and completion criteria](02-development-and-completion.md): harness constraints, delivery gates, and definition of done.
- [User stories](user-stories/README.md): individually scoped stories with acceptance criteria and test scenarios.

## Confirmed decisions

- One artist and one preconfigured administrator account.
- Public browsing without visitor accounts.
- European Portuguese by default, with English available.
- Artist-written translations, not automatic translation.
- Portfolio projects support multiple images and optional YouTube/Vimeo links.
- Store listings are independent from portfolio projects.
- Prices are in EUR; listings are available or sold.
- Purchase enquiries use an email link; no checkout or order processing.
- The existing harness determines the technical stack and environment.

## Using this specification

1. Review the requirements and approve the implementation decisions listed in the development criteria.
2. Model and approve the backend-owned OpenAPI contract before implementing dependent features.
3. Implement stories in dependency order, reusing shared components and test fixtures.
4. Evaluate the acceptance criteria and shared definition of done before delivery.

These files are a proposed development baseline, not evidence that implementation or human approval has occurred.
