# Development and Completion Criteria

## 1. Technical baseline

Use the existing Angular + Java Team Harness. Do not introduce a replacement stack or additional infrastructure unless necessary and approved.

The default layout is two application repositories:

- Backend owns the hand-written OpenAPI contract and functional/architecture documentation.
- Maven generates Java DTOs and the TypeScript client consumed by Angular.

A separate contracts repository is an explicit alternative, not the default for this pilot. Place this documentation in the backend repository when integrating it with the harness.

## 2. Mandatory harness conventions

- Apply `coding-guidelines` to all implementation work.
- Apply Socket Pattern to Angular screens and Java business boundaries.
- Use `backend-security-review` for Java backend review.
- Use `conventional-commit` only when a commit is explicitly authorized.
- Do not automatically commit, push, or approve changes.

The Devin adapter is unvalidated until this pilot is completed; report adapter or harness failures rather than bypassing gates.

## 3. Contract-first implementation

Before implementing dependent behavior, model and obtain human approval for the backend-owned OpenAPI contract.

The contract must describe:

- Public reads and authenticated content-management operations.
- Authentication/session behavior and authorization/error responses.
- Localization fields and language-selection behavior.
- Category/subcategory metadata and store availability.
- Price representation and EUR formatting inputs.
- Image upload/removal and video-link fields.
- Required fields, supported formats, limits, defaults, and validation responses.
- Backend-provided configuration and constraints required to render the UI.

All business formulas, constants, limits, defaults, and business-rule validations belong in the backend. Angular presents/formats data, collects input, and calls the generated client. Socket viewmodels own UI state, not business rules.

Missing contract data reopens the model/approval step. Do not insert hard-coded frontend business defaults or validations as a workaround.

## 4. Decisions to approve during modeling

These are intentionally unresolved implementation details, not permission to expand scope:

| Decision | Required outcome |
|---|---|
| Authentication | Select a harness-compatible approach, secure credential provisioning, session expiration, and logout behavior. |
| Persistence | Select the database and image storage supported by the environment; document restart persistence. |
| Media | Define allowed image formats, upload/count limits, accessibility metadata, ordering/cover behavior, and supported YouTube/Vimeo URL forms. |
| Content validation | Define bilingual field requiredness, text lengths, price precision/range, and applicable category constraints. |
| Localization | Define locale propagation, language retention, missing-translation behavior, and approved public labels. |
| Contact configuration | Define how the artist email is configured and exposed for purchase enquiries. |
| Collection behavior | Define deterministic display order; avoid adding pagination unless the pilot needs it. |
| Visual baseline | Approve a minimal layout and sample content; do not make real branding a blocker. |

Use the simplest harness-compatible options. Record approvals before generating dependent code.

## 5. Spring configuration gate

- Use `application.yaml` and `application-<profile>.yaml`.
- Never introduce `application*.properties` or `application*.yml`.
- Preserve port `8089` in the harness examples.
- From the backend root, run:

```sh
node <harness>/gates/spring-config-yaml.mjs
```

Replace `<harness>` with the actual harness path. The dependency-free gate checks configuration filenames under `src/main/resources` and `src/test/resources`, including modules and nested folders.

Record `springConfigYaml` with status `go` and command/log evidence before backend review and delivery. Missing or failing evidence blocks delivery. Build/test/review must separately verify YAML syntax, imports, and runtime behavior.

## 6. Focused validation

Use existing harness tooling rather than introducing a new testing stack.

- Backend: content validation, authorization, persistence, locale responses, media handling, and listing availability.
- Frontend: browsing, language switching, content-management forms, and loading/empty/error states.
- End-to-end: administrator signs in, creates bilingual content, observes it publicly, updates it, and deletes it.
- Include a store journey covering available artwork, email-link generation, and sold-state behavior.
- Verify saved records and uploaded images remain usable after restart.
- Use fixtures; do not depend on external video services or an email application to pass automated tests.

Keep tests focused on observable behavior and business boundaries. Include negative cases; avoid testing framework internals or duplicating every assertion at every layer.

## 7. Definition of ready

A story is ready when:

- Its scope and acceptance criteria are understood.
- Required dependencies are complete or represented by agreed contract fixtures.
- Relevant API operations, constraints, and error responses are human-approved.
- Required bilingual fixtures and environment configuration are available.

## 8. Shared definition of done

A story is done when:

- Its acceptance criteria are met in the running application.
- Frontend and backend are integrated through the generated client where applicable.
- Relevant focused tests and harness gates pass, with evidence recorded.
- Backend business rules and authorization are enforced independently of the UI.
- Required loading, empty, validation, and failure states are handled.
- Related documentation and generated artifacts are consistent with the approved contract.
- No credentials or secrets are committed.

The MVP is complete when all stories meet this definition, local setup/run/test instructions are supplied, sample data is available, and content/media persistence has been verified.

Document unavailable or failing checks explicitly; do not describe them as passed.
