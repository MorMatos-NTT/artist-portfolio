# US-01: Read About the Artist

**Status:** Proposed  
**Priority:** MVP  
**Actor:** Visitor  
**Requirement:** FR-01  
**Dependencies:** None beyond the shared approved contract.

## User story

As a visitor, I want to read about the artist so that I can understand their background and artistic practice.

## Preconditions

- The application has a saved or seeded bilingual artist biography.
- The visitor does not need an account.

## Acceptance criteria

### AC-01: Open the biography

Given the public site is available,  
when I select About the artist,  
then I see the artist's biography in the current public language.

### AC-02: Default language

Given I open the site without a previously selected language,  
when the biography loads,  
then the page uses European Portuguese.

### AC-03: Retrieval failure

Given the biography cannot be retrieved,  
when I open the page,  
then I see an understandable error state rather than a blank page or fabricated biography.

## Business rules

- Biography content is maintained by the administrator, not editable by visitors.
- Missing-content behavior follows the approved backend contract.

## Test scenarios

- Read a seeded Portuguese biography without authentication.
- Read the English biography with English selected.
- Simulate an API failure and verify the error state.

## Out of scope

Biography editing is covered by US-08. Social feeds, timelines, and additional biography sections are not required.
