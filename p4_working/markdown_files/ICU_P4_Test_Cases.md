# Requirements Based Test Cases for I-C-U v0.5

Revision 0.2, P2 specification mapped    
December 14, 2026    
Group 14    
CSCI 4801

## Document Revision History

|Rev|Date|Author|Change description|
|---|---|---|---|
|0.1|Dec 14, 2026|Group 14|Recorded 44 cases and actual baseline outcomes.|
|0.2|Dec 14, 2026|Group 14|Mapped the submitted P2 EARS and teacher bug categories. Raw execution results<br>retained; meeting records still require actual team information.|

This test-case format originates from Neil Bitzenhofer and DataCard Corporation, as acknowledged in the supplied course template.

## 1. Test Requirements

### 1.1 Objective

Test the unmodified I-C-U v0.5 prototype and retain reproducible evidence for each constructed case. The recorded run has 24 passing cases, 14 assertion failures, 1 application exception and 5 blocked cases. The submitted team P2 EARS specification is now the primary test basis; raw baseline outcomes have not changed.  
Baseline commit 53c3b5e4be0d7d56231cc12577a6230a609b65ae from sahu0037/CSCI-4801-Fall26-ICU. P2 source: MJrands/csci_4801_group_14 at snapshot dbb07c080346f5ad23fe23db2b9633f0062bfa1b, project_deliverables/project_2/EARS Spec.md. Saved specification text and source hashes are under specification/. A clause such as 6.1 means statement 1 of section 6. F1-F5 remain workflow labels, not requirement IDs.  
JUnit is optional under the instructor clarification. This package uses it to preserve repeatable evidence. Several checks cover prototype contracts or only part of a P2 requirement. They do not certify the whole P2 system or establish that every minor bug has been found.

### 1.2 Definitions and Test Setup

EARS means Easy Approach to Requirements Syntax. CLI means command-line interface. OCS means Office of Community Standards. BLOCKED means an earlier failure prevented the intended assertion from being reached. Each case uses a fresh SQLite database and temporary files. The original SetupSampleData generates 12 student records and 14 mock JPEG captures. To isolate other components from the broken importer, lookup, intake and export cases insert those same sample student fields using a test fixture helper. No original Java source was changed.  
Actual execution used Linux, OpenJDK 21.0.13.1, SQLite JDBC 3.45.3.0 and JUnit Jupiter 5.11.4. Compile source and target level was 17. Java 17 runtime compatibility was not separately tested. Run python assessment/run_assessment.py from the package root. Raw JUnit XML, console output, per-case SQLite files and ZIPs are retained in the timestamped evidence folder.

### 1.3 Traceability Matrix

The matrix links cases to submitted P2 clauses and original requirement IDs. The Scope column distinguishes direct, partial and derived checks. Email lookup, byte-score arithmetic and OCS subset behavior also follow the supplied prototype contract. <u>Full details are in coverage_matrix.csv and p2_requirement_scope.csv.</u>

