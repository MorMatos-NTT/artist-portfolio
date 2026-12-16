# US-05: Browse Store Listings

**Status:** Proposed  
**Priority:** MVP  
**Actor:** Visitor  
**Requirement:** FR-04  
**Dependencies:** None beyond the shared approved contract.

## User story

As a visitor, I want to browse artwork listed for sale so that I can see what interests me and whether it is available.

## Preconditions

- The store is publicly accessible.
- Listings may exist or the catalog may be empty.

## Acceptance criteria

### AC-01: Store collection

Given listings exist,  
when I open the Store,  
then I can see their titles, representative images, EUR prices, and available/sold status.

### AC-02: Listing details

Given a listing exists,  
when I open it from the Store or its direct URL,  
then I see its translated title and description, images, EUR price, and availability.

### AC-03: Sold visibility

Given a listing is sold,  
when I browse or open it,  
then it remains visible and is clearly labelled sold.

### AC-04: Empty store

Given no listings exist,  
when I open the Store,  
then I see a localized empty state.

### AC-05: Missing listing and request failure

Given a listing has been deleted or a request fails,  
when I open the relevant page,  
then I see a not-found or request-error state respectively, rather than fabricated data.

## Business rules

- Currency is EUR; display formatting follows the selected locale.
- Listings are independent of portfolio projects.
- Availability is either available or sold.
- Prices and availability come from the backend.

## Test scenarios

- Browse fixtures containing available and sold listings.
- Open listing details directly and verify bilingual content and EUR display.
- Verify empty, not-found, and API-failure states.

## Out of scope

Cart, checkout, stock quantities, discounts, search, and orders. Enquiries are covered by US-06.
