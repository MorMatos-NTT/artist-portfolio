# US-02: Browse Portfolio Disciplines

**Status:** Proposed  
**Priority:** MVP  
**Actor:** Visitor  
**Requirement:** FR-02  
**Dependencies:** None beyond the shared approved contract.

## User story

As a visitor, I want to browse artwork by discipline so that I can find the types of work that interest me.

## Preconditions

- Fixed category metadata is available through the approved backend contract.
- Project collections may contain seeded projects or be empty.

## Acceptance criteria

### AC-01: Navigate disciplines

Given I am on the public site,  
when I use the portfolio navigation,  
then I can access Photography, Video, Performance, and Fashion.

### AC-02: Browse Fashion subsections

Given I open Fashion,  
when I select Upcycle, Personalized Designs, or Accessories,  
then I see only projects assigned to that subsection.

### AC-03: Display matching projects

Given projects exist in a selected discipline,  
when its collection loads,  
then I see the matching projects with translated titles and a way to open each project's detail page.

### AC-04: Empty collection

Given no projects exist in the selected discipline or subsection,  
when I open it,  
then I see a localized empty state without unrelated projects.

### AC-05: Loading and failure

Given a collection request is pending or fails,  
when I view the collection,  
then the page presents the appropriate loading or error state rather than treating failure as an empty collection.

## Business rules

- Disciplines and Fashion subsections are fixed for the MVP.
- Category assignment and valid combinations are backend-owned.
- Public browsing requires no authentication.

## Test scenarios

- Verify each discipline and Fashion subsection is reachable.
- Seed projects across categories and confirm collection isolation.
- Verify empty and failed requests produce distinct states.

## Out of scope

Search, advanced filters, and administrator-defined categories.
