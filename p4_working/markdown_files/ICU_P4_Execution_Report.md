# I-C-U v0.5 baseline execution report

Group 14 - December 14, 2026. Submitted P2 EARS mapped.

The 44 constructed cases produced 24 PASS, 14 assertion FAIL, 1 ERROR and 5 BLOCKED results. The error is the reproduced roster-import exception. Five cases could not reach their intended parser checks.

Nine findings are reproduced against requirements or documented workflows. One additional reproduced surname inconsistency uses a disclosed lookup-normalization interpretation. Two parser findings are visible in source but blocked at runtime by the importer. No production bug fixes were applied.

The primary basis is the team P2 submitted EARS specification. P2 source snapshot dbb07c080346f5ad23fe23db2b9633f0062bfa1b and saved Markdown hashes are recorded in specification/provenance.json. The README and TESTING_GUIDE define the smaller CLI workflows. Coverage is partial; this does not establish that every minor defect has been found. JUnit is an optional execution aid, not an instructor requirement.

## Baseline and execution

Repository https://github.com/sahu0037/CSCI-4801-Fall26-ICU  
Commit 53c3b5e4be0d7d56231cc12577a6230a609b65ae  
All original files were verified against upstream Git blob hashes.

Linux, OpenJDK 21.0.13.1, SQLite JDBC 3.45.3.0, JUnit Jupiter 5.11.4 and Python 3.12. Compile source and target level was 17. A Java 17 runtime was not separately executed.

Run started 2026-12-14T04:51:17.532039-06:00 and ended 2026-12-14T04:51:26.462798-06:00. Command: python assessment/run_assessment.py  
The actual recorded execution used the Python/JUnit runner. The alternative Maven configuration is included but was not used for this result.

Raw evidence is under assessment/evidence/runs/20261214T105117527678Z/. Each test has observations, a SQLite snapshot and generated files; CLI cases also retain exact keyboard input and console output. JUnit XML and execution.log preserve assertion failures and stack traces.

## Fixtures and limitations

Each test starts with independent temporary state. SetupSampleData generates the official roster and mock captures. Cases outside import seed those sample records directly so lookup, intake and export can be checked in isolation from B01. These tests do not prove that production ingestion works.

Captured database snapshots retain temporary absolute paths from the original run; the corresponding files are copied beside them for inspection. Rerun the suite or use run_cli.py --seed for working current paths.

|Result|Count|Meaning|
|---|---|---|
|PASS|24|Defined assertions met; limited to each case scope|
|FAIL|14|Original assertion not met; TC-14 lookup rule is derived, TC-24 now supported by EARS 6.1|
|ERROR|1|TC-01 existing ZIP throws FileNotFoundException|
|BLOCKED|5|B01 prevents parser checks|

## Executed test cases