|Case|P2 clauses|Requirements|Scope|Result|
|---|---|---|---|---|
|TC-01|2.2|R1, R33|Direct import requirement|ERROR|
|TC-02|2.2|R1|Direct import requirement|BLOCKED|
|TC-03|2.2|R1|Direct import requirement|BLOCKED|
|TC-04|2.5|R2, R33|Direct photo mapping requirement|BLOCKED|
|TC-05|2.2|R1|Derived file-error handling; prototype API contract|PASS|
|TC-06|2.2|R1|Derived malformed-input check; no exact archive clause|BLOCKED|
|TC-07|None|Contract|Security robustness check; no exact EARS archive-path clause|BLOCKED|
|TC-08|7.1|R31|Direct ID lookup requirement|PASS|
|TC-09|7.1, 5.5|R31, R14|Name lookup; case normalization inferred for lookup|PASS|
|TC-10|7.1|R31|Direct name lookup requirement|PASS|
|TC-11|None|Contract|Prototype README email-lookup contract; email not<br>enumerated in P2 7.1|PASS|
|TC-12|7.2|R31|Direct multi-candidate requirement|FAIL|
|TC-13|7.2|R31|Direct multi-candidate requirement|FAIL|
|TC-14|7.1, 5.5|R31, R14|Derived lookup normalization; 5.5 is in the matching section|FAIL|
|TC-15|7.3|R31|Direct no-match requirement|FAIL|
|TC-16|7.3|R31|No-match requirement applied to blank input|FAIL|
|TC-17|7.3|R31|Derived null-API robustness; no user-visible null requirement|FAIL|
|TC-18|7.1|R31|Derived whitespace-tolerance check|PASS|
|TC-19|5.4|R14|Prototype byte-similarity contract only; no face-accuracy<br>claim|PASS|
|TC-20|5.4|R14|Prototype byte-score arithmetic only; no face-accuracy claim|PASS|
|TC-21|6.4|R22|Partial missing-evidence check; manual fallback not<br>established|PASS|
|TC-22|6.4|R22|Partial missing-evidence check; manual fallback not<br>established|PASS|
|TC-23|6.4|R22|Derived empty-file score check|PASS|
|TC-24|6.1|R3, R16, R17|Direct inclusive-boundary rule; 0.75 comes from prototype<br>constant|FAIL|
|TC-25|6.2|R3, R16, R19|Direct below-threshold rule; prototype score scale|PASS|
|TC-26|6.1|R3, R16, R17|Direct above-threshold rule; prototype score scale|PASS|
|TC-27|5.4|R14|Prototype byte-score arithmetic; weighted P2 matching not<br>tested|PASS|
|TC-28|8.1|R24|Partial record-field coverage; TA and criterion fields not<br>asserted|PASS|
|TC-29|8.1|R24|Derived persistence-order check; append-only changes not<br>tested|PASS|
|TC-30|9.1|R26|Prototype flagged/overridden filter; P2 OCS authorization not<br>tested|PASS|
|TC-31|6.1, 8.1|R16, R17, R24|Partial CLI acceptance and persistence; presenter display not<br>tested|PASS|
|TC-32|6.2, 8.1|R16, R19, R24|Partial CLI flagged decision and persistence|PASS|
|TC-33|6.10, 8.1|R6, R23, R24|Reason and saved result; role-policy enforcement not tested|PASS|
|TC-34|6.10, 8.1|R6, R23, R24|Direct mandatory-reason rule in available override workflow|FAIL|
|TC-35|4.9|R21|Partial repeat-step rule; prior-attempt history not tested|FAIL|
|TC-36|7.3, 8.1|R31, R24|No-match CLI and invented-record regression|FAIL|
|TC-37|7.2|R31|Direct CLI disambiguation requirement|FAIL|
|TC-38|None|Contract|Prototype menu robustness; no exact EARS menu clause|PASS|
|TC-39|9.8|R27|Partial export record check using prototype OCS subset|PASS|
|TC-40|9.1, 9.8|R26, R27|All eligible records in prototype export; full-session export not<br>tested|FAIL|
|TC-41|8.1, 9.8|R24, R27|Saved reason retained in exported record|FAIL|
|TC-42|8.1, 9.8|R24, R27|Photos required; reference/live selection also follows<br>README|FAIL|
|TC-43|None|Contract|Prototype OCS subset contract; not a test of P2 full-session<br>export|PASS|
|TC-44|9.8|R27|Derived empty-session export robustness|PASS|

TC-14 extends matching-name normalization (EARS 5.5) to lookup as a disclosed interpretation. TC-24 is supported by the inclusive threshold rule in EARS 6.1. The raw run keeps its older assumption wording. TC-02, TC-03, TC-04, TC-06 and TC-07 are blocked by B01.

## 2. Test Cases

The tables use the supplied template fields. Group 14 owns this working set; the team must confirm the maintainer. Each case also records its actual outcome and evidence location. The separate execution report contains the finding register and full reproduction notes.

### TC-01 Import the existing 12-student ZIP

