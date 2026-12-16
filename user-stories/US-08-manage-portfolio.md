# US-08: Manage Biography and Portfolio

**Status:** Proposed  
**Priority:** MVP  
**Actor:** Artist / administrator  
**Requirements:** FR-01, FR-03, FR-07, FR-08  
**Dependencies:** US-07; US-01, US-02, and US-03 for public verification.

## User story

As the artist, I want to manage my biography and portfolio projects so that visitors can see accurate, up-to-date work in both languages.

## Preconditions

- I am authenticated as the administrator.
- Content fields, constraints, categories, media handling, and errors are defined by the approved contract.

## Acceptance criteria

### AC-01: Edit biography

Given I am editing the artist profile,  
when I save valid Portuguese and English biography content,  
then the saved translations appear on the corresponding public About page after it reloads.

### AC-02: Create a project

Given I provide valid bilingual project content, a discipline, applicable Fashion subsection, and media,  
when I save the project,  
then it appears in the correct public collection and its detail page displays the saved content.

### AC-03: Edit a project

Given a project exists,  
when I change its text, category assignment, images, or video links and save valid changes,  
then the public project and collection reflect those changes after reloading.

### AC-04: Manage media

Given I am creating or editing a project,  
when I upload supported images or add supported YouTube/Vimeo links,  
then the saved media is displayed on the public project; removed media is no longer associated with it.

### AC-05: Reject invalid content

Given my submission violates approved rules, including invalid category combinations or unsupported media,  
when I attempt to save it,  
then the backend rejects the invalid operation with actionable validation errors and does not report a successful save.

### AC-06: Delete a project

Given a project exists,  
when I delete it successfully,  
then it disappears from public collections and its former detail URL returns a not-found state.

### AC-07: Persist content

Given I saved profile or project content and images,  
when the application restarts,  
then the saved content and associated images remain accessible.

### AC-08: Save failure

Given a save or delete request fails,  
when I receive the response,  
then the interface shows the failure without presenting the operation as successful.

## Business rules

- One discipline per project; a Fashion subsection is applicable only to Fashion.
- Titles, descriptions, and biography support manual Portuguese and English translations.
- Media constraints and all content validations are backend-owned and contract-exposed.
- There is no draft/publish workflow.

## Test scenarios

- Edit both biography translations and verify public output.
- Create a Fashion project with multiple images and a supported video link.
- Edit its category and media, then verify both old and new collections.
- Reject invalid content and unauthenticated mutations.
- Delete a project; verify removal and not found.
- Verify content and image persistence after restart.

## Out of scope

Category management, bulk import, direct video uploads, and store listing management.
