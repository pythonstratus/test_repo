# Phase I and II Update Draft


## Purpose of this draft

This draft holds replacement and new text for the Phase I and Phase II parts of *USPS – CBP: ACE Interface Phase III – Requirements*. The technical detail comes from the USPS / CBP ACE API Interface Control Document (ICD) v2.1, dated December 2, 2026 (API v1.7.0). The ICD's Appendix C and Revision History were not reviewed.

| Section of this draft | Where it goes in the requirements doc | Action |
| --- | --- | --- |
| Phase I: wording fixes | Section 3, Purpose and Scope paragraphs | Replace paragraphs |
| Phase I: as implemented | Section 3, after Implementation Timeline | Add subsection |
| Phase II | New section after Section 3 | Add section once scope is confirmed |
| Appendix B | Appendix B, above the YAML | Add heading and intro |
| Open items | Not for the doc | Resolve with Jaya and the architects |

## Phase I: wording fixes to Section 3

Two paragraphs in Section 3 need rewording: payloads are JSON only (YAML is just the specification format), and "IATMATT" is a typo. Paste these in place of the current paragraphs.

**Purpose and objectives:** The purpose of USPS CBP ACE Interface Phase I is to transmit USPS ITMATT data to the CBP ACE system through a REST API, sending JSON payloads over HTTPS as defined in an OpenAPI 3.0 (YAML) specification, while continuing to transfer ITMATT to CBP ATS through the existing ETL process. The ETL process will be discontinued in Phase III, after ACE is confirmed to process ITMATT successfully and to interact with internal and external systems.

**Phase I Scope & specifications:** Phase I scope is to create API JSON specifications matching ITMATT (UPU M33) and to transmit ITMATT to the CBP ACE system by setting up the necessary technical and hardware infrastructure, including API endpoints. The API specification is in Appendix B. The governing interface definition is the USPS / CBP ACE API Interface Control Document v2.1 (December 2, 2026).

## Phase I: as implemented

Phase I went live on September 22, 2026. Under ICD v2.1, CBPMAN sends ITMATT to the CBP ACE External API every 5 minutes, with at most 5,000 items per request.

| Item | Phase I implementation |
| --- | --- |
| Source system | CBPMAN (USPS), Spring Boot / Java |
| Destination | CBP ACE External API |
| Message | ITMATT (Item Attributes), UPU M33 |
| Endpoint | POST /itmatt |
| Base URL | https://api-ng.cbp.dhs.gov/ace-usps-external-api/{env}/v1/ (env = test or prod) |
| Authentication | OAuth 2.0 Client Credentials; bearer token on every call |
| Transport | HTTPS (TLS) through the USPS proxy, with a custom truststore |
| Payload | JSON object with one item array; maximum 5,000 items per request |
| Required item fields | ID, parties, natureOfTransactionCode, totalDeclaredValue, contentPiece, event |
| Unique key | Item ID plus date (IDs can be reused after 365 days) |
| Schedule | Every 5 minutes (batch status key CRON-ITMATT) |
| Current specification | ICD v2.1, December 2, 2026; API v1.7.0 |

**Batch processing.** Each scheduled run works as follows:

1. Select ITMATT records created since the last successful run, up to database time minus a 5-minute lag.
2. Split the records into chunks of no more than 5,000 items.
3. Send each chunk as a separate POST, in sequence.
4. Advance the batch watermark only after every chunk succeeds.

**Error handling and recovery.**

- Token: reused until it expires (300 seconds in the ICD sample), then refreshed.
- Retry: a non-2xx response triggers one retry with a refreshed token. If the retry fails, the remaining chunks are skipped and the watermark does not advance. An I/O exception aborts the chunk with no retry.
- Duplicates: chunks are not transactional, so the next run resends the whole window, including chunks CBP already accepted.
- Self-heal: after a successful run, a 24-hour lookback finds unsent items and sends up to 5,000 per run (on by default).
- Audit: items in successful chunks are recorded in CUSTOMS.CBP\_SENT\_T. Self-heal is disabled if that table is missing.
- Empty window: no request is sent and the watermark does not advance.

