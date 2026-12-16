# US-06: Enquire About Artwork

**Status:** Proposed  
**Priority:** MVP  
**Actor:** Visitor  
**Requirement:** FR-05  
**Dependencies:** US-05.

## User story

As a visitor, I want to email the artist about an available artwork so that I can discuss purchasing it.

## Preconditions

- A listing exists.
- The artist's contact email is configured and available through the approved backend contract.

## Acceptance criteria

### AC-01: Available artwork

Given a listing is available,  
when I view its details,  
then I see a purchase-enquiry action in the selected public language.

### AC-02: Email link

Given a listing is available,  
when I activate its enquiry action,  
then a `mailto:` link targets the configured artist email and includes the current-language listing title in the subject or body.

### AC-03: Safe link encoding

Given a listing title contains accents or URL-reserved characters,  
when the email link is generated,  
then the intended recipient and title are preserved using correct URI encoding.

### AC-04: Sold artwork

Given a listing is sold,  
when I view its details,  
then its sold state is visible and no purchase-enquiry action is offered.

## Business rules

- The backend supplies availability and contact configuration.
- Opening an email link does not reserve artwork or change availability.
- The site does not send, store, or confirm delivery of email.
- A visitor's mail application handles the link; the site must not claim an enquiry was sent.

## Test scenarios

- Inspect the generated link recipient and decoded title for an available listing.
- Include accented characters, ampersands, and question marks in a fixture title.
- Verify no purchase-enquiry action for a sold listing.
- Verify activating the action does not mutate listing state.

## Out of scope

Contact forms, server-side email, enquiry history, reservations, and payment processing.
