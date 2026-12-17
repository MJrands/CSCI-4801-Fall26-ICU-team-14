# P4 Day 1: Roster and Lookup

Check whether an offline roster imports correctly and whether each lookup returns the correct stored student or a clear no-match result.

Work-session date: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ Tester(s): \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

This is a planned work grouping with existing baseline evidence. All listed results come from one actual run on December 14, 2026, 04:51:17-04:51:26 CST. They are not evidence of three separate execution dates or team meetings.

## Work for this session

| **Task** | **What to do** | **Proposed effort** |
| --- | --- | --- |
| Read P2 and agree on scope | Read EARS 2.2-2.6 and 7.1-7.3. Record the baseline commit and assign the two product stories. | 30-45 min |
| Check import and metadata | Review TC-01 to TC-07. Compare sample CSV rows, sections and photo names with the intended imported data. Keep B01 and blocked parser checks separate. | 45-60 min |
| Check lookup and selection | Review TC-08 to TC-18 and TC-36/37. Try ID, names, duplicate names, unknown and empty input. Save exact inputs and outputs. | 45-60 min |
| Update records | Record defects and blockers, update the sprint backlog, and hold Daily Scrum 1 on its actual day. | 20-30 min |

Done when the assigned cases have reviewed expected and actual results, retained evidence and a defect or blocker entry where needed. Update statuses after the work, using the actual date. Estimated effort is a plan, not measured time.

## Two starting product backlog items

**PB-01. As an exam operator, I want to import an offline roster and find every matching student so that I can select the correct person.**

Acceptance: roster data and photo mappings are retained; lookup lists every matching student or reports no match. Current draft status: In progress because product defects remain.

**PB-02. As an exam operator, I want verification decisions, justified overrides and complete OCS exports so that intake decisions can be reviewed offline.**

Acceptance: threshold boundaries are correct; override reasons and audit data are saved; all eligible records and available photos are exported. Current draft status: In progress because product defects remain.

The team should agree on the Product Owner, Scrum Master, testers, estimates and selected tasks during real sprint planning. Completing a testing task can mean documenting a failing product test.

## Test basis and setup