|ID|Case|Result|Finding|
|---|---|---|---|
|TC-01|Import the existing 12-student ZIP|ERROR|B01|
|TC-02|Retain the first data row|BLOCKED|B02|
|TC-03|Preserve imported sections|BLOCKED|B03|
|TC-04|Associate the imported reference photo|BLOCKED|B01|
|TC-05|Report a missing ZIP|PASS|-|
|TC-06|Reject a ZIP without roster.csv|BLOCKED|B01|
|TC-07|Reject a ZIP entry outside storage|BLOCKED|B01|
|TC-08|Look up student ID|PASS|-|
|TC-09|Look up a unique first name|PASS|-|
|TC-10|Look up a unique last name|PASS|-|
|TC-11|Look up an email|PASS|-|
|TC-12|Return all shared first-name candidates|FAIL|B04|
|TC-13|Return all shared last-name candidates|FAIL|B04|
|TC-14|Apply consistent last-name case handling|FAIL|B05|
|TC-15|Handle an unknown identifier|FAIL|B06|
|TC-16|Handle a blank identifier|FAIL|B06|
|TC-17|Handle a null identifier|FAIL|B06|
|TC-18|Trim lookup whitespace|PASS|-|
|TC-19|Compare identical files|PASS|-|
|TC-20|Compare entirely different byte fixtures|PASS|-|
|TC-21|Handle a missing image file|PASS|-|
|TC-22|Handle skipped or null image evidence|PASS|-|
|TC-23|Handle empty files|PASS|-|
|TC-24|Test the exact threshold boundary|FAIL|B07|
|TC-25|Reject a score below the threshold|PASS|-|
|TC-26|Accept a score above the threshold|PASS|-|
|TC-27|Calculate a 75 percent byte match|PASS|-|
|TC-28|Persist and reload the prototype audit fields|PASS|-|
|TC-29|Keep submission order|PASS|-|
|TC-30|Select records eligible for OCS export|PASS|-|
|TC-31|Accept and persist an identical capture through CLI|PASS|-|
|TC-32|Flag a mismatch when override is declined|PASS|-|
|TC-33|Record a justified manual override|PASS|-|
|TC-34|Reject a blank override justification|FAIL|B08|
|TC-35|Retry a missing capture path|FAIL|B09|
|TC-36|Stop an unknown lookup without a fictitious log|FAIL|B06|
|TC-37|Select the second candidate for a shared name|FAIL|B04|
|TC-38|Recover from an invalid menu option|PASS|-|
|TC-39|Export one flagged submission|PASS|-|
|TC-40|Export all eligible submissions|FAIL|B10|
|TC-41|Keep the override reason in the export|FAIL|B11|
|TC-42|Include the reference and live evidence images|FAIL|B12|
|TC-43|Exclude clean accepted submissions|PASS|-|
|TC-44|Export when no submissions exist|PASS|-|

Interpretation: EARS 5.5 explicitly normalizes matching names; extending that to lookup in TC-14 is disclosed as an inference. EARS 6.1 explicitly says at or above, confirming the inclusive boundary tested by TC-24 at the prototype level 0.75. Original raw logs are unchanged. BLOCKED cases are not passing tests.

## Finding register

|ID|Finding|State|
|---|---|---|
|B01|Existing roster ZIP is always rejected|Reproduced|
|B02|The parser skips the first student data row|Source finding; runtime blocked by B01|
|B03|The parser discards the section field|Source finding; runtime blocked by B01|
|B04|Shared identifiers return only the first candidate|Reproduced|
|B05|Last-name lookup handles case differently from other identifiers|Reproduced behavior; lookup-normalization<br>requirement inferred|
|B06|An unknown lookup invents a Default Student and permits a log|Reproduced|
|B07|A score exactly equal to 0.75 is rejected|Reproduced|
|B08|A mandatory override reason can be blank|Reproduced|
|B09|The offered image-path retry exits intake|Reproduced|
|B10|OCS export omits the first eligible record when there are several|Reproduced|
|B11|OCS export drops saved override justifications|Reproduced|
|B12|OCS ZIP contains no evidence images|Reproduced|

B01 and B10 map to the two critical categories; B02/B03, B04, B06, B08, B09 and B11/B12 map to the six major categories. Student metadata import is source-identified and runtime-blocked. B05 and B07 are additional minor findings, with the B05 scope inference stated. Most non-import cases seed the official fixture to isolate the component from B01; original source remains unchanged.

## B01 Existing roster ZIP is always rejected

State: Reproduced. Severity: Critical.

Requirement: P2 EARS 2.2; R1, R33. Teacher category: Roster Import Issue. Tests TC-01.

Environment: original baseline and runtime listed on page 1. Preconditions: Fresh sandbox. Cases outside import use the documented test fixture seed to bypass B01 without modifying source.

Basis: P2 EARS 2.2; R1, R33. Roster import must load the student records.

1. Run python assessment/run_assessment.py to generate the sample bundle and test baseline.

2. For interactive reproduction run python assessment/run_cli.py, then enter 1 and roster.zip.

Expected: The existing valid ZIP imports all 12 student records.

