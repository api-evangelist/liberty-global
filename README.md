# Liberty Global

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

Liberty Global is a London-headquartered converged connectivity group that owns and operates fixed-broadband and mobile networks across Europe, mostly through joint ventures rather than under its own brand — Virgin Media O2 in the United Kingdom (50/50 with Telefonica), VodafoneZiggo in the Netherlands (50/50 with Vodafone Group), Telenet in Belgium, and Virgin Media Ireland — serving roughly 80 million connections over fibre-rich broadband and 5G. It sits in the value chain as a network owner and holding company, not as a developer-facing platform. Liberty Global has been a GSMA Open Gateway participant since the initiative launched at MWC 2023 and announced a Network-as-a-Service framework with AWS in February 2024 built on CAMARA standard APIs, but its API posture toward developers is partner-gated and indirect: there is no first-party developer portal on libertyglobal.com — the developer.libertyglobal.com hostname advertised on its own GitHub organisation profile does not resolve — and every callable CAMARA network API reaches the market through the operating joint ventures (Virgin Media O2's UK KYC Age Verify, KYC Tenure and SIM Swap APIs; VodafoneZiggo's four Dutch network APIs) or through the operators' shared channels, never from the parent. The only OpenAPI definitions Liberty Global itself publishes are the Apache-2.0 RDK App Store service specs in its public GitHub organisation.

**Areas:** Telecommunications · United Kingdom · Broadband · Fixed Broadband · Mobile Network Operator · Network APIs · CAMARA · Open Gateway · 5G · Europe · Set-Top Box · RDK

## Liberty Global on APIs.io

Everything profiled for Liberty Global is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/liberty-global/](https://apis.io/providers/liberty-global/)** — or go straight to one of the APIs or properties below.

### APIs (3)

- [Liberty Global Maintainer API](https://apis.io/apis/liberty-global/liberty-global-maintainer-api/) — The Maintainer API from Liberty Global — 4 operation(s) for maintainer.
- [Liberty Global STB API](https://apis.io/apis/liberty-global/liberty-global-stb-api/) — The STB API from Liberty Global — 2 operation(s) for stb.
- [Liberty Global Applications API](https://apis.io/apis/liberty-global/liberty-global-applications-api/) — The Applications API from Liberty Global, for applications.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [liberty-global-mcp.yml](https://apis.io/servers/liberty-global/liberty-global-mcp-yml/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Liberty Global Agentic Access](https://apis.io/agentic-access/liberty-global/liberty-global-agentic-access/)

#### JSON Schema (8)

The data models the API reads and writes.

- [Application](https://apis.io/schemas/liberty-global/liberty-global-application/)
- [ApplicationForUpdate](https://apis.io/schemas/liberty-global/liberty-global-application-for-update/)
- [Maintainer](https://apis.io/schemas/liberty-global/liberty-global-maintainer/)
- [MaintainerApplicationDetails](https://apis.io/schemas/liberty-global/liberty-global-maintainer-application-details/)
- [MaintainerForUpdate](https://apis.io/schemas/liberty-global/liberty-global-maintainer-for-update/)
- [MaintainerList](https://apis.io/schemas/liberty-global/liberty-global-maintainer-list/)
- [StbApplicationDetails](https://apis.io/schemas/liberty-global/liberty-global-stb-application-details/)
- [StbApplicationsList](https://apis.io/schemas/liberty-global/liberty-global-stb-applications-list/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Liberty Global Context](https://apis.io/jsonld/liberty-global/liberty-global-context/)

#### Collections (3)

Postman and Open Collection request collections.

- [AppStore Bundle Service API](https://apis.io/collections/liberty-global/open-liberty-global-appstore-bundle-service/)
- [AppStore Caching Service API](https://apis.io/collections/liberty-global/open-liberty-global-appstore-caching-service/)
- [ASMS API](https://apis.io/collections/liberty-global/open-liberty-global-appstore-metadata-service/)

#### Overlays (3)

OpenAPI overlays, including conversational phrasing for each operation.

- [Liberty Global Appstore Bundle Service Overlay](https://apis.io/overlays/liberty-global/liberty-global-appstore-bundle-service-overlay/)
- [Liberty Global Appstore Caching Service Overlay](https://apis.io/overlays/liberty-global/liberty-global-appstore-caching-service-overlay/)
- [Liberty Global Appstore Metadata Service Overlay](https://apis.io/overlays/liberty-global/liberty-global-appstore-metadata-service-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Liberty Global API Rules](https://apis.io/rules/liberty-global/liberty-global-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [Liberty Global Authentication](https://apis.io/security/liberty-global/liberty-global-authentication/)
- [Liberty Global Domain Security](https://apis.io/security/liberty-global/liberty-global-domain-security/)
- [Liberty Global Vulnerability Disclosure](https://apis.io/security/liberty-global/liberty-global-vulnerability-disclosure/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.libertyglobal.com/)
- [Blog](https://www.libertyglobal.com/news-insights/insights/)
- [Compliance](https://www.libertyglobal.com/about/corporate-governance/data-privacy-protection/)
- [Terms of service](https://www.libertyglobal.com/legal-notices/)
- [Privacy policy](https://www.libertyglobal.com/privacy-and-security-policy/)
- [GitHub](https://github.com/LibertyGlobal)

## API Evangelist rating

**Kin Score 42.8** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 69.6 |
| Contract quality | 44.8 |
| Contract governance | 31.8 |
| Operational transparency | 28.6 |
| Developer ergonomics | 39.9 |
| Access clarity | 38.3 |

**Agent readiness 45.3** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 35.0** — Telecommunications

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/liberty-global/](https://apis.io/providers/liberty-global/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Liberty Global: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/liberty-global/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
