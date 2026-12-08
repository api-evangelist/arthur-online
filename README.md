# Arthur Online

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

Arthur Online is a London-headquartered UK property management software platform, founded in 2008 and acquired by Aareon in January 2021, that gives letting agents, self-managing landlords, block and social housing managers, and student accommodation operators a cloud system of record for properties, units, tenancies, tenants, applicants, viewings, maintenance work orders, certificates, utilities and rental financials, with companion mobile apps for managers, tenants, contractors and owners. It sits in the middle of the UK residential lettings value chain: it is the agency-side operational system that pushes stock out to the Rightmove and Zoopla portals and pulls accounting into Xero and QuickBooks, rather than a listings marketplace or a data cooperative. Its API posture is unusually open for the sector but is not open data: the full Arthur API v2 reference is published without a login as a public Postman collection at developer.arthuronline.co.uk covering 324 documented requests across 16 resource areas, yet every call is tenant-scoped OAuth 2.0 Authorization Code plus an X-EntityID header, credentials are issued only from inside a paying Arthur account after contacting Arthur support, and no data is readable anonymously. There is no RESO posture at all — the United Kingdom has no MLS, no NAR, and no RESO Data Dictionary or Web API certification regime, so listings interoperability here is portal-to-CRM feeds rather than a certified machine-readable standard.

**Areas:** Real Estate · United Kingdom · Property Management · PropTech · Rentals · Lettings · Tenancy · Maintenance · Property Listings · Social Housing · Student Housing · Block Management

## Arthur Online on APIs.io