Actual: FileNotFoundException is thrown even though the supplied ZIP exists. The importer unconditionally throws before extraction.

Source: baseline/src/main/java/edu/icu/service/ZipService.java, line 38.

## B02 The parser skips the first student data row

State: Source finding; runtime blocked by B01. Severity: Major.

Requirement: P2 EARS 2.2; R1. Teacher category: Student Metadata Import Issue. Tests TC-02.

Environment: original baseline and runtime listed on page 1. Preconditions: Fresh sandbox. Cases outside import use the documented test fixture seed to bypass B01 without modifying source.

Basis: P2 EARS 2.2; R1. Every student data row must be loaded, including Alice 1001.

1. Inspect the original parser condition i <= 1.

2. After B01 is resolved in a separate build, rerun TC-02 against that build and check ID 1001.

Expected: Header index 0 is skipped and data index 1 is imported.

Actual: Source condition i <= 1 skips both the header and the first student. TC-02 is BLOCKED on the unmodified baseline; this effect was not executed past B01.

Source: baseline/src/main/java/edu/icu/service/ZipService.java, line 74.

## B03 The parser discards the section field

State: Source finding; runtime blocked by B01. Severity: Major.

Requirement: P2 EARS 2.2; R1. Teacher category: Student Metadata Import Issue. Tests TC-03.

Environment: original baseline and runtime listed on page 1. Preconditions: Fresh sandbox. Cases outside import use the documented test fixture seed to bypass B01 without modifying source.

Basis: P2 EARS 2.2; R1. Section is explicitly one of the required imported fields.

1. Inspect String section = "" in the original parser.

2. After B01 is resolved in a separate build, rerun TC-03 and compare Bob section to CS101-B.

Expected: The section column is stored unchanged.

Actual: The parser hardcodes an empty section instead of reading column 5. TC-03 is BLOCKED on the unmodified baseline.

Source: baseline/src/main/java/edu/icu/service/ZipService.java, line 87.

## B04 Shared identifiers return only the first candidate

State: Reproduced. Severity: Major.

Requirement: P2 EARS 7.2; R31. Teacher category: Multi-Candidate Lookup Issue. Tests TC-12, TC-13, TC-37.

Environment: original baseline and runtime listed on page 1. Preconditions: Fresh sandbox. Cases outside import use the documented test fixture seed to bypass B01 without modifying source.

Basis: P2 EARS 7.2; R31. All matches must be displayed for selection.

1. Run python assessment/run_cli.py --seed. The helper inserts official sample data to isolate lookup from B01.

2. Enter 2, then Smith. Observe that Alice is selected without a candidate list.

Expected: Both matching Smith records are displayed for explicit selection.

Actual: SQL LIMIT 1 returns ID 1001 only. The CLI disambiguation branch is not reached.

Source: baseline/src/main/java/edu/icu/data/DatabaseManager.java, line 94.

## B05 Last-name lookup handles case differently from other identifiers

State: Reproduced behavior; lookup-normalization requirement inferred. Severity: Minor (lookup rule inferred).

Requirement: P2 EARS 5.5, 7.1; R14, R31. Teacher category: Additional surname-normalization issue. Tests TC-14.

Environment: original baseline and runtime listed on page 1. Preconditions: Fresh sandbox. Cases outside import use the documented test fixture seed to bypass B01 without modifying source.

Basis: P2 EARS 5.5, 7.1; R14, R31. Name matching ignores case. Extending that rule to lookup is an inference; the mixed-case surname inconsistency is observed in the prototype.

1. Run python assessment/run_cli.py --seed.

2. Enter 2, then bRoWn. Compare with a separate lookup for Brown.

Expected: Brown and bRoWn should both return Charlie Brown (1003) if EARS 5.5 name normalization is shared by lookup. Confirm that scope with the team.

Actual: Brown returns 1003; bRoWn returns the invented Default Student (0000). This inconsistency is reproduced. EARS 5.5 is in the matching section, so the lookup interpretation is disclosed.

