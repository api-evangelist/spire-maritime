# Spire Maritime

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

Spire Maritime (Spire Global) delivers satellite and terrestrial AIS vessel data - global ship positions, static vessel characteristics, voyage and destination data, port events, and predicted ETAs. The flagship Maritime 2.0 service is GraphQL-first at a single endpoint (https://api.spire.com/graphql, Bearer token auth), with a separate raw-TCP AIS stream for real-time message delivery in NMEA 0183 format. Access is enterprise / contact-sales. NOTE - following Spire Maritime's acquisition by Kpler, these APIs are being migrated/discontinued; new integrations are directed to developers.kpler.com.

**Areas:** Vessel Tracking · AIS · Maritime · Satellite AIS · Ship Tracking · Real-Time Data · Maritime Data · Predicted ETA · Port Events · Location · GraphQL

## Spire Maritime on APIs.io

Everything profiled for Spire Maritime is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/spire-maritime/](https://apis.io/providers/spire-maritime/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [Spire Maritime Vessels API](https://apis.io/apis/spire-maritime/spire-maritime-vessels-api/) — GraphQL `vessels` query returning up to 1,000 vessels per page - static data (name, MMSI, IMO, callsign, flag, shipType, dimensions), last position update…
- [Spire Maritime Messages API](https://apis.io/apis/spire-maritime/spire-maritime-messages-api/) — GraphQL query surface for decoded AIS messages (position and static/voyage reports) filtered by MMSI and time window, returned in large paginated batches.…
- [Spire Maritime Port Events API](https://apis.io/apis/spire-maritime/spire-maritime-port-events-api/) — GraphQL port-event queries - `portEventsByVessel`, `portEventsByLocation`, and `portEventsByShipType` - surfacing vessel arrivals and departures (ATA/ATD),…
- [Spire Maritime Predicted ETA / Routing API](https://apis.io/apis/spire-maritime/spire-maritime-predicted-eta-api/) — Predicted vessel routing and ETA - a `predictedVesselRoute` query taking an origin, destination, and vessel and returning the predicted sea route, distance,…
- [Spire Maritime AIS TCP Stream](https://apis.io/apis/spire-maritime/spire-maritime-ais-tcp-stream/) — Always-on real-time AIS feed delivered over a RAW TCP SOCKET (not HTTP, not WebSocket). Client opens a TCP connection to streamingv2.ais.spire.com port…
- [Spire Maritime API](https://apis.io/apis/spire-maritime/spire-maritime-api/) — Spire Maritime API as documented publicly. Contract generated from the documentation by API Evangelist (2026-12-11); not the provider's own document.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### JSON Schema (6)

The data models the API reads and writes.

- [GetQuotaResponse](https://apis.io/schemas/spire-maritime/spire-maritime-get-quota-response/)
- [GetSatelliteSatelliteidResponse](https://apis.io/schemas/spire-maritime/spire-maritime-get-satellite-satelliteid-response/)
- [GetTaskingWindowsResponse](https://apis.io/schemas/spire-maritime/spire-maritime-get-tasking-windows-response/)
- [GetUploadsResponse](https://apis.io/schemas/spire-maritime/spire-maritime-get-uploads-response/)
- [GetV2AvailabilityResponse](https://apis.io/schemas/spire-maritime/spire-maritime-get-v2-availability-response/)
- [GetWindowsResponse](https://apis.io/schemas/spire-maritime/spire-maritime-get-windows-response/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Spire Maritime Context](https://apis.io/jsonld/spire-maritime/spire-maritime-context/)

#### Collections (1)

Postman and Open Collection request collections.

- [Spire Maritime 2.0 (GraphQL)](https://apis.io/collections/spire-maritime/open-spire-maritime/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Spire Maritime API Rules](https://apis.io/rules/spire-maritime/spire-maritime-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Spire Maritime Authentication](https://apis.io/security/spire-maritime/spire-maritime-authentication/)
- [Spire Maritime Domain Security](https://apis.io/security/spire-maritime/spire-maritime-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Spire Maritime Plans Pricing](https://apis.io/plans/spire-maritime/spire-maritime-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Spire Maritime Rate Limits](https://apis.io/rate-limits/spire-maritime/spire-maritime-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Spire Maritime Finops](https://apis.io/finops/spire-maritime/spire-maritime-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://spire.com/maritime/)
- [Documentation](https://documentation.spire.com/)
- [Getting started](https://developers.wx.spire.com/overview)
- [Pricing](https://spire.com/plans/)
- [Blog](https://www.kpler.com/resources/blog)
- [Terms of service](https://www.kpler.com/company/terms-of-use)
- [Privacy policy](https://www.kpler.com/company/privacy)
- [GitHub](https://github.com/spireglobal)
- [Status](https://status.spire.com/)

## API Evangelist rating

**Kin Score 15.5** — emerging · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 78.6 |
| Contract quality | 0.0 |
| Contract governance | 0.0 |
| Operational transparency | 11.9 |
| Developer ergonomics | 32.9 |
| Access clarity | 4.3 |

**Agent readiness 3.1** — human-only

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | — |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 5.9** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/spire-maritime/](https://apis.io/providers/spire-maritime/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Spire Maritime: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/spire-maritime/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
