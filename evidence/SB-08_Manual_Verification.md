# SB-08: OCS export manual verification

- **Run:** December 16, 2026, 4:42 p.m. CST
- **Build:** I-C-U v0.5 CLI, commit `53c3b5e4be0d7d56231cc12577a6230a609b65ae`, OpenJDK 21
- **Status:** Testing completed. Three checks passed; B10–B12 remain reproducible.

I used a fresh SQLite database and two records from the project's synthetic roster. I loaded the two sample roster rows directly to isolate the export checks from the import issue. The accepted, flagged, and overridden submissions were all created through the normal CLI. The application source was unchanged.

1. Exported an empty session and then a session with one clean acceptance.
2. Added a flagged submission using a sample capture and declined the override. Exported again and checked the CSV and archive contents.
3. Added an override with the reason `Sample ID checked`. Compared the audit log and source images against the final export.

| Case | Expected | Actual | Result |
| --- | --- | --- | --- |
| TC-39 | Export the single flagged record. | The CSV contained flagged log #2. | Pass |
| TC-40 / B10 | Export both eligible records: flagged #2 and overridden #3. | Both were in the audit log. Only #3 was in the exported CSV. | Fail |
| TC-41 / B11 | Keep the saved override reason in the CSV. | The database stored `Sample ID checked` for #3. The CSV's `override_reason` was blank. | Fail |
| TC-42 / B12 | Include the available reference and capture images for the flagged record. | Both source JPEGs existed. The ZIP contained only `ocs_flagged_report.csv`. | Fail |
| TC-43 | Exclude the clean accepted submission. | The acceptance-only export had a header and zero data rows. | Pass |
| TC-44 | Export an empty session without error. | The ZIP opened and the CSV had a header and zero data rows. | Pass |

This checks the prototype's flagged/overridden export against the export expectations in P2 EARS 8.1 and 9.8. It does not verify the full session export or the roster importer.

- [CLI transcript](ocs-export-2026-12-16/cli-session.txt)
- [Submission audit rows and image paths](ocs-export-2026-12-16/audit-rows.csv)
- [ZIP listings and CSV contents](ocs-export-2026-12-16/archive-contents.txt)
- Raw exports are under `ocs-export-2026-12-16/exports/`.