**API responses.**

| Code | Meaning |
| --- | --- |
| 201 | Resource created; request sent successfully |
| 400 | Bad request; error in the received request |
| 401 | Unauthorized request |
| 403 | Access denied |
| 429 | Too many requests in a short time |
| 503 | Service unavailable |

Every 4xx and 5xx response returns a common error body (ErrorMessage): the API version, the HTTP code, a message, and a list of detailed errors that name the field at fault and a valid example (ICD §7).

## Phase II (draft; scope to confirm)

The ICD defines two more message types and an ITMATT correction call that fall outside Phase I's ITMATT-only scope. This draft treats them as Phase II until Jaya confirms.

**Purpose and objectives:** Phase II extends the CBPMAN to CBP ACE interface so that USPS sends pre-advice of despatch (PREDES) and responses to CBP item referrals (ITMREFRSP), and can correct ITMATT records it has already sent.

**Phase II Scope & specifications:**

| Capability | UPU standard | Endpoint | Schedule | Purpose |
| --- | --- | --- | --- | --- |
| PREDES (Pre-advice of Despatch) | M41-7 | POST /predes | Every 5 minutes | Notifies CBP of a despatch before it arrives; each receptacle lists customs barcodes that match S10 numbers sent in ITMATT |
| Item Referral Response (ITMREFRSP) | M54-2 REFRSP V1 | POST /item-ref-resp | Every 10 minutes | Answers a CBP item referral (INC or ASC) with R10 (Export Cancelled) or R40 (ITMATT updated and re-sent) |
| ITMATT correction | M33 | PATCH /itmatt/update | As needed | Overwrites a previous ITMATT transmission by CBP ID; rejected if the tariff is already paid |

Payload notes:

- PREDES: the root is a JSON array with one element per despatch. Each despatch has a despatchID and receptacles; each receptacle has receptacleID, originCountryCode, destinationExchangeOffice (port of entry), carrierCode, originDepartureDate, destinationArrivalDate and customsBarcodes.
- ITMREFRSP: the root object carries mailFlow ("I" = import) and an item array of up to 5,000. Each item has IDRef (S10 value, up to 13 characters, plus the CBP referral reference) and response (code R10 or R40, date-time as YYYYMMDDHHMM, USPS response reference). The IDRef key is uppercase on the wire, as in the UPU spec.
- ITMATT correction: same request body as POST /itmatt.

Supporting jobs in ICD §8.3, phase not stated:

| Job | Schedule |
| --- | --- |
| Kafka Inbound | Every 30 seconds |
| Kafka Outbound | Every 30 seconds |
| Kafka Disposition | Every 30 seconds |
| Kafka Tariff | Every 30 minutes |
| Monitoring (WebSocket /topic/monitor) | Every 55th second |

**Implementation timeline:** not stated in the ICD; confirm the Phase II go-live date.

**Deliverable matrix and test results:** to be added in the same format as the Phase I test results dashboard.

## Appendix B: heading and intro

Paste this heading and paragraph above the YAML listing. Fill in the bracketed version and date once the right YAML file is confirmed (see Open items).

**Appendix B – ITMATT API Specification (OpenAPI 3.0.1)**

This appendix reproduces the OpenAPI definition for the ITMATT message, file international-tariffs.yaml, version \[x.x.x\], dated \[MM/DD/YYYY\]. It defines every ITMATT field with its data type and length limit. Endpoints, authentication, environments and error handling are governed by the USPS / CBP ACE API Interface Control Document v2.1 (December 2, 2026). Message payloads are JSON; YAML is used only for this specification.

The ICD has its own Appendix B (PREDES sample payload). When citing this appendix, say "Appendix B of the requirements document" so readers don't confuse the two.

## Open items

Settle these seven points before the update goes to Jaya. The first two change what goes into the document.