Primary basis: [Team P2 submitted EARS specification](https://github.com/MJrands/csci_4801_group_14/blob/dbb07c080346f5ad23fe23db2b9633f0062bfa1b/project_deliverables/project_2/EARS%20Spec.md)

Prototype and CLI instructions: [P4 support repository](https://github.com/sahu0037/CSCI-4801-Fall26-ICU)

Baseline commit: 53c3b5e4be0d7d56231cc12577a6230a609b65ae. Clause numbering is section.statement, for example 6.1. The complete P2 system is wider than this lightweight CLI; each case states its coverage limits.

The recorded run used Linux, OpenJDK 21.0.13.1, SQLite JDBC 3.45.3.0 and JUnit Jupiter 5.11.4. JUnit is optional under the instructor clarification. The saved scripts provide repeatable execution; manual reproduction can also supply the required evidence.

Common evidence folder: assessment/evidence/runs/20261214T105117527678Z/. Each TC directory contains observations and relevant files. CLI cases also retain keyboard input and console output. The suite uses separate SQLite databases. Cases needing roster data seed the official students to isolate the component from B01; pure image and threshold cases need no roster seed. Original Java source is unchanged.

From the assessment package root, python assessment/run\_assessment.py runs all 44 cases and creates a new timestamped evidence folder. For isolated manual checks use python assessment/run\_cli.py --seed; omit --seed for the original import failure. Record which cases you actually rerun and their new evidence paths.

EARS 5.5 explicitly normalizes names in the matching section. Extending it to lookup in TC-14 is a stated interpretation to confirm. B02/B03 have source evidence, but their parser assertions are blocked by B01 on the original baseline.

## Recorded results

**20 cases: 6 PASS, 8 FAIL, 1 ERROR, 5 BLOCKED.**

| **Case** | **Test** | **Result** | **Finding** |
| --- | --- | --- | --- |
| TC-01 | Import the existing 12-student ZIP | ERROR | B01 |
| TC-02 | Retain the first data row | BLOCKED | B02 |
| TC-03 | Preserve imported sections | BLOCKED | B03 |
| TC-04 | Associate the imported reference photo | BLOCKED | B01 |
| TC-05 | Report a missing ZIP | PASS | none |
| TC-06 | Reject a ZIP without roster.csv | BLOCKED | B01 |
| TC-07 | Reject a ZIP entry outside storage | BLOCKED | B01 |
| TC-08 | Look up student ID | PASS | none |
| TC-09 | Look up a unique first name | PASS | none |
| TC-10 | Look up a unique last name | PASS | none |
| TC-11 | Look up an email | PASS | none |
| TC-12 | Return all shared first-name candidates | FAIL | B04 |
| TC-13 | Return all shared last-name candidates | FAIL | B04 |
| TC-14 | Apply consistent last-name case handling | FAIL | B05 |
| TC-15 | Handle an unknown identifier | FAIL | B06 |
| TC-16 | Handle a blank identifier | FAIL | B06 |
| TC-17 | Handle a null identifier | FAIL | B06 |
| TC-18 | Trim lookup whitespace | PASS | none |
| TC-36 | Stop an unknown lookup without a fictitious log | FAIL | B06 |
| TC-37 | Select the second candidate for a shared name | FAIL | B04 |

## Defects to carry forward

**B01 Existing roster ZIP is always rejected**

Critical. Roster Import Issue. Reproduced.

Expected: The existing valid ZIP imports all 12 student records.

Observed: FileNotFoundException is thrown even though the supplied ZIP exists. The importer unconditionally throws before extraction.

Trace: P2 EARS 2.2; tests TC-01.

**B02 The parser skips the first student data row**

Major. Student Metadata Import Issue. Source finding; runtime blocked by B01.

Expected: Header index 0 is skipped and data index 1 is imported.

Observed: Source condition i <= 1 skips both the header and the first student. TC-02 is BLOCKED on the unmodified baseline; this effect was not executed past B01.

Trace: P2 EARS 2.2; tests TC-02.

**B03 The parser discards the section field**

Major. Student Metadata Import Issue. Source finding; runtime blocked by B01.

Expected: The section column is stored unchanged.

Observed: The parser hardcodes an empty section instead of reading column 5. TC-03 is BLOCKED on the unmodified baseline.

Trace: P2 EARS 2.2; tests TC-03.

**B04 Shared identifiers return only the first candidate**

Major. Multi-Candidate Lookup Issue. Reproduced.

Expected: Both matching Smith records are displayed for explicit selection.

Observed: SQL LIMIT 1 returns ID 1001 only. The CLI disambiguation branch is not reached.

Trace: P2 EARS 7.2; tests TC-12, TC-13, TC-37.

**B05 Last-name lookup handles case differently from other identifiers**

Minor (lookup rule inferred). Additional surname-normalization issue. Reproduced behavior; lookup-normalization requirement inferred.

Expected: Brown and bRoWn should both return Charlie Brown (1003) if EARS 5.5 name normalization is shared by lookup. Confirm that scope with the team.

Observed: Brown returns 1003; bRoWn returns the invented Default Student (0000). This inconsistency is reproduced. EARS 5.5 is in the matching section, so the lookup interpretation is disclosed.

Trace: P2 EARS 5.5, 7.1; tests TC-14.

**B06 An unknown lookup invents a Default Student and permits a log**

Major. Invalid / Empty Lookup Input Issue. Reproduced.

Expected: NO MATCH is shown and no submission is recorded for an invented student.

Observed: The CLI displays [0000] Default Student and saves a FLAGGED submission for 0000. The supplied fixture contains no such student.

Trace: P2 EARS 7.3, 8.1; tests TC-15, TC-16, TC-17, TC-36.

## Detailed test cases

The fields below follow the course test-case outline. Group 14 owns this case set. Case IDs stay the same in all three documents and in the raw execution evidence.

### <u>TC-01</u> Import the existing 12-student ZIP

|  |  |
| --- | --- |
| **Description** | Import the existing 12-student ZIP. |
| **Test Inputs** | roster.zip generated by SetupSampleData |
| **Expected Results** | 12 records import successfully. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program. |
| **Test Steps** | 1. Call importRosterZip with the existing ZIP. 2. Check returned count is 12. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | ERROR. Existing ZIP=true FileNotFoundException: Roster ZIP file not found: /tmp/junit-9708303529270481643/roster.zip |
| **Requirement / Evidence** | P2 EARS 2.2; R1, R33. Direct import requirement. Findings: B01. Evidence: TC-01/ under the common run folder. |

### <u>TC-02</u> Retain the first data row

|  |  |
| --- | --- |
| **Description** | Retain the first data row. |
| **Test Inputs** | First CSV data row is Alice Smith, ID 1001 |
| **Expected Results** | Lookup of 1001 returns Alice after import. |
| **Dependencies** | B01 must be resolved in a separately identified build before the intended parser assertion can run. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program. |
| **Test Steps** | 1. Import the ZIP. 2. Look up 1001. 3. Check the returned student ID. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | BLOCKED. The importer fails before the intended parser assertions. This is not a passing test. |
| **Requirement / Evidence** | P2 EARS 2.2; R1. Direct import requirement. Findings: B02. Evidence: TC-02/ under the common run folder. |

### <u>TC-03</u> Preserve imported sections

|  |  |
| --- | --- |
| **Description** | Preserve imported sections. |
| **Test Inputs** | Bob Smith, ID 1002, section CS101-B |
| **Expected Results** | Bob retains section CS101-B. |
| **Dependencies** | B01 must be resolved in a separately identified build before the intended parser assertion can run. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program. |
| **Test Steps** | 1. Import the ZIP. 2. Look up 1002. 3. Compare section with the input CSV. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | BLOCKED. The importer fails before the intended parser assertions. This is not a passing test. |
| **Requirement / Evidence** | P2 EARS 2.2; R1. Direct import requirement. Findings: B03. Evidence: TC-03/ under the common run folder. |

### <u>TC-04</u> Associate the imported reference photo

|  |  |
| --- | --- |
| **Description** | Associate the imported reference photo. |
| **Test Inputs** | photos/1002.jpg in the ZIP and 1002\_bob\_match.jpg |
| **Expected Results** | The stored reference path points to the expected photo bytes. |
| **Dependencies** | B01 must be resolved in a separately identified build before the intended parser assertion can run. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program. |
| **Test Steps** | 1. Import the ZIP. 2. Find 1002. 3. Read the reference file and compare bytes with the sample capture. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | BLOCKED. The importer fails before the intended parser assertions. This is not a passing test. |
| **Requirement / Evidence** | P2 EARS 2.5; R2, R33. Direct photo mapping requirement. Findings: B01. Evidence: TC-04/ under the common run folder. |

### <u>TC-05</u> Report a missing ZIP

|  |  |
| --- | --- |
| **Description** | Report a missing ZIP. |
| **Test Inputs** | A nonexistent path named missing.zip |
| **Expected Results** | FileNotFoundException identifies the missing path. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program. |
| **Test Steps** | 1. Call importRosterZip for missing.zip. 2. Inspect exception type and message. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. java.io.FileNotFoundException: Roster ZIP file not found: /tmp/junit-13222489851321347037/missing.zip |
| **Requirement / Evidence** | P2 EARS 2.2; R1. Derived file-error handling; prototype API contract. Findings: none. Evidence: TC-05/ under the common run folder. |

### <u>TC-06</u> Reject a ZIP without roster.csv

|  |  |
| --- | --- |
| **Description** | Reject a ZIP without roster.csv. |
| **Test Inputs** | Archive containing only readme.txt |
| **Expected Results** | IOException explicitly identifies missing roster.csv. |
| **Dependencies** | B01 must be resolved in a separately identified build before the intended parser assertion can run. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program. |
| **Test Steps** | 1. Verify normal import can run. 2. Create a ZIP without the CSV. 3. Import and inspect the error. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | BLOCKED. The importer fails before the intended parser assertions. This is not a passing test. |
| **Requirement / Evidence** | P2 EARS 2.2; R1. Derived malformed-input check; no exact archive clause. Findings: B01. Evidence: TC-06/ under the common run folder. |

### <u>TC-07</u> Reject a ZIP entry outside storage

|  |  |
| --- | --- |
| **Description** | Reject a ZIP entry outside storage. |
| **Test Inputs** | Archive entry ../outside.txt |
| **Expected Results** | Unsafe entry is rejected and outside.txt is not created. |
| **Dependencies** | B01 must be resolved in a separately identified build before the intended parser assertion can run. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program. |
| **Test Steps** | 1. Verify normal import can run. 2. Import the crafted archive. 3. Check error and storage boundary. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | BLOCKED. The importer fails before the intended parser assertions. This is not a passing test. |
| **Requirement / Evidence** | Prototype / robustness check. Security robustness check; no exact EARS archive-path clause. Findings: B01. Evidence: TC-07/ under the common run folder. |

### <u>TC-08</u> Look up student ID

|  |  |
| --- | --- |
| **Description** | Look up student ID. |
| **Test Inputs** | 1002 |
| **Expected Results** | Only Bob Smith, ID 1002, is returned. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with 1002. 2. Compare returned IDs. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. Query 1002 -> [[1002] Bob Smith | Email: bob.smith@university.edu | Section: CS101-B] |
| **Requirement / Evidence** | P2 EARS 7.1; R31. Direct ID lookup requirement. Findings: none. Evidence: TC-08/ under the common run folder. |

### <u>TC-09</u> Look up a unique first name

|  |  |
| --- | --- |
| **Description** | Look up a unique first name. |
| **Test Inputs** | CHARLIE |
| **Expected Results** | Only Charlie Brown, ID 1003, is returned. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with CHARLIE. 2. Compare returned IDs. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. Query CHARLIE -> [[1003] Charlie Brown | Email: charlie.brown@university.edu | Section: CS101-A] |
| **Requirement / Evidence** | P2 EARS 7.1, 5.5; R31, R14. Name lookup; case normalization inferred for lookup. Findings: none. Evidence: TC-09/ under the common run folder. |

### <u>TC-10</u> Look up a unique last name

|  |  |
| --- | --- |
| **Description** | Look up a unique last name. |
| **Test Inputs** | Brown |
| **Expected Results** | Only Charlie Brown, ID 1003, is returned. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with Brown. 2. Compare returned IDs. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. Query Brown -> [[1003] Charlie Brown | Email: charlie.brown@university.edu | Section: CS101-A] |
| **Requirement / Evidence** | P2 EARS 7.1; R31. Direct name lookup requirement. Findings: none. Evidence: TC-10/ under the common run folder. |

### <u>TC-11</u> Look up an email

|  |  |
| --- | --- |
| **Description** | Look up an email. |
| **Test Inputs** | BOB.SMITH@UNIVERSITY.EDU |
| **Expected Results** | Only Bob Smith, ID 1002, is returned. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with the uppercase email. 2. Compare returned IDs. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. Query BOB.SMITH@UNIVERSITY.EDU -> [[1002] Bob Smith | Email: bob.smith@university.edu | Section: CS101-B] |
| **Requirement / Evidence** | Prototype / robustness check. Prototype README email-lookup contract; email not enumerated in P2 7.1. Findings: none. Evidence: TC-11/ under the common run folder. |

### <u>TC-12</u> Return all shared first-name candidates

|  |  |
| --- | --- |
| **Description** | Return all shared first-name candidates. |
| **Test Inputs** | Alice |
| **Expected Results** | IDs 1001 and 1012 are both returned. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with Alice. 2. Compare the full candidate ID set. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | FAIL. Query Alice -> [[1001] Alice Smith | Email: alice.smith@university.edu | Section: CS101-A] |
| **Requirement / Evidence** | P2 EARS 7.2; R31. Direct multi-candidate requirement. Findings: B04. Evidence: TC-12/ under the common run folder. |

### <u>TC-13</u> Return all shared last-name candidates

|  |  |
| --- | --- |
| **Description** | Return all shared last-name candidates. |
| **Test Inputs** | Smith |
| **Expected Results** | IDs 1001 and 1002 are both returned. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with Smith. 2. Compare the full candidate ID set. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | FAIL. Query Smith -> [[1001] Alice Smith | Email: alice.smith@university.edu | Section: CS101-A] |
| **Requirement / Evidence** | P2 EARS 7.2; R31. Direct multi-candidate requirement. Findings: B04. Evidence: TC-13/ under the common run folder. |

### <u>TC-14</u> Apply consistent last-name case handling

|  |  |
| --- | --- |
| **Description** | Apply consistent last-name case handling. |
| **Test Inputs** | bRoWn |
| **Expected Results** | Return Charlie Brown (1003) under the consistent name-normalization expectation. EARS 5.5 explicitly normalizes matching names; its application to lookup is an interpretation to confirm with the team. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with bRoWn. 2. Compare returned IDs with 1003. 3. Use the independent Brown result in TC-10 as a control and disclose the lookup-normalization interpretation. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | FAIL. Query bRoWn -> [[0000] Default Student | Email: unassigned@university.edu | Section: GEN-000] |
| **Requirement / Evidence** | P2 EARS 7.1, 5.5; R31, R14. Derived lookup normalization; 5.5 is in the matching section. Findings: B05. Evidence: TC-14/ under the common run folder. |

### <u>TC-15</u> Handle an unknown identifier

|  |  |
| --- | --- |
| **Description** | Handle an unknown identifier. |
| **Test Inputs** | NO-SUCH-STUDENT |
| **Expected Results** | No candidate is returned. No fictitious student is created. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with an unknown value. 2. Verify the result list is empty. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | FAIL. Query NO-SUCH-STUDENT -> [[0000] Default Student | Email: unassigned@university.edu | Section: GEN-000] |
| **Requirement / Evidence** | P2 EARS 7.3; R31. Direct no-match requirement. Findings: B06. Evidence: TC-15/ under the common run folder. |

### <u>TC-16</u> Handle a blank identifier

|  |  |
| --- | --- |
| **Description** | Handle a blank identifier. |
| **Test Inputs** | Two spaces |
| **Expected Results** | No candidate is returned. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with two spaces. 2. Verify the result list is empty. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | FAIL. Query -> [[0000] Default Student | Email: unassigned@university.edu | Section: GEN-000] |
| **Requirement / Evidence** | P2 EARS 7.3; R31. No-match requirement applied to blank input. Findings: B06. Evidence: TC-16/ under the common run folder. |

### <u>TC-17</u> Handle a null identifier

|  |  |
| --- | --- |
| **Description** | Handle a null identifier. |
| **Test Inputs** | Java null |
| **Expected Results** | No candidate is returned and no exception occurs. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call the database lookup API with null. 2. Verify the result list is empty. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | FAIL. Query <null> -> [[0000] Default Student | Email: unassigned@university.edu | Section: GEN-000] |
| **Requirement / Evidence** | P2 EARS 7.3; R31. Derived null-API robustness; no user-visible null requirement. Findings: B06. Evidence: TC-17/ under the common run folder. |

### <u>TC-18</u> Trim lookup whitespace

|  |  |
| --- | --- |
| **Description** | Trim lookup whitespace. |
| **Test Inputs** | 1002 |
| **Expected Results** | Only ID 1002 is returned. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with spaces around 1002. 2. Compare returned IDs. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. Query 1002 -> [[1002] Bob Smith | Email: bob.smith@university.edu | Section: CS101-B] |
| **Requirement / Evidence** | P2 EARS 7.1; R31. Derived whitespace-tolerance check. Findings: none. Evidence: TC-18/ under the common run folder. |

### <u>TC-36</u> Stop an unknown lookup without a fictitious log

|  |  |
| --- | --- |
| **Description** | Stop an unknown lookup without a fictitious log. |
| **Test Inputs** | 2, NO-SUCH-STUDENT, blank, n, 5 |
| **Expected Results** | CLI takes its NO MATCH branch and saves no submission. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Start Main with those input lines. 2. Inspect console and SQLite rows. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | FAIL. CLI exit=0; submissions=[Log #1 | Student: 0000 | Status: FLAGGED | Score: 0.00 | Reason: Operator declined override | Time: 2026-12-14T04:51:25.417239222] |
| **Requirement / Evidence** | P2 EARS 7.3, 8.1; R31, R24. No-match CLI and invented-record regression. Findings: B06. Evidence: TC-36/ under the common run folder. |

### <u>TC-37</u> Select the second candidate for a shared name

|  |  |
| --- | --- |
| **Description** | Select the second candidate for a shared name. |
| **Test Inputs** | 2, Smith, 2, matching Bob capture, n, 5 |
| **Expected Results** | CLI displays disambiguation and selects Bob, ID 1002. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Start Main with those input lines. 2. Inspect candidate prompt and saved student ID. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | FAIL. CLI exit=0; submissions=[] |
| **Requirement / Evidence** | P2 EARS 7.2; R31. Direct CLI disambiguation requirement. Findings: B04. Evidence: TC-37/ under the common run folder. |

## Handoff and next step

Carry B01-B06 into the defect register. Keep metadata tests blocked until a separately identified version can reach the parser. Use the seeded official roster to isolate Day 2 checks.

## Daily Scrum 1: actual record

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
