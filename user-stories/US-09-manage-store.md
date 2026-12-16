# US-09: Manage Store Listings

**Status:** Proposed  
**Priority:** MVP  
**Actor:** Artist / administrator  
**Requirements:** FR-06, FR-07, FR-08  
**Dependencies:** US-07; US-05 and US-06 for public verification.

## User story

As the artist, I want to manage artwork listings and their availability so that visitors can see accurate sale information and contact me about available work.

## Preconditions

- I am authenticated as the administrator.
- Listing fields, price representation, media constraints, and validation responses are contract-approved.

## Acceptance criteria

### AC-01: Create a listing

Given I enter valid Portuguese and English titles and descriptions, images, a EUR price, and availability,  
when I save the listing,  
then it appears in the public Store with the saved details.

### AC-02: Independent catalog entry

Given I am creating a listing,  
when I save valid content without selecting a portfolio project,  
then the listing is created without creating or changing any portfolio project.

### AC-03: Edit listing details

Given a listing exists,  
when I save valid changes to its text, images, or price,  
then the public listing reflects those changes after reloading.

### AC-04: Mark sold

Given an available listing exists,  
when I change its status to sold and save,  
then it remains visible, is labelled sold, and no longer offers the purchase-enquiry action.

### AC-05: Mark available

Given a sold listing exists,  
when I change its status to available and save,  
then it is labelled available and offers the purchase-enquiry action.

### AC-06: Reject invalid content

Given a submission violates approved price, translation, availability, or media constraints,  
when I attempt to save,  
then the backend rejects it with actionable errors and does not report a successful save.

### AC-07: Delete listing

Given a listing exists,  
when I delete it successfully,  
then it is removed from the Store and its former detail URL returns a not-found state.

### AC-08: Persistence and failures

Given valid listing content and images were saved,  
when the application restarts,  
then they remain available; failed save/delete requests are shown as failures rather than success.

## Business rules

- Store listings are independent from portfolio projects.
- Currency is EUR; numeric representation and price constraints belong to the backend.
- Availability is available or sold; there are no stock quantities or reservations.
- The administrator changes availability manually; opening an enquiry does not change it.

## Test scenarios

- Create an independent bilingual listing with images and a valid price.
- Reject values outside the approved price constraints and unsupported media.
- Edit the listing and verify public output.
- Toggle available/sold and verify the enquiry action.
- Delete the listing and verify not-found behavior.
- Verify authorization, failure handling, and persistence across restart.

## Out of scope

Payments, order management, stock tracking, shipping, discounts, and automatic sales updates.