- [ ] **YAML version.** The international-tariffs.yaml header shows version 1.6.0 (updated 05/07/2025), server api.usps.com/international-tariffs/v3, API-key security and path /tariffs. ICD v2.1 shows API v1.7.0, the api-ng.cbp.dhs.gov base URL, OAuth 2.0 and POST /itmatt. Get the v1.7.0 file from the architects. Its "reviewed on" and "approved on" lines are also still placeholders.
- [ ] **Phase II scope.** Confirm which of PREDES, ITMREFRSP, PATCH /itmatt/update and the Kafka jobs belong to Phase II, and their go-live dates. The ICD revision history should show when each was added.
- [ ] **Expected status code.** CBP's contract returns 201, but CBPMAN's expected-status setting (cbp.expected-status.itmatt) defaults to 200. Unless production overrides it, every successful send logs a contract warning.
- [ ] **Duplicate resends.** When a later chunk fails, the next run resends chunks CBP already accepted. Confirm how ACE handles a repeated ITMATT with the same ID and date; this may be a Phase III requirement.
- [ ] **PREDES limits.** The ICD gives no maxItems or field lengths for PREDES, and the 5,000-item chunking covers only ITMATT and ITMREFRSP. Confirm CBP's limits.
- [ ] **Referral intake.** The ICD covers USPS responses to CBP item referrals but not how USPS receives the referrals, possibly through the Kafka Inbound or Disposition jobs. Confirm the channel.
- [ ] **Correction key.** PATCH /itmatt/update overwrites "based on CBP ID." Confirm whether that is the item's S10 ID plus date or an identifier CBP assigns.


Hi Jaya and Sundar,

I didn't have edit permission on the shared Phase III Requirements document, so I made the updates in a local copy, which is attached. Please review the changes below and send me your feedback before I merge them into the main document.

Phase I (Section 3), updated
- Corrected the Purpose wording. Payloads are JSON only; YAML is just the format of the OpenAPI specification. The old text said "API JSON/YAML file format."
- Fixed the "IATMATT" typo and cited ICD v2.1 (December 2, 2026; API v1.7.0) as the governing interface document.
- Added an "As implemented" subsection:
  - Interface: CBPMAN (Spring Boot/Java) sends to the CBP ACE External API through POST /itmatt, using OAuth 2.0 client credentials.
  - Schedule and limits: runs every 5 minutes, sends at most 5,000 items per request and splits larger batches.
  - Uniqueness: each item is identified by its ID plus date.
  - Error handling: retry, self-heal and audit behavior, plus the API response codes.

Phase II, new section (scope to confirm)
- PREDES (UPU M41-7): POST /predes every 5 minutes. It sends pre-advice of despatch, linking receptacles and customs barcodes to the S10 numbers in ITMATT.
- Item Referral Response (UPU M54-2): POST /item-ref-resp every 10 minutes. USPS answers CBP INC/ASC referrals with R10 (Export Cancelled) or R40 (ITMATT updated and re-sent).
- ITMATT corrections: PATCH /itmatt/update overwrites an earlier transmission. CBP rejects the correction if the tariff has already been paid.
- Supporting jobs: Kafka Inbound, Outbound, Disposition and Tariff, plus monitoring. These are listed but not yet assigned to a phase.
- The go-live date and test results are placeholders for now.

Appendix B
- Added the full ITMATT OpenAPI YAML. It runs to about [X] pages. If that's too long, I can keep a one-page endpoint summary in the appendix and attach the .yaml file separately.

Questions for you
1. Phase II scope: do PREDES, Item Referral Response, PATCH corrections and the Kafka jobs all belong to Phase II? What is the go-live date?
2. YAML version: my YAML file is v1.6.0 (May 2025). It uses the api.usps.com server, API-key authentication and the /tariffs path. The ICD is v1.7.0 and uses the CBP base URL, OAuth 2.0 and /itmatt. Is there a v1.7.0 YAML I should use instead?
3. Appendix B: is it OK to keep the full YAML, or would you prefer the summary plus an attached file?

Thanks,
