# P4 Day 3: OCS and Final Review

Check that the OCS archive includes every eligible record, preserves saved reasons and contains its available photos. Then consolidate the test and process documents.

Work-session date: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ Tester(s): \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

This is a planned work grouping with existing baseline evidence. All listed results come from one actual run on December 14, 2026, 04:51:17-04:51:26 CST. They are not evidence of three separate execution dates or team meetings.

## Work for this session

| **Task** | **What to do** | **Proposed effort** |
| --- | --- | --- |
| Check export cases | Read EARS 8.1 and 9.8 and the prototype OCS workflow. Review TC-39 to TC-44, including empty, single and multiple-record exports. | 45-60 min |
| Inspect the archive contents | Compare CSV row counts and saved override reasons against SQLite. List ZIP entries and compare evidence image bytes. | 30-45 min |
| Consolidate the reports | Check all 44 cases, the eight teacher bug categories, requirement mappings, blocked checks and retained raw evidence. | 45-60 min |
| Finish process records | Hold Daily Scrum 3 on its actual date. Update final backlog snapshots; record review and retrospective when the team actually holds them. | 30-45 min of record work |

Done when the assigned cases have reviewed expected and actual results, retained evidence and a defect or blocker entry where needed. Update statuses after the work, using the actual date. Estimated effort is a plan, not measured time.

## Test basis and setup

