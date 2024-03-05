## 001 - Preventing duplicate officers from being displayed when searching within a case in NOIPM

#### Date

01/25/2024

#### Status

Proposed

#### Context

[Issue #328](https://github.com/PublicDataWorks/complaint-manager/issues/328) – Do not display duplicated officers in the UI

- The `officers` table in NOIPM prod has a lot of duplicated data.
- When someone is creating or editing a case and searching for an officer, we don't want duplicates to be shown.
- We don't want to remove the duplicated data from the `officers` table because previous cases might be assigned to some of those officers, and we still want those to be searchable from the search bar on the main page.

#### Decision

- An environment variable, `OFFICER_ROSTER_LATEST_DATE`,  was added to NOIPM production in Heroku.
  - When we receive a new list of officers from NOIPM, we will update the value of this variable in Heroku.
  - This value is in [epoch time](https://www.epochconverter.com/#:~:text=What%20is%20epoch%20time%3F,01T00%3A00%3A00Z%29.) format.
- We chose to create this environment variable rather than changing any database schemas to avoid having to do a database migration.
- Logic was added so that when searching for officers within a case, only officers with a `created_at` date equal to or after `OFFICER_ROSTER_LATEST_DATE` will be displayed.
- [Pull request](https://github.com/PublicDataWorks/complaint-manager/pull/453)

#### Consequences

- The environment variable was created only in the production environment for NOIPM. Therefore, testing it locally or in CI or Staging environments will require a code change.
- To modify the environment variable on Heroku, NOIPM prod permissions are required.
- When the environment variable is updated, a new deploy to production will be necessary.
- We only expect to receive a new list of officers every ~6 months, so this operation will not have to be done often.
- Parts of the system in NOIPM that use the API endpoint /officers/search will be affected by this change.
- The Hawaii pipeline is not affected by this decision.

---

## 002 - Hosting our wiki somewhere other than Google Sites

#### Date

03/05/2024

#### Status

Proposed

#### Context

[Issue #499](https://github.com/PublicDataWorks/complaint-manager/issues/499) – Migrate Wiki from Google

- Our existing wiki is currently hosted on Google Sites. We want to migrate this to another platform to provide more structure and transparency for our product, as we eventually want it to become a digital public good.
- An [architectural decision matrix (ADM)](https://docs.google.com/spreadsheets/d/1CnENYvGxAxI-C9YUOJot7cYBVaAnOW06jlZBjD66tOQ/edit#gid=0) was created comparing the following options:
  - Google Sites, where our wiki is currently hosted
  - GitHub Wiki
  - Confluence
  - DokuWiki
  - Wiki.js
  - Read The Docs

#### Decision

- We have decided to move forward with GitHub wiki. This does have drawbacks, particularly the following:
  - Aesthetically, GitHub is somewhat bare bones and not customizable.
  - With GitHub, wiki pages can only be edited using markdown, which is not ideal, especially for non-technical users.
  - There is no option to have both public and private wiki pages.
- We chose GitHub over the other options for the following reasons:

  | Option        | Rationale Against |
  | ------------- | ----------------- |
  | Confluence    | Cost              |
  | DokuWiki      | Aesthetics        |
  | Wiki.js       | This initially seemed to be the preferred option, but requires a lot of setup and maintenance |
  | Read The Docs | Cost              |

#### Consequences

- We may have to migrate the wiki again in the future if we decide that GitHub doesn't offer us enough flexibility or accessibility for non-technical editors.
- The current team members will need to learn markdown in order to edit the wiki.
- Some sort of markdown style guide for the wiki may need to be created, if we want to maintain consistency.
