## De-identification Validation Checklist (Release Gate)

1. **Schema Verification:** Data is provided strictly in token/label (CoNLL) format. Raw clinical notes or original database exports are not included.
2. **Label Integrity:** All 14 PHI tags (PER, DATE, AGE, MRID, etc.) follow IOB2 constraints. Validated against illegal transitions (e.g., no I-PER without B-PER).
3. **Structured Identifier Audit:** 100% scan via high-precision Regex for phone numbers, emails, and URLs. Any unintentional residual matches in non-labeled segments were masked.
4. **Unstructured Identifier Audit:** NER-based sweep combined with full manual annotation by three domain experts for all 1,000 benchmark documents.
5. **Gold-Standard Adjudication:** All ambiguous spans resolved via consensus adjudication to ensure zero-leakage of high-risk identifiers (PER, PHONE).
6. **Leakage Spot-check:** Final manual audit of the 10% test split to confirm no obvious identifiers remain visible in the token sequences.
7. **Traceability:** Release version 1.0.0 tagged. Audit log includes annotation dates and tool (Doccano) versioning.
8. **Licensing & DUA:** Released under CC BY-NC 4.0. Access is governed by a Data Use Agreement (DUA) requiring users to pledge against re-identification and redistribution.
