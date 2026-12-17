# P4 Day 2: Verification and Audit

Check similarity boundaries, intake decisions, mandatory override reasons, image-path retry and the audit fields implemented by the prototype.

Work-session date: \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ Tester(s): \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

This is a planned work grouping with existing baseline evidence. All listed results come from one actual run on December 14, 2026, 04:51:17-04:51:26 CST. They are not evidence of three separate execution dates or team meetings.

## Work for this session

| **Task** | **What to do** | **Proposed effort** |
| --- | --- | --- |
| Review the relevant rules | Read EARS 4.9, 6.1, 6.2, 6.10 and 8.1. Note that at or above includes equality. | 20-30 min |
| Check image and threshold cases | Review TC-19 to TC-27 using identical, different, missing and empty files and scores below, at and above 0.75. | 45-60 min |
| Check intake and audit | Review TC-28 to TC-35 and TC-38. Check saved statuses and reasons, then try a bad capture path followed by retry. | 45-60 min |
| Update records | Save console and database evidence, update the backlog, and hold Daily Scrum 2 on a different actual date. | 20-30 min |

Done when the assigned cases have reviewed expected and actual results, retained evidence and a defect or blocker entry where needed. Update statuses after the work, using the actual date. Estimated effort is a plan, not measured time.

## Test basis and setup

