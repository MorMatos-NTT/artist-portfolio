# User Stories

All stories are MVP priority and initially **Proposed**. Each inherits the [shared definition of ready and done](../02-development-and-completion.md).

| ID | Story | Dependencies |
|---|---|---|
| [US-01](US-01-about-the-artist.md) | Read about the artist | None |
| [US-02](US-02-browse-portfolio.md) | Browse portfolio disciplines | None |
| [US-03](US-03-view-project.md) | View project details | US-02 |
| [US-04](US-04-switch-language.md) | Switch public language | US-01, US-02, US-03, US-05, US-06 for full-site verification |
| [US-05](US-05-browse-store.md) | Browse store listings | None |
| [US-06](US-06-enquire-about-artwork.md) | Enquire about artwork | US-05 |
| [US-07](US-07-administrator-access.md) | Sign in and out as administrator | None |
| [US-08](US-08-manage-portfolio.md) | Manage biography and portfolio | US-07; US-01/02/03 for public verification |
| [US-09](US-09-manage-store.md) | Manage store listings | US-07; US-05/06 for public verification |

The approved API contract is a shared prerequisite. Localization must be designed from the beginning; US-04 represents integrated language-switching behavior, not a late translation retrofit.

Public browsing stories can use seeded data before administration is implemented. Story order does not mandate separate applications, infrastructure, or duplicated components.