| Field | Value |
| --- | --- |
| **Description** | Import the existing 12-student ZIP. |
| **Test Inputs** | roster.zip generated by SetupSampleData |
| **Expected Results** | 12 records import successfully. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program. |
| **Test Steps** | 1. Call importRosterZip with the existing ZIP.<br>2. Check returned count is 12. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | ERROR. Roster ZIP file not found: /tmp/junit-9708303529270481643/roster.zip<br>P2 EARS 2.2; R1, R33. Finding B01.<br>Scope: Direct import requirement.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-01/ |

### TC-02 Retain the first data row

| Field | Value |
| --- | --- |
| **Description** | Retain the first data row. |
| **Test Inputs** | First CSV data row is Alice Smith, ID 1001 |
| **Expected Results** | Lookup of 1001 returns Alice after import. |
| **Dependencies** | Blocked by B01 until a valid ZIP can reach the parser. These are JUnit-aborted, not passing tests. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program. |
| **Test Steps** | 1. Import the ZIP.<br>2. Look up 1001.<br>3. Check the returned student ID. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | BLOCKED. B01 prevents this case from reaching its intended parser assertions.<br>P2 EARS 2.2; R1. Finding B02.<br>Scope: Direct import requirement.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-02/ |

### TC-03 Preserve imported sections

| Field | Value |
| --- | --- |
| **Description** | Preserve imported sections. |
| **Test Inputs** | Bob Smith, ID 1002, section CS101-B |
| **Expected Results** | Bob retains section CS101-B. |
| **Dependencies** | Blocked by B01 until a valid ZIP can reach the parser. These are JUnit-aborted, not passing tests. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program. |
| **Test Steps** | 1. Import the ZIP.<br>2. Look up 1002.<br>3. Compare section with the input CSV. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | BLOCKED. B01 prevents this case from reaching its intended parser assertions.<br>P2 EARS 2.2; R1. Finding B03.<br>Scope: Direct import requirement.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-03/ |

### TC-04 Associate the imported reference photo

| Field | Value |
| --- | --- |
| **Description** | Associate the imported reference photo. |
| **Test Inputs** | photos/1002.jpg in the ZIP and 1002_bob_match.jpg |
| **Expected Results** | The stored reference path points to the expected photo bytes. |
| **Dependencies** | Blocked by B01 until a valid ZIP can reach the parser. These are JUnit-aborted, not passing tests. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program. |
| **Test Steps** | 1. Import the ZIP.<br>2. Find 1002.<br>3. Read the reference file and compare bytes with the sample capture. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | BLOCKED. B01 prevents this case from reaching its intended parser assertions.<br>P2 EARS 2.5; R2, R33. Finding B01.<br>Scope: Direct photo mapping requirement.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-04/ |

### TC-05 Report a missing ZIP

| Field | Value |
| --- | --- |
| **Description** | Report a missing ZIP. |
| **Test Inputs** | A nonexistent path named missing.zip |
| **Expected Results** | FileNotFoundException identifies the missing path. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program. |
| **Test Steps** | 1. Call importRosterZip for missing.zip.<br>2. Inspect exception type and message. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 2.2; R1. Finding none.<br>Scope: Derived file-error handling; prototype API contract.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-05/ |

### TC-06 Reject a ZIP without roster.csv

| Field | Value |
| --- | --- |
| **Description** | Reject a ZIP without roster.csv. |
| **Test Inputs** | Archive containing only readme.txt |
| **Expected Results** | IOException explicitly identifies missing roster.csv. |
| **Dependencies** | Blocked by B01 until a valid ZIP can reach the parser. These are JUnit-aborted, not passing tests. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program. |
| **Test Steps** | 1. Verify normal import can run.<br>2. Create a ZIP without the CSV.<br>3. Import and inspect the error. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | BLOCKED. B01 prevents this case from reaching its intended parser assertions.<br>P2 EARS 2.2; R1. Finding B01.<br>Scope: Derived malformed-input check; no exact archive clause.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-06/ |

### TC-07 Reject a ZIP entry outside storage