Source: baseline/src/main/java/edu/icu/data/DatabaseManager.java, line 92.

## B06 An unknown lookup invents a Default Student and permits a log

State: Reproduced. Severity: Major.

Requirement: P2 EARS 7.3, 8.1; R31, R24. Teacher category: Invalid / Empty Lookup Input Issue. Tests TC-15, TC-16, TC-17, TC-36.

Environment: original baseline and runtime listed on page 1. Preconditions: Fresh sandbox. Cases outside import use the documented test fixture seed to bypass B01 without modifying source.

Basis: P2 EARS 7.3, 8.1; R31, R24. An unsuccessful search must show no match and offer another search, without inventing a roster student.

1. Run python assessment/run_cli.py --seed.

2. Enter 2, NO-SUCH-STUDENT, a blank capture path, n, then 3.

Expected: NO MATCH is shown and no submission is recorded for an invented student.

Actual: The CLI displays [0000] Default Student and saves a FLAGGED submission for 0000. The supplied fixture contains no such student.

Source: baseline/src/main/java/edu/icu/data/DatabaseManager.java, line 121.

## B07 A score exactly equal to 0.75 is rejected

State: Reproduced. Severity: Minor.

Requirement: P2 EARS 6.1; R3, R16, R17. Teacher category: Additional threshold-boundary issue. Tests TC-24.

Environment: original baseline and runtime listed on page 1. Preconditions: Fresh sandbox. Cases outside import use the documented test fixture seed to bypass B01 without modifying source.

Basis: P2 EARS 6.1; R3, R16, R17. At or above is inclusive. Test the prototype constant of 0.75; P2 has a separate configurable/default level.

1. Run python assessment/run_assessment.py.

2. Inspect TC-24 and ImageMatchService.isMatchPassed(0.75).

Expected: A score equal to the configured match level passes (P2 EARS 6.1). With the prototype level 0.75, isMatchPassed(0.75) must be true.

Actual: isMatchPassed(0.75) is false because the code uses >. The recorded failure violates the inclusive boundary rule in EARS 6.1.

Source: baseline/src/main/java/edu/icu/service/ImageMatchService.java, line 57.

## B08 A mandatory override reason can be blank

State: Reproduced. Severity: Major.

Requirement: P2 EARS 6.10, 8.1; R6, R23, R24. Teacher category: Manual Override Justification Issue. Tests TC-34.

Environment: original baseline and runtime listed on page 1. Preconditions: Fresh sandbox. Cases outside import use the documented test fixture seed to bypass B01 without modifying source.

Basis: P2 EARS 6.10, 8.1; R6, R23, R24. Accepting a flagged submission requires an override reason.

1. Run python assessment/run_cli.py --seed.

2. Enter 2, 1002, captures/bob_imposter.jpg, y, then three spaces.

3. Enter 3 to inspect the saved audit log.

Expected: A blank reason is rejected or reprompted and cannot authorize acceptance.

Actual: The record is saved as ACCEPTED_WITH_OVERRIDE with override_reason equal to the empty string.

Source: baseline/src/main/java/edu/icu/Main.java, line 130.

## B09 The offered image-path retry exits intake

State: Reproduced. Severity: Major.

Requirement: P2 EARS 4.9; R21. Teacher category: Live-Capture Image Retry Issue. Tests TC-35.

Environment: original baseline and runtime listed on page 1. Preconditions: Fresh sandbox. Cases outside import use the documented test fixture seed to bypass B01 without modifying source.

Basis: P2 EARS 4.9; R21. Redo must repeat the selected step; the prototype explicitly offers image-path retry.

1. Run python assessment/run_cli.py --seed.

2. Enter 2, 1002, missing.jpg, then y.

3. Try to enter captures/1002_bob_match.jpg as the corrected path.

Expected: The offered retry accepts the corrected path without abandoning the selected student.

Actual: The CLI prints Retry unavailable in current session. Exiting intake... and returns to the menu. No submission is saved.