Primary basis: [Team P2 submitted EARS specification](https://github.com/MJrands/csci_4801_group_14/blob/dbb07c080346f5ad23fe23db2b9633f0062bfa1b/project_deliverables/project_2/EARS%20Spec.md)

Prototype and CLI instructions: [P4 support repository](https://github.com/sahu0037/CSCI-4801-Fall26-ICU)

Baseline commit: 53c3b5e4be0d7d56231cc12577a6230a609b65ae. Clause numbering is section.statement, for example 6.1. The complete P2 system is wider than this lightweight CLI; each case states its coverage limits.

The recorded run used Linux, OpenJDK 21.0.13.1, SQLite JDBC 3.45.3.0 and JUnit Jupiter 5.11.4. JUnit is optional under the instructor clarification. The saved scripts provide repeatable execution; manual reproduction can also supply the required evidence.

Common evidence folder: assessment/evidence/runs/20261214T105117527678Z/. Each TC directory contains observations and relevant files. CLI cases also retain keyboard input and console output. The suite uses separate SQLite databases. Cases needing roster data seed the official students to isolate the component from B01; pure image and threshold cases need no roster seed. Original Java source is unchanged.

From the assessment package root, python assessment/run\_assessment.py runs all 44 cases and creates a new timestamped evidence folder. For isolated manual checks use python assessment/run\_cli.py --seed; omit --seed for the original import failure. Record which cases you actually rerun and their new evidence paths.

EARS 6.1 explicitly includes equality. The 0.75 threshold is the prototype constant, not the P2 default. Raw TC-24 logs still say to confirm EARS because the run preceded this review. Byte-score tests check the stub algorithm; audit tests cover the prototype fields, not every field in EARS 8.1.

## Recorded results

**18 cases: 15 PASS, 3 FAIL.**

| **Case** | **Test** | **Result** | **Finding** |
| --- | --- | --- | --- |
| TC-19 | Compare identical files | PASS | none |
| TC-20 | Compare entirely different byte fixtures | PASS | none |
| TC-21 | Handle a missing image file | PASS | none |
| TC-22 | Handle skipped or null image evidence | PASS | none |
| TC-23 | Handle empty files | PASS | none |
| TC-24 | Test the exact threshold boundary | FAIL | B07 |
| TC-25 | Reject a score below the threshold | PASS | none |
| TC-26 | Accept a score above the threshold | PASS | none |
| TC-27 | Calculate a 75 percent byte match | PASS | none |
| TC-28 | Persist and reload the prototype audit fields | PASS | none |
| TC-29 | Keep submission order | PASS | none |
| TC-30 | Select records eligible for OCS export | PASS | none |
| TC-31 | Accept and persist an identical capture through CLI | PASS | none |
| TC-32 | Flag a mismatch when override is declined | PASS | none |
| TC-33 | Record a justified manual override | PASS | none |
| TC-34 | Reject a blank override justification | FAIL | B08 |
| TC-35 | Retry a missing capture path | FAIL | B09 |
| TC-38 | Recover from an invalid menu option | PASS | none |

## Defects to carry forward

**B07 A score exactly equal to 0.75 is rejected**

Minor. Additional threshold-boundary issue. Reproduced.

Expected: A score equal to the configured match level passes (P2 EARS 6.1). With the prototype level 0.75, isMatchPassed(0.75) must be true.

Observed: isMatchPassed(0.75) is false because the code uses >. The recorded failure violates the inclusive boundary rule in EARS 6.1.

Trace: P2 EARS 6.1; tests TC-24.

**B08 A mandatory override reason can be blank**

Major. Manual Override Justification Issue. Reproduced.

Expected: A blank reason is rejected or reprompted and cannot authorize acceptance.

Observed: The record is saved as ACCEPTED\_WITH\_OVERRIDE with override\_reason equal to the empty string.

Trace: P2 EARS 6.10, 8.1; tests TC-34.

**B09 The offered image-path retry exits intake**

Major. Live-Capture Image Retry Issue. Reproduced.

Expected: The offered retry accepts the corrected path without abandoning the selected student.

Observed: The CLI prints Retry unavailable in current session. Exiting intake... and returns to the menu. No submission is saved.

Trace: P2 EARS 4.9; tests TC-35.

## Detailed test cases

The fields below follow the course test-case outline. Group 14 owns this case set. Case IDs stay the same in all three documents and in the raw execution evidence.

### <u>TC-19</u> Compare identical files

|  |  |
| --- | --- |
| **Description** | Compare identical files. |
| **Test Inputs** | The same nonempty sample JPEG as both arguments |
| **Expected Results** | Similarity score is 1.0. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Call computeSimilarityScore on the identical file pair. 2. Check score. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. Score=1.0 |
| **Requirement / Evidence** | P2 EARS 5.4; R14. Prototype byte-similarity contract only; no face-accuracy claim. Findings: none. Evidence: TC-19/ under the common run folder. |

### <u>TC-20</u> Compare entirely different byte fixtures

|  |  |
| --- | --- |
| **Description** | Compare entirely different byte fixtures. |
| **Test Inputs** | a.bin=[0,0,0,0], b.bin=[1,1,1,1] |
| **Expected Results** | Similarity score is 0.0. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Create the two byte fixtures. 2. Compute their score. 3. This tests arithmetic, not face recognition. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. Score=0.0 |
| **Requirement / Evidence** | P2 EARS 5.4; R14. Prototype byte-score arithmetic only; no face-accuracy claim. Findings: none. Evidence: TC-20/ under the common run folder. |

### <u>TC-21</u> Handle a missing image file

|  |  |
| --- | --- |
| **Description** | Handle a missing image file. |
| **Test Inputs** | One valid JPEG and one missing path, in each direction |
| **Expected Results** | Similarity score is 0.0 for both calls. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Compute with missing reference, then missing live image. 2. Check both scores. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. Both missing-file directions score 0.0 |
| **Requirement / Evidence** | P2 EARS 6.4; R22. Partial missing-evidence check; manual fallback not established. Findings: none. Evidence: TC-21/ under the common run folder. |

### <u>TC-22</u> Handle skipped or null image evidence

|  |  |
| --- | --- |
| **Description** | Handle skipped or null image evidence. |
| **Test Inputs** | Blank live path, null live path, null reference path |
| **Expected Results** | Each call returns 0.0. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Call the scorer for all three missing-evidence combinations. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. Skipped/null captures score 0.0 |
| **Requirement / Evidence** | P2 EARS 6.4; R22. Partial missing-evidence check; manual fallback not established. Findings: none. Evidence: TC-22/ under the common run folder. |

### <u>TC-23</u> Handle empty files

|  |  |
| --- | --- |
| **Description** | Handle empty files. |
| **Test Inputs** | An existing zero-byte file used for both arguments |
| **Expected Results** | Similarity score is 0.0. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Create an empty file. 2. Compare it with itself. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. Empty identical files score 0.0 |
| **Requirement / Evidence** | P2 EARS 6.4; R22. Derived empty-file score check. Findings: none. Evidence: TC-23/ under the common run folder. |

### <u>TC-24</u> Test the exact threshold boundary

|  |  |
| --- | --- |
| **Description** | Test the exact threshold boundary. |
| **Test Inputs** | Score 0.75 |
| **Expected Results** | isMatchPassed(0.75) is true: EARS 6.1 permits a match at or above the configured level. The 0.75 level is the prototype constant, not the P2 default. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Call isMatchPassed(0.75). 2. Check true. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | FAIL. isMatchPassed(0.75)=false |
| **Requirement / Evidence** | P2 EARS 6.1; R3, R16, R17. Direct inclusive-boundary rule; 0.75 comes from prototype constant. Findings: B07. Evidence: TC-24/ under the common run folder. |

### <u>TC-25</u> Reject a score below the threshold

|  |  |
| --- | --- |
| **Description** | Reject a score below the threshold. |
| **Test Inputs** | Score 0.74 |
| **Expected Results** | isMatchPassed returns false. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Call isMatchPassed(0.74). 2. Check false. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. isMatchPassed(0.74)=false |
| **Requirement / Evidence** | P2 EARS 6.2; R3, R16, R19. Direct below-threshold rule; prototype score scale. Findings: none. Evidence: TC-25/ under the common run folder. |

### <u>TC-26</u> Accept a score above the threshold

|  |  |
| --- | --- |
| **Description** | Accept a score above the threshold. |
| **Test Inputs** | Score 0.76 |
| **Expected Results** | isMatchPassed returns true. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Call isMatchPassed(0.76). 2. Check true. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. isMatchPassed(0.76)=true |
| **Requirement / Evidence** | P2 EARS 6.1; R3, R16, R17. Direct above-threshold rule; prototype score scale. Findings: none. Evidence: TC-26/ under the common run folder. |

### <u>TC-27</u> Calculate a 75 percent byte match

|  |  |
| --- | --- |
| **Description** | Calculate a 75 percent byte match. |
| **Test Inputs** | a.bin=[0,0,0,0], b.bin=[0,0,0,1] |
| **Expected Results** | Computed similarity score is 0.75. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Create the two four-byte fixtures. 2. Compare and check the numeric score. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. Score=0.75 |
| **Requirement / Evidence** | P2 EARS 5.4; R14. Prototype byte-score arithmetic; weighted P2 matching not tested. Findings: none. Evidence: TC-27/ under the common run folder. |

### <u>TC-28</u> Persist and reload the prototype audit fields

|  |  |
| --- | --- |
| **Description** | Check the audit fields implemented by this prototype survive database reopen. This is partial coverage of EARS 8.1. |
| **Test Inputs** | 1002; ACCEPTED\_WITH\_OVERRIDE; score 0.2; reason Verified physical ID; live path |
| **Expected Results** | ID, student, status, score, reason, live path and timestamp survive reopen. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert one submission. 2. Reopen the database. 3. Compare every field and parse its timestamp. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. Log #1 | Student: 1002 | Status: ACCEPTED\_WITH\_OVERRIDE | Score: 0.20 | Reason: Verified physical ID | Time: 2026-12-14T04:51:22.426043542 |
| **Requirement / Evidence** | P2 EARS 8.1; R24. Partial record-field coverage; TA and criterion fields not asserted. Findings: none. Evidence: TC-28/ under the common run folder. |

### <u>TC-29</u> Keep submission order

|  |  |
| --- | --- |
| **Description** | Keep submission order. |
| **Test Inputs** | Two submissions inserted in known order |
| **Expected Results** | getAllSubmissions returns the generated IDs in insertion order. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert records for 1001 and 1002. 2. Read all logs. 3. Compare ID order. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. [Log #1 | Student: 1001 | Status: FLAGGED | Score: 0.10 | Reason: A | Time: 2026-12-14T04:51:22.456961861, Log #2 | Student: 1002 | Status: FLAGGED | Score: 0.20 | Reason: B | Time: 2026-12-14T04:51:22.457512993] |
| **Requirement / Evidence** | P2 EARS 8.1; R24. Derived persistence-order check; append-only changes not tested. Findings: none. Evidence: TC-29/ under the common run folder. |

### <u>TC-30</u> Select records eligible for OCS export

|  |  |
| --- | --- |
| **Description** | Select records eligible for OCS export. |
| **Test Inputs** | ACCEPTED, FLAGGED and ACCEPTED\_WITH\_OVERRIDE records |
| **Expected Results** | Only flagged and overridden records are selected. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Insert the three statuses. 2. Call getFlaggedOrOverriddenSubmissions. 3. Compare IDs. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. [Log #2 | Student: 1002 | Status: FLAGGED | Score: 0.10 | Reason: B | Time: 2026-12-14T04:51:22.479886427, Log #3 | Student: 1003 | Status: ACCEPTED\_WITH\_OVERRIDE | Score: 0.20 | Reason: C | Time: 2026-12-14T04:51:22.48029729] |
| **Requirement / Evidence** | P2 EARS 9.1; R26. Prototype flagged/overridden filter; P2 OCS authorization not tested. Findings: none. Evidence: TC-30/ under the common run folder. |

### <u>TC-31</u> Accept and persist an identical capture through CLI

|  |  |
| --- | --- |
| **Description** | Accept and persist an identical capture through CLI. |
| **Test Inputs** | 2, 1002, sample\_captures/1002\_bob\_match.jpg, 3, 5 |
| **Expected Results** | CLI reports a pass and the database contains an ACCEPTED record. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Start Main with those input lines. 2. Check console and saved status. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. CLI exit=0; submissions=[Log #1 | Student: 1002 | Status: ACCEPTED | Score: 1.00 | Reason: N/A | Time: 2026-12-14T04:51:22.940352918] |
| **Requirement / Evidence** | P2 EARS 6.1, 8.1; R16, R17, R24. Partial CLI acceptance and persistence; presenter display not tested. Findings: none. Evidence: TC-31/ under the common run folder. |

### <u>TC-32</u> Flag a mismatch when override is declined

|  |  |
| --- | --- |
| **Description** | Flag a mismatch when override is declined. |
| **Test Inputs** | 2, 1002, sample\_captures/bob\_imposter.jpg, n, 5 |
| **Expected Results** | CLI reports FLAGGED and saves that status. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Start Main with those input lines. 2. Check console and saved status. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. CLI exit=0; submissions=[Log #1 | Student: 1002 | Status: FLAGGED | Score: 0.16 | Reason: Operator declined override | Time: 2026-12-14T04:51:23.38849923] |
| **Requirement / Evidence** | P2 EARS 6.2, 8.1; R16, R19, R24. Partial CLI flagged decision and persistence. Findings: none. Evidence: TC-32/ under the common run folder. |

### <u>TC-33</u> Record a justified manual override

|  |  |
| --- | --- |
| **Description** | Record a justified manual override. |
| **Test Inputs** | 2, 1002, sample\_captures/bob\_imposter.jpg, y, Verified physical ID, 5 |
| **Expected Results** | ACCEPTED\_WITH\_OVERRIDE is saved with the supplied reason. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Start Main with those input lines. 2. Read status and reason from SQLite. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. CLI exit=0; submissions=[Log #1 | Student: 1002 | Status: ACCEPTED\_WITH\_OVERRIDE | Score: 0.16 | Reason: Verified physical ID | Time: 2026-12-14T04:51:24.006199478] |
| **Requirement / Evidence** | P2 EARS 6.10, 8.1; R6, R23, R24. Reason and saved result; role-policy enforcement not tested. Findings: none. Evidence: TC-33/ under the common run folder. |

### <u>TC-34</u> Reject a blank override justification

|  |  |
| --- | --- |
| **Description** | Reject a blank override justification. |
| **Test Inputs** | 2, 1002, sample\_captures/bob\_imposter.jpg, y, three spaces, Verified physical ID, 5 |
| **Expected Results** | No ACCEPTED\_WITH\_OVERRIDE record is authorized by a blank reason. A later valid reason is allowed if the CLI reprompts. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Start Main with those input lines. 2. Check saved override reasons. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | FAIL. CLI exit=0; submissions=[Log #1 | Student: 1002 | Status: ACCEPTED\_WITH\_OVERRIDE | Score: 0.16 | Reason: N/A | Time: 2026-12-14T04:51:24.516142334] |
| **Requirement / Evidence** | P2 EARS 6.10, 8.1; R6, R23, R24. Direct mandatory-reason rule in available override workflow. Findings: B08. Evidence: TC-34/ under the common run folder. |

### <u>TC-35</u> Retry a missing capture path

|  |  |
| --- | --- |
| **Description** | Retry a missing capture path. |
| **Test Inputs** | 2, 1002, missing.jpg, y, corrected matching capture path, 5 |
| **Expected Results** | The offered retry accepts the corrected path in the same intake. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation. |
| **Test Steps** | 1. Start Main with those input lines. 2. Check retry output and saved submission. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | FAIL. CLI exit=0; submissions=[] |
| **Requirement / Evidence** | P2 EARS 4.9; R21. Partial repeat-step rule; prior-attempt history not tested. Findings: B09. Evidence: TC-35/ under the common run folder. |

### <u>TC-38</u> Recover from an invalid menu option

|  |  |
| --- | --- |
| **Description** | Recover from an invalid menu option. |
| **Test Inputs** | x, 5 |
| **Expected Results** | CLI reports an invalid option and exits normally on 5. |
| **Dependencies** | No earlier test case is required. Each case uses independent fixtures. |
| **Initialization** | Fresh temporary SQLite database and files for each test. |
| **Test Steps** | 1. Run Main with x then 5. 2. Check output and process exit code. |
| **Owner** | CSCI 4801 Group 14; named maintainer to be assigned by the team |
| **Actual Results** | PASS. CLI exit=0; submissions=[] |
| **Requirement / Evidence** | Prototype / robustness check. Prototype menu robustness; no exact EARS menu clause. Findings: none. Evidence: TC-38/ under the common run folder. |

## Handoff and next step

Carry B07-B09 into the defect register. Preserve justified and flagged sample submissions for the OCS export review. A byte-comparison pass does not demonstrate face-recognition accuracy.

## Daily Scrum 2: actual record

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