| Field | Value |
| --- | --- |
| **Description** | Reject a ZIP entry outside storage. |
| **Test Inputs** | Archive entry ../outside.txt |
| **Expected Results** | Unsafe entry is rejected and outside.txt is not created. |
| **Dependencies** | Blocked by B01 until a valid ZIP can reach the parser. These are JUnit-aborted, not passing tests. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program. |
| **Test Steps** | 1. Verify normal import can run.<br>2. Import the crafted archive.<br>3. Check error and storage boundary. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | BLOCKED. B01 prevents this case from reaching its intended parser assertions.<br>P2 EARS prototype / robustness contract; no direct R ID. Finding B01.<br>Scope: Security robustness check; no exact EARS archive-path clause.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-07/ |

### TC-08 Look up student ID

| Field | Value |
| --- | --- |
| **Description** | Look up student ID. |
| **Test Inputs** | 1002 |
| **Expected Results** | Only Bob Smith, ID 1002, is returned. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with 1002.<br>2. Compare returned IDs. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 7.1; R31. Finding none.<br>Scope: Direct ID lookup requirement.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-08/ |

### TC-09 Look up a unique first name

| Field | Value |
| --- | --- |
| **Description** | Look up a unique first name. |
| **Test Inputs** | CHARLIE |
| **Expected Results** | Only Charlie Brown, ID 1003, is returned. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with CHARLIE.<br>2. Compare returned IDs. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 7.1, 5.5; R31, R14. Finding none.<br>Scope: Name lookup; case normalization inferred for lookup.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-09/ |

### TC-10 Look up a unique last name

| Field | Value |
| --- | --- |
| **Description** | Look up a unique last name. |
| **Test Inputs** | Brown |
| **Expected Results** | Only Charlie Brown, ID 1003, is returned. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with Brown.<br>2. Compare returned IDs. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 7.1; R31. Finding none.<br>Scope: Direct name lookup requirement.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-10/ |

### TC-11 Look up an email

| Field | Value |
| --- | --- |
| **Description** | Look up an email. |
| **Test Inputs** | BOB.SMITH@UNIVERSITY.EDU |
| **Expected Results** | Only Bob Smith, ID 1002, is returned. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with the uppercase email.<br>2. Compare returned IDs. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS prototype / robustness contract; no direct R ID. Finding none.<br>Scope: Prototype README email-lookup contract; email not enumerated in P2 7.1.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-11/ |

### TC-12 Return all shared first-name candidates

| Field | Value |
| --- | --- |
| **Description** | Return all shared first-name candidates. |
| **Test Inputs** | Alice |
| **Expected Results** | IDs 1001 and 1012 are both returned. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with Alice.<br>2. Compare the full candidate ID set. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | FAIL. expected: <[1001, 1012]> but was: <[1001]><br>P2 EARS 7.2; R31. Finding B04.<br>Scope: Direct multi-candidate requirement.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-12/ |

### TC-13 Return all shared last-name candidates

| Field | Value |
| --- | --- |
| **Description** | Return all shared last-name candidates. |
| **Test Inputs** | Smith |
| **Expected Results** | IDs 1001 and 1002 are both returned. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with Smith.<br>2. Compare the full candidate ID set. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | FAIL. expected: <[1001, 1002]> but was: <[1001]><br>P2 EARS 7.2; R31. Finding B04.<br>Scope: Direct multi-candidate requirement.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-13/ |

### TC-14 Apply consistent last-name case handling

| Field | Value |
| --- | --- |
| **Description** | Apply consistent last-name case handling. |
| **Test Inputs** | bRoWn |
| **Expected Results** | Return Charlie Brown (1003) under the consistent name-normalization expectation. EARS 5.5 explicitly normalizes matching names; its application to lookup is an interpretation to confirm with the team. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with bRoWn.<br>2. Compare returned IDs with 1003.<br>3. Use the independent Brown result in TC-10 as a control and disclose the lookup-normalization interpretation. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | FAIL. expected: <[1003]> but was: <[0000]><br>P2 EARS 7.1, 5.5; R31, R14. Finding B05.<br>Scope: Derived lookup normalization; 5.5 is in the matching section.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-14/ |

### TC-15 Handle an unknown identifier