Primary basis: [Team P2 submitted EARS specification](https://github.com/MJrands/csci_4801_group_14/blob/dbb07c080346f5ad23fe23db2b9633f0062bfa1b/project_deliverables/project_2/EARS%20Spec.md)

Prototype and CLI instructions: [P4 support repository](https://github.com/sahu0037/CSCI-4801-Fall26-ICU)

Baseline commit: 53c3b5e4be0d7d56231cc12577a6230a609b65ae. Clause numbering is section.statement, for example 6.1. The complete P2 system is wider than this lightweight CLI; each case states its coverage limits.

The recorded run used Linux, OpenJDK 21.0.13.1, SQLite JDBC 3.45.3.0 and JUnit Jupiter 5.11.4. JUnit is optional under the instructor clarification. The saved scripts provide repeatable execution; manual reproduction can also supply the required evidence.

Common evidence folder: assessment/evidence/runs/20261214T105117527678Z/. Each TC directory contains observations and relevant files. CLI cases also retain keyboard input and console output. The suite uses separate SQLite databases. Cases needing roster data seed the official students to isolate the component from B01; pure image and threshold cases need no roster seed. Original Java source is unchanged.

From the assessment package root, python assessment/run\_assessment.py runs all 44 cases and creates a new timestamped evidence folder. For isolated manual checks use python assessment/run\_cli.py --seed; omit --seed for the original import failure. Record which cases you actually rerun and their new evidence paths.

P2 9.8 covers general exam-record export. The prototype OCS workflow selects flagged/overridden cases; TC-43 tests that documented subset, not complete P2 export or OCS authorization. The two critical and six major teacher categories are mapped, but metadata import remains runtime-blocked and all minor bugs are not certified as found.

## Recorded results

**6 cases: 3 PASS, 3 FAIL.**

| **Case** | **Test** | **Result** | **Finding** |
| --- | --- | --- | --- |
| TC-39 | Export one flagged submission | PASS | none |
| TC-40 | Export all eligible submissions | FAIL | B10 |
| TC-41 | Keep the override reason in the export | FAIL | B11 |
| TC-42 | Include the reference and live evidence images | FAIL | B12 |
| TC-43 | Exclude clean accepted submissions | PASS | none |
| TC-44 | Export when no submissions exist | PASS | none |

## Defects to carry forward

**B10 OCS export omits the first eligible record when there are several**

Critical. OCS Export Issue. Reproduced.

Expected: The CSV contains both eligible records.

Observed: Two eligible database records produce one CSV data row. The earlier FLAGGED record is omitted.

Trace: P2 EARS 9.1, 9.8; tests TC-40.

**B11 OCS export drops saved override justifications**

Major. OCS Evidence Package Completeness Issue. Reproduced.

Expected: The export preserves Verified physical ID in the reason field.

Observed: The database contains Verified physical ID, but the CSV override\_reason field is empty.

Trace: P2 EARS 8.1, 9.8; tests TC-41.

**B12 OCS ZIP contains no evidence images**

Major. OCS Evidence Package Completeness Issue. Reproduced.

Expected: The record export includes its available photos. For the supplied prototype fixture, include the reference and live evidence files promised by its README. EARS does not prescribe archive folder names.

Observed: The archive contains only ocs\_flagged\_report.csv. Both existing JPEG evidence files are absent.

Trace: P2 EARS 8.1, 9.8; tests TC-42.

## Detailed test cases

The fields below follow the course test-case outline. Group 14 owns this case set. Case IDs stay the same in all three documents and in the raw execution evidence.

### <u>TC-39</u> Export one flagged submission

|  |  |
| --- | --- |
| **Description** | Export one flagged submission. |
| **Test Inputs** | One FLAGGED submission for 1002 |
| **Expected Results** | Report contains the header and that one data row. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert the record. 2. Export a ZIP. 3. Read ocs\_flagged\_report.csv and count lines. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. Export entries=[ocs\_flagged\_report.csv] CSV=log\_id,student\_id,status,match\_score,override\_reason,timestamp 1,1002,FLAGGED,0.10,,2026-12-14T04:51:26.305413802 |
| **Requirement / Evidence** | P2 EARS 9.8; R27. Partial export record check using prototype OCS subset. Findings: none. Evidence: TC-39/ under the common run folder. |

### <u>TC-40</u> Export all eligible submissions

|  |  |
| --- | --- |
| **Description** | Export all eligible submissions. |
| **Test Inputs** | One FLAGGED record for 1001 and one ACCEPTED\_WITH\_OVERRIDE record for 1002 |
| **Expected Results** | Report contains both records and its header. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert both records. 2. Export. 3. Compare both IDs and total line count. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | FAIL. Export entries=[ocs\_flagged\_report.csv] CSV=log\_id,student\_id,status,match\_score,override\_reason,timestamp 2,1002,ACCEPTED\_WITH\_OVERRIDE,0.20,,2026-12-14T04:51:26.33342925 |
| **Requirement / Evidence** | P2 EARS 9.1, 9.8; R26, R27. All eligible records in prototype export; full-session export not tested. Findings: B10. Evidence: TC-40/ under the common run folder. |

### <u>TC-41</u> Keep the override reason in the export

|  |  |
| --- | --- |
| **Description** | Keep the override reason in the export. |
| **Test Inputs** | Override reason Verified physical ID |
| **Expected Results** | The exported CSV includes the saved reason. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert an override. 2. Export. 3. Search the CSV for its exact reason. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | FAIL. Export entries=[ocs\_flagged\_report.csv] CSV=log\_id,student\_id,status,match\_score,override\_reason,timestamp 1,1002,ACCEPTED\_WITH\_OVERRIDE,0.20,,2026-12-14T04:51:26.352692261 |
| **Requirement / Evidence** | P2 EARS 8.1, 9.8; R24, R27. Saved reason retained in exported record. Findings: B11. Evidence: TC-41/ under the common run folder. |

### <u>TC-42</u> Include the reference and live evidence images

|  |  |
| --- | --- |
| **Description** | Include the reference and live evidence images. |
| **Test Inputs** | One flagged record with existing reference and live JPEGs |
| **Expected Results** | The ZIP contains both images with unchanged bytes. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert the flagged record. 2. Export. 3. Compare archive contents to both source images. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | FAIL. Export entries=[ocs\_flagged\_report.csv] CSV=log\_id,student\_id,status,match\_score,override\_reason,timestamp 1,1002,FLAGGED,0.20,,2026-12-14T04:51:26.374997223 |
| **Requirement / Evidence** | P2 EARS 8.1, 9.8; R24, R27. Photos required; reference/live selection also follows README. Findings: B12. Evidence: TC-42/ under the common run folder. |

### <u>TC-43</u> Exclude clean accepted submissions

|  |  |
| --- | --- |
| **Description** | Exclude clean accepted submissions. |
| **Test Inputs** | One clean ACCEPTED record for 1001 |
| **Expected Results** | The OCS report has a header and no accepted data row. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert an accepted record. 2. Export. 3. Verify 1001 is excluded. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. Export entries=[ocs\_flagged\_report.csv] CSV=log\_id,student\_id,status,match\_score,override\_reason,timestamp |
| **Requirement / Evidence** | Prototype / robustness check. Prototype OCS subset contract; not a test of P2 full-session export. Findings: none. Evidence: TC-43/ under the common run folder. |

### <u>TC-44</u> Export when no submissions exist

|  |  |
| --- | --- |
| **Description** | Export when no submissions exist. |
| **Test Inputs** | Fresh SQLite submission log with no submission records; the common roster fixture may be seeded |
| **Expected Results** | The ZIP contains ocs\_flagged\_report.csv with its header only. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Export from the empty database. 2. Compare the complete CSV text. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. Export entries=[ocs\_flagged\_report.csv] CSV=log\_id,student\_id,status,match\_score,override\_reason,timestamp |
| **Requirement / Evidence** | P2 EARS 9.8; R27. Derived empty-session export robustness. Findings: none. Evidence: TC-44/ under the common run folder. |

## Final consolidation

Across the three files: 44 cases, 24 PASS, 14 assertion FAIL, 1 ERROR and 5 BLOCKED. Keep the original execution report and raw files as the technical evidence; the three work groupings do not create a multi-day timeline.

| **Teacher category** | **Finding(s)** | **Evidence** |
| --- | --- | --- |
| Critical: Roster Import | B01 | Runtime exception reproduced |
| Critical: OCS Export | B10 | First eligible record omitted |
| Major: Student Metadata Import | B02, B03 | Source evidence; runtime blocked by B01 |
| Major: Multi-Candidate Lookup | B04 | Missing candidates reproduced |
| Major: Invalid / Empty Lookup | B06 | Invented student reproduced |
| Major: Override Justification | B08 | Blank reason accepted |
| Major: Live-Capture Retry | B09 | Retry exits intake |
| Major: OCS Evidence Completeness | B11, B12 | Reasons and images missing |
| Additional minor checks | B05, B07 | Surname rule inferred; threshold boundary confirmed |

Check the submission includes test-case documentation, actual execution report and evidence, product backlog, sprint backlog and six actual meeting records. Keep initial and final backlog history with verifiable Git timestamps. Include the existing automation if useful; writing JUnit is not required.

Plan the remaining review and retrospective with the team. Do not mark product stories complete just because their defects were documented. Bug fixes are separate optional work after defect assessment; the teacher issued revised bonus guidance.

## Handoff and next step

Keep unresolved product defects and source-only parser findings visible in the final report. Complete real planning, three Daily Scrums, review, retrospective and Git timeline evidence before treating the process section as finished.

## Daily Scrum 3: actual record

Fill this section after the team meeting. Each Daily Scrum needs a different actual date during the sprint week.

Date: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ Start/end: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Participants: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

| **Member** | **Completed since last meeting** | **Next task** | **Blocker** |
| --- | --- | --- | --- |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

Decisions / task status changes: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Action and owner: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Google Docs version / actual Git commit: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Actual work or rerun date and evidence path: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

These three session files supplement the full process record. The assignment also needs sprint planning, sprint review and sprint retrospective minutes, plus actual initial/final backlog history.

Template source: the course example adapted from Neil Bitzenhofer / DataCard Corporation. These records use the field names in the teacher clarification.
