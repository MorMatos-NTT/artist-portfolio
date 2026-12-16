# US-03: View Project Details

**Status:** Proposed  
**Priority:** MVP  
**Actor:** Visitor  
**Requirement:** FR-02  
**Dependencies:** US-02.

## User story

As a visitor, I want to open a project and view its media and description so that I can explore the artist's work in more detail.

## Preconditions

- A saved or seeded project exists.
- Its image references and optional video links are available.

## Acceptance criteria

### AC-01: Project content

Given a project exists,  
when I open it from a collection or its direct URL,  
then I see its title and description in the current language and all associated images.

### AC-02: Optional video

Given a project has approved YouTube/Vimeo links,  
when I open its detail page,  
then the corresponding embedded videos are present.

### AC-03: Image-only project

Given a project has no video links,  
when I open it,  
then its content displays without empty or broken video placeholders.

### AC-04: Unknown or deleted project

Given the requested project does not exist,  
when I open its URL,  
then I see a localized not-found state with a way back to public browsing.

### AC-05: Detail request failure

Given retrieval fails for a reason other than not found,  
when I open the project,  
then I see an error state distinct from not found.

## Business rules

- Images are uploaded; videos use supported external links only.
- Valid providers and URL forms are backend-owned.
- Media layout remains usable on mobile and desktop, with accessible image alternatives.

## Test scenarios

- Open a project with multiple images and no video.
- Open a project with supported video embeds using fixture URLs.
- Verify direct navigation, not-found, and API-failure behavior.

## Out of scope

Direct video uploads, custom video players, and guaranteed external-provider availability.