| Field | Value |
| --- | --- |
| **Description** | Handle an unknown identifier. |
| **Test Inputs** | NO-SUCH-STUDENT |
| **Expected Results** | No candidate is returned. No fictitious student is created. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with an unknown value.<br>2. Verify the result list is empty. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | FAIL. Unknown query must not create a Default Student ==> expected: <true> but was: <false><br>P2 EARS 7.3; R31. Finding B06.<br>Scope: Direct no-match requirement.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-15/ |

### TC-16 Handle a blank identifier

| Field | Value |
| --- | --- |
| **Description** | Handle a blank identifier. |
| **Test Inputs** | Two spaces |
| **Expected Results** | No candidate is returned. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with two spaces.<br>2. Verify the result list is empty. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | FAIL. expected: <true> but was: <false><br>P2 EARS 7.3; R31. Finding B06.<br>Scope: No-match requirement applied to blank input.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-16/ |

### TC-17 Handle a null identifier

| Field | Value |
| --- | --- |
| **Description** | Handle a null identifier. |
| **Test Inputs** | Java null |
| **Expected Results** | No candidate is returned and no exception occurs. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call the database lookup API with null.<br>2. Verify the result list is empty. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | FAIL. expected: <true> but was: <false><br>P2 EARS 7.3; R31. Finding B06.<br>Scope: Derived null-API robustness; no user-visible null requirement.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-17/ |

### TC-18 Trim lookup whitespace

| Field | Value |
| --- | --- |
| **Description** | Trim lookup whitespace. |
| **Test Inputs** | 1002 |
| **Expected Results** | Only ID 1002 is returned. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Call lookup with spaces around 1002.<br>2. Compare returned IDs. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 7.1; R31. Finding none.<br>Scope: Derived whitespace-tolerance check.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-18/ |

### TC-19 Compare identical files

| Field | Value |
| --- | --- |
| **Description** | Compare identical files. |
| **Test Inputs** | The same nonempty sample JPEG as both arguments |
| **Expected Results** | Similarity score is 1.0. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Call computeSimilarityScore on the identical file pair.<br>2. Check score. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 5.4; R14. Finding none.<br>Scope: Prototype byte-similarity contract only; no face-accuracy claim.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-19/ |

### TC-20 Compare entirely different byte fixtures

| Field | Value |
| --- | --- |
| **Description** | Compare entirely different byte fixtures. |
| **Test Inputs** | a.bin=[0,0,0,0], b.bin=[1,1,1,1] |
| **Expected Results** | Similarity score is 0.0. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Create the two byte fixtures.<br>2. Compute their score.<br>3. This tests arithmetic, not face recognition. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 5.4; R14. Finding none.<br>Scope: Prototype byte-score arithmetic only; no face-accuracy claim.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-20/ |

### TC-21 Handle a missing image file

| Field | Value |
| --- | --- |
| **Description** | Handle a missing image file. |
| **Test Inputs** | One valid JPEG and one missing path, in each direction |
| **Expected Results** | Similarity score is 0.0 for both calls. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Compute with missing reference, then missing live image.<br>2. Check both scores. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 6.4; R22. Finding none.<br>Scope: Partial missing-evidence check; manual fallback not established.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-21/ |

### TC-22 Handle skipped or null image evidence

| Field | Value |
| --- | --- |
| **Description** | Handle skipped or null image evidence. |
| **Test Inputs** | Blank live path, null live path, null reference path |
| **Expected Results** | Each call returns 0.0. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Call the scorer for all three missing-evidence combinations. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 6.4; R22. Finding none.<br>Scope: Partial missing-evidence check; manual fallback not established.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-22/ |

### TC-23 Handle empty files

| Field | Value |
| --- | --- |
| **Description** | Handle empty files. |
| **Test Inputs** | An existing zero-byte file used for both arguments |
| **Expected Results** | Similarity score is 0.0. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Create an empty file.<br>2. Compare it with itself. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 6.4; R22. Finding none.<br>Scope: Derived empty-file score check.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-23/ |

### TC-24 Test the exact threshold boundary

