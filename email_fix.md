Hi Sripadh,

Thanks for putting the minutes together so quickly. Before they go out, I'd suggest a few edits so they match what we discussed.

Corrections:
- Item 1: Calling the UPU lookup only when the postcode is blank is how it works today, not the change we're exploring. The proposal is to capture clean addresses at Retail through autofill.
- Item 2: The exact-match failures happen against UPU's database, not ours.
- Item 3: UPU isn't an internal USPS tool. ESRI is internal, but it doesn't support international postcodes yet; Joe said it could be enabled. We'll track results on the existing Qlik ICS2 error dashboard.
- Item 4: Jaya, not Shawn, will send the details and the cost comparison. Google lookup is the fallback only if both ESRI and UPU fall short.
- Item 5: "MPG" should be MPE. Origin ZIP mapping routes items to the JFK ISC. The S10 barcode issue started in September after a TRP change, and alphanumeric postcodes currently default to 00100.

Points to add:
- Canada and New Zealand aren't supported because their UPU contracts are still unresolved.
- Rick hasn't budgeted for this and needs cost estimates before committing.
- A later phase is to ask commercial mailers for valid postcodes, once we can offer them a lookup.
- Mickey was briefed for the first time and agreed the issue needs to be addressed.

Action items (please fill in owners and due dates):
1. Evaluate ESRI and UPU autofill in parallel and compare costs (Jaya)
2. Request a UPU demo of the autofill feature (Jaya)
3. Follow up with Joe on USPS GAS locators for international postcodes (Jaya)
4. Use the existing Qlik dashboard to track monthly ICS2 postcode errors
5. Send the deck and collateral to attendees (Jaya)
6. Add this topic to the biweekly Monday 10 AM meeting agenda (Jaya)
7. Confirm MPE sorting works with alphanumeric postcodes before rollout (Jaya, with Barry)
8. Copy the team on the UPU and ESRI emails and keep a log (Jaya)
9. Press UPU on data quality, more supported countries, and the Canada and New Zealand contracts

There are also a few typos to fix: Ootober, ocurring, solutuons, evalutation, Eurpoe, originiating, exisitng, revisitng, and customer-provide (should be customer-provided).

Happy to help with a final pass.

Thanks,
Santosh
