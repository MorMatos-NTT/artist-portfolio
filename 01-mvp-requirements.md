# MVP Requirements

## 1. Product goal

Create a simple bilingual portfolio for a multidisciplinary artist, with a catalog of artwork available for sale. Exercise frontend, backend, and automated testing without building a full e-commerce platform.

## 2. Actors

| Actor | Capabilities |
|---|---|
| Visitor | Browse public content, switch languages, and enquire by email about available artwork. No account required. |
| Artist / administrator | Sign in and manage the biography, portfolio projects, and store listings. |

There is one artist and one preconfigured administrator account. There is no public registration or account-management interface.

## 3. Public information architecture

- About the artist
- Photography
- Video
- Performance
- Fashion
  - Upcycle
  - Personalized Designs
  - Accessories
- Store

These are fixed sections, not administrator-created categories. Display navigation labels in the selected language. Approve the Portuguese labels when reviewing sample content.

## 4. Functional requirements

### FR-01: About the artist

Display the artist's biography in the selected language. The administrator can edit both translations.

### FR-02: Portfolio browsing

Visitors can browse projects by discipline and Fashion subsection, then open a project to see its title, description, images, and optional embedded videos.

Each project belongs to one discipline. Fashion projects also belong to one of the specified Fashion subsections. Other disciplines do not use Fashion subsections.

### FR-03: Portfolio management

The administrator can create, edit, and delete projects, upload and remove images, and add or remove YouTube/Vimeo links. A project can contain multiple images.

### FR-04: Store catalog

Visitors can browse and open store listings. Each listing displays images, title, description, EUR price, and available/sold status. Sold listings remain visible and clearly labelled.

Listings are independent records; creating a listing does not require or create a portfolio project.

### FR-05: Purchase enquiries

Available listings provide a `mailto:` link to the artist's configured email address, with the listing title in the enquiry subject or body.

Sold listings have no purchase-enquiry action. There is no server-side email sending, enquiry storage, reservation, or guarantee that the visitor sends an email.

### FR-06: Store management

The administrator can create, edit, and delete listings, manage their images, and set availability to available or sold.

### FR-07: Languages

European Portuguese (`pt-PT`) is the default public language. Visitors can switch to English (`en`) without leaving the current section or item.

Public navigation, actions, status labels, empty/error states, and artist-written text must be available in both languages. The artist supplies content translations manually.

Admin interface localization is not required for this MVP; artist-written content must still be editable in both languages.

### FR-08: Authentication and authorization

Only the preconfigured administrator can modify content. Backend authorization is mandatory; hiding controls in Angular is not sufficient. Logout ends authenticated access.

## 5. Minimum content model

This is a conceptual model, not an API schema. Final field names, types, requiredness, constraints, defaults, and errors require contract approval.

| Entity | Information |
|---|---|
| Artist profile | Biography in Portuguese and English |
| Portfolio project | Identifier, bilingual title and description, discipline, Fashion subsection where applicable, image references, optional YouTube/Vimeo links |
| Store listing | Identifier, bilingual title and description, image references, EUR price, available/sold status |
| Media | Identifier/reference and information needed to display the uploaded image accessibly |
| Administrator | One securely provisioned account; no public account-management API |
| Public settings | Artist contact email and backend-owned metadata needed by the UI |

## 6. Quality requirements

- Use a simple, responsive, image-focused layout suitable for mobile and desktop.
- Use semantic navigation, keyboard-accessible controls, labelled forms, and meaningful image alternatives.
- Show loading, empty, validation-error, and request-failure states where applicable.
- Persist saved content and uploaded images across application restarts.
- Keep credentials and environment-specific secrets outside source control.
- Provide clearly labelled bilingual sample content; real branding and artwork are not prerequisites.

## 7. Out of scope

- Payments, checkout, carts, orders, shipping, taxes, and inventory quantities.
- Reservations, enquiry tracking, or server-side email sending.
- Visitor accounts, registration, password-reset flows, and account-management screens.
- Multiple artists or roles beyond the single administrator.
- Automatic translation and multilingual administration UI.
- Direct video uploads, transcoding, and custom video hosting.
- Search, advanced filtering, analytics, custom category management, and draft/publishing workflows.

## 8. Traceability

| Requirement | Stories |
|---|---|
| FR-01 | US-01, US-08 |
| FR-02 | US-02, US-03 |
| FR-03 | US-08 |
| FR-04 | US-05 |
| FR-05 | US-06 |
| FR-06 | US-09 |
| FR-07 | US-04, US-08, US-09 |
| FR-08 | US-07, US-08, US-09 |