| Field | Value |
| --- | --- |
| **Description** | Test the exact threshold boundary. |
| **Test Inputs** | Score 0.75 |
| **Expected Results** | isMatchPassed(0.75) is true: EARS 6.1 permits a match at or above the configured level. The 0.75 level is the prototype constant, not the P2 default. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Call isMatchPassed(0.75).<br>2. Check true. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | FAIL. Expected inclusive >= 0.75; confirm against approved EARS ==> expected: <true> but was: <false><br>P2 EARS 6.1; R3, R16, R17. Finding B07.<br>Scope: Direct inclusive-boundary rule; 0.75 comes from prototype constant.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-24/ |

### TC-25 Reject a score below the threshold

| Field | Value |
| --- | --- |
| **Description** | Reject a score below the threshold. |
| **Test Inputs** | Score 0.74 |
| **Expected Results** | isMatchPassed returns false. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Call isMatchPassed(0.74).<br>2. Check false. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 6.2; R3, R16, R19. Finding none.<br>Scope: Direct below-threshold rule; prototype score scale.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-25/ |

### TC-26 Accept a score above the threshold

| Field | Value |
| --- | --- |
| **Description** | Accept a score above the threshold. |
| **Test Inputs** | Score 0.76 |
| **Expected Results** | isMatchPassed returns true. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Call isMatchPassed(0.76).<br>2. Check true. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 6.1; R3, R16, R17. Finding none.<br>Scope: Direct above-threshold rule; prototype score scale.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-26/ |

### TC-27 Calculate a 75 percent byte match

| Field | Value |
| --- | --- |
| **Description** | Calculate a 75 percent byte match. |
| **Test Inputs** | a.bin=[0,0,0,0], b.bin=[0,0,0,1] |
| **Expected Results** | Computed similarity score is 0.75. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Create the two four-byte fixtures.<br>2. Compare and check the numeric score. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 5.4; R14. Finding none.<br>Scope: Prototype byte-score arithmetic; weighted P2 matching not tested.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-27/ |

### TC-28 Persist and reload the prototype audit fields

| Field | Value |
| --- | --- |
| **Description** | Check the audit fields implemented by this prototype survive database reopen. This is partial coverage of EARS 8.1. |
| **Test Inputs** | 1002; ACCEPTED_WITH_OVERRIDE; score 0.2; reason Verified physical ID; live path |
| **Expected Results** | ID, student, status, score, reason, live path and timestamp survive reopen. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert one submission.<br>2. Reopen the database.<br>3. Compare every field and parse its timestamp. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 8.1; R24. Finding none.<br>Scope: Partial record-field coverage; TA and criterion fields not asserted.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-28/ |

### TC-29 Keep submission order

| Field | Value |
| --- | --- |
| **Description** | Keep submission order. |
| **Test Inputs** | Two submissions inserted in known order |
| **Expected Results** | getAllSubmissions returns the generated IDs in insertion order. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert records for 1001 and 1002.<br>2. Read all logs.<br>3. Compare ID order. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 8.1; R24. Finding none.<br>Scope: Derived persistence-order check; append-only changes not tested.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-29/ |

### TC-30 Select records eligible for OCS export

| Field | Value |
| --- | --- |
| **Description** | Select records eligible for OCS export. |
| **Test Inputs** | ACCEPTED, FLAGGED and ACCEPTED_WITH_OVERRIDE records |
| **Expected Results** | Only flagged and overridden records are selected. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert the three statuses.<br>2. Call getFlaggedOrOverriddenSubmissions.<br>3. Compare IDs. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 9.1; R26. Finding none.<br>Scope: Prototype flagged/overridden filter; P2 OCS authorization not tested.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-30/ |

### TC-31 Accept and persist an identical capture through CLI

| Field | Value |
| --- | --- |
| **Description** | Accept and persist an identical capture through CLI. |
| **Test Inputs** | 2, 1002, sample_captures/1002_bob_match.jpg, 3, 5 |
| **Expected Results** | CLI reports a pass and the database contains an ACCEPTED record. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Start Main with those input lines.<br>2. Check console and saved status. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 6.1, 8.1; R16, R17, R24. Finding none.<br>Scope: Partial CLI acceptance and persistence; presenter display not tested.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-31/ |