Everything profiled for Arthur Online is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/arthur-online/](https://apis.io/providers/arthur-online/)** — or go straight to one of the APIs or properties below.

### APIs (32)

- [Arthur Online Applicant API](https://apis.io/apis/arthur-online/arthur-online-applicant-api/) — The Applicant API from Arthur Online — 5 operation(s) for applicant.
- [Arthur Online Contractor Invoices API](https://apis.io/apis/arthur-online/arthur-online-contractor-invoices-api/) — The Contractor Invoices API from Arthur Online — 2 operation(s) for contractor invoices.
- [Arthur Online Credit Checks API](https://apis.io/apis/arthur-online/arthur-online-credit-checks-api/) — The Credit Checks API from Arthur Online — 1 operation(s) for credit checks.
- [Arthur Online Entities API](https://apis.io/apis/arthur-online/arthur-online-entities-api/) — The Entities API from Arthur Online — 2 operation(s) for entities.
- [Arthur Online Invite API](https://apis.io/apis/arthur-online/arthur-online-invite-api/) — The Invite API from Arthur Online — 1 operation(s) for invite.
- [Arthur Online Messages API](https://apis.io/apis/arthur-online/arthur-online-messages-api/) — The Messages API from Arthur Online — 2 operation(s) for messages.
- [Arthur Online Offers API](https://apis.io/apis/arthur-online/arthur-online-offers-api/) — The Offers API from Arthur Online — 1 operation(s) for offers.
- [Arthur Online Properties API](https://apis.io/apis/arthur-online/arthur-online-properties-api/) — The Properties API from Arthur Online — 2 operation(s) for properties.
- [Arthur Online Property API](https://apis.io/apis/arthur-online/arthur-online-property-api/) — The Property API from Arthur Online — 1 operation(s) for property.
- [Arthur Online Quotes API](https://apis.io/apis/arthur-online/arthur-online-quotes-api/) — The Quotes API from Arthur Online — 2 operation(s) for quotes.
- [Arthur Online Readings API](https://apis.io/apis/arthur-online/arthur-online-readings-api/) — The Readings API from Arthur Online — 2 operation(s) for readings.
- [Arthur Online Register Deposit API](https://apis.io/apis/arthur-online/arthur-online-register-deposit-api/) — The Register Deposit API from Arthur Online — 1 operation(s) for register deposit.
- [Arthur Online Subtasks API](https://apis.io/apis/arthur-online/arthur-online-subtasks-api/) — The Subtasks API from Arthur Online — 2 operation(s) for subtasks.
- [Arthur Online Task API](https://apis.io/apis/arthur-online/arthur-online-task-api/) — The Task API from Arthur Online — 3 operation(s) for task.
- [Arthur Online Types API](https://apis.io/apis/arthur-online/arthur-online-types-api/) — The Types API from Arthur Online — 31 operation(s) for types.
- [Arthur Online Applicants API](https://apis.io/apis/arthur-online/arthur-online-applicants-api/) — The Applicants API from Arthur Online — 4 operation(s) for applicants.
- [Arthur Online Assets API](https://apis.io/apis/arthur-online/arthur-online-assets-api/) — The Assets API from Arthur Online — 7 operation(s) for assets.
- [Arthur Online Assigned Managers API](https://apis.io/apis/arthur-online/arthur-online-assigned-managers-api/) — The Assigned Managers API from Arthur Online — 4 operation(s) for assigned managers.
- [Arthur Online Certificates API](https://apis.io/apis/arthur-online/arthur-online-certificates-api/) — The Certificates API from Arthur Online — 5 operation(s) for certificates.
- [Arthur Online Conversations API](https://apis.io/apis/arthur-online/arthur-online-conversations-api/) — The Conversations API from Arthur Online — 11 operation(s) for conversations.
- [Arthur Online General Information API](https://apis.io/apis/arthur-online/arthur-online-general-information-api/) — The General Information API from Arthur Online — 2 operation(s) for general information.
- [Arthur Online Notes API](https://apis.io/apis/arthur-online/arthur-online-notes-api/) — The Notes API from Arthur Online — 12 operation(s) for notes.
- [Arthur Online Recurrings API](https://apis.io/apis/arthur-online/arthur-online-recurrings-api/) — The Recurrings API from Arthur Online — 2 operation(s) for recurrings.
- [Arthur Online Tags API](https://apis.io/apis/arthur-online/arthur-online-tags-api/) — The Tags API from Arthur Online — 21 operation(s) for tags.
- [Arthur Online Tasks API](https://apis.io/apis/arthur-online/arthur-online-tasks-api/) — The Tasks API from Arthur Online — 26 operation(s) for tasks.
- [Arthur Online Tenancies API](https://apis.io/apis/arthur-online/arthur-online-tenancies-api/) — The Tenancies API from Arthur Online — 5 operation(s) for tenancies.
- [Arthur Online Tenants API](https://apis.io/apis/arthur-online/arthur-online-tenants-api/) — The Tenants API from Arthur Online — 3 operation(s) for tenants.
- [Arthur Online Transactions API](https://apis.io/apis/arthur-online/arthur-online-transactions-api/) — The Transactions API from Arthur Online — 6 operation(s) for transactions.
- [Arthur Online Units API](https://apis.io/apis/arthur-online/arthur-online-units-api/) — The Units API from Arthur Online — 3 operation(s) for units.
- [Arthur Online Utilities API](https://apis.io/apis/arthur-online/arthur-online-utilities-api/) — The Utilities API from Arthur Online — 4 operation(s) for utilities.
- [Arthur Online Viewings API](https://apis.io/apis/arthur-online/arthur-online-viewings-api/) — The Viewings API from Arthur Online — 5 operation(s) for viewings.
- [Arthur Online Work Orders API](https://apis.io/apis/arthur-online/arthur-online-work-orders-api/) — The Work Orders API from Arthur Online — 29 operation(s) for work orders.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Arazzo workflows (3)

Multi-step workflows that chain operations into a business task.

- [Arthur Online - applicant to tenancy](https://apis.io/arazzos/arthur-online/arthur-online-applicant-to-tenancy/)
- [Arthur Online - maintenance dispatch](https://apis.io/arazzos/arthur-online/arthur-online-maintenance-dispatch/)
- [Arthur Online - onboard a property](https://apis.io/arazzos/arthur-online/arthur-online-onboard-property/)

#### AsyncAPI (2)

Event-driven and webhook contracts.

- [Arthur Online Webhooks](https://apis.io/asyncapis/arthur-online/arthur-online-webhooks/)
- [Arthur Online Webhooks](https://apis.io/asyncapis/arthur-online/arthur-online-webhooks-asyncapi/)

#### Event channels (1)

Individual events and webhooks the provider emits.

- [/](https://apis.io/channels/arthur-online/arthurwebhook/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [arthur-online](https://apis.io/servers/arthur-online/arthur-online/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Arthur Online Agentic Access](https://apis.io/agentic-access/arthur-online/arthur-online-agentic-access/)

#### JSON Schema (1)

The data models the API reads and writes.

- [Pagination](https://apis.io/schemas/arthur-online/arthur-online-pagination/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Arthur Online Context](https://apis.io/jsonld/arthur-online/arthur-online-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [Arthur Online Vocabulary](https://apis.io/vocabularies/arthur-online/arthur-online-vocabulary/)

#### Collections (32)

Postman and Open Collection request collections.

- [Arthur Applicants API](https://apis.io/collections/arthur-online/open-arthur-online-applicants/)
- [Arthur Assets API](https://apis.io/collections/arthur-online/open-arthur-online-assets/)
- [Arthur Certificates API](https://apis.io/collections/arthur-online/open-arthur-online-certificates/)
- [Arthur Conversations API](https://apis.io/collections/arthur-online/open-arthur-online-conversations/)
- [Arthur Entities API](https://apis.io/collections/arthur-online/open-arthur-online-entities/)
- [Arthur Financials API](https://apis.io/collections/arthur-online/open-arthur-online-financials/)
- [Arthur Maintenance API](https://apis.io/collections/arthur-online/open-arthur-online-maintenance/)
- [Arthur Notes API](https://apis.io/collections/arthur-online/open-arthur-online-notes/)
- [Arthur Properties API](https://apis.io/collections/arthur-online/open-arthur-online-properties/)
- [Arthur Tags API](https://apis.io/collections/arthur-online/open-arthur-online-tags/)
- [Arthur Tenancies API](https://apis.io/collections/arthur-online/open-arthur-online-tenancies/)
- [Arthur Tenants API](https://apis.io/collections/arthur-online/open-arthur-online-tenants/)
- [Arthur Types API](https://apis.io/collections/arthur-online/open-arthur-online-types/)
- [Arthur Units API](https://apis.io/collections/arthur-online/open-arthur-online-units/)
- [Arthur Utilities API](https://apis.io/collections/arthur-online/open-arthur-online-utilities/)
- [Arthur Viewings API](https://apis.io/collections/arthur-online/open-arthur-online-viewings/)
- [Arthur Applicants API](https://apis.io/collections/arthur-online/postman-arthur-online-applicants/)
- [Arthur Assets API](https://apis.io/collections/arthur-online/postman-arthur-online-assets/)
- [Arthur Certificates API](https://apis.io/collections/arthur-online/postman-arthur-online-certificates/)
- [Arthur Conversations API](https://apis.io/collections/arthur-online/postman-arthur-online-conversations/)
- [Arthur Entities API](https://apis.io/collections/arthur-online/postman-arthur-online-entities/)
- [Arthur Financials API](https://apis.io/collections/arthur-online/postman-arthur-online-financials/)
- [Arthur Maintenance API](https://apis.io/collections/arthur-online/postman-arthur-online-maintenance/)
- [Arthur Notes API](https://apis.io/collections/arthur-online/postman-arthur-online-notes/)
- [Arthur Properties API](https://apis.io/collections/arthur-online/postman-arthur-online-properties/)
- …and 7 more published on APIs.io

#### Overlays (16)

OpenAPI overlays, including conversational phrasing for each operation.

- [Arthur Online Applicants Overlay](https://apis.io/overlays/arthur-online/arthur-online-applicants-overlay/)
- [Arthur Online Assets Overlay](https://apis.io/overlays/arthur-online/arthur-online-assets-overlay/)
- [Arthur Online Certificates Overlay](https://apis.io/overlays/arthur-online/arthur-online-certificates-overlay/)
- [Arthur Online Conversations Overlay](https://apis.io/overlays/arthur-online/arthur-online-conversations-overlay/)
- [Arthur Online Entities Overlay](https://apis.io/overlays/arthur-online/arthur-online-entities-overlay/)
- [Arthur Online Financials Overlay](https://apis.io/overlays/arthur-online/arthur-online-financials-overlay/)
- [Arthur Online Maintenance Overlay](https://apis.io/overlays/arthur-online/arthur-online-maintenance-overlay/)
- [Arthur Online Notes Overlay](https://apis.io/overlays/arthur-online/arthur-online-notes-overlay/)
- [Arthur Online Properties Overlay](https://apis.io/overlays/arthur-online/arthur-online-properties-overlay/)
- [Arthur Online Tags Overlay](https://apis.io/overlays/arthur-online/arthur-online-tags-overlay/)
- [Arthur Online Tenancies Overlay](https://apis.io/overlays/arthur-online/arthur-online-tenancies-overlay/)
- [Arthur Online Tenants Overlay](https://apis.io/overlays/arthur-online/arthur-online-tenants-overlay/)
- [Arthur Online Types Overlay](https://apis.io/overlays/arthur-online/arthur-online-types-overlay/)
- [Arthur Online Units Overlay](https://apis.io/overlays/arthur-online/arthur-online-units-overlay/)
- [Arthur Online Utilities Overlay](https://apis.io/overlays/arthur-online/arthur-online-utilities-overlay/)
- [Arthur Online Viewings Overlay](https://apis.io/overlays/arthur-online/arthur-online-viewings-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Arthur Online API Rules](https://apis.io/rules/arthur-online/arthur-online-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Arthur Online Authentication](https://apis.io/security/arthur-online/arthur-online-authentication/)
- [Arthur Online Domain Security](https://apis.io/security/arthur-online/arthur-online-domain-security/)

#### OAuth scopes (1)

The permissions the API asks for.

- [Arthur Online Scopes](https://apis.io/scopes/arthur-online/arthur-online-scopes/)

#### Plans and pricing (3)

Published plans, tiers and prices.

- [Arthur Online Plans](https://apis.io/plans/arthur-online/arthur-online-plans/)
- [Arthur Online Plans Pricing](https://apis.io/plans/arthur-online/arthur-online-plans-pricing/)
- [Arthur Online Price Estimates](https://apis.io/plans/arthur-online/arthur-online-price-estimates/)

#### Rate limits (1)

Published request limits.

- [Arthur Online Rate Limits](https://apis.io/rate-limits/arthur-online/arthur-online-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Arthur Online Finops](https://apis.io/finops/arthur-online/arthur-online-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.arthuronline.co.uk/)
- [Documentation](https://developer.arthuronline.co.uk/)
- [Getting started](https://www.arthuronline.co.uk/connect/arthur-api)
- [API reference](https://developer.arthuronline.co.uk/)
- [Pricing](https://www.arthuronline.co.uk/pricing)
- [Sign up](https://www.arthuronline.co.uk/connect/arthur-api)
- [Support](https://support.arthuronline.co.uk/)
- [Blog](https://www.arthuronline.co.uk/arthur-insight/blog)
- [Terms of service](https://www.arthuronline.co.uk/legal/terms-and-conditions)
- [Privacy policy](https://www.arthuronline.co.uk/legal/privacy-policy)
- [GitHub](https://github.com/arthur-crm)

## API Evangelist rating

**Kin Score 50.5** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 78.6 |
| Contract quality | 29.4 |
| Contract governance | 22.0 |
| Operational transparency | 31.0 |
| Developer ergonomics | 63.7 |
| Access clarity | 83.0 |

**Agent readiness 41.5** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | negotiable (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | verified |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | documented (partial credit) |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 18.6** — Education & Research

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/arthur-online/](https://apis.io/providers/arthur-online/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Arthur Online: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/arthur-online/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