Source: baseline/src/main/java/edu/icu/Main.java, line 111.

## B10 OCS export omits the first eligible record when there are several

State: Reproduced. Severity: Critical.

Requirement: P2 EARS 9.1, 9.8; R26, R27. Teacher category: OCS Export Issue. Tests TC-40.

Environment: original baseline and runtime listed on page 1. Preconditions: Fresh sandbox. Cases outside import use the documented test fixture seed to bypass B01 without modifying source.

Basis: P2 EARS 9.1, 9.8; R26, R27. The prototype promises all eligible flagged/overridden records; P2 requires records to be available and exported.

1. Run python assessment/run_cli.py --seed.

2. Record a flagged intake for 1001 using captures/unknown_imposter.jpg and decline override.

3. Record an overridden intake for 1002 using captures/bob_imposter.jpg and a nonempty reason.

4. Enter 4, exports. Read ocs_flagged_report.csv in the ZIP.

Expected: The CSV contains both eligible records.

Actual: Two eligible database records produce one CSV data row. The earlier FLAGGED record is omitted.

Source: baseline/src/main/java/edu/icu/service/ZipService.java, line 124.

## B11 OCS export drops saved override justifications

State: Reproduced. Severity: Major.

Requirement: P2 EARS 8.1, 9.8; R24, R27. Teacher category: OCS Evidence Package Completeness Issue. Tests TC-41.

Environment: original baseline and runtime listed on page 1. Preconditions: Fresh sandbox. Cases outside import use the documented test fixture seed to bypass B01 without modifying source.

Basis: P2 EARS 8.1, 9.8; R24, R27. Override reasons are saved record data and should survive record export.

1. Run python assessment/run_cli.py --seed.

2. Override the mismatching intake for 1002 with reason Verified physical ID.

3. Enter 4, exports. Read the exported override_reason column.

Expected: The export preserves Verified physical ID in the reason field.

Actual: The database contains Verified physical ID, but the CSV override_reason field is empty.

Source: baseline/src/main/java/edu/icu/service/ZipService.java, line 128.

## B12 OCS ZIP contains no evidence images

State: Reproduced. Severity: Major.

Requirement: P2 EARS 8.1, 9.8; R24, R27. Teacher category: OCS Evidence Package Completeness Issue. Tests TC-42.

Environment: original baseline and runtime listed on page 1. Preconditions: Fresh sandbox. Cases outside import use the documented test fixture seed to bypass B01 without modifying source.

Basis: P2 EARS 8.1, 9.8; R24, R27. Record export must include photos; the README further specifies available reference and live evidence.

1. Run python assessment/run_cli.py --seed.

2. Record a flagged intake for 1002 with captures/bob_imposter.jpg.

3. Enter 4, exports. List the entries in the generated ZIP.

Expected: The record export includes its available photos. For the supplied prototype fixture, include the reference and live evidence files promised by its README. EARS does not prescribe archive folder names.

Actual: The archive contains only ocs_flagged_report.csv. Both existing JPEG evidence files are absent.

Source: baseline/src/main/java/edu/icu/service/ZipService.java, line 133.

## Remaining work before final submission

Review partial P2 scope using coverage_matrix.csv and p2_requirement_scope.csv. Accounts, roles, sessions, allocations, accommodations and plug-ins are not certified by this prototype suite.

Confirm the lookup-normalization interpretation and continue minor/boundary testing. P2 EARS 6.1 already confirms inclusive threshold handling. Image arithmetic tests do not establish face-recognition accuracy.

After addressing B01 in a separate version, run the currently blocked parser cases. Preserve the original baseline results.

Confirm real team roles, sprint dates and backlog approval. Supply planning, three Daily Scrums on different days over the week, sprint review and retrospective records.

Save actual meeting records and backlog changes to the team repository with verifiable timestamps. The blank forms in this package do not prove meetings happened.

Review the submission contents as a team. No bonus fix has been attempted and nothing was submitted to Canvas or pushed to the team repository.