### TC-32 Flag a mismatch when override is declined

| Field | Value |
| --- | --- |
| **Description** | Flag a mismatch when override is declined. |
| **Test Inputs** | 2, 1002, sample_captures/bob_imposter.jpg, n, 5 |
| **Expected Results** | CLI reports FLAGGED and saves that status. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Start Main with those input lines.<br>2. Check console and saved status. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 6.2, 8.1; R16, R19, R24. Finding none.<br>Scope: Partial CLI flagged decision and persistence.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-32/ |

### TC-33 Record a justified manual override

| Field | Value |
| --- | --- |
| **Description** | Record a justified manual override. |
| **Test Inputs** | 2, 1002, sample_captures/bob_imposter.jpg, y, Verified physical ID, 5 |
| **Expected Results** | ACCEPTED_WITH_OVERRIDE is saved with the supplied reason. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Start Main with those input lines.<br>2. Read status and reason from SQLite. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 6.10, 8.1; R6, R23, R24. Finding none.<br>Scope: Reason and saved result; role-policy enforcement not tested.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-33/ |

### TC-34 Reject a blank override justification

| Field | Value |
| --- | --- |
| **Description** | Reject a blank override justification. |
| **Test Inputs** | 2, 1002, sample_captures/bob_imposter.jpg, y, three spaces, Verified physical ID, 5 |
| **Expected Results** | No ACCEPTED_WITH_OVERRIDE record is authorized by a blank reason. A later valid reason is allowed if the CLI reprompts. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Start Main with those input lines.<br>2. Check saved override reasons. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | FAIL. Blank justification must not authorize an override ==> expected: <false> but was: <true><br>P2 EARS 6.10, 8.1; R6, R23, R24. Finding B08.<br>Scope: Direct mandatory-reason rule in available override workflow.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-34/ |

### TC-35 Retry a missing capture path

| Field | Value |
| --- | --- |
| **Description** | Retry a missing capture path. |
| **Test Inputs** | 2, 1002, missing.jpg, y, corrected matching capture path, 5 |
| **Expected Results** | The offered retry accepts the corrected path in the same intake. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Start Main with those input lines.<br>2. Check retry output and saved submission. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | FAIL. The offered retry must accept a corrected path ==> expected: <false> but was: <true><br>P2 EARS 4.9; R21. Finding B09.<br>Scope: Partial repeat-step rule; prior-attempt history not tested.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-35/ |

### TC-36 Stop an unknown lookup without a fictitious log

| Field | Value |
| --- | --- |
| **Description** | Stop an unknown lookup without a fictitious log. |
| **Test Inputs** | 2, NO-SUCH-STUDENT, blank, n, 5 |
| **Expected Results** | CLI takes its NO MATCH branch and saves no submission. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Start Main with those input lines.<br>2. Inspect console and SQLite rows. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | FAIL. Unknown identifier must use the no-match branch ==> expected: <true> but was: <false><br>P2 EARS 7.3, 8.1; R31, R24. Finding B06.<br>Scope: No-match CLI and invented-record regression.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-36/ |

### TC-37 Select the second candidate for a shared name

| Field | Value |
| --- | --- |
| **Description** | Select the second candidate for a shared name. |
| **Test Inputs** | 2, Smith, 2, matching Bob capture, n, 5 |
| **Expected Results** | CLI displays disambiguation and selects Bob, ID 1002. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Start Main with those input lines.<br>2. Inspect candidate prompt and saved student ID. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | FAIL. All Smith candidates must be shown before selecting a capture ==> expected: <true> but was: <false><br>P2 EARS 7.2; R31. Finding B04.<br>Scope: Direct CLI disambiguation requirement.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-37/ |

### TC-38 Recover from an invalid menu option

