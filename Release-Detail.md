From latest to oldest.

---

## 3.6.2: Dec 4, 2026

This release introduces loading a release package into a running connectCenter, a redesigned Home page built around the signed-in user's own work, and ownership transfer requests with administrator-editable mail templates. It also improves the BIE and Core Component tree search, the SMTP and passkey configuration, and the speed of the first page load, and includes a large set of fixes for Core Components, BIE, Code Lists, Business Terms, schema export and OpenAPI Documents. The platform is refreshed with Spring Boot 4.2.0 and Angular 22.3.0.

### Enhancements

#### Release package load

- [Issue #1758 - Integrate the OAGIS data-loader into connectCenter — isolated, drift-resilient release migration loads](https://github.com/OAGi/Score/issues/1758)

An administrator can now upload a release package, inspect it, load it, and follow the load in the background. The package is loaded into a schema of its own and checked against the database, and the dialog shows what the update changes. Only when everything is right is it swapped in for the served schema, while every writer waits. An applied update can be undone by swapping again, until its retention period ends (7 days by default). A load stops only for what it would lose or break, and the same behavior now covers column changes that cannot lose data. If the database account is not allowed to create the schemas a load needs, the application shows the administrator the GRANT statements to run. The release-package-load settings (lock and drain waits, retention, maximum package size, upload directory, and so on) can be tuned in application.yml.

#### Home page

- [Issue #1915 - Redesign the Home page around my own work](https://github.com/OAGi/Score/issues/1915)

The Home page now starts from My work, with a carousel of state summaries, an Overview, a users panel, and the recently used items below. Counts open the same pages as the matching state chip. The linked GitHub issues are shown to Developers only, and the sections load with skeletons and parallel requests.

- [Issue #1918 - Open the first page faster by loading each part of the application only when it is needed](https://github.com/OAGi/Score/issues/1918)

#### Search

- [Issue #1909 - Search the text, business terms and value domains of a BIE in the tree search, and check the search against the database](https://github.com/OAGi/Score/issues/1909)

Every tree now searches through its graph, matches names by what they contain, and also finds BIEs that a BIE reuses. The name search of the lists also uses the abbreviations of the library, and the DSL contains() keywords combine with and/or precedence.

#### Mail and account

- An administrator can edit the Mail Templates, which are restyled like the sign-in, pending and disabled pages.
- A user can ask the owner for the ownership of a BIE, a BIE Package or a core component (Request Ownership Transfer, which needs Email-Based Workflows). The owner accepts it from a mail link or from the messages. The link is valid for 3 days by default (SCORE_OWNERSHIP_TRANSFER_REQUEST_VALIDITY).
- The SMTP settings gain OAuth2 sign-in, a fixed From address, timeouts and TLS options.
- The e-mail validation link is encrypted with AES-GCM.
- Mails that hold a link are not sent, and GitHub is not offered, while the web address (SCORE_WEB_BASE_URL) is not set. The Application Features page warns about it, and the backend warns at startup when the GitHub integration is enabled but not configured, or when passkey sign-in is enabled without SCORE_APP_SECRET_KEY.
- The error, pending and disabled screens use the style of the sign-in page.

#### Core Components, BIE and Business Terms

- Where Used is available in the Business Term list, ranks business terms by business context, and can be filtered. Developers can view assigned business terms.
- The Reuse Report and Find Reuses show the BIE GUID and open the reuse location.
- The branch choices show how many BIEs or Code Lists each branch has.
- The BIE list can be filtered by whether the owner is a developer, and Business Term assignments by External Reference URI.
- The History Compare dialog shows the Entity Type, Default Value and Fixed Value of a BCC and highlights the changed supplementary components of a Data Type.
- A Core Component page can be opened from a copied node link.
- Release can be discarded for the releases selected in the list.

#### User interface

- Responsive layouts for the CC and BIE detail panels, the Code List and Agency ID List detail cards, and the module finder. The detail pane is a slide-up bottom sheet on mobile, and page action bars are sticky.
- Table and dialog refinements: the Context Scheme Value dialog, the Edit Tags dialog, and the BIE diagram dialog (layout, PlantUML formatting, copy action).

### Bug fixes

#### BIE

- [Issue #844 - Schema generated from BIE should include version information for the BIE version from the BIE meta data](https://github.com/OAGi/Score/issues/844): fixed the BIE Version Sync loading and the divergence warning of the Version Identifier.
- Copying or uplifting a BIE keeps the assigned business terms and the BBIE.IS_NULL value, and copies Supporting Documentation. Uplift restores child mappings after unmapping and remapping a reused node, and offers the same Code Lists and Agency ID Lists as the BIE editor.
- Reset detail keeps the base BIE's cardinality, length facets and value restrictions in an inherited BIE, restores the Core Component value constraint, and no longer changes the ASBIEP of a reused BIE.
- A BIE can no longer be reused by itself or by a BIE derived from it, and the details of a BIE that is not in WIP are refused.
- The Deprecated flag is kept when a BIE is made reusable or inherited, and nillable is checked only on children whose Core Component is nillable.
- Unsaved edits are saved or kept before Remove Reused BIE, Retain Reused BIE, Change DT and Change ACC.
- Ungroup keeps the settings of the grouped associations and derives its insert position on the backend.
- A BIE with the same name appears as a separate box in the BIE diagram, and a replaced BIE appears again when added back to a BIE Package.

#### Core Components, Data Types and Libraries

- The default and fixed values of a BCC or BCCP are cleared when no value constraint is requested. A BCCP accepts only a BDT as its data type.
- An ASCCP can no longer be made non-reusable while several ASCCs refer to it.
- An emptied Definition is written when a core component or Data Type is updated, and a set or deleted ACC base is recorded in the History.
- The Code Lists and Agency ID Lists of derived Data Types are told apart by GUID.
- A library that still has components can no longer be discarded.
- The History list sorts by the log ID last, so its pages no longer repeat or skip revisions.

#### Code List and Agency ID List

- A Code List keeps its Agency ID List Value when the Agency ID List is deleted or another list has a value with the same name.
- A Code List cannot move to Production while its Agency ID List is not Production or Published.
- An Agency ID List whose values are in use can no longer be purged, and the module assignments of a purged list are deleted.
- A developer creates a Code List only in the Working release and an end user only in another release.

#### Schema export

- XML Schema: the length facets of number or date-time BBIEs are left out, an attribute with a default is no longer written on required attributes, a Legacy Business Term is written to the CCTS metadata, and the XBT itself is restricted when a facet is added.
- JSON Schema and OpenAPI: group types are left open, numeric and boolean fixed values and examples keep their JSON type, and the root required list survives Meta Header or Pagination Response. A reused BIE List schema is shared only between associations with identical arrays.
- Zip entries and stand-alone export paths use the canonical path of the base directory, drop file name characters that are not allowed, and keep every namespace schema when names collide. Module names that could name another path are refused.

#### OpenAPI / OAS

- Editing a Security Scheme prunes removed or disallowed scopes, and the HTTP headers of a change set are normalized before saving.
- A Verb or Resource Name change that makes two operations share an endpoint is refused, and the Request and Response rows agree on Tag, verb and Operation ID before they are saved.
- The saved OpenAPI Documents are not sent again after a partial save failure, and the OpenAPI Version is shown as plain text.

#### Security

- The GitHub OAuth callback is bound to the user who started it.
- The migration script no longer carries passwords and e-mail addresses, and only a developer can ask for it.
- A comment deleted by its author no longer appears in the comments API, and the WebSocket server refuses every message a client sends.
- The stored OAuth2 authorized client fields are removed from Redis, and application mails go only to the recipients and content the server decides.

#### Sign-in and navigation

- A disabled account is answered with 403, so it can be told from wrong credentials. A signed-in user who may not open a page is sent to a page of the same area with a message.
- Pending, disabled and service-unavailable states are handled (including 502), and the query string of the page to return to is kept after sign-in.

#### Lists, dialogs and other fixes

- Selections, sorting and pagination: the lists clear or keep selections as expected after a new search or a branch change, keep the + of every search URL after a reload, and show the last remaining page when a page is emptied.
- Business Term import: the result reaches the list when the dialog is closed with Escape or a backdrop click, and URIs without an http, https or urn scheme are flagged.
- Comments: panels show comments other users post while they are open and start without a leftover draft.
- Login ID checks ignore letter case, a blank Login ID is refused, and an account that data still refers to cannot be removed.

#### Platform updates

- Spring Boot upgraded from 4.1.2 to 4.2.0, Spring AI from 2.0.2 to 2.1.0, jOOQ from 3.21.9 to 3.21.10, springdoc from 3.2.0 to 3.2.1, and PlantUML from 1.2026.9 to 1.2026.10
- score-web upgraded from Angular 22.2.5 to 22.3.0 (Angular Material/CDK 22.3.0), and the application is now standalone with lazy-loaded parts
- Tomcat upgraded from 11.0.27 to 11.0.29, MariaDB from 11.8.9 to 11.8.10, and nginx-unprivileged from 1.31.8 to 1.31.10
- Routine library and security updates (for example minimatch and cross-spawn)

### Upgrade note

Before proceeding with the upgrade, we strongly recommend backing up your data. Database version management is handled by Flyway. On first startup the backend automatically applies the V3_6_2 migration — which adds the tables for the loads of release packages, and restyles the mail templates (including any template an administrator edited) — so you do not need to manually apply a database migration SQL script.

- Release package load: the load needs the HikariCP connection pool (the Spring Boot default). The database account oagi must be allowed to manage the oagi_load_%, oagi_backup_% and oagi_discarded_% schemas. The new srt-repo image does this at first initialization, but an existing database needs the GRANT statements shown to the administrator on the load screen.
- E-mail: set SCORE_WEB_BASE_URL to the public address of the web application. Without it, mails that hold a link are not sent and the GitHub integration is not available.

### Docker environment

If you are running connectCenter in a Docker environment, update the following image tags:

- `srt-web` to `3.6.2`
- `srt-http-gateway` to `3.6.2`
- `srt-repo` to `3.6.2` (optional, see the note below)
- `redis` to `7.4`

> Note on srt-repo: srt-repo 3.6.2 is built from MariaDB 11.8.10 and adds an initialization script (00-grant-oagi.sql) that gives the oagi account the privileges for the schemas of a release package load. The seed data and database schema are otherwise unchanged. The schema is updated by the backend through Flyway, so an existing installation keeps working with an earlier srt-repo, but it needs the GRANT statements above to use the release package load. A new installation should use 3.6.2.

See [docker-compose.yml](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment) for an example.


## 3.6.1: Nov 12, 2026

This release introduces support for OpenTelemetry's `traceparent` HTTP request and response headers in OpenAPI Documents, as well as the Code List bulk actions, and a custom page size for every table. It also includes fixes for the release process, cancelling a revision or an amendment, Data Type and BIE handling, and OpenAPI Document generation. The platform is refreshed with Angular 22.2.5 and a set of library updates.

### Enhancements

#### OpenAPI / OAS

- [Issue #1791 - OpenAPI Doc: add checkbox to enable Open Telemetry's traceparent HTTP request and response headers](https://github.com/OAGi/Score/issues/1791)

The requests and responses of an OpenAPI Document can carry general HTTP headers, with `traceparent` as a preset. The headers are checked against OpenAPI 3.0 and 3.1, and the Operation ID and Resource Name of an operation are now made and checked on the server.

#### Code List and user interface

- [Issue #1881 - Add bulk actions (state change, transfer ownership) to the Code List list](https://github.com/OAGi/Score/issues/1881)

- [Issue #1883 - Let a user type a page size of their own in the Items per page list of every table](https://github.com/OAGi/Score/issues/1883)

### Bug fixes

#### OpenAPI / OAS

- [Issue #1788 - OpenAPI Doc: type: ["string", null] for various format: options including "date-time"](https://github.com/OAGi/Score/issues/1788)

The empty example of a date-time, date or time field is no longer written to the OpenAPI schema.

- [Issue #1891 - OpenAPI Doc: names the OpenAPI Specification defines as case-sensitive are compared case-insensitively (database collation)](https://github.com/OAGi/Score/issues/1891)

#### Release

- [Issue #1895 - Releasing a draft or publishing it can leave a release half done, and components can be changed while it is being released](https://github.com/OAGi/Score/issues/1895)

The work of a release now runs in a transaction of its own and has a time limit. Only the user who requested it is told when it fails, and **Recover** is offered only for a release that nothing is working on.

#### Core Components and BIE

- [Issue #1896 - Cancelling a revision or an amendment does not always bring a component back as it was, and some screens read an older version of what a component refers to](https://github.com/OAGi/Score/issues/1896)

Cancelling a revision or an amendment now gives back everything a Core Component or a Data Type had, and Code Lists and Agency ID Lists follow the same revise, amend and cancel rules as the other components.

- [Issue #1879 - Handle a Data Type whose default Value Constraint is a Code List when creating, editing, and generating a BIE](https://github.com/OAGi/Score/issues/1879)

- [Issue #1884 - Copy the allowed primitives of a base Data Type into the release of the new Data Type](https://github.com/OAGi/Score/issues/1884)

- [Issue #1885 - Make the Core Component list usable with 1000 items per page](https://github.com/OAGi/Score/issues/1885)

- [Issue #1886 - Apply the Date Time / Date / Time primitive rule of #808 wherever a BBIE or BBIE SC starts with a primitive, from one place](https://github.com/OAGi/Score/issues/1886)

### Platform updates

- score-web upgraded to Angular 22.2.5 (Angular Material/CDK 22.2.6), and CodeMirror added for the JSON editors
- AspectJ upgraded from 1.9.26 to 1.9.27, Guava from 33.7.2 to 33.8.0, and Apache Commons Lang from 3.21.0 to 3.22.0
- Routine library and security updates

### Upgrade note

Before proceeding with the upgrade, we strongly recommend **backing up your data**. Database version management is handled by Flyway. On first startup the backend automatically applies the `V3_6_1` migration — which adds the tables and columns for the HTTP headers of an OpenAPI Document — so you do not need to manually apply a database migration SQL script.

### Docker environment

If you are running connectCenter in a Docker environment, update the following image tags:

- `srt-web` to `3.6.1`
- `srt-http-gateway` to `3.6.1`
- `srt-repo` to `3.6.1` (optional, see the note below)
- `redis` to `7.4`

> **Note on `srt-repo`:** `srt-repo` `3.6.1` is built from the same MariaDB 11.8.9 as `3.6.0`, and the seed data and database schema are unchanged. It only refreshes the operating-system packages of the image (for example, a security update of Perl). The database schema is updated by the backend through Flyway, so an existing installation keeps working with `srt-repo` `3.6.0`, and you may update it at your convenience. A new installation should use `3.6.1`.

See [docker-compose.yml](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment) for an example.


## 3.6.0: Nov 2, 2026

This release introduces a new passkey (WebAuthn) sign-in feature for local accounts, along with several enhancements such as a shared Core Component cache that makes CC list loading, Where Used, BIE generation, tree search and the levenshtein search function substantially faster and lighter, a validation panel for Core Components, streaming Inverse Mode XML Schema generation, and a Flyway baseline that lets an empty MariaDB initialize itself. It also fixes several BIE Package and Filename Expression defects, together with a broad set of validation, authorization and security hardening fixes. On the platform side, score-http moves to Spring Boot 4.1 on Java 21 and score-web to Angular 22.

### Enhancements

#### Authentication

- [Issue #1815 - Sign in with a passkey (WebAuthn)](https://github.com/OAGi/Score/issues/1815)

Passkeys are off by default. They are on only when both `SCORE_PASSKEY_RP_ID` and `SCORE_PASSKEY_ALLOWED_ORIGINS` are set — see [How to set up Passkey sign-in in Score](https://github.com/OAGi/Score/wiki/How-to-set-up-Passkey-sign-in-in-Score). Local accounts can sign in with a passkey, and manage (list, rename, delete) their own passkeys under Settings > Account > Passkeys. With passkeys, the sign-in page becomes username-first (Continue asks for the passkey, Try another way falls back to the password), and Account settings is split into Personal Info, Password and Passkeys.

#### Core Components and BIE

- [Issue #1528 - Add Duplicate Property validation Rule to a Menu Item on the ellipse of the root component](https://github.com/OAGi/Score/issues/1528)

- [Issue #1733 - Populate Backward Compatibility Indicator and Revision Reason Text in BIE Package Manifest](https://github.com/OAGi/Score/issues/1733)

- [Issue #1817 - Search the trees with XPath-like expressions through their component graph in a Web Worker](https://github.com/OAGi/Score/issues/1817)

Tree search accepts XPath-like path expressions with suggestions while typing, and searches the component graph in a Web Worker so the page no longer freezes on very large trees (e.g. Acknowledge Expense Report, about 11 million nodes from about 1,000 components).

#### Performance and scalability

- [Issue #1818 - Serve the CC records from a shared cache invalidated by a trigger-written change log](https://github.com/OAGi/Score/issues/1818)

Core Component records are now served from a cache (Caffeine by default; Redis when spring.cache.type selects it) instead of building a whole-release document per request. Triggers on the CC tables write a temporary `cc_change_log` table (created by the 3.6.0 migration), and every backend instance invalidates its cache from it, so changes made by a script or SQL client are picked up too.

- [Issue #1823 - Make Where Used of a component cheaper](https://github.com/OAGi/Score/issues/1823)

- [Issue #1824 - Load the CC list with fewer queries and cheaper count and page queries](https://github.com/OAGi/Score/issues/1824)

- [Issue #1822 - Read less from the database when generating a BIE expression](https://github.com/OAGi/Score/issues/1822)

- [Issue #1825 - Resolve the used flag of Agency ID List and Code List values in one query](https://github.com/OAGi/Score/issues/1825)

- [Issue #1821 - Add default primitive lookup indexes for the data type list](https://github.com/OAGi/Score/issues/1821)

- [Issue #1820 - Make the levenshtein function faster without changing its result](https://github.com/OAGi/Score/issues/1820)

The result of levenshtein is unchanged for every input; it is about 2–6 times faster depending on the query.

- [Issue #1869 - XML Schema generation of a BIE in Inverse Mode runs out of memory because the whole DOM is kept](https://github.com/OAGi/Score/issues/1869)

Inverse Mode XML Schema generation now writes the schema while generating it. The output is byte-identical to before, and a multi-gigabyte schema no longer needs a heap that large.

#### Operations and deployment

- [Issue #1814 - Add a Flyway baseline so an empty MariaDB initializes itself](https://github.com/OAGi/Score/issues/1814)

A new environment no longer needs the schema and built-in rows loaded by hand: on an empty MariaDB, score-http creates the 3.4.0 schema, the built-in users and the global catalogs (CCTS primitive types and built-in XSD types) at first start. Existing databases are not affected. Library, release and data type content is not seeded — load it with the data-loader (see Upgrade note).

#### User interface

- [Issue #1865 - Split Application settings into sub-menu pages](https://github.com/OAGi/Score/issues/1865)

Application settings is now split into Features, SMTP, Filename Expressions and Web Page pages; /settings/application_settings redirects to Features. Access remains administrator-only and saving behaves as before.

- [Issue #1866 - Add a compact layout for narrow screens to every table of score-web](https://github.com/OAGi/Score/issues/1866)

On narrow screens (below 1024px by default) every table is drawn as one block per record instead of columns; wide screens keep the table as it was.

- [Issue #1816 - score-web: build the screens on shared page, table, dialog and tree components](https://github.com/OAGi/Score/issues/1816)

- [Issue #1819 - score-web: share the tree header, rows, breadcrumbs and operations of the tree screens](https://github.com/OAGi/Score/issues/1819)

These are internal refactorings with no intended behavior change apart from minor layout polish; the model browser, ACC/ASCCP/BCCP/BDT/extension, BIE editor and BIE uplift trees now share the same tree components.

### Bug fixes

#### BIE expression

- [Issue #1870 - BIE Express page ignores the configured BIE Schema filename expression](https://github.com/OAGi/Score/issues/1870)

The configured BIE Schema/BIE Package Schema filename expression is now applied on the BIE Express page and on BIE Package export; BIE Package files are named only by the configured expression.

- [Issue #1813 - BIE Package XML Schema Generation Produces an Invalid Schema When an Indicator Element Appears In Multiple Files Defining the Schema](https://github.com/OAGi/Score/issues/1813)

Global types shared by the files of a BIE Package (e.g. xbt_BooleanType) are declared once, so the package no longer fails with duplicate global components.

#### Additional fixes

This release also includes a large set of correctness, validation, authorization and security hardening fixes found in an audit of score-http and score-web, including:

- Input validation: blank or whitespace-only names are rejected for Code Lists, Agency ID List values, Context Schemes, Libraries, Module Sets, Releases, Tags and BIE Packages; Code List values require a Code and Meaning; OpenAPI Document URL/email fields and the Resource Name path are validated.
- Authorization: stricter role and ownership checks for purging deleted Core Components, Code Lists and Agency ID Lists, for Module Set write services, tag and account endpoints, and BIE Package state changes; cross-origin state-changing requests are rejected and CORS uses an origin allow-list.
- Security: SameSite=Lax session cookie, open-redirect fix in the GitHub connect flow, a session requirement and subscription limits on the WebSocket endpoint, PlantUML run in the sandbox profile.
- Data integrity: circular base-ACC chains, module copy into itself, deleted ASCCPs/BCCPs appended to an ACC, and purges of components that are still referenced are now refused.
- OpenAPI: nillable BIEs are expressed correctly for 3.0 (nullable) and 3.1; file names are safe for titles with special characters.
UI: spinner, link and filter fixes on the Core Component, Data Type, Release Assignment, Home and Module pages; STOMP reconnects with back-off.

### Platform updates

- score-http upgraded to Spring Boot 4.1 (Spring Framework 7, Spring Security 7, Jakarta EE 11) on Java 21 ([Issue #1750](https://github.com/OAGi/Score/issues/1750))
- score-web upgraded to Angular 22 with TypeScript 6.0 ([Issue #1749](https://github.com/OAGi/Score/issues/1749))
- Routine library and security updates

### Upgrade note

Before proceeding with the upgrade, we strongly recommend backing up your data. Database version management is handled by Flyway. On first startup the backend automatically applies the V3_6_0 migration — which adds the passkey tables, the default primitive lookup indexes, the faster levenshtein function and the cc_change_log table with its triggers — so you do not need to manually apply a database migration SQL script.

- **Java 21 is required** for score-http (previously Java 17).
- **Data-loader**: use **data-loader 1.3.2** from [OAGi/oagis](https://github.com/OAGi/oagis) to load OAGIS release content. Earlier data-loader versions are not compatible with the 3.6.0 schema.
- **Passkeys** are off until you configure them (see [How to set up Passkey sign-in in Score](https://github.com/OAGi/Score/wiki/How-to-set-up-Passkey-sign-in-in-Score)). Without the settings, sign-in behaves exactly as before.

### Docker environment

If you are running connectCenter in a Docker environment, update the following image tags:

- `srt-web` to `3.6.0`
- `srt-http-gateway` to `3.6.0`
- `srt-repo` to `3.6.0`
- `redis` to `7.4`

See [docker-compose.yml](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment) for an example.


## 3.5.3: Sep 29, 2026

This release focuses on stability and operational readiness. It resolves a 500 error when expressing a BIE that uses a custom Agency ID List as its value domain, and it further hardens BIE uplifting for BIEs that involve reuse BIEs, building on the initial fix delivered in 3.5.1. On the operations side, the database connection pool size and log levels are now configurable, with safer defaults for production deployments, and associating GitHub issues with component revisions no longer alters the issues' GitHub state. The platform is refreshed with Spring Boot 3.5.16, Apache Tomcat 10.1.60, and Angular 21.2.24, together with a broad set of library and security updates, including the removal of an unused dependency chain that cleared CVE-2026-35568.

### Enhancements

- [Issue #1784 - Make the database connection pool size and log levels configurable, with safer defaults](https://github.com/OAGi/Score/issues/1784)
- [Issue #1767 - Do not change Github state for issues when associating them with component revisions](https://github.com/OAGi/Score/issues/1767)

### Bug fixes

- [Issue #1805 - 500 Error When Expressing BIE With Scheme Agency Identifier That Uses a Custom Agency ID List As Value Domain](https://github.com/OAGi/Score/issues/1805)
- [Issue #1735 - Unexpected Results When Uplifting a BIE with Reuse BIEs](https://github.com/OAGi/Score/issues/1735)
> **Note on #1735:** This issue was first addressed in 3.5.1. Further uplifting scenarios involving reuse BIEs were fixed in this release.

### Platform updates

- Spring Boot upgraded from 3.5.15 to 3.5.16
- Apache Tomcat (Docker base image and embedded) upgraded from 10.1.53 to 10.1.60
- Angular upgraded from 21.2.17 to 21.2.24
- Security and library updates, including jackson-bom 2.21.6, Netty 4.2.17, jOOQ 3.20.20, MariaDB Java client 3.5.10, Log4j 2.25.5, Lombok 1.18.48, PlantUML 1.2026.8, json-schema-validator 2.0.7 and marked 18.0.14
- Removed the unused MCP client dependency chain from score-http, which cleared CVE-2026-35568 in the Trivy scan of the WAR
- `srt-web` base image updated to nginx-unprivileged 1.29.8
- MariaDB base image of `srt-repo` upgraded from 11.8.6 to 11.8.9 ([#1811](https://github.com/OAGi/Score/pull/1811)). This includes security fixes from the 11.8.7–11.8.9 releases, plus InnoDB, JSON and `mariadb-backup` fixes.

### Upgrade note

Before proceeding with the upgrade, we strongly recommend **backing up your data**. This release contains no new database migration.
> **Note on the `v3.5.3` tag (updated Oct 5, 2026):** After the initial release, the `v3.5.3` tag was moved forward by one commit to include the `srt-repo` MariaDB 11.8.6 → 11.8.9 base-image upgrade ([#1811](https://github.com/OAGi/Score/pull/1811)). The only change is `score-repo/docker/Dockerfile`; no application code or database migration changed. If you already fetched the old tag, run `git fetch --tags --force`. Before upgrading `srt-repo` in place, check for any views whose `DEFINER` contains a backslash and recreate them, because 11.8.9 now escapes usernames in view `.frm` files. The standard schema does not contain any views.

### Docker environment

If you are running connectCenter in a Docker environment, update the following image tags:

- `srt-web` to `3.5.3`
- `srt-http-gateway` to `3.5.3`
- `srt-repo` to `3.5.3` (rebuilt on MariaDB 11.8.9)

See [docker-compose.yml](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment) for an example.


## 3.5.2: Jul 7, 2026

This release centers on a substantial OpenAPI Document upgrade — RFC 9457 error responses, request bodies on DELETE operations, an OpenAPI 3.0/3.1 minor-version selector, and the ability to edit a BIE's OpenAPI options directly from its root — together with a broad Business Term overhaul that adds a drag-and-drop import dialog, in-place term management in the BIE editor, and a large set of correctness and integrity fixes. It also introduces developer-controlled sibling sort order for model browsing, a safety warning in the BIE editor, and richer database schema documentation. On the platform side, the score-web front end moves to Angular 21.

### Enhancements

#### OpenAPI / OAS

* [Issue #1347 - OpenAPI Doc: Add error HTTP response codes, using RFC 9457 ProblemDetails schema in an OpenAPI context](https://github.com/OAGi/Score/issues/1347)
* [Issue #1610 - DELETE verb expression has no request body or responses](https://github.com/OAGi/Score/issues/1610)
* [Issue #1760 - OpenAPI Document: show minor version (3.0/3.1) in the UI and emit the canonical patch on generate](https://github.com/OAGi/Score/issues/1760)
* [Issue #1519 - Update BIE root view to include OpenAPI options](https://github.com/OAGi/Score/issues/1519)

  > **Note on OpenAPI version and DELETE bodies (#1610 / #1760):** The OpenAPI Version selector now offers just the minor version (3.0 or 3.1); new documents default to the 3.1 family, and generated documents automatically declare the latest patch of the selected family (3.0.4 or 3.1.2). A DELETE **Request** message body is expressed only for 3.1 documents — if a document targets 3.0 the body is intentionally dropped, and the editor shows an amber banner to warn you before generation.

#### Business Term

* [Issue #1754 - Business Term UX: import dialog and in-place management in the BIE editor](https://github.com/OAGi/Score/issues/1754)
* [Issue #1753 - Business Term: UX improvements and assignment-list scoping](https://github.com/OAGi/Score/issues/1753)

#### BIE editor and model browsing

* [Issue #1638 - Add support for sibling sort order for model browsing and BIE editing](https://github.com/OAGi/Score/issues/1638)
* [Issue #1755 - BIE editor: warn before an 'Used' un-check clears descendants](https://github.com/OAGi/Score/issues/1755)

  > **Note on sibling sort order (#1638):** Reordering is a developer capability available in the Model Browser (the BIE editor reflects the order but is view-only), attributes remain grouped above elements, and the ordering is release-specific. Custom order carries forward automatically into newly drafted releases; exporting it in the migration script is opt-in via an "Include sibling view order" option.

#### Database schema

* [Issue #1759 - Augment database schema tables and comments](https://github.com/OAGi/Score/issues/1759)

  > This is a documentation-only change — table-level descriptions were added for 60 previously-undocumented tables and column comments were corrected or filled in. There are no structural, column, index, or constraint changes.

### Bug fixes

#### OpenAPI / OAS

* [Issue #1757 - OpenAPI Doc: false "Operation ID must be unique" error when saving a request/response operation pair](https://github.com/OAGi/Score/issues/1757)

#### Business Term

* [Issue #1752 - Business Term: correctness, authorization, and integrity defects](https://github.com/OAGi/Score/issues/1752)

  > A broad set of Business Term catalog and assignment defects were fixed, including assignment Discard removing the wrong record, missing server-side authorization on endpoints, a non-working in-use deletion guard, unpersisted list filters, duplicate assignments, and External Reference URI truncation, along with numerous validation and UI fixes.

### Platform updates

* score-web front end upgraded from Angular 20.3.25 to Angular 21.2.17 ([Issue #1748](https://github.com/OAGi/Score/issues/1748)), including TypeScript 5.9 and the Angular Material/CDK 21 toolchain
* Security and library updates, including jackson-bom 2.21.1 → 2.21.4 (patching jackson-databind CVEs) and jOOQ 3.20.12 → 3.20.17
* Spring Boot remains at 3.5.15

### Upgrade note

Before proceeding with the upgrade, we strongly recommend **backing up your data**. As with versions 3.5.0 and 3.5.1, database version management is handled by Flyway. On first startup the backend automatically applies the `V3_5_2` migration — which adds the sibling sort-order table, the OpenAPI error-response columns, and the schema table/column comments — so you do not need to manually apply a database migration SQL script during the upgrade.

### Docker environment

If you are running connectCenter in a Docker environment, update the following image tags:

* `srt-web` to `3.5.2`
* `srt-http-gateway` to `3.5.2`
* `srt-repo` to `3.5.2`
* `redis` to `7.4.8`

See [docker-compose.yml](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment) for an example.

---

## 3.5.1: Jun 21, 2026

This release focuses on OpenAPI Doc improvements, including the ability to define endpoints that do not reference a BIE, a simplified operationId format, and additional security scheme options. It also enhances the BIE Package manifest with backward-compatibility and revision reason information (delivered as a Draft 0.3 manifest — see the note below), introduces GitHub issue tracking for component changes, and resolves several bug fixes. Key platform dependencies are updated as well, including Spring Boot 3.5.15 and Angular 20.3.25.

### Enhancements
  
#### OpenAPI / OAS

* [Issue #1730 - OpenAPI Doc: Provide ability to define endpoints that do NOT reference a BIE](https://github.com/OAGi/Score/issues/1730)
* [Issue #1732 - OpenAPI Doc:  Modify the generation of the OperationId to exclude the business context in the name](https://github.com/OAGi/Score/issues/1732)
* [Issue #1729 - OpenAPI Doc: Enable the API Key and JWT bearer options as additional security scheme object](https://github.com/OAGi/Score/issues/1729)
* [Issue #1731 - OpenAPI Doc:  move the Discard button away from the Update Button](https://github.com/OAGi/Score/issues/1731)

#### BIE package

* [Issue #1733 - Populate Backward Compatibility Indicator and Revision Reason Text in BIE Package Manifest](https://github.com/OAGi/Score/issues/1733)

  > **Partially delivered — emitted only under the new Draft 0.3 manifest** (selectable via the **Manifest Version** dropdown next to **Generate**; 0.2 stays the stable default). The package-level **Revision Reason** is complete, but 0.3 is marked **Draft** because the **Backward Compatibility Indicator** design is not yet final: the confusing `syntaxIndependent` indicator will likely be dropped in favor of the XML/JSON indicators, the JSON scalar→array cardinality-flip break is still unresolved, and the rule set needs further review. See the issue's comments.

#### Component change tracking

* [Issue #1533 - Score to track github issues for component changes](https://github.com/OAGi/Score/issues/1533)

### Bug fixes

#### OpenAPI / OAS

* [Issue #1728 - OpenAPI Doc: Two separate schema objects are created for the same BIE](https://github.com/OAGi/Score/issues/1728)

#### Additional fixes

* [Issue #1744 - Cannot update an existing Context Scheme — uniqueness check treats the scheme as a duplicate of itself](https://github.com/OAGi/Score/issues/1744)
* [Issue #1738 - Remove duplicate 'Move to WIP' toolbar button from CC/DT/BIE list pages](https://github.com/OAGi/Score/issues/1738)
* [Issue #1737 - createAscc rejects the first ASCC against a non-reusable ASCCP](https://github.com/OAGi/Score/issues/1737)
* [Issue #1735 - Unexpected Results When Uplifting a BIE with Reuse BIEs](https://github.com/OAGi/Score/issues/1735)
* [Issue #1723 - Codelist value domain value not showing in UI](https://github.com/OAGi/Score/issues/1723)

### Platform updates

* Spring Boot upgraded to 3.5.15
* Angular upgraded to 20.3.25
* Routine library and security updates, including jOOQ, Netty, Lombok, MariaDB Java client, Log4j, springdoc, Spring AI, AspectJ, PlantUML, json-schema-validator, and XSOM

### Upgrade note

Before proceeding with the upgrade, we strongly recommend **backing up your data**. As with version 3.5.0, database version management in 3.5.1 is handled by Flyway. As a result, users do not need to manually apply a database migration SQL script during upgrade.

### Docker environment

If you are running connectCenter in a Docker environment, update the following image tags:

* `srt-web` to `3.5.1`
* `srt-http-gateway` to `3.5.1`
* `srt-repo` to `3.5.1` 
* `redis` to `7.4.8`

See [docker-compose.yml](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment) for an example.

---

# 3.5.0: Mar 30, 2026

This release includes significant enhancements to BIE expression and packaging, expanded JSON Schema and OpenAPI support, and several fixes for OpenAPI document generation and BIE behavior. It also updates key platform dependencies, including Spring Boot 3.5.13, Angular 20.3.18, MariaDB 11.8.6, and Redis 7.4.8.

## Enhancements

### BIE expression and packaging

* [Issue #1703 - Add Expression Format Options to Generate BIE Package](https://github.com/OAGi/Score/issues/1703)
* [Issue #1711 - Ability to Express BIEs with File Names Having a Preferred Pattern](https://github.com/OAGi/Score/issues/1711)
* [Issue #1712 - BIE Expression Option with Separated Reuse BIE and Reuse BIE Types In Separate Files](https://github.com/OAGi/Score/issues/1712)
* [Issue #1713 - Reusable BIE Type Expression - JSON Schema](https://github.com/OAGi/Score/issues/1713)
* [Issue #1714 - Reusable BIE Type Expression - XML Schema](https://github.com/OAGi/Score/issues/1714)
* [Issue #1311 - Add capability to for stand-alone export in JSON schema format](https://github.com/OAGi/Score/issues/1311)
* [Issue #1701 - Json Schema Expression of BIE lacks Descriptions](https://github.com/OAGi/Score/issues/1701)
* [Issue #1691 - Pagination Response and Meta Header no longer expressing with BIE](https://github.com/OAGi/Score/issues/1691)

### OpenAPI / OAS

* [Issue #1704 - OAS Doc HTTP 500](https://github.com/OAGi/Score/issues/1704)
* [Issue #1709 - OpenAPI Doc - Orphaned reference to a Reused BIE that was in a BIE is still being expressed](https://github.com/OAGi/Score/issues/1709)
* [Issue #1710 - OpenAPI Doc: Minor Enhancement to generate all path parameters when specified in the Resource name](https://github.com/OAGi/Score/issues/1710)
* [Issue #1715 - OpenAPI Doc: Minor Enhancement to add {version} to the resource name and pass in the Document Version into {version} during generation](https://github.com/OAGi/Score/issues/1715)

### Browser view and end-user experience

* [Issue #1700 - Enable a modified Core Component Menu item and modified Core Component screen for end user accounts for the all instances including multi-tenant cloud](https://github.com/OAGi/Score/issues/1700)
* [Issue #1699 - Allow for BCCP visibility during Browser View for Dev/Admin accounts](https://github.com/OAGi/Score/issues/1699)

### BIE state transition

* [Issue #1708 - Moving Reuse BIE to Production state causes BIEs to also automatically move to Production](https://github.com/OAGi/Score/issues/1708)

### Additional fixes

* [Issue #1628 - Can't cancel recent changes made to a BDT](https://github.com/OAGi/Score/issues/1628)


## Platform updates

* Spring Boot upgraded to 3.5.13
* Angular upgraded to 20.3.18
* MariaDB upgraded to 11.8.6
* Redis upgraded to 7.4.8

## Upgrade note

Before proceeding with the upgrade, we strongly recommend **backing up your data**. Starting with version 3.5.0, database version management is handled by Flyway. As a result, users no longer need to manually apply a database migration SQL script during upgrade.

## Docker environment

If you are running connectCenter in a Docker environment, update the following image tags:

* `srt-web` to `3.5.0`
* `srt-http-gateway` to `3.5.0`
* `srt-repo` to `3.5.0`
* `redis` to `7.4.8`

See [docker-compose.yml](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment) for an example.


# 3.4.2: Feb 13, 2025
This release includes several enhancements and bug fixes. Detailed information about each change is available in the linked issues below.

## Enhancements
- [Issue #1659 - Add support for attaching/referencing data definition documentation files (or URI pointing to documentation) to a BIE](https://github.com/OAGi/Score/issues/1659)
- [Issue #1678 - Version Change Tracking and Impact Indicators for the BIE Package](https://github.com/OAGi/Score/issues/1678)

## Bug fixes
- [Issue #1704 - OAS Doc HTTP 500](https://github.com/OAGi/Score/issues/1704)
- [Issue #1705 - JSON Schema: incorrect required property inside definition object](https://github.com/OAGi/Score/issues/1705)

If you are running connectCenter in a Docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) Docker image tags to version 3.4.2 (example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)).

## Upgrade from 3.4.1
connectCenter 3.4.1 user MUST upgrade DB schemas through the migration script [mig_3.4.1_to_3.4.2.sql](https://github.com/OAGi/Score/blob/master/score-repo/scripts/mig_3.4.1_to_3.4.2.sql) before application upgrading. It is a normal SQL script, and any preferred MySQL client could be used to execute the script. If you have no MySQL client, [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) could be an option.


# 3.4.1: Sep 5, 2025
This release includes several enhancements and bug fixes. Detailed information about each change is available in the linked issues below.

## Enhancements
- [Issue #1668 - UI Enhancement: Default library option possibly being connectSpec.](https://github.com/OAGi/Score/issues/1668)
- [Issue #1672 - UI Enhancement: Add a Where Used menu option to the browser view of a CC](https://github.com/OAGi/Score/issues/1672)
- [Issue #1673 - UI Enhancement: PlantUML option for the Show Diagram option in view bie area](https://github.com/OAGi/Score/issues/1673)
- [Issue #1677 - BIE Package Name](https://github.com/OAGi/Score/issues/1677)
- [Issue #1683 - Change sign in page label above the credentials form.](https://github.com/OAGi/Score/issues/1683)
- [Issue #1684 - Change page titles](https://github.com/OAGi/Score/issues/1684)

## Bug fixes
- [Issue #1670 - Generating OpenAPI expression does not include Context Definition in yml whereas Expressing BIE as OpenAPI does](https://github.com/OAGi/Score/issues/1670)
- [Issue #1679 - XSD expression's element declaration contains two Annotation child elements](https://github.com/OAGi/Score/issues/1679)
- [Issue #1686 - Add Control-S on BIE edit screen, even when text boxes have focus](https://github.com/OAGi/Score/issues/1686)
- [Issue #1687 - Login ID updates](https://github.com/OAGi/Score/issues/1687)

If you are running connectCenter in a Docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) Docker image tags to version 3.4.1 (example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)).

## Upgrade from 3.4.0
connectCenter 3.4.0 user MUST upgrade DB schemas through the migration script [mig_3.4.0_to_3.4.1.sql](https://github.com/OAGi/Score/blob/master/score-repo/scripts/mig_3.4.0_to_3.4.1.sql) before application upgrading. It is a normal SQL script, and any preferred MySQL client could be used to execute the script. If you have no MySQL client, [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) could be an option.


# 3.4.0.1: May 29, 2025
We are releasing version 3.4.0.1 as a patch update that includes hotfixes addressing several bugs, such as those listed below:

- The log creation time not being displayed correctly.
- The owner name not being displayed correctly in a module assignment page.
- [Issue #1665 - Right clicking on a BIE in the view BIE menu no longer shows the default browser menu](https://github.com/OAGi/Score/issues/1665)
- [Issue #1667 - Copy BIE with existing Business Context is only rendering the first BIE](https://github.com/OAGi/Score/issues/1667)

If you have already upgraded to version 3.4.0, we strongly recommend updating to this version. Otherwise, please review the [3.4.0 Release Notes](https://github.com/OAGi/Score/wiki/Release-Detail#340-may-16-2025) and perform the database migration before upgrading to this version.

If you are running connectCenter in a Docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) Docker image tags to version 3.4.0.1 (example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)).

# 3.4.0: May 16, 2025
**[Deprecated. See 3.4.0.1]**
This release includes two major new features — BIE Inheritance and Multi-Library Support — along with a few bug fixes. Detailed information about each change is available in the individual issues listed below.

## Key Features
- [BIE Inheritance](https://oagi.atlassian.net/wiki/x/CgB0QQE)
- [Multi-Library Support](https://oagi.atlassian.net/wiki/x/AgATQAE)

## Bug fixes
- [#1643 - Need to increase the size of den columns](https://github.com/OAGi/Score/issues/1643)
- [#1655 - Do not copy SVG Logo, favicon, and color theme values during updates and migrations](https://github.com/OAGi/Score/issues/1655)
- [#1661 - Context scheme value search in business context does not work for at least one case.](https://github.com/OAGi/Score/issues/1661)

If you are running connectCenter in a Docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) Docker image tags to version 3.4.0 (example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)).

## Upgrade from 3.3.x
connectCenter 3.3.x user MUST upgrade DB schemas through the migration script [mig_3.3.0_to_3.4.0.sql](https://github.com/OAGi/Score/blob/master/score-repo/scripts/mig_3.3.0_to_3.4.0.sql) before application upgrading. It is a normal SQL script, and any preferred MySQL client could be used to execute the script. If you have no MySQL client, [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) could be an option.

# 3.3.3: Nov 6, 2024

This release includes improvements related to [UI enhancements](https://oagi.atlassian.net/l/cp/51bZ4iyy) as well as some bug fixes. Here is the list of related issues.

## Enhancements
- [#1636 - Add a "copy to clipboard" button on the BIE screen](https://github.com/OAGi/Score/issues/1636)
- [#1637 - Add model browser view](https://github.com/OAGi/Score/issues/1637)
- [#1639 - Add simplified search option](https://github.com/OAGi/Score/issues/1639)
- [#1640 - Add simplified search-results view](https://github.com/OAGi/Score/issues/1640)

## Bug fix
- [#1642 - Cannot delete multiple selected Context Schemes.](https://github.com/OAGi/Score/issues/1642)

If you are running connectCenter in a Docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) Docker image tags to version 3.3.3 (example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)).


# 3.3.2: Aug 9, 2024

This release includes a patch to fix the following issues:

## Bug fix
- [#1630 Annotation is appearing twice in expressed xsd bies](https://github.com/OAGi/Score/issues/1630])

Accordingly, the previous version 3.3.1 is deprecated, and we strongly recommend upgrading to 3.3.2 if you are currently using it.

If you are running connectCenter in a Docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) Docker image tags to version 3.3.2 (example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)).

# 3.3.1: Jun 27, 2024 (Deprecated)

This patch release includes several enhancements and bug fixes as described below.

## Enhancements
- [#1616 - Linking Existing Accounts option for SSO missing developer accounts in the list](https://github.com/OAGi/Score/issues/1616)
- [#1625 - Nice to Have - Business Context is not used to Filter BIEs to Copy - Pre-populate ask](https://github.com/OAGi/Score/issues/1625)
- [#1626 - prepopulate definition on new component](https://github.com/OAGi/Score/issues/1626)

## Bug fixes
- [#1622 - Transfer Ownership UI Issue, if you click on a username in the transfer ownership list it shows a not-found works message.](https://github.com/OAGi/Score/issues/1622)
- [#1623 - BIE Uplifting Issue: Users unable to uplift BIE's that the user owns, but can uplift other users BIEs](https://github.com/OAGi/Score/issues/1623)
- [#1624 - Unable to reuse BIE as a common response body for OpenAPI document](https://github.com/OAGi/Score/issues/1624)

If you are running connectCenter in a Docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) Docker image tags to version 3.3.1 (example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)).

# 3.3.0: May 8, 2024

## New Features / Enhancements
- [#1603 - OpenAPI - refine naming convention and check for duplicate topLevelBIE by id](https://github.com/OAGi/Score/issues/1603)
- [#1615 - BIE Package](https://github.com/OAGi/Score/issues/1615)
- [#1617 - Version Info no longer appearing in BIE expression (.XSD)](https://github.com/OAGi/Score/issues/1617)
- [#1618 - Ability to Add/Remove Business Contexts from Production BIEs.](https://github.com/OAGi/Score/issues/1618)
- [#1619 - Validate for multi-level extension existence during component creation](https://github.com/OAGi/Score/issues/1619)
- [#1620 - Duplication property term check](https://github.com/OAGi/Score/issues/1620)

If you are running connectCenter in a Docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) Docker image tags to version 3.3.0 (example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)).

## Upgrade from 3.2.x
connectCenter 3.2.x user MUST upgrade DB schemas through the migration script [mig_3.2.0_to_3.3.0.sql](https://github.com/OAGi/Score/blob/master/score-repo/scripts/mig_3.2.0_to_3.3.0.sql) before application upgrading. It is a normal SQL script, and any preferred MySQL client could be used to execute the script. If you have no MySQL client, [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) could be an option.


# 3.2.2: Mar 15, 2024

This patch release includes several enhancements, such as updating the OpenAPI document expression and administrative features. Below is a list of issues in this milestone:

## Enhancements
- [#1576 - Admin capability to transfer WIP BIEs owned by any users](https://github.com/OAGi/Score/issues/1576)
- [#1577 - Ability to disassociate SSO with an account or to merge to account together](https://github.com/OAGi/Score/issues/1577)
- [#1597 - BIE's GUID should use a Top-Level ASBIEP's GUID](https://github.com/OAGi/Score/issues/1597)
- [#1602 - AVSC schemas are generating with invalid integer field](https://github.com/OAGi/Score/issues/1602)
- [#1603 - OpenAPI - refine naming convention and check for duplicate topLevelBIE by id](https://github.com/OAGi/Score/issues/1603)
- [#1604 - Reducing the amount of steps need to edit a nested reused bie](https://github.com/OAGi/Score/issues/1604)

## Bug fixes
- [#1587 - BIE Editability Restriction When EUACC is WIP and EUASCCP is Production](https://github.com/OAGi/Score/issues/1587)
- [#1588 - OpenAPI Document list not displaying properly in Chromium - previously worked fine.](https://github.com/OAGi/Score/issues/1588)
- [#1589 - OpenAPI document - insert into oas_resource_tag when updating BIE](https://github.com/OAGi/Score/issues/1589)
- [#1590 - OpenAPI document, suppressing root property no longer working](https://github.com/OAGi/Score/issues/1590)
- [#1591 - OpenAPI generated expression: Extra schemas created, two unused, same referenced BIE should not have be duplicated but set as global property](https://github.com/OAGi/Score/issues/1591)
- [#1592 - BIE referenced but not expressed in OpenAPI document](https://github.com/OAGi/Score/issues/1592)
- [#1601 - No longer can discard an OpenAPI document - Discard's forbidden! The OpenAPI Doc is used.](https://github.com/OAGi/Score/issues/1601)

If you are running connectCenter in a Docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) Docker image tags to version 3.2.2 (example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)). Additionally, the [`srt-repo`](https://hub.docker.com/repository/docker/oagi1docker/srt-repo/general) image has also been updated to version 3.2.2 to patch MariaDB to version 11.0.5. You can optionally choose to use this image.

Furthermore, the [`external-api`](https://hub.docker.com/repository/docker/oagi1docker/srt-external-api/general) module is now available. To integrate it, please refer to [this guide](https://github.com/OAGi/Score/wiki/How-to-set-up-the-external%E2%80%90api-module-in-docker%E2%80%90compose.yaml) for configuring it in your current docker-compose.yaml configuration.


# 3.2.1: Dec 13, 2023

This patch release includes several enhancements, including a variety of changes related to Open API documents (thanks to [@dubnemo](https://github.com/dubnemo)) and addressing critical security concerns (thanks to [@smorgan19](https://github.com/smorgan19)). Here is a list of issues in this milestone:

## Enhancements
- [#1193 - Refactor a property to a based ACC](https://github.com/OAGi/Score/issues/1193)
- [#1519 - Update BIE root view to include Open API options](https://github.com/OAGi/Score/issues/1519)
- [#1569 - When Deleting a BIE, check to see if the BIE is referenced in an OpenAPI document](https://github.com/OAGi/Score/issues/1569)
- [#1570 - Add BIE Release to Edit OpenAPI Document view](https://github.com/OAGi/Score/issues/1570)
- [#1571 - OpenAPI Document Generated YML - PATCH request and response are swapped](https://github.com/OAGi/Score/issues/1571)
- [#1574 - Refined custom x-oagis-* properties move to the BIE level, add x-oagis-bie-uri](https://github.com/OAGi/Score/issues/1574)
- [#1584 - Http Gateway Image is showing 2 critical vulnerabilities associated with CVE-2023-28531 and CVE-2023-45853](https://github.com/OAGi/Score/issues/1584)

## Bug fix
- [#1579 - Releases Details What's Changed Feature/Button available for End User Accounts](https://github.com/OAGi/Score/issues/1579)

If you are running connectCenter in the docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) docker image tags to `3.2.1` (Example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)).

In addition, the [`external-api`](https://hub.docker.com/repository/docker/oagi1docker/srt-external-api/general) module is now available. To use it, please read [this guide](https://github.com/OAGi/Score/wiki/How-to-set-up-the-external%E2%80%90api-module-in-docker%E2%80%90compose.yaml) on setting it up in your current docker-compose.yaml configuration.

# 3.2.0: Nov 3, 2023
This release includes several enhancements, including addition of the 'OpenAPI Document' menu to manage merged OpenAPI expressions, moving `den` columns from CC history tables to CC manifest tables, etc. Here are some of the key changes:

## Enhancements
- [#1221 - REST API support for SCORE to access/update its contents (BIE, Schema, CC, OAGIS spec) to support tool integration and automation](https://github.com/OAGi/Score/issues/1221) (Special thanks to [@lmkennethburnett](https://github.com/lmkennethburnett))
- [#1298 - Enable Deprecation of a property on a BIE for OpenAPI support](https://github.com/OAGi/Score/issues/1298)
- [#1492 - Consider an interim approach to generate and merge multiple OpenAPI YML files into one file](https://github.com/OAGi/Score/issues/1492) (Special thanks to [@dubnemo](https://github.com/dubnemo) and [@bingqi2045](https://github.com/bingqi2045))
- [#1553 - Provide ability to delete multiple notification messages](https://github.com/OAGi/Score/issues/1553)
- [#1558 - Update connectCenter colors to better reflect our brand color template](https://github.com/OAGi/Score/issues/1558)
- [#1562 - Move den field from CC tables to CC_manifest tables](https://github.com/OAGi/Score/issues/1562)

If you are running connectCenter on the docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general), [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general), and [`srt-repo`](https://hub.docker.com/repository/docker/oagi1docker/srt-repo/general) docker image tags to `3.2.0` (Example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)).

## Upgrade from 3.1.x
Score 3.1.x user MUST upgrade DB schemas through the migration script [mig_3.1.0_to_3.2.0.sql](https://github.com/OAGi/Score/blob/master/score-repo/scripts/mig_3.1.0_to_3.2.0.sql) before application upgrading. It is a normal SQL script, and any preferred MySQL client could be used to execute the script. If you have no MySQL client, [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) could be an option.


# 3.1.2: Oct 27, 2023
This is a patch release to fix a module set release validation failure for connectSpec 10.10.1. If you are running connectCenter on the docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) docker image tags to `3.1.2` (Example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)).

## Bug fixes
- [#1551 - Validation 500 error when running module set release validation](https://github.com/OAGi/Score/issues/1551)

# 3.1.1: Oct 13, 2023
This release contains several bug fixes and small enhancements. Here is a list of changes:

## Enhancements
- [#1524 - New User Banner or Help Area on the Login Page](https://github.com/OAGi/Score/issues/1524)
- [#1529 - Add 'Find Reuses' menu option in View/Edit BIE popup menu](https://github.com/OAGi/Score/issues/1529)
- [#1535 - Update Score logo to connectCenter logo for tenant.oagiscore.net](https://github.com/OAGi/Score/issues/1535)
- [#1537 - Update the Score favicon to the new connect favicon](https://github.com/OAGi/Score/issues/1537)

## Bug fixes
- [#1506 - Change the structure of the BCCP DEN with the DT DEN](https://github.com/OAGi/Score/issues/1506)
- [#1543 - AVSC schema generates an invalid schema when a component has no children attributes](https://github.com/OAGi/Score/issues/1543)
- [#1546 - Error when updating BIE with new code lists](https://github.com/OAGi/Score/issues/1546)
- [#1551 - Validation 500 error when running module set release validation](https://github.com/OAGi/Score/issues/1551)
- [#1552 - Revised core components in WIP state will produce a bug in creating release draft process](https://github.com/OAGi/Score/issues/1552)

Please see [Score 3.1.1 milestone](https://github.com/OAGi/Score/milestone/78?closed=1) for more details.

If you are running Score on the docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) docker image tags to `3.1.1` (Example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)).

# 3.1.0: Aug 27, 2023

This release includes several enhancements and bug fixes, including 'Convert Database to MariaDB', addition of AVSC/AVRO as an Expressable schema format, etc. Here are some of the key changes:

## Enhancements
- [#1526 - Convert Database to MariaDB](https://github.com/OAGi/Score/issues/1526)
- [#1500 - Addition of AVSC/AVRO as an Expressable Schema Format](https://github.com/OAGi/Score/issues/1500)
- [#1520 - View BIE - Search BIEs across any Branch](https://github.com/OAGi/Score/issues/1520)

## Bug fixes
- [#1538 - Error expressing JSON Schema in demo.oagiscore.ent](https://github.com/OAGi/Score/issues/1538)
- [#1536 - Cannot change the BDT of Value BCCP](https://github.com/OAGi/Score/issues/1536)

# 3.0.4: Jun 7, 2023

This is a patch release included changing a logo, updating BCCP DENs, and bug fixes. If you are running Score on the docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) docker image tags to `3.0.4` (Example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)).

## Enhancements
- [#1505 - Logo changed](https://github.com/OAGi/Score/issues/1505)
- [#1506 - Change the structure of the BCCP DEN with the DT DEN](https://github.com/OAGi/Score/issues/1506)

## Bug fixes
- [#1483 - OpenAPI Expression - When expressing an array, make the inner object a global property, and have the array reference that property](https://github.com/OAGi/Score/issues/1483)
- [#1383 - missing format check for the external csv file upload](https://github.com/OAGi/Score/issues/1383)
- [#1501 - Definition should not be overwritten in the derived BDT if it was changed earlier](https://github.com/OAGi/Score/issues/1501)
- [#1504 - Revision number is reset to 1 after the SC is removed](https://github.com/OAGi/Score/issues/1504)


# 3.0.3: May 18, 2023

This is a patch release included several enhancements and bug fixes. If you are running Score on the docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) docker image tags to `3.0.3` (Example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)).

## Enhancements
- [#1481 - OpenAPI Expression - Enable reusable global schema when a BIE references a reusable BIE](https://github.com/OAGi/Score/issues/1481)
- [#1482 - Feature Request: Retain Enabled Properties, including their primitives, cardinality, and context definitions of a reused BIE when user disables its reuse](https://github.com/OAGi/Score/issues/1482)
- [#1483 - OpenAPI Expression - When expressing an array, make the inner object a global property, and have the array reference that property](https://github.com/OAGi/Score/issues/1483)
- [#1484 - Use of Pattern keyword for date related primitives.](https://github.com/OAGi/Score/issues/1484)
- [#1491 - Use a different background color for each role.](https://github.com/OAGi/Score/issues/1491)
- [#1494 - Add a "Components" tab to the home screen dashboard for displaying Component related work](https://github.com/OAGi/Score/issues/1494)
- [#1495 - Add control-S/command-S hotkey functionality for saving when on the BIE edit screen and component edit screen](https://github.com/OAGi/Score/issues/1495)

## Bug fixes
- [#1486 - Removing a Reused BIE at Lower Level removes a higher level reference to a different reused](https://github.com/OAGi/Score/issues/1486)
- [#1488 - Cannot update the description of a Context Schema Value](https://github.com/OAGi/Score/issues/1488)

# 3.0.2: Apr 28, 2023

This is a patch release included several enhancements and bug fixes. If you are running Score on the docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) docker image tags to `3.0.2` (Example: [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment)).

* Note: the `srt-repo` image has been updated to `3.0.2` to keep up with the base image, MySQL, which has been updated from 5.7.41 to 5.7.42. Please consider updating the version of the `srt-repo`.

## Enhancements
- [#1469 - Allow BCCs referencing BCCPs based on Open Identifier to be selected as an integer (override feature)](https://github.com/OAGi/Score/issues/1469)
- [#1472 - Change the prefix "oagis-id-" with "_" for the "id" attribute in XML schema](https://github.com/OAGi/Score/issues/1472)
- [#1473 - Allow mass status update of BIEs from WIP -> QA -> Production similar to Core Components](https://github.com/OAGi/Score/issues/1473)

## Bug fixes
- [#1470 - Generated migration script does not contain *_manifest_tag records.](https://github.com/OAGi/Score/issues/1470)
- [#1471 - "413 Request Entity Too Large" Response during BIE updating.](https://github.com/OAGi/Score/issues/1471)
- [#1476 - Confirm Verb tagged as Noun](https://github.com/OAGi/Score/issues/1476)

# 3.0.1: Apr 7, 2023

This is a patch release included several enhancements and bug fixes. If you are running Score on the docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) docker image tags to `3.0.1`.

## Enhancements
- [#1424 - Set Base ACC - make Conflicts a dialog box that forces me to either click OK or Copy to Clipboard](https://github.com/OAGi/Score/issues/1424)
- [#1447 - Add validation function for the module set release](https://github.com/OAGi/Score/issues/1447)
- [#1452 - Add 'Generate Migration Script' function](https://github.com/OAGi/Score/issues/1452)
- 'Stand-alone' export in XML schema format - Related to [#1311 - Add capability to for stand-alone export in JSON schema format](https://github.com/OAGi/Score/issues/1311)

## Bug Fixes
- [#1356 - Uplifting BIE feature is not uplifting attached Code lists](https://github.com/OAGi/Score/issues/1356)
- [#1458 - Create Business Term: cannot paste the full length of a URI](https://github.com/OAGi/Score/issues/1458)
- [#1460 - XML schema generated via Module Set Release should use 'import' if the reference has a different namespace](https://github.com/OAGi/Score/issues/1460)
- [#1464 - Long Definitions for Business Terms mark through the Updated On Column](https://github.com/OAGi/Score/issues/1464)


# 3.0.0: Mar 21, 2023

This release includes several enhancements and bug fixes, including multi-tenancy, business term management, tagging, etc. Here are some of the key changes:

## Enhancements

* [#1346](https://github.com/OAGi/Score/issues/1346) Update database and BIE retrieval to support multi-tenancy
* [#602](https://github.com/OAGi/Score/issues/602) Create Business Term capabilities map to BIE tables and relate to a data catalog
* [#1047](https://github.com/OAGi/Score/issues/1047) Add a "OAGIS Entity" filter to CC VIew/Edit page and also ASCCP selection page for BIE creation
* Upgrade Angular to 14.2.12 and Spring Boot to 3.0.4
   - [#1333](https://github.com/OAGi/Score/issues/1333) Angular v14
   - [#1425](https://github.com/OAGi/Score/issues/1425) Http-Gateway Image Contains 2 Critical Security Vulnerabilities

## Bug Fixes

* [#1353](https://github.com/OAGi/Score/issues/1353) Fail to update context scheme value that derived from the code list
* [#1365](https://github.com/OAGi/Score/issues/1365) 'My recent BIEs' and 'My unused extensions in BIEs' panels in homepage doesn't show DEN
* [#1393](https://github.com/OAGi/Score/issues/1393) If the code list is in Deleted state it should be displayed using Strikethrough font for the code list selection
* [#1431](https://github.com/OAGi/Score/issues/1431) "Update" button unexpectedly disabled when editing BIE
* [#1445](https://github.com/OAGi/Score/issues/1445) Nothing's happened during creating a new module set with 'default' option.

Please see [Score 3.0 milestone](https://github.com/OAGi/Score/milestone/67?closed=1) for more details.

## Upgrade from 2.4.x
Score 2.4.x user MUST upgrade DB schemas through the migration script [mig_2.4.0_to_3.0.0.sql](https://github.com/OAGi/Score/blob/v3.0.0/score-repo/scripts/mig_2.4.0_to_3.0.0.sql) before application upgrading. It is a normal SQL script, and any preferred MySQL client could be used to execute the script. If you have no MySQL client, [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) could be an option.


# 2.4.1: Feb 17, 2023
This is a patch release included several enhancements in OpenAPI expression. If you are running Score on the docker environment, you need to update the [`srt-web`](https://hub.docker.com/repository/docker/oagi1docker/srt-web/general) and [`srt-http-gateway`](https://hub.docker.com/repository/docker/oagi1docker/srt-http-gateway/general) docker image tags to `2.4.1`.

## Enhancements
- [Add option to suppress root property to OpenAPI expression](https://github.com/OAGi/Score/issues/1317)
- [OpenAPI template is missing operationId](https://github.com/OAGi/Score/issues/1341)
- [Add Security Scheme capabilities to the OpenAPI template](https://github.com/OAGi/Score/issues/1351)

## Bug Fixes
- [BIE Expression → Open Document Spreadsheet fails for all types (ODS, FDOS, XLSX)](https://github.com/OAGi/Score/issues/1400)


# 2.4.0.1: Dec 07, 2022 (Updated)
This version is a patch release to fix the reported bugs. Score 2.4.0 users need to upgrade the `srt-web` and `srt-http-gateway` docker image tags from `2.4.0` to `2.4.0.1`.

## Bug Fixes
* Uplifting BIE needs warning message under verification when reused BIEs need to be mapped, and other potential issues [#1350](https://github.com/OAGi/Score/issues/1350)
* Spring Security Core Critical Vulnerability in Http-Gateway Image [#1354](https://github.com/OAGi/Score/issues/1354)

# 2.4.0: Oct 30, 2022

## Upgrade from 2.3.0
Score 2.4.0 has DB schema changes. Score 2.3 user MUST upgrade DB schemas through the migration script [mig_2.3.0_to_2.4.0.zip](https://github.com/OAGi/Score/files/10072839/mig_2.3.0_to_2.4.0.zip) before application upgrading. It is a normal SQL script, and any preferred MySQL client could be used to execute the script. If you have no MySQL client, [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) could be an option.

## Enhancements
* Create Open Document Format expression capabilities to handle large volumes of data in Comma Separated Value (CSV) format as well as supporting needs of Small, Medium-sized Enterprises [#992](https://github.com/OAGi/Score/issues/992)
* Create pop up message warning of specific property conflicts when re-assigning Base ACC to another ACC [#1024](https://github.com/OAGi/Score/issues/1024)
* Show cardinality in the CC and BIE tree [#1045](https://github.com/OAGi/Score/issues/1045)
* Modify OAS expression to use OAS extensions to hold the guid, eliminate guid from reference to have cleaner code generation [#1148](https://github.com/OAGi/Score/issues/1148)
* Improve the real estate of the Code List UI [#1156](https://github.com/OAGi/Score/issues/1156)
* Add Name and Description fields to Module Set Release (MSR) [#1177](https://github.com/OAGi/Score/issues/1177)
* Display the number of files and directories on the Edit Module Set page [#1178](https://github.com/OAGi/Score/issues/1178)
* Display the number of assigned CCs to the CC assignment page [#1179](https://github.com/OAGi/Score/issues/1179)
* Change BIE pages to show DEN instead of just property term [#1188](https://github.com/OAGi/Score/issues/1188)
* Enhance algorithm to check for duplicate property when adding a new one [#1192](https://github.com/OAGi/Score/issues/1192)
* Add the ability to get a url link pointing directly to BIE's component/attribute level object [#1254](https://github.com/OAGi/Score/issues/1254)
* Change labels 'OAGIS Developer' to 'Standard Developer' [#1288](https://github.com/OAGi/Score/issues/1288)
* Express identifier as id in JSON properties [#1301](https://github.com/OAGi/Score/issues/1301)
* OpenAPI Expression issue: Eliminate duplicate schema object in OAS yaml when the same BIE is referenced [#1302](https://github.com/OAGi/Score/issues/1302)
* Update Resource Path in OAS expression to include Business Context and Version [#1308](https://github.com/OAGi/Score/issues/1308)
* Have 'Code Generation Friendly' feature become the default and only behavior and eliminate the non-code-gen option from the UI [#1338](https://github.com/OAGi/Score/issues/1338)

## Bug Fixes
* Compare in history showed incorrect content [#1185](https://github.com/OAGi/Score/issues/1185)
* Unable to uplift from 10.8 to 10.8.1 in v2.3 on oagiscore.net - infinite loop [#1291](https://github.com/OAGi/Score/issues/1291)
* Code List name in BIE Expression doesn't properly show the value of the agency ID list value. [#1329](https://github.com/OAGi/Score/issues/1329)
* OAGIS 10.8.3 Module Release cannot be exported with a new agency ID list revision. [#1330](https://github.com/OAGi/Score/issues/1330)
* The value domains for CDTs show empty or null value. [#1337](https://github.com/OAGi/Score/issues/1337)

Please see [2.4.0 milestone](https://github.com/OAGi/Score/milestone/65?closed=1) for more details.

# 2.3.1: Jul 15, 2022

This is a patch release to fix [a critical bug](https://github.com/OAGi/Score/issues/1307) that admin end-users can't access 'Pending SSO' menu. Users who have not relied on OAuth2 identification providers, such as 'OpenID Connect', have no need to update this version. Another issue is to update docker images to fix critical vulnerabilities recently reported in the CVE. Thanks to [**@smorgan19**](https://github.com/smorgan19) for reporting this issue.

Issues:
- [#1293](https://github.com/OAGi/Score/issues/1293): Srt Repo Image 2.3.0 contains a critical vulnerability
- [#1306](https://github.com/OAGi/Score/issues/1306): Redis image contains a critical vulnerability
- [#1307](https://github.com/OAGi/Score/issues/1307): End User Admin accounts reverts back to the login page when Pending SSO page is selected

Please see [2.3.1 milestone](https://github.com/OAGi/Score/milestone/66?closed=1) for more details.

# 2.3.0: May 14, 2022

This release contains several important changes ([DT Management](https://github.com/OAGi/Score/issues/493), [Agency ID List Management](https://github.com/OAGi/Score/issues/7), [Module Management](https://github.com/OAGi/Score/issues/801)), new features ([ACC Refactoring](https://github.com/OAGi/Score/issues/1193), [Seperating Admin role](https://github.com/OAGi/Score/issues/1274)), and bug fixes. 

Please see [2.3.0 milestone](https://github.com/OAGi/Score/milestone/64?closed=1) for more details.

## Clean installation via Docker
Follow the [installation instruction here](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up).

## Upgrade from 2.2.0
Since Score 2.3.0 has DB schema changes, Score 2.2.0 user MUST upgrade DB schemas through the migration script [mig_2.2.0_to_2.3.0.zip](https://github.com/OAGi/Score/files/8771900/mig_2.2.0_to_2.3.0.zip) before application upgrading. It is a normal SQL script, and any preferred MySQL client could be used to execute the script. If you have no MySQL client, [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) could be an option.

### [Important Note] Score repo image upgrading issue
It reported a Score repo docker image upgrading issue, especially from v2.1. We made a change to make volume ownership to non-root privileges, and it causes a conflict. Here's an error message:
```
score-db-1        | 2022-06-27 13:05:37+00:00 [Note] [Entrypoint]: Entrypoint script for MySQL Server 5.7.38-1debian10 started.
score-db-1        | 2022-06-27 13:05:38+00:00 [Note] [Entrypoint]: Initializing database files
score-db-1        | mysqld: Can't create directory '/var/lib/mysql/' (Errcode: 17 - File exists)
score-db-1        | 2022-06-27T13:05:38.242209Z 0 [Warning] TIMESTAMP with implicit DEFAULT value is deprecated. Please use --explicit_defaults_for_timestamp server option (see documentation for more details).
score-db-1        | 2022-06-27T13:05:38.243438Z 0 [ERROR] Aborting
score-db-1        | score-db-1 exited with code 1
```

If you have the same problem, first make a backup data. And clean up all docker containers and volumes using `docker-compose rm` and `docker volume prune` commands. The following is an example with these commands:

```
$ docker-compose rm
? Going to remove score-frontend-1, score-backend-1, score-db-1, score-redis-1 Yes
[+] Running 4/0
 ⠿ Container score-redis-1     Removed                                                                                                 0.0s
 ⠿ Container score-backend-1   Removed                                                                                                 0.1s
 ⠿ Container score-frontend-1  Removed                                                                                                 0.0s
 ⠿ Container score-db-1        Removed                                                                                                 0.0s

$ docker volume prune
WARNING! This will remove all local volumes not used by at least one container.
Are you sure you want to continue? [y/N] y
Deleted Volumes:
score_db-volume
score_redis-volume

Total reclaimed space: 846.8MB
```

After that, run `docker-compose up -d` command and import a backup file to restore data.


# 2.2.0: September 17, 2021

This release contains not only new Score features and fixes but also the new OAGIS 10.7.2 release and Score DB schema update.

The main changes to the core component(CC) are as follows.
 - `Where Used` functionality has been added. You can immediately see which CCs a particular node is related to in the tree. [See details](https://github.com/OAGi/Score/issues/820)
 - Supplementary components can be excluded from the search with a CC tree as default. It can be turned on/off by a checkbox UI. Similar feature also available on the BIE tree. [See details](https://github.com/OAGi/Score/issues/1054)

The main changes on the BIE are as follows.
 - You can create a BIE from an End-User CC. See user guide in the Help menu for some restrictions to ensure the consistency between the BIE and CCs as they can still be changed. [See details](https://github.com/OAGi/Score/issues/1154)
 - The `Reset` button was added to the BIE detail pane. It returns BIE data to the initialized CC's data. [See details](https://github.com/OAGi/Score/issues/568)
 - Deprecated CCs are shown as gray background in the BIE tree.  [See details](https://github.com/OAGi/Score/issues/1018)

In addition, UI improvement and bug fixes have been added. Please see [2.2.0 milestone](https://github.com/OAGi/Score/milestone/13?closed=1) for more details.

## Clean Score 2.2 installation via Docker

Follow the [installation instruction here](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up).

**It is important **to execute this [After installation script](https://github.com/OAGi/Score/files/7123236/migration_auto_increment_for_initial_data.sql.zip) right after the docker deployment before any use. This script is needed to  distinguish between core components created by users of the standard (in on-prem instances) and core components created by a standard body.

In case you need help, here's the guide for [Connect to Score database](https://github.com/OAGi/Score/wiki/How-to-backup-and-restore-Score-data#1-connect-to-score-database).

## Upgrade

There are two steps to 2.2.0 upgrade since there are database changes. Make sure your current version is 2.1.0, if not perform upgrades in sequence of the Score releases.

1. Upgrade the database. You should take down the application server to prevent any changes to the data during the upgrade. 
>>1.1 Make a backup data before upgrade database.    

>>1.2 If Score v2.1.0 was installed from the green field.
      
>>>* Please execute [this java command line program](https://github.com/OAGi/Score/files/7179868/Score2.2.0-migration-program.jar.zip) before executing the database migration script - [mig_2.1.0_to_2.2.0.sql.zip](https://github.com/OAGi/Score/files/7248442/mig_2.1.0_to_2.2.0.sql.zip). It is needed to distinguish between end-user core components and developer core components.
>>>* **Note**, it is assumed that there is no core component that has been revised or created with a Developer account. If your instance has undergone such action please contact Score developer team at hakju.oh@nist.gov.


A command line example for localhost is as follows.

          ```$bash
          $ java -jar Score2.2.0-migration-program.jar --host=localhost --user=oagi --password={YOUR PASSWORD}
          -------------------------
          Relocate User data.
          -------------------------
          Relocate user data...
          Update relative data...
          Completed.
          ```
>>1.3 If Score v2.1.0 was upgraded from the previous release

>>>* Only execute the database migration script [mig_2.1.0_to_2.2.0.sql.zip](https://github.com/OAGi/Score/files/7248442/mig_2.1.0_to_2.2.0.sql.zip).

2. Upgrade the front end components

If you are using a `docker-compose.yml` file, you can use the instructions as shown below.
Note that `srt-web` image now exposes `4200` port instead of `80` for mitigating security concerns.

- `srt-web` image got updated to 2.2.0
    ```diff
    -    image: oagi1docker/srt-web:2.1.0
    -    ports:
    -      - 4200:80
    +    image: oagi1docker/srt-web:2.2.0
    +    ports:
    +      - 4200:4200
    ```

- `srt-http-gateway` image got updated to 2.2.0
    ```diff
    -    image: oagi1docker/srt-http-gateway:2.1.0
    +    image: oagi1docker/srt-http-gateway:2.2.0
    ```

  Also, `srt-http-gateway` container now has allocated 4G memory resources.
    ```diff
    -    depends_on:
    -      - db
    -      - redis
    +    depends_on:
    +      - db
    +      - redis
    +    deploy:
    +      resources:
    +        limits:
    +          memory: 4096M
    +      reservations:
    +          memory: 2048M
    ```

# 2.1.0: June 2,  2021

Release detail - [2.1.0 milestone](https://github.com/OAGi/Score/milestone/60?closed=1)

## Clean Installation via Docker

Follow the [installation instruction here](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up).

## For upgrade, follow the procedure below.

As always, before upgrade with database changes, [back up your data](https://github.com/OAGi/Score/wiki/How-to-backup-and-Restore-Score-data) first. And you have to upgrade to the previous release before this upgrade, skipping releases is not allowed.

There are three steps to this upgrade that has to be done in this specified sequence. 1) Update data which includes fixing some data and syncing OAGIS  data including 10.7.1 and working branch. 2) Update database schema. 3) Update and redeploy Score 2.1.0 docker-compose.yml file. 

## 1. Update data using a Java command line program.

Please download

[For java 11: Score2.1.0-migration-program.jar](https://github.com/OAGi/Score/files/6576972/Score2.1.0-migration-program.jar.zip)

[For java 8: Score2.1.0-migration-program.jar](https://github.com/OAGi/Score/files/6687889/Score2.1.0-migration-program-java8.jar.zip) 

And execute it in an environment where Score database is accessible. We will use this program to accomplish two tasks **a) fix BIE data and **b) adding OAGIS 10.7.1 data. Instruction for each of these task is provide provided after the command line options below.  

```
your console$ java -jar Score2.1.0-migration-program.jar -h
Usage: scoremig [-hV] [--password[=<password>]]... [--host=<host>]
                [--port=<port>] --type=<type> --user=<user>
Score migration program.
  -h, --help          Show this help message and exit.
      --host=<host>   Host on which Score Repository is located. Default:
                        localhost
      --password[=<password>]
                      Password to use when connecting to server.
      --port=<port>   TCP/IP port number for connection. Default: 3306
      --type=<type>   Task name to be executed. Available: 'oagis1071',
                        'fixprimitive'.
      --user=<user>   Score Repository user name to use when connecting to
                        server.
  -V, --version       Print version information and exit.
```

### a) Fix primitive info of 10.7.0.1 BIE uplifted from 10.6 BIE

The first task is data correction. During BIE's Uplift process, we found that the BIE of 10.7 is referring to the code list of 10.6.
This task finds incorrect references of 10.7.0.1 BIE and replaces them with a valid code list.
 
Please use `--type=fixprimitive` to execute this task. An example command line for localhost is as follows.

```
your console$ java -jar Score2.1.0-migration-program.jar --type=fixprimitive --host=localhost --port=3306 --user=oagi --password
Enter value for --password (Password to use when connecting to server.):
```

If the program found that there are data that need to be fixed, you will get the message like below.
If not, the program exits and the task is finished (i.e., no data need to be corrected).

```

---------------------------------------------------------
Fix primitive info of 10.7.0.1 BIE uplifted from 10.6 BIE
Note: If your Score instance has only OAGIS 10.7 please upgrade it to 10.7.0.1 First.
---------------------------------------------------------
Database connected.
Step(1/2) Search for 10.6 end-user code lists that are used by 10.7.0.1 BIEs.
NAME	|	GUID	|	LIST ID	|	VERSION	|	AGENCY ID	|	OWNER
CL_10.6_only	| dfe64a982c294cdaa17a5fda5b96273b	| 606caa5210c34b8d84efcfcb383b9a12	| 1	|	402	|	khlee
CL_10.6_and_10.7.0.1	| bd595c4d31a24c59a20609b6527c3e0e	| c6a9aad078da456bbdf80864e6a33c57	| 1	|	402	|	khlee
CL_duplicated_name_case	| 2b52f057adad44ac9fe3c4fc516ab5dd	| c14b81b45dd24d0fbce14eb32a117eb3	| 1	|	402	|	khlee
3 code list(s) from 10.6 above have been found that are used in 10.7.0.1 BIEs.
Please uplift these code lists to 10.7.0.1 before continuing otherwise they will be replaced with default primitives.
Press Enter to continue.
```

Through this step, check the required code list in 10.7.0.1 and uplift the required code list through the Score. Once done with code lists uplift, press Enter to proceed to the next step. It is important to note that if there is no corresponding code list in 10.7.0.1, the troubling BIE nodes will be updated to point to its default primitive instead. After hitting Enter, the program proceeds to step 2 and you will see messages similar to the code block below based on the following three situations. For the the third situation, a user input is needed:

1. Can not find same name code list.
    - The node will be updated to its default primitive.
2. Only one code list found.
    - The node will be updated to referring to found code list.
3. Multiple code lists found.
    - The matching list is displayed, selectable among them.


```
Step(2/2) Fix the BIEs that use these 10.6 code lists to use the 10.7.0.1 code list.
---------------------------------------------------------
Attention! - The top-level BIE with `Get Item Master[248b94f07f884688ae77ae32a0c62935]` has the node `Get Item Master/Data Area/Item Master/Identifier` updated to its the default primitive from `CL_10.6_only` because there is no code list with the same name.
---------------------------------------------------------
Top Level BIE `Get Item Master[248b94f07f884688ae77ae32a0c62935]` has the node `Get Item Master/Application Area/Receiver/Sequence Number` that uses a 10.6 code list.
There is a code list in 10.7.0.1 with the same name shown below. It will be used to replace the 10.6 code list ::
NAME | GUID | LIST ID | VERSION | AGENCY ID | OWNER
CL_10.6_and_10.7.0.1 | 370445aa79404bb68ea1e7cf08684be6 | 755f463bf4684324b1d1e3e446eaa162 | 1 | 402 | khlee
---------------------------------------------------------
Top Level BIE `Get Item Master[248b94f07f884688ae77ae32a0c62935]` has the node `Get Item Master/Application Area/Correlation Identifier` that uses a 10.6 code list. There are 2 code lists in 10.7 with the same name shown below. Please select one to replace.
INDEX | NAME | GUID | LIST ID | VERSION | AGENCY ID | OWNER
1. | CL_duplicated_name_case | 99565d68916344bf911375263f6e7ad0 | c58197f2ac844798add484ead608f83e | 1 | 402 | khlee
2. | CL_duplicated_name_case | 7b3e2c46d8964ed1a28eef3e039ae4ed | 345526b3091c468b92c62a94066312dd | 1 | 402 | khlee
Enter the index to select [1-2]:
1
Migration finished.
```
  
### b) Syncing OAGIS data including 10.7.1 release and working branch content

Please use `--type=oagis1071` in the command line to accomplish this task. A command line example for localhost is as follows.

```
your console$ java -jar Score2.1.0-migration-program.jar --type=oagis1071 --host=localhost --port=3306 --user=oagi --password
Enter value for --password (Password to use when connecting to server.):
```

This test updates the user's database with the changed data from 10.7.1 and the latest information currently working on it.
After the data migration is done, update the schema for Score 2.1.0.

```

-------------------------
Add OAGIS 10.7.1 release.
-------------------------
Relocate user data...
Clean up old data...
Insert 10.7.1 data...
Update relative data...
Alter Score 2.1.0 schema...
Completed.
```


## 2. Update the docker-compose file point to Score 2.1.0 docker images

- `srt-web` image got updated to 2.1.0
    ```diff
    -    image: oagi1docker/srt-web:2.0.0.3
    +    image: oagi1docker/srt-web:2.1.0
    ```

- `srt-http-gateway` image got updated to 2.1.0
    ```diff
    -    image: oagi1docker/srt-http-gateway:2.0.0.3
    +    image: oagi1docker/srt-http-gateway:2.1.0
    ```


# 2.0.0.4d: April 19, 2021

This release fixes [bug in the OAGIS 10.7](https://github.com/OAGi/oagis/issues/332). See [2.0.0.4d milestone](https://github.com/OAGi/Score/milestone/61?closed=1) for details. Sales Lead Header Base ACC has two associations to the Party ASCCP - one in the CRM Header Base ACC and one in the Sales Lead Header Base ACC itself. To fix OAGIS 10.7, the Party ASCCP in the Sales Lead Header Base has to be removed from the database. This changes results in OAGIS release 10.7.0.1 that replaces OAGIS 10.7 in the Score database. 

## Clean Installation via Docker

Follow the [installation instruction here](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up).

## Upgrade

For upgrade, follow the following update instruction. If there is any BIE depends on the `Sales Lead Header Base. Party`, it too has to be manually removed. This condition can exist only in the any BIE tree containing a `Sales Lead Header` node. If the user open a `Sales Lead Header` node, he will see two Party children nodes, either one or both could be marked as used and has some user data. To prevent lost of data, the update script checks for whether there is any second Party node that is marked as used. If so, the script directs the user to manually migrate/merge data from the second Party node to the first Party node manually. Then, the user has to execute the script again to finish the migration which will delete the second Party node and corresponding CC.

The update script is a java command line program to patch Score data. It can be access at [migration-10-7-0-1.jar.zip](https://github.com/OAGi/Score/files/6339401/migration-10-7-0-1.jar.zip)

###To execute the update script

#### 1. Make sure before running this program that [java](https://openjdk.java.net/install/) is available and able to access Score DB. Start this program using the command line.

```
shell> java -jar migration-10-7-0-1.jar
```

Enter the information to access the Score database.

```
--------------------------------------
Migrate the OAGI 10.7 to OAGI 10.7.0.1
--------------------------------------
Step(1/3) Enter the Score database connection details
Hostname(default: localhost)>localhost
Port(default: 3306)>3306
Username(default: oagi)>oagi
Password> 
```

#### 2. Migration

The program will now connect to the Score DB and inspect the BIEs referring to the core component that need to be removed.
If BIEs exist that use the second Party in the `Sales Lead Header` BIE node, they have to be manually fixed to un-use that second Party node and merge the data to the first node. The script will provide the URL path of the affected BIEs. If the affected BIEs are not in the WIP state, the script will ask the user to confirm updating the state of the affected BIE to WIP.

Find the BIEs that need to be modified and display them with these information `URL`, `name`, `state`.
```
Step(2/3) Validating BIEs
[domain]/profile_bie/edit/6	Get Sales Lead. Get Sales Lead	Production
[domain]/profile_bie/edit/5	Acknowledge Sales Lead. Acknowledge Sales Lead	WIP
There are 2 BIEs using the second Party node in the "Sales Lead Header". These BIEs must be manually edited to unused the second Party node and move/merge the BIE detail to the first Party node.

Do you want to change the status of all BIEs to "WIP" for editing?(y/n)y
State updated. Please edit the BIEs using Score and then re-run this script again after making correction. 
```

Case 2-1. If there are BIEs to be modified

If there are BIEs to be modified, the program will change the BIEs to the WIP state. 
You need to open your Score using the provided URL in browser and change the affected BIEs to do not use the second Party node under a Sales Lead Header node. Then re-run this program.


Case 2-2. If there is no BIE to be modified. The program continue to update the OAGIS data and release number to 10.7.0.1. The script will show the following output.
```
Step(2/3) Validating BIEs
No BIE is using the second Party node in the "Sales Lead Header".
Press Enter to continue 10.7.0.1 migration.

Step(3/3) Migrate OAGI 10.7 to 10.7.0.1.
10.7.0.1 migration successfully finished.
```
If there is no BIE to be modified, the program ends after patching the core component data.
You can checked in Score that the 10.7 branch has now been replaced with 10.7.0.1. This indicates that the update is completed normally.

#### 3. Update the state of the affected BIEs

If BIEs are returned to WIP because there are 2-1 cases, please make sure to change BIE to the original state after all the work is completed.


# 2.0.0.3: March 9, 2021

This patch release contains several bug-fixes, especially [generating invalid BIE expression in case of having multiple reused BIEs](https://github.com/OAGi/Score/issues/1101) and [missing 'version' and 'status' properties after copying BIE](https://github.com/OAGi/Score/issues/1102). See [2.0.0.3 milestone](https://github.com/OAGi/Score/milestone/59?closed=1) for details. There is no database change so there is no database update or data migration script. Consequently, only `oagidocker/srt-web` and `oagi1docker/srt-http-gateway` docker image needs to be updated. The updated image has been uploaded to the [Docker Hub](https://hub.docker.com/u/oagi1docker). Please update your docker configurations to the new image using the `2.0.0.3` tag. If you are using a `docker-compose.yml` file, you can use the instructions as shown below.

- `srt-web` image got updated to 2.0.0.3
    ```diff
    -    image: oagi1docker/srt-web:2.0.0.2
    +    image: oagi1docker/srt-web:2.0.0.3
    ```

- `srt-http-gateway` image got updated to 2.0.0.3
    ```diff
    -    image: oagi1docker/srt-http-gateway:2.0.0.2
    +    image: oagi1docker/srt-http-gateway:2.0.0.3
    ```

# 2.0.0.2: February 23, 2021

This hotfix release fixes bugs related to CodeList in the BIE editing and BIE expression. For details check [closed issues in Milestone 2.0.0.2](https://github.com/OAGi/Score/milestone/58?closed=1). There is no database change so there is no database update or data migration script. Consequently, only `oagidocker/srt-web` and `oagi1docker/srt-http-gateway` docker image needs to be updated. The updated image has been uploaded to the [Docker Hub](https://hub.docker.com/u/oagi1docker). Please update your docker configurations to the new image using the `2.0.0.2` tag. If you are using a `docker-compose.yml` file, you can use the instructions as shown below.

- `srt-web` image got updated to 2.0.0.2
    ```diff
    -    image: oagi1docker/srt-web:2.0.0.1
    +    image: oagi1docker/srt-web:2.0.0.2
    ```

- `srt-http-gateway` image got updated to 2.0.0.2
    ```diff
    -    image: oagi1docker/srt-http-gateway:2.0.0.1
    +    image: oagi1docker/srt-http-gateway:2.0.0.2
    ```

# 2.0.0.1: February 18, 2021

This hotfix release fixes bugs related to BIE reuse in the BIE Uplifting and other minor bugs. For details check [closed issues in Milestone 2.0.0.1](https://github.com/OAGi/Score/milestone/57?closed=1). There is no database change so there is no database update or data migration script. Consequently, only `oagidocker/srt-web` and `oagi1docker/srt-http-gateway` docker image needs to be updated. The updated image has been uploaded to the [Docker Hub](https://hub.docker.com/u/oagi1docker). Please update your docker configurations to the new image using the `2.0.0.1` tag. If you are using a `docker-compose.yml` file, you can use the instructions as shown below.

- `srt-web` image got updated to 2.0.0.1
    ```diff
    -    image: oagi1docker/srt-web:2.0.0
    +    image: oagi1docker/srt-web:2.0.0.1
    ```

- `srt-http-gateway` image got updated to 2.0.0.1
    ```diff
    -    image: oagi1docker/srt-http-gateway:2.0.0
    +    image: oagi1docker/srt-http-gateway:2.0.0.1
    ```

# 2.0.0: Feb 1, 2021

Score 2.0 is a major milestone. The whole [core component (CC) management functionality](https://github.com/OAGi/Score/issues/658) including  [code list management for end-users](https://github.com/OAGi/Score/issues/815), [release management](https://github.com/OAGi/Score/issues/802), and [namespace management](https://github.com/OAGi/Score/issues/800), has been added (or revamped) allowing for making a new/revised release of a standard. It is the first time that OAGIS standard, specifically release 10.7, was made on the Score tool. Some parts of CC management functionality are yet to be completed including [code list management for developers](https://github.com/OAGi/Score/issues/781), [agency ID list management](https://github.com/OAGi/Score/issues/7), [business data type management](https://github.com/OAGi/Score/issues/493), [module management](https://github.com/OAGi/Score/issues/801), and [CC serialization](https://github.com/OAGi/Score/issues/524). 

Score 2.0 also includes a [basic BIE uplift functionality](https://github.com/OAGi/Score/issues/454) that helps the user port BIEs that are based on prior OAGIS releases to a newer release. As part of that the [end user code list uplift functionality](https://github.com/OAGi/Score/issues/1068) is also included. 

Another significant enhancement includes enhanced performance of BIE and CC trees using [Virtual Scroll](https://material.angular.io/cdk/scrolling/overview#virtual-scrolling). While trees may take a little longer to load for the first time, expanding it is much faster even when the node is deep [without a lag](https://github.com/OAGi/Score/issues/1048).

The user will also enjoy the ability to search within both CC and BIE trees to locate the desire property. Simple path based search is also supported with the forward slash.

These are just major enhancements. There are many more including addition of OAS Tag in the API specification expression. For details about all changes, check all closed issues in [Milestone 2.0](https://github.com/OAGi/Score/milestone/29?closed=1). 


Score 2.0 database schema has a very significant change. Therefore, instead of a database upgrade script, a data transfer tool is provided. It is a browser-based tool and has a [separate docker image](https://hub.docker.com/r/oagi1docker/srt-transfer). While the data transfer tool includes a validation step, as an additional layer of assurance a tool to express all BIEs from the Score database is provided. The tool can be used against both 1.7.0.2 and 2.0 instances. Exported BIEs can then be diff/compared to find out if there is any error in the data transfer of the BIE.  

To deploy Score 2.0, please use the docker-compose file [here](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up#deployment).


# 1.7.0.2
Released 11/13/2020

This patch release contains one urgent bug fix, [Transfer Ownership Bug with SSO Accounts](https://github.com/OAGi/Score/issues/1016). There is no need to migrate data. Consequently, only [`oagi1docker/srt-http-gateway`](https://hub.docker.com/r/oagi1docker/srt-http-gateway) docker image needs to be updated. The updated image has been uploaded to the [Docker Hub](https://hub.docker.com/u/oagi1docker). Please update your docker configurations to the new image using the `1.7.0.2` tag. If you are using a `docker-compose.yml` file, you can use the instructions as shown below.

- `srt-web` image got updated to 1.7.0.2
    ```diff
    -    image: oagi1docker/srt-web:1.7.0
    +    image: oagi1docker/srt-web:1.7.0.2
    ```

- `srt-http-gateway` image got updated to 1.7.0.2
    ```diff
    -    image: oagi1docker/srt-http-gateway:1.7.0.1
    +    image: oagi1docker/srt-http-gateway:1.7.0.2
    ```

# 1.7.0.1
Released 10/16/2020

This patch release contains one urgent bug fix of a [BIE expression failure in case of nested BIE reuses](https://github.com/OAGi/Score/issues/985). This is a patch release with no database change, so there is no need to migrate data. And consequently, only [`oagi1docker/srt-http-gateway`](https://hub.docker.com/r/oagi1docker/srt-http-gateway) docker image needs to be updated. The updated image has been uploaded to the [Docker Hub](https://hub.docker.com/u/oagi1docker). Please update your docker configurations to the new image using the `1.7.0.1` tag. If you are using a `docker-compose.yml` file, you can use the instructions as shown below.

- `srt-http-gateway` image got updated to 1.7.0.1
    ```diff
    -    image: oagi1docker/srt-http-gateway:1.7.0
    +    image: oagi1docker/srt-http-gateway:1.7.0.1
    ```

# 1.7.0
Released 10/06/2020

This release focuses on two new features to improve the application usability. [Synchronizing Version information with Version Identifier in BOD](https://github.com/OAGi/Score/issues/844) provides an efficient way to use version metadata in expressed BIEs. [Account lock feature](https://github.com/OAGi/Score/issues/892) also allows to control accounts access control by switching the account status to be enabled or disabled. Furthermore, security audits were performed using [OWASP ZAP](https://www.zaproxy.org/) and the application security has been strengthened, respectively. Please see [1.7 milestone](https://github.com/OAGi/Score/milestone/53?closed=1) for more details. The users who want to keep the database schema in sync with this release must execute the migration script [mig_1.6.0_to_1.7.0.sql](https://drive.google.com/file/d/14SN0KCiqqzR3cmHhBjCZsPXYNnrwyJbJ/view?usp=sharing).
As always, before upgrade with database changes, [back up your data](https://github.com/OAGi/Score/wiki/How-to-backup-and-Restore-Score-data) first. 

For the users who upgraded OAGIS 10.5 data to 10.6 by the migration script [oagis_10.5_to_10.6.sql](https://drive.google.com/open?id=1obPP_C64u1NK1_Nq465tQfqebQXmGx5x) in the earlier Score upgrade, [patch_oagis_10.5_to_10.6.sql](https://drive.google.com/file/d/1dmetmZg4N33x99KBOiVQwBrPOe6MezWj/view?usp=sharing) should be executed to fix [incorrectly OAGIS 10.5 to 10.6 data migration](https://github.com/OAGi/Score/issues/913). This script can be executed at any time during 1.7 Score upgrade.

[`oagi1docker/srt-web`](https://hub.docker.com/r/oagi1docker/srt-web), [`oagi1docker/srt-http-gateway`](https://hub.docker.com/r/oagi1docker/srt-http-gateway), and [`oagi1docker/srt-repo`](https://hub.docker.com/r/oagi1docker/srt-repo) Docker images for this release have also been uploaded to the [Docker Hub](https://hub.docker.com/u/oagi1docker). Please update your docker configurations to these images using the `1.7.0` tag. If you are using a `docker-compose.yml` file, you can use the instructions as shown below. Note that if `srt-repo` container already has a data volume in local, it will not be updated by changing the tag. In this case, apply the database migration scripts above to keep using existing data with the new release; or remove the volume to initialize fresh data for clean installation (note: remove the volume will wipe out all existing data).

- `srt-web` image got updated to 1.7.0
    ```diff
    -    image: oagi1docker/srt-web:1.6.0
    +    image: oagi1docker/srt-web:1.7.0
    ```

- `srt-http-gateway` image got updated to 1.7.0
    ```diff
    -    image: oagi1docker/srt-http-gateway:1.6.0
    +    image: oagi1docker/srt-http-gateway:1.7.0
    ```

- `srt-repo` image got updated to 1.7.0
    ```diff
    -    image: oagi1docker/srt-repo:1.6.0
    +    image: oagi1docker/srt-repo:1.7.0
    ```

After successful deployment of new docker images, the cached data in redis should be deleted with the following command:
1) Access to redis through `redis-cli`
```
$ redis-cli -h localhost -p 6379
```
2) Execute `FLUSHALL` command
```
localhost:6379> FLUSHALL
OK
```

In case of that you don't have `redis-cli`, you can remove docker volume for `redis` container by the following command:
```
$ docker volume ls | grep redis | awk '{print $2;}' | xargs docker volume rm
```

# 1.6.0
Released 09/03/2020

In this release, we focus on the [integrating SSO issue](https://github.com/OAGi/Score/issues/728) to support [OpenID Connect 1.0 authentication protocol](https://openid.net/connect/) which allows separating an authentication process from Score. Please see [the instruction](https://github.com/OAGi/Score/wiki/How-to-set-up-OpenID-Connect-Provider-configuration-in-Score) to set up SSO configurations. Also, it has bug fixes including [occurring an unexpected error during expressing BIE with Meta Header](https://github.com/OAGi/Score/issues/871). Please see [1.6 milestone](https://github.com/OAGi/Score/milestone/52?closed=1) for more details. The users who want to keep the database schema in sync with this release must execute the migration script [mig_1.5.0_to_1.6.0.sql](https://drive.google.com/file/d/1kevSnJ2mA6fUjrJbpJquj6yiCre9mEDA/view?usp=sharing).
[`oagi1docker/srt-web`](https://hub.docker.com/r/oagi1docker/srt-web), [`oagi1docker/srt-http-gateway`](https://hub.docker.com/r/oagi1docker/srt-http-gateway), and [`oagi1docker/srt-repo`](https://hub.docker.com/r/oagi1docker/srt-repo) Docker images for this release are also updated on the [Docker Hub](https://hub.docker.com/u/oagi1docker). Please update your docker configurations to these images using the `1.6.0` tag. If you are using a `docker-compose.yml` file, you can use the instructions as shown below. Note that if `srt-repo` container has already a data volume in local, it will not be updated by changing the tag. In this case, apply the database migration script to use existing data with the new release; or remove the volume to initialize fresh data for clean installation (note: remove the volume will wipe out all existing data).

- `srt-web` image got updated to 1.6.0
    ```diff
    -    image: oagi1docker/srt-web:1.5.0
    +    image: oagi1docker/srt-web:1.6.0
    ```

- `srt-http-gateway` image got updated to 1.6.0
    ```diff
    -    image: oagi1docker/srt-http-gateway:1.5.0
    +    image: oagi1docker/srt-http-gateway:1.6.0
    ```

- `srt-repo` image got updated to 1.6.0
    ```diff
    -    image: oagi1docker/srt-repo:1.5.0
    +    image: oagi1docker/srt-repo:1.6.0
    ```

Plus, the cached data in redis should be deleted with the following command:
1) Access to redis through `redis-cli`
```
$ redis-cli -h localhost -p 6379
```
2) Execute `FLUSHALL` command
```
localhost:6379> FLUSHALL
OK
```

# 1.5.0
Released 08/03/2020

In this release, we introduce the BIE reusability by [reusing of previously profiled BIEs](https://github.com/OAGi/Score/issues/821) so that it allows profiling BIEs in a bottom-up fashion. Moreover, the reference of top-level BIEs changes from ABIE to ASBIEP. As a result, users who want to preserve data from the 1.4 release can execute the migration script [mig_1.4.0_to_1.5.0.sql](https://drive.google.com/file/d/1poq294W9c4H3fNg0Pf_DJE9IrXOnKhXV/view?usp=sharing) instead of initializing database schema from scratch. You also can look at [Score 1.5.0 milestone](https://github.com/OAGi/Score/milestone/51?closed=1) for more details.

[`oagi1docker/srt-web`](https://hub.docker.com/r/oagi1docker/srt-web), [`oagi1docker/srt-http-gateway`](https://hub.docker.com/r/oagi1docker/srt-http-gateway), and [`oagi1docker/srt-repo`](https://hub.docker.com/r/oagi1docker/srt-repo) Docker images for this release are also updated on the [Docker Hub](https://hub.docker.com/u/oagi1docker). Please update your docker configurations to these images using the `1.5.0` tag. If you are using a `docker-compose.yml` file, you can use the instructions as shown below. Note that if `srt-repo` container has already a data volume in local, it will not be updated by changing the tag. In this case, apply the database migration script to use existing data with the new release; or remove the volume to initialize fresh data for clean installation (note: remove the volume will wipe out all existing data).

- `srt-web` image got updated to 1.5.0
    ```diff
    -    image: oagi1docker/srt-web:1.4.0
    +    image: oagi1docker/srt-web:1.5.0
    ```

- `srt-http-gateway` image got updated to 1.5.0
    ```diff
    -    image: oagi1docker/srt-http-gateway:1.4.0
    +    image: oagi1docker/srt-http-gateway:1.5.0
    ```

- `srt-repo` image got updated to 1.5.0
    ```diff
    -    image: oagi1docker/srt-repo:1.4.0
    +    image: oagi1docker/srt-repo:1.5.0
    ```

Plus, the cached data in redis should be deleted with the following command:
1) Access to redis through `redis-cli`
```
$ redis-cli -h localhost -p 6379
```
2) Execute `FLUSHALL` command
```
localhost:6379> FLUSHALL
OK
```

# 1.4.0
Released 05/31/2020

This release contains several enhancements such as [Updating a landing page with a summary of BIEs and Extensions](https://github.com/OAGi/Score/issues/766). The most important enhancement to note is the [Defaulting of the primitives on the BBIEP & Supplementary Component (i.e., fields and attributes) whose data type term is date time, date, and time to the respective primitives] (https://github.com/OAGi/Score/issues/808). Some major bug fixes include [Correct default mappings of Date, Time, and DateTime](https://github.com/OAGi/Score/issues/809) and [Unable to show revised extension components up](https://github.com/OAGi/Score/issues/823). See [Score 1.4.0 milestone](https://github.com/OAGi/Score/milestone/47?closed=1) for more details.

If you have existing data, the database migration script ([mig_1.3.0_to_1.4.0.sql](https://drive.google.com/file/d/16oFJtAzmoPqwANEkVRaetUexFjaw6oUD/view?usp=sharing)) should be executed to update the database schema and to remove inaccurately generated BIE data (due to [#823](https://github.com/OAGi/Score/issues/823)). Make a backup data before executing the migration script.

[`oagi1docker/srt-web`](https://hub.docker.com/r/oagi1docker/srt-web), [`oagi1docker/srt-http-gateway`](https://hub.docker.com/r/oagi1docker/srt-http-gateway), and [`oagi1docker/srt-repo`](https://hub.docker.com/r/oagi1docker/srt-repo) Docker images for this release also updated on the [Docker Hub](https://hub.docker.com/u/oagi1docker). Please update your docker configurations to these images using the `1.4.0` tag. If you are using a `docker-compose.yml` file, you can use the instructions below. Note that if `srt-repo` container has already a data volume in local, it will not be updated by changing the tag. In this case, apply the database migration script to use existing data with the new release; or remove the volume to initialize fresh data for clean installation (note: remove the volume will wipe out all existing data).
 
- `srt-web` image got updated to 1.4.0
    ```diff
    -    image: oagi1docker/srt-web:1.3.1.1
    +    image: oagi1docker/srt-web:1.4.0
    ```

- `srt-http-gateway` image got updated to 1.4.0
    ```diff
    -    image: oagi1docker/srt-http-gateway:1.3.1.1
    +    image: oagi1docker/srt-http-gateway:1.4.0
    ```

- `srt-repo` image got updated to 1.4.0
    ```diff
    -    image: oagi1docker/srt-repo:1.3.0
    +    image: oagi1docker/srt-repo:1.4.0
    ```

# 1.3.1.1
Released 04/01/2020

This is a patch release that contains bug fixes such as [incorrect behavior associated with selection of multiple checkboxes](https://github.com/OAGi/Score/issues/783) and enhancements for OAS schema generation such as [removing GUID from the path in generated OAS schema](https://github.com/OAGi/Score/issues/782) and [relocate a position of examples](https://github.com/OAGi/Score/issues/785). See [Score 1.3.1.1 milestone](https://github.com/OAGi/Score/milestone/50?closed=1) for more details. 

As we mentioned in 1.3.1 release, this release is needs `srt-repo` 1.3.0 and you might need to execute the migration script if you have data in the older version of the repo ([mig_1.2.0_to_1.3.0.sql](https://drive.google.com/open?id=1uFTmoR41UyDg4OmOl2kIHXxi7PQ_Oi-0)).

[`oagi1docker/srt-web`](https://hub.docker.com/r/oagi1docker/srt-web) and [`srt-http-gateway`](https://hub.docker.com/r/oagi1docker/srt-http-gateway) Docker images for this release has also been updated on the [Docker Hub](https://hub.docker.com/u/oagi1docker). Please update your docker configurations to these images using the `1.3.1.1` tag. If you are using a `docker-compose.yml` file, you might modify it as follows,

- `srt-web` image got updated to 1.3.1.1
    ```diff
    -    image: oagi1docker/srt-web:1.3.1
    +    image: oagi1docker/srt-web:1.3.1.1
    ```

- `srt-http-gateway` image got updated to 1.3.1
    ```diff
    -    image: oagi1docker/srt-http-gateway:1.3.1
    +    image: oagi1docker/srt-http-gateway:1.3.1.1
    ```


# 1.3.1
Released 03/12/2020

This release has bug fixes including [sign-in failure issue](https://github.com/OAGi/Score/issues/771) by applying [a secure-by-default model for Cookies in Chrome 80+ browser](https://www.chromestatus.com/feature/5633521622188032) and [enhancements for searching](https://github.com/OAGi/Score/issues/774). See [Score 1.3.1 milestone](https://github.com/OAGi/Score/milestone/49?closed=1) for more details. 

As we mentioned in 1.3.0.1 release, this release is needs `srt-repo` 1.3.0 and you might need to execute the migration script if you have data in the older version of the repo ([mig_1.2.0_to_1.3.0.sql](https://drive.google.com/open?id=1uFTmoR41UyDg4OmOl2kIHXxi7PQ_Oi-0)).

[`oagi1docker/srt-web`](https://hub.docker.com/r/oagi1docker/srt-web) and [`srt-http-gateway`](https://hub.docker.com/r/oagi1docker/srt-http-gateway) Docker images for this release also updated on the [Docker Hub](https://hub.docker.com/u/oagi1docker). Please update your docker configurations to these images using the `1.3.1` tag. If you are using a `docker-compose.yml` file, you can use the instructions as follows,

- `srt-web` image got updated to 1.3.1
    ```diff
    -    image: oagi1docker/srt-web:1.3.0.1
    +    image: oagi1docker/srt-web:1.3.1
    ```

- `srt-http-gateway` image got updated to 1.3.1
    ```diff
    -    image: oagi1docker/srt-http-gateway:1.3.0.1
    +    image: oagi1docker/srt-http-gateway:1.3.1
    ```

# 1.3.0.1
Released 02/07/2020

This release contains bug fixes that changed primitive types in BIE wouldn't be able to revert ([#762](https://github.com/OAGi/Score/issues/762)) in 1.3.0. If you have not updated to 1.3.0 from 1.2.0 yet, the migration script ([mig_1.2.0_to_1.3.0.sql](https://drive.google.com/open?id=1uFTmoR41UyDg4OmOl2kIHXxi7PQ_Oi-0)) MUST need to be executed. Note that you need to take a look at 1.3.0 release note before updating. Also see [Score 1.3.0.1 milestone](https://github.com/OAGi/Score/milestone/48?closed=1) for more details. 

[`oagi1docker/srt-web`](https://hub.docker.com/r/oagi1docker/srt-web) and [`srt-http-gateway`](https://hub.docker.com/r/oagi1docker/srt-http-gateway) Docker images for this release also updated on the [Docker Hub](https://hub.docker.com/u/oagi1docker). Please update your docker configurations to these images using the `1.3.0.1` tag. If you are using a `docker-compose.yml` file, you can use the instructions as follows,

- `srt-web` image got updated to 1.3.0.1
    ```diff
    -    image: oagi1docker/srt-web:1.3.0
    +    image: oagi1docker/srt-web:1.3.0.1
    ```

- `srt-http-gateway` image got updated to 1.3.0.1
    ```diff
    -    image: oagi1docker/srt-http-gateway:1.3.0
    +    image: oagi1docker/srt-http-gateway:1.3.0.1
    ```

# 1.3.0
Released 01/31/2020

This release mainly focused on introducing an expression schema using OpenAPI Specification ([#700](https://github.com/OAGi/Score/issues/700)), improving BIE and Code List functions for usability ([#673](https://github.com/OAGi/Score/issues/673), [#737](https://github.com/OAGi/Score/issues/737), [#755](https://github.com/OAGi/Score/issues/755)), and bug fixes. See [Score 1.3.0 milestone](https://github.com/OAGi/Score/milestone/24?closed=1) for more details. The migration script ([mig_1.2.0_to_1.3.0.sql](https://drive.google.com/open?id=1uFTmoR41UyDg4OmOl2kIHXxi7PQ_Oi-0)) may need to be executed to update the database schema for this release if you want to preserve existing data. Note that make a backup data before executing the migration script.

[`oagi1docker/srt-repo`](https://hub.docker.com/r/oagi1docker/srt-repo), [`oagi1docker/srt-web`](https://hub.docker.com/r/oagi1docker/srt-web), and [`srt-http-gateway`](https://hub.docker.com/r/oagi1docker/srt-http-gateway) Docker images for this release also updated on the [Docker Hub](https://hub.docker.com/u/oagi1docker). Please update your docker configurations to these images using the `1.3.0` tag. If you are using a `docker-compose.yml` file, you can use the instructions as follows,

- `srt-web` image got updated to 1.3.0
    ```diff
    -    image: oagi1docker/srt-web:1.2.0
    +    image: oagi1docker/srt-web:1.3.0
    ```

- `srt-http-gateway` image got updated to 1.3.0
    ```diff
    -    image: oagi1docker/srt-http-gateway:1.2.0
    +    image: oagi1docker/srt-http-gateway:1.3.0
    ```
In case you are still not familiar with the 1.1.2 and up releases, please see this [link](https://github.com/OAGi/Score/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up) for basic installation guide using docker.

# 1.2.0
Released 10/20/2019

This release contains several enhancements and bug fixes. The user now can create the context scheme by importing code list data ([#531](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/531)) and assign multiple business contexts to BIE ([#671](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/671)). See [Score 1.2.0 milestone](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/milestone/41?closed=1) for more details. By the changes of database schema, the user who has a demand of preserving existing data needs to execute the migration script ([mig_1.1.2.3_to_1.2.0.sql](https://drive.google.com/open?id=1yjX5CwO2Ng9nuCXw-PShDvDf7Uez4fog)). Furthermore, OAGIS 10.6 migration script ([oagis_10_5_to_10_6.sql](https://drive.google.com/open?id=1obPP_C64u1NK1_Nq465tQfqebQXmGx5x)) also is ready. Note that `oagis_10_5_to_10_6.sql` script **MUST** be executed before `mig_1.1.2.3_to_1.2.0.sql` executes. Please make sure to back up data before executing the scripts.

[`oagi1docker/srt-repo`](https://hub.docker.com/r/oagi1docker/srt-repo), [`oagi1docker/srt-web`](https://hub.docker.com/r/oagi1docker/srt-web) and [`srt-http-gateway`](https://hub.docker.com/r/oagi1docker/srt-http-gateway) Docker images for this release also updated on the [Docker Hub](https://hub.docker.com/u/oagi1docker). Please update your docker configurations to these images using the `1.2.0` tag. If you are using a `docker-compose.yml` file, you can use the instructions as follows,

- `srt-web` image got updated to 1.2.0
    ```diff
    -    image: oagi1docker/srt-web:1.1.2.3
    +    image: oagi1docker/srt-web:1.2.0
    ```

- `srt-http-gateway` image got updated to 1.2.0
    ```diff
    -    image: oagi1docker/srt-http-gateway:1.1.2.3
    +    image: oagi1docker/srt-http-gateway:1.2.0
    ```
In case you are still not familiar with the 1.1.2 and up releases, please see this [link](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up) for basic installation guide using docker.


# 1.1.2.3
Released 09/25/2019

This release has focused on a bug fix in regard to the issue [#693](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/693), that the generated schema may contain duplicate elements. Affected releases by this release are from 1.1.2 to 1.1.2.2. At the same time, users also should execute the [migration script](https://drive.google.com/file/d/1VmrPXA1eUTDlXU-BrdxvorklEXIRrQ0h/view?usp=sharing) to clear duplicate data in DB. See the details of all the issues addressed in this release at the [Score 1.1.2.3 milestone](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/milestone/40?closed=1) page. Make sure to back up your data before executing the script.

[`oagi1docker/srt-web`](https://hub.docker.com/r/oagi1docker/srt-web) and [`srt-http-gateway`](https://hub.docker.com/r/oagi1docker/srt-http-gateway) Docker images for this release also updated on the [Docker Hub](https://hub.docker.com/u/oagi1docker). Please update your docker configurations to these images using the `1.1.2.3` tag. If you are using a `docker-compose.yml` file, you can use the instructions as follows,

- `srt-web` image got updated to 1.1.2.3
    ```diff
    -    image: oagi1docker/srt-web:1.1.2
    +    image: oagi1docker/srt-web:1.1.2.3
    ```

- `srt-http-gateway` image got updated to 1.1.2.3
    ```diff
    -    image: oagi1docker/srt-http-gateway:1.1.2
    +    image: oagi1docker/srt-http-gateway:1.1.2.3
    ```
In case you are still not familiar with the 1.1.2 and up releases, please see this [link](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up) for basic installation guide using docker. 

# 1.1.2.2 (retired)
Released 07/26/2019
09/05/2019 This release is retired. Users should use/upgrade to 1.1.2.3 directly due to issue [#693](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/693) involving duplicated data.

In this release, we fixed major bugs in regards to the editing and generating expression BIEs and added 'About' page to recognize which release currently operates on the user system. See the details at the [Score 1.1.2.2 milestone](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/milestone/38?closed=1) page.

# 1.1.2.1 (retired)
Released 05/30/2019
09/05/2019 This release is retired. User should use/upgrade to 1.1.2.3 directly due to issue #693 involving duplicated data.

This release addressed JSON schema generation and other issues logged in [Score 1.1.2.1 milestone](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/milestone/37).

# 1.1.2 (retired)
* Released 05/07/2019
09/05/2019 This release is retired. User should use/upgrade to 1.1.2.3 directly due to issue #693 involving duplicated data.

* This is the release that changed from JSF to Angular framework. See [Basic Installation Guide using Docker for Score Application Release 1.1.2 and up](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/wiki/Basic-Installation-Guide-using-Docker-for-Score-Application-Release-1.1.2-and-up) for Docker deployment instruction. The application logic is intended to be exactly the same as 1.1.1.2d release with no database change. Switching the web application component between the two releases was designed to be possible to reduce the risk of up taking the Angular framework.  

* Always make sure that the data is backed up before upgrading.

# 1.1.1.2d
This release contains upgrading OAGIS 10.4 to 10.5 and new features of the JSON schema generation.

* [Issue #590](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/590) Upgrade OAGIS 10.4 to 10.5.
* [Issue #603](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/603) 'MetaHeader' and 'PaginationResponse' profiling for JSON schema.

See more at [SRT 1.1.1.2d milestone](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/milestone/36).

This release contains a database change that affects upgrades (not a clean install).

# 1.1.1.1
This release contains few bug fixes.

* [Issue #575](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/575) Missing "items" properties for generating JSON schema as an array.
* [Issue #576](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/576) Failing to update user-defined core-components' data.

See [SRT 1.1.1.1 milestone](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/milestone/35).

# 1.1.1
This release contains updating JSON schema generation rules, bug fixes, and user guide documentations for beginners. 
### Below is highlights of feature enhancements
* [Issue #543](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/543),
  [Issue #562](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/562),
  [Issue #564](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/564) Revise JSON Schema Generation Rules.
* [Issue #566](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/566) Changes generate schema filename rules.

### User-Guide
* [Issue #544](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/544) Now the main menu at the top-right of the page, the user can access a user guide.

See details about all bugs and enhancements [here](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/milestone/33).
# 1.1.0_3d
This release contains a schema fix of the `srt-repo` v1.1.0_0 for MySQL, which contains incorrect unique key on `abie` table. See the [Issue #548](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/548).

This release contains a database change that affects upgrades (not a clean install).

# 1.1.0_2
This release contains a bug fix related to the code list. Check out the issues fixed in the [1.1.0.2 milestone](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/milestone/31).

# 1.1.0_1
This release contains a bug fix of the JSON Schema Expression which does not reflect changes of BBIE and BBIE_SC primitive types. See the [Issue #532](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/issues/532).

By this release published, the prior docker image's tag name changes to 1.1.0.0 and the tag 1.1.0 is now pointed to 1.1.0.1 as an alias. This release does not relevant with `srt-repo` docker images by the [SRT release scheme](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/wiki/SRT-Release-Numbering-Scheme).

# 1.1.0
This release has a beta JSON schema generation function. It is beta because OAGi JSON/Mobile working group has not finalized the JSON schema Naming and Design Rules and respectively the necessary production rules to generate JSON schema from the SRT repository. Please make sure that your `docker-compose.yml` file points to the image tags 1.1.0 for both the `oagi1docker/srt-repo` and `oagi1docker/srt-web`. Please read below if you are not doing a clean docker-based installation of 1.1.0. 

**IMPORTANT** Please note that there are database changes in this release. For the docker-based deployment, if you have the prior version of the srt-repo docker image, you MUST execute a database script to alter your schema and data (docker will not overwrite existing repository installation even if you have updated the `docker-compose.yml` file to point to 'oagi1docker/srt-repo`). The script which contains DDL and DML statements can be downloaded here [migration script](https://drive.google.com/drive/u/0/folders/1BRRGaAYUVtNPQhmAiPWD0dJGjOVNraef). Optionally, you can read the database change note in [1.0.0 to 1.1.0 document](https://drive.google.com/open?id=1kvmNsvmtI9F6wXNXLW0pJmTzl4aBsXLKD6Q4NNHmRpg). 
In order to run the script, you can use any SQL clients like the [Oracle SQL Developer](http://www.oracle.com/technetwork/developer-tools/sql-developer/overview/index.html). Instead, the SQL\*Plus in the docker container also can be used. The following command prompt sequences describe how to run the script in the SQL\*Plus.

```
> CNT_ID=`docker container ls | grep srt-repo | awk '{print $1}'` # Suppose that the srt-repo is running.
> docker cp mig_1.0_to_1.1_oracle.sql $CNT_ID:/u01/app/oracle     # Copy the script file to the container.
> docker exec -it $CNT_ID /bin/bash                               # Execute /bin/bash of the container.

root:/# su - oracle                                               # Change the session to the 'oracle' user.
oracle:~$ sqlplus oagi/oagi                                       # Execute SQL\*Plus

SQL> @mig_1.0_to_1.1_oracle.sql                                   # Run the script
```

# 1.0.1
The significant change in this release is the UI update. Menus have been changed to consistently use Core Component terminology as the main label while standard specific (such as OAGIS) terms are in the UI component's tool tip and parenthesis of form labels. To display tool tips, the user click on the username drop down menu and select the specific terminology.

It is also IMPORTANT to note that this release has no database change (and hence there is no 1.0.1 tag in the SRT-repo docker repository). However, there is a UI simplification that may affect existing data. Specifically, on the BIE (formerly Profile BOD) page, if you have specified Definition in the text box other than ASBIE Definition and BBIE Definition, the UI in 1.0.1 no longer display those definitions. We assume that no one has used other definitions other than the ASBIE Definition box and the BBIE Definition box. 

Other minor fixes and enhancements are also included. Check the "1.0.1 Milestone" in the Issues log.  

We have created a link between 1.0.1 tag and 1.0 tag of the srt-web docker images. In this way, the user who pull 1.0 tag will automatically get 1.0.1 tag of the srt-web and going forward the latest 1.0.x releases. This is described in more detail in the [OAGIS SRT Environment Installation Guide using Docker](https://github.com/OAGi/OAGi-Semantic-Refinement-and-Tooling/wiki/OAGIS-SRT-Environment-Installation-Guide-using-Docker)

# 1.0-mysql
This is the release 1.0 but with MySQL database backend. It is IMPORTANT to note that this is a development test to use MySQL as the backend database. It has not received much testing. 

# Tag: 20180126. This tag is synonymous with 1.0 tag
* CC revision was added.
* Release management was added, although still not quite stable.
* User management was added.
* Profile BOD (or now any component can be profiled) can now be managed with multiple OAGIS releases. Although the extension is limited to OAGIS CCs. The end user defined CC (EUDCC) management still need an enhancement.
* Ownership of CCs can be transferred.
* There are also many other bug fixes and UI improvements such as on the Profile BOD editing page - changing the update successful message to a floating dialog box and that the tree position is not reset to the top after the update.

# Tag: Justransform_08122017
This is the version given to JT. It can handle only one OAGIS release. Limited CC editing, i.e., The user can create/update CC but cannot revise. The profile BOD, Context, and Code List managements are stable. The user can only extend a profile BOD using OAGIS CCs and end user defined CCs.

