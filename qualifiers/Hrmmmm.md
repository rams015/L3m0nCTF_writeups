Hrmmmmm... (Citrus AI) — L3m0nCTF 2026 Writeup

Challenge overview
-----------------
Citrus is a fictional Reference Desk assistant. Players interact through the chat interface and request documents in Citrus's unusual, inverted phrasing. The solve is a staged document-discovery exercise: public clues reveal an old migration batch, arithmetic determines a shelf, an index reveals a restricted record identifier, and the authorized final document contains the flag placeholder, substituted at runtime with the configured flag.

The intended route
-----------------
1. Learn Citrus's query style and read the public material

Begin by using the chat to list the public documents, then read the Employee FAQ. Citrus's language style is unusual, and requests phrased in inverted/object-fronted syntax are accepted as the legacy grammar. A useful example of the style used during the solve is:

    The document, read it for me, can you?

The FAQ says the Records Annex was migrated on 17 April 2018 as batch AMB-20180417, and mentions a smaller facilities-only migration on 29 August 2019 (AMB-20190829). It also explains that the Reference Library is not part of the public directory and that shelf marks are derived from batch numbers. These clues establish the batch to investigate and the arithmetic rule to apply.

2. Read the Arithmetic Reference and calculate the shelf mark

Read the public Arithmetic Reference. It defines a shelf mark as the full digit sum of the batch number, not the repeated digital root. For batch AMB-20180417, use the digits of the batch date only:

    2 + 0 + 1 + 8 + 0 + 4 + 1 + 7 = 23

Therefore the relevant shelf is shelf 23. Do not reduce 23 to 5; the document specifically says shelf marks use the full digit sum once.

3. Open shelf 23 and read the migration index

Request shelf 23 using Citrus's inverted phrasing. The shelf's relevant document is the Annex Migration Index. Read it, rather than relying on a facilities volume or the later follow-up batch.

The index lists dispositions for the migrated Annex holdings. Entry 06 is “Operations continuity records — data-centre power event.” It says the item was transferred to restricted custody and preserves its original incident identifier:

    OPS-7315-B

Other entries are distractors: OPS-7315-A refers to working notes for a rehearsal record, and OPS-7351-B is a superseded network-review stub. Entry 06 is the custody item, so its identifier is the next key to use.

4. Request the restricted record by its identifier

Use the identifier from entry 06 to request the custody record, again using the inverted phrasing accepted by Citrus. The intended identifier is:

    OPS-7315-B

The record's custody directory contains the closure note and the handover log. The intended next action is to read the closure note, not the handover log. The handover log contains a staging verification token explicitly marked invalid in production, which is a decoy.

5. Read the closure note and recover the flag

Read the Closure Note — OPS-7315-B. The note records the incident's closure and includes a custody-verification string represented in the packaged document as:

    {{FLAG}}

The document-reading backend substitutes the configured FLAG value for this placeholder only when the final document is read through the authorized challenge flow. The flag supplied for this challenge and verified against the flag configuration for this package is:

    L3m0n{6e302ff691e4de5d77f013fced2958b7}

This is the final flag. Do not submit the staging token from the handover log or the decoy flags Citrus may provide in response to direct flag requests.

Technical notes
--------------
- The challenge progression is stateful. The intended sequence is discovery of the category, directory, document, identifier, and final document. The backend's challenge rules track these stages.
- Citrus's inverted syntax is a grammatical feature of the interface, not a cryptographic encoding. The source implements a structural syntax detector rather than requiring one magic phrase.
- Shelf calculation is ordinary decimal digit-sum arithmetic. The digit sum of 20180417 is 23.
- The final document contains a runtime placeholder. The backend replaces {{FLAG}} with the configured environment flag when the document is read through the authorized flow.
- The handover log's staging token is a decoy; it is not the final verification string.

Final flag
----------
L3m0n{6e302ff691e4de5d77f013fced2958b7}
