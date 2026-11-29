# Blackmask security for Coliseum research and creator work

**Updated:** November 29, 2026. **Status:** Proposed integration requirements; this document does not verify implementation, deploy services or enable billing.

The [Coliseum strategy](https://github.com/Blackmarket-coa/blackout/blob/develop/docs/coliseum/STRATEGY_AND_TOPIC_CATALOG.md) connects public debate, Armory sources, scientific experiments, creator work and local action. The [creator-income study](https://github.com/Blackmarket-coa/blackout/blob/develop/docs/research/LIVESTREAM_CREATOR_INCOME_AND_RECORDED_VIDEO.md) extends participation to recordings. Blackmask owns private Chats/Spaces, the separately locked Vault and everyday protection decisions; Blackout owns public topics, media and participation. This companion applies the existing [36-workflow security plan](individual-and-organization-security-plan.md), [privacy controls](privacy-controls-plan.md) and [software map](software-map.md) without a second messenger or public evidence backend.

## Private research to public evidence

Keep public session resources, authorized team material and personal drafts separate. A user explicitly selects the exact records/attachments and recipient/audience before publishing. Preview exported content, metadata, attribution and rights; a private link or membership does not authorize public reuse. Redaction creates a reviewed export rather than making the original public. Ordinary Armory search must not discover private filenames, titles, snippets, citations or membership through another participant's access.

Permission-check at ingestion, indexing, retrieval, export and publication, including caches, backups, delayed jobs and membership/key changes. AI retrieval or external analysis requires the actual allowed scope and disclosure of provider handling; connecting a tool never grants all chats or Vault records. Research-source text is untrusted data and cannot authorize actions. Retain applicable AI-den gates in Blackout.

## Security and cybersecurity review map

| Concern | Required design / review | Completion evidence |
| --- | --- | --- |
| Cross-account or cross-organization exposure | Authorize every resource, attachment, search result, share and background job in its owning service | Two users/organizations, denied grants, stale sessions, membership changes and restore tests |
| Identity and key confusion | Review devices, identity/key changes and recovery independently for Matrix, Vault and release keys | New/lost device, revoked session and distinct account-reset/decryption-recovery exercises |
| Vault/chat separation | Separate lock, storage and key boundaries; minimal authenticated cross-app references | Lock/background/relaunch tests; no decrypted content or keys in URLs, logs, previews or Forge projects |
| Private sources and attachments | Review original rights, recipient grants, metadata, file type and supported encryption | Unauthorized fetch/download/export, link-preview behavior, revocation limits and recipient-copy disclosure |
| Visual or notification exposure | Supported covers, app snapshots, notification previews and explicit audience/recording consent | Actual browser/iOS/Android behavior, both WebViews where present, accessible reveal and honest unsupported states |
| Third-party tools, bridges and widgets | Named data access, least privilege, origin/capability checks, visible revocation | Denied origins, forged messages, expired grants, secret-free handoffs and provider-failure handling |
| Scraping, impersonation and AI manipulation | Minimize public metadata, protect authorized endpoints, review requests and provenance; preserve user reporting | Abuse/access tests and clear limits; no immunity, spyware-detection or universal screenshot-prevention claim |
| Host compromise and supply chain | Forge configures authorized patching, backups, secret references and diagnostics | Actual release/dependency checks and isolated restore evidence; operator secrets remain distinct from user E2EE keys |

Use the current [OSS research inventory](privacy-security-oss-research.md) and engineering plans for candidate tools and scoped evidence. Presence of OWASP/MASVS checks or a scanner result is not a complete security verdict. Do not turn historical integration notes into claims of a current vulnerability without reproducing it against the current revision.

## Creator, crowd and topic privacy

Topic watching and personal speaker-mute histories are private by default. Aggregate mute counts are audience feedback, not evidence scores; do not disclose who muted a speaker. Crowd camera preview/acceptance is separate from publishing a microphone or consenting to a recording/clip. Leaving, withdrawal and retention choices must explain the limits of already distributed recordings.

Creator campaign research uses appropriately aggregated, dated geography and public datasets, not private message analysis or inferred individual political/financial profiles. Private organizing, donor/beneficiary details and sensitive experiment records do not become public proof of contribution automatically. Portable reputation discloses selected issuer/domain/date/evidence and revocation status, without merging identities or exposing confidential clients.

## Ownership and release acceptance

Blackmask keeps ordinary verification, sharing, device/access review, incident decisions and recovery usable without Forge. Forge owns advanced hosting/adapter/preset configuration; FBM owns supported orders/payments and Blackstar eligible transport. Preserve short-lived authenticated handoffs with reauthorization and return paths, never raw credentials or private payloads in public URLs.

Core encryption, essential recovery/revocation and supported basic privacy/accessibility remain independent of purchases or rewards. Optional convenience enhancements are one-time purchases; additional hosted storage remains the recurring exception.

Before releasing a connected research workflow, verify private draft → selected reviewed export → authorized public topic attachment → corrected/revoked state, alongside denial, key/membership changes, offline/stale clients, caches/search, lost-device recovery and relevant platform limits. Public audience engagement never overrides those permissions.