| Field | Value |
| --- | --- |
| **Description** | Recover from an invalid menu option. |
| **Test Inputs** | x, 5 |
| **Expected Results** | CLI reports an invalid option and exits normally on 5. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Run Main with x then 5.<br>2. Check output and process exit code. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS prototype / robustness contract; no direct R ID. Finding none.<br>Scope: Prototype menu robustness; no exact EARS menu clause.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-38/ |

### TC-39 Export one flagged submission

| Field | Value |
| --- | --- |
| **Description** | Export one flagged submission. |
| **Test Inputs** | One FLAGGED submission for 1002 |
| **Expected Results** | Report contains the header and that one data row. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert the record.<br>2. Export a ZIP.<br>3. Read ocs_flagged_report.csv and count lines. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 9.8; R27. Finding none.<br>Scope: Partial export record check using prototype OCS subset.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-39/ |

### TC-40 Export all eligible submissions

| Field | Value |
| --- | --- |
| **Description** | Export all eligible submissions. |
| **Test Inputs** | One FLAGGED record for 1001 and one ACCEPTED_WITH_OVERRIDE record for 1002 |
| **Expected Results** | Report contains both records and its header. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert both records.<br>2. Export.<br>3. Compare both IDs and total line count. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | FAIL. Multiple Failures (2 failures) org.opentest4j.AssertionFailedError: First flagged row missing ==> expected: <true> but was: <false> org.opentest4j.AssertionFailedError: expected: <3> but was: <2><br>P2 EARS 9.1, 9.8; R26, R27. Finding B10.<br>Scope: All eligible records in prototype export; full-session export not tested.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-40/ |

### TC-41 Keep the override reason in the export

| Field | Value |
| --- | --- |
| **Description** | Keep the override reason in the export. |
| **Test Inputs** | Override reason Verified physical ID |
| **Expected Results** | The exported CSV includes the saved reason. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert an override.<br>2. Export.<br>3. Search the CSV for its exact reason. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | FAIL. Export must preserve the recorded override reason ==> expected: <true> but was: <false><br>P2 EARS 8.1, 9.8; R24, R27. Finding B11.<br>Scope: Saved reason retained in exported record.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-41/ |

### TC-42 Include the reference and live evidence images

| Field | Value |
| --- | --- |
| **Description** | Include the reference and live evidence images. |
| **Test Inputs** | One flagged record with existing reference and live JPEGs |
| **Expected Results** | The ZIP contains both images with unchanged bytes. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert the flagged record.<br>2. Export.<br>3. Compare archive contents to both source images. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | FAIL. Multiple Failures (2 failures) org.opentest4j.AssertionFailedError: Reference image missing ==> expected: <true> but was: <false> org.opentest4j.AssertionFailedError: Live image missing ==> expected: <true> but was: <false><br>P2 EARS 8.1, 9.8; R24, R27. Finding B12.<br>Scope: Photos required; reference/live selection also follows README.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-42/ |

### TC-43 Exclude clean accepted submissions

| Field | Value |
| --- | --- |
| **Description** | Exclude clean accepted submissions. |
| **Test Inputs** | One clean ACCEPTED record for 1001 |
| **Expected Results** | The OCS report has a header and no accepted data row. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert an accepted record.<br>2. Export.<br>3. Verify 1001 is excluded. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS prototype / robustness contract; no direct R ID. Finding none.<br>Scope: Prototype OCS subset contract; not a test of P2 full-session export.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-43/ |

### TC-44 Export when no submissions exist

| Field | Value |
| --- | --- |
| **Description** | Export when no submissions exist. |
| **Test Inputs** | Fresh SQLite submission log with no submission records; the common roster fixture may be seeded |
| **Expected Results** | The ZIP contains ocs_flagged_report.csv with its header only. |
| **Dependencies** | None; every test has an independent database. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Export from the empty database.<br>2. Compare the complete CSV text. |
| **Owner** | Group 14; team to confirm maintainer |
| **Actual / Trace** | PASS. All assertions for this case were met. See observations.txt for recorded values.<br>P2 EARS 9.8; R27. Finding none.<br>Scope: Derived empty-session export robustness.<br>Evidence: assessment/evidence/runs/20261214T105117527678Z/TC-44/ |
