# US-07: Sign In and Out as Administrator

**Status:** Proposed  
**Priority:** MVP  
**Actor:** Artist / administrator  
**Requirement:** FR-08  
**Dependencies:** Approved authentication contract and securely provisioned administrator credentials.

## User story

As the artist, I want to sign in to a protected administration area so that only I can modify portfolio and store content.

## Preconditions

- One administrator account is securely provisioned outside committed source code.
- The authentication approach, session behavior, and error responses are approved.

## Acceptance criteria

### AC-01: Valid sign-in

Given I am signed out,  
when I submit valid credentials,  
then I gain access to the administration area.

### AC-02: Invalid sign-in

Given I submit invalid credentials,  
when authentication completes,  
then access is denied and an understandable error is shown without exposing credentials or sensitive account details.

### AC-03: Protected operations

Given a request is unauthenticated,  
when it attempts to create, change, delete, upload, or remove managed content directly through the backend,  
then it is rejected and no mutation occurs.

### AC-04: Logout

Given I am signed in,  
when I log out,  
then the session is ended and subsequent protected requests using it are rejected.

### AC-05: Expired session

Given my session is no longer valid,  
when I attempt a protected action,  
then no mutation occurs and the interface makes clear that sign-in is required.

### AC-06: Public access

Given I am signed out,  
when I browse public portfolio or store content,  
then no login is required.

## Business rules

- One preconfigured administrator; no registration or role-management features.
- Authorization is enforced by Java, not only Angular route guards.
- Follow harness security conventions and backend security review requirements.

## Test scenarios

- Valid and invalid login; logout and subsequent rejected mutation.
- Direct unauthenticated mutations against each protected resource and media operation.
- Expired-session behavior without silent loss or false success.
- Public reads without authentication.

## Out of scope

Registration, password-reset screens, account management, and multi-user administration.
