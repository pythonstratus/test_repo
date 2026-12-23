**Block 1: paste under "1. Executive Summary"** (replaces all the old text above 1.1)

```
This document defines the business, technical, data, security, and operational requirements for Phase III of the USPS–CBP ACE Interface, with a proposed go-live date of January 20, 2027, or earlier. Phase III supports Entry Type 13 (ET13), the electronic informal entry for international mail shipments valued at $2,500 or less, under the Interim Final Rule (IFR) effective July 24, 2026.

Phase II, implemented October 22, 2026, delivers PGA holds to USPS through the existing ATS path. Phase III moves this exchange to ACE through a direct API/JSON connection with the USPS CBPMAN system:

• CBP will process ET13 entries and PGA, AQI, and enforcement holds and releases in ACE, and send the holds and releases to USPS through the Entry Status Message.
• USPS will receive and process these messages in CBPMAN and downstream systems.
• ITMATT transmission to ATS will be discontinued. PREDES, PRECON, 350 Scan, and X12 (outbound mail) transmissions to ATS will continue.

Processing remains exception-based: USPS interdicts only mail with an explicit hold and does not wait for an ACE release. Final rule processes are not covered.

Sections 1.1 and 1.2 present requirements status, key decisions, and open questions. Section 5 details scope, and Section 10 provides the interface specifications.
```

**Block 2: paste under "2. Background"** (replaces the paragraph above Illustration 1)

```
2.1 Regulatory Context

The Interim Final Rule (IFR), effective July 24, 2026, established new entry requirements for low-value mail shipments. Beginning January 20, 2027, brokers must file entries in ACE for mail subject to PGA requirements or certain Chapter 98 and 99 conditions. Other mail will continue to be entered by spreadsheet.

2.2 Interface Phases

• Phase I (September 22, 2026): USPS began transmitting ITMATT data to ACE via API.
• Phase II (October 22, 2026): PGA holds began flowing to USPS through the existing ATS path.
• Phase III (January 20, 2027, or earlier): PGA, AQI, and enforcement holds and releases will flow from ACE to USPS through the Entry Status Message API. USPS will stop sending ITMATT to ATS.

2.3 Process Illustrations

Illustrations 1 and 2 show the Phase II physical mail and data flows. Illustration 3 shows the Phase III data flow. Appendix D contains the supporting Concept of Operations.
```

**Block 3: replaces the "5. Phase III - Purpose and Objectives" heading** (also delete the separate "5. Scope" line)

```
5. Phase III – Purpose, Objectives, and Scope
```

**Block 4: new heading after Appendix C** (paste the old Executive Summary text below it)

```
Appendix D. Concept of Operations
```

Two facts still need confirming: that September 22 was Phase I, and that ITMATT to ATS will stop, since the ConOps text says it continues.


```
Hi Jaya,

Vlad left comments on the ACE Phase III Requirements document, and I've updated it to address them. Could you please review the attached copy (saved with _SS) and let me know if you approve, or if you'd like anything changed, before I send it to him?

What I changed:

1. Executive Summary (Section 1): Rewritten to summarize this document. Vlad noted that the earlier text came from the Concept of Operations.
2. Concept of Operations: Moved the earlier text to a new Appendix D.
3. Background (Section 2): Added the regulatory context and a summary of Phases I, II, and III. The illustrations are unchanged.
4. Section 5: Removed the repeated "5. Scope" heading and renamed the section "Phase III – Purpose, Objectives, and Scope." Sections 5.1 and 5.2 are unchanged.

Two points I'd like your help confirming:

- ITMATT to ATS: Section 5.1 says this transmission will stop in Phase III, but the Concept of Operations says it continues. The new summary and Background follow Section 5.1.
- Phase I date: I listed it as September 22, 2026, when USPS began sending mail data to ACE. Is that correct?

Thank you,

```
