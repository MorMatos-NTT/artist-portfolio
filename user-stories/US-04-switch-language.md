# US-04: Switch Public Language

**Status:** Proposed  
**Priority:** MVP  
**Actor:** Visitor  
**Requirement:** FR-07  
**Dependencies:** US-01, US-02, US-03, US-05, and US-06 for full-site verification. Design localization before implementing those stories.

## User story

As a visitor, I want to switch between European Portuguese and English so that I can explore the site in my preferred language.

## Preconditions

- Public interface translations and bilingual sample content exist.
- The approved contract defines locale handling and missing-translation behavior.

## Acceptance criteria

### AC-01: Initial language

Given I have no previously selected language,  
when I first open a public page,  
then navigation and content are shown in European Portuguese.

### AC-02: Switch in place

Given I am viewing a section, project, or store listing,  
when I switch to English,  
then I remain on the same section or item and see its English content.

### AC-03: Switch back

Given English is selected,  
when I switch to Portuguese,  
then the same page displays its European Portuguese content.

### AC-04: Navigation continuity

Given I have selected a language,  
when I navigate between public pages,  
then that language remains selected.

### AC-05: Public interface coverage

Given a public page has actions, availability labels, or loading/empty/error messages,  
when a language is selected,  
then those elements use that language as well as the artist-written content.

## Business rules

- Supported public languages are `pt-PT` and `en`.
- Artist-written translations are entered manually.
- Missing translations follow the approved contract; Angular must not invent a fallback policy.
- Cross-session language retention is not required unless explicitly approved.

## Test scenarios

- Open a fresh session and verify Portuguese.
- Switch languages on a project and on a store listing without changing the item.
- Navigate between sections and verify the language remains selected.
- Verify translated sold labels, enquiry action, and empty/error states.

## Out of scope

Automatic translation, additional languages, and localized administration screens.
