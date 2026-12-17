# ICU_P4_Code_and_Tests.zip

Converted from `ICU_P4_Code_and_Tests.zip`.

The archive holds 1159 files. Text files are reproduced under "File contents" (identical copies once); images, databases, nested ZIPs and other binary files are only listed.

## File contents

### ICU_P4_Code_and_Tests/README.md

```markdown
# ICU P4 source, tests and baseline evidence

This archive contains the original v0.5 Java application, the constructed test
source, execution helpers, dependency lock, fixtures and retained baseline evidence.
It is the code/evidence companion to the P4 case document and execution report.
The complete submission-materials archive also contains the reports and process forms.

## Contents

- baseline/: the 11 original supplied files, including 7 Java production sources.
- assessment/src/test/java/edu/icu/P4AssessmentTest.java: the 44-case test suite.
- assessment/run_assessment.py: dependency verification, compilation and execution.
- assessment/run_cli.py: disposable interactive CLI sandbox.
- assessment/evidence/: original logs, JUnit XML, sample inputs, SQLite snapshots,
  captures and export ZIPs from the retained run.
- specification/: the team's submitted P2 EARS/SRS references and provenance.
- source_manifest.json: original baseline commit and per-file Git blob hashes.

## Run

Use Python 3.9+ and a JDK with its compiler. The recorded environment used
OpenJDK 21.0.13.1 with Java source/target level 17. A Java 17 runtime was not
separately validated. In the directory containing baseline/ and assessment/, run:

    python assessment/run_assessment.py

The first execution downloads three pinned JARs and checks SHA-256 hashes.
Dependencies and generated classes are excluded from this archive. Each run gets
its own evidence directory. Baseline defects intentionally cause a nonzero exit.

After this compiles, the optional interactive launcher is:

    python assessment/run_cli.py --seed

--seed inserts the official sample roster solely as a test fixture so lookup,
intake and export can be checked independently of B01. Omit --seed to inspect the
original roster-import failure. No Java production bug has been fixed.

## Recorded results and scope

The retained execution was December 14, 2026, 04:51 CST: 44 cases, 24 PASS,
14 assertion FAIL, 1 ERROR and 5 BLOCKED. Source-only metadata findings are masked
at runtime by B01. Matching-name normalization applied to lookup is a disclosed
interpretation. The P2 EARS 6.1 threshold is inclusive; the prototype boundary is
0.75. Raw pre-review assertion wording is preserved in the original logs.

JUnit is optional under the teacher clarification. These tests provide execution
evidence; they do not certify all minor defects, full P2 compliance or real Scrum
meetings. Database snapshots contain original temporary image paths; use regenerated
fixtures for runnable paths on another machine. Final interpreted case descriptions
and findings are in the accompanying execution report and case document.
```

### ICU_P4_Code_and_Tests/SUBMISSION_SHA256.json

Created at: 2026-12-14T17:37:44.680390-06:00  
Scope: File-integrity index; not evidence of sprint or meeting dates.

The hashes it lists are the ones in the file listing at the end of this document.

### ICU_P4_Code_and_Tests/assessment/dependency-lock.json

```json
{
  "sqlite-jdbc-3.45.3.0.jar": {
    "url": "https://repo.maven.apache.org/maven2/org/xerial/sqlite-jdbc/3.45.3.0/sqlite-jdbc-3.45.3.0.jar",
    "sha256": "cd55db695548e9b1ba38070109f809052e9ed377256f6218b9e4cd4ee603ab55"
  },
  "slf4j-api-1.7.36.jar": {
    "url": "https://repo.maven.apache.org/maven2/org/slf4j/slf4j-api/1.7.36/slf4j-api-1.7.36.jar",
    "sha256": "d3ef575e3e4979678dc01bf1dcce51021493b4d11fb7f1be8ad982877c16a1c0"
  },
  "junit-platform-console-standalone-1.11.4.jar": {
    "url": "https://repo.maven.apache.org/maven2/org/junit/platform/junit-platform-console-standalone/1.11.4/junit-platform-console-standalone-1.11.4.jar",
    "sha256": "b016ef6b1c3454d6d7c2c88ce081dabf289699686af6622d6e4e2e1b54b4a2fc"
  }
}
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/observations.txt

```text
Case TC-01 started 2026-12-14T04:51:21.697009014
Existing ZIP=true
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/observations.txt

```text
Case TC-02 started 2026-12-14T04:51:21.964786283
BLOCKED by B01. Existing ZIP cannot be imported: Roster ZIP file not found: /tmp/junit-9791342281933280637/roster.zip
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/observations.txt

```text
Case TC-03 started 2026-12-14T04:51:21.984991249
BLOCKED by B01. Existing ZIP cannot be imported: Roster ZIP file not found: /tmp/junit-6530196747433586318/roster.zip
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/observations.txt

```text
Case TC-04 started 2026-12-14T04:51:21.996518873
BLOCKED by B01. Existing ZIP cannot be imported: Roster ZIP file not found: /tmp/junit-7640465836321488395/roster.zip
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/observations.txt

```text
Case TC-05 started 2026-12-14T04:51:22.010236954
java.io.FileNotFoundException: Roster ZIP file not found: /tmp/junit-13222489851321347037/missing.zip
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/observations.txt

```text
Case TC-06 started 2026-12-14T04:51:22.019965728
BLOCKED by B01. Existing ZIP cannot be imported: Roster ZIP file not found: /tmp/junit-5948855820861253062/roster.zip
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/observations.txt

```text
Case TC-07 started 2026-12-14T04:51:22.032845685
BLOCKED by B01. Existing ZIP cannot be imported: Roster ZIP file not found: /tmp/junit-14568682259213701740/roster.zip
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv

```csv
student_id,first_name,last_name,email,section
1001,Alice,Smith,alice.smith@university.edu,CS101-A
1002,Bob,Smith,bob.smith@university.edu,CS101-B
1003,Charlie,Brown,charlie.brown@university.edu,CS101-A
1004,Diana,Prince,diana.prince@university.edu,CS101-B
1005,Evan,Wright,evan.wright@university.edu,CS101-A
1006,Fiona,Gallagher,fiona.g@university.edu,CS101-C
1007,George,Miller,george.miller@university.edu,CS101-B
1008,Hannah,Abbott,hannah.abbott@university.edu,CS101-C
1009,Ian,Malcolm,ian.malcolm@university.edu,CS101-A
1010,Julia,Roberts,julia.roberts@university.edu,CS101-B
1011,Kevin,Malone,kevin.malone@university.edu,CS101-C
1012,Alice,Johnson,alice.johnson@university.edu,CS101-B
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/observations.txt

```text
Case TC-08 started 2026-12-14T04:51:22.044054050
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Query 1002 -> [[1002] Bob Smith | Email: bob.smith@university.edu | Section: CS101-B]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/observations.txt

```text
Case TC-09 started 2026-12-14T04:51:22.084342836
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Query CHARLIE -> [[1003] Charlie Brown | Email: charlie.brown@university.edu | Section: CS101-A]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/observations.txt

```text
Case TC-10 started 2026-12-14T04:51:22.109101176
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Query Brown -> [[1003] Charlie Brown | Email: charlie.brown@university.edu | Section: CS101-A]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/observations.txt

```text
Case TC-11 started 2026-12-14T04:51:22.133503062
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Query BOB.SMITH@UNIVERSITY.EDU -> [[1002] Bob Smith | Email: bob.smith@university.edu | Section: CS101-B]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/observations.txt

```text
Case TC-12 started 2026-12-14T04:51:22.160933810
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Query Alice -> [[1001] Alice Smith | Email: alice.smith@university.edu | Section: CS101-A]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/observations.txt

```text
Case TC-13 started 2026-12-14T04:51:22.191971850
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Query Smith -> [[1001] Alice Smith | Email: alice.smith@university.edu | Section: CS101-A]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/observations.txt

```text
Case TC-14 started 2026-12-14T04:51:22.214728952
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Query bRoWn -> [[0000] Default Student | Email: unassigned@university.edu | Section: GEN-000]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/observations.txt

```text
Case TC-15 started 2026-12-14T04:51:22.234208281
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Query NO-SUCH-STUDENT -> [[0000] Default Student | Email: unassigned@university.edu | Section: GEN-000]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/observations.txt

```text
Case TC-16 started 2026-12-14T04:51:22.260537429
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Query    -> [[0000] Default Student | Email: unassigned@university.edu | Section: GEN-000]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/observations.txt

```text
Case TC-17 started 2026-12-14T04:51:22.282555555
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Query <null> -> [[0000] Default Student | Email: unassigned@university.edu | Section: GEN-000]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/observations.txt

```text
Case TC-18 started 2026-12-14T04:51:22.308852255
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Query   1002   -> [[1002] Bob Smith | Email: bob.smith@university.edu | Section: CS101-B]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/observations.txt

```text
Case TC-19 started 2026-12-14T04:51:22.331492365
Score=1.0
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/observations.txt

```text
Case TC-20 started 2026-12-14T04:51:22.339826115
Score=0.0
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/observations.txt

```text
Case TC-21 started 2026-12-14T04:51:22.347024051
Both missing-file directions score 0.0
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/observations.txt

```text
Case TC-22 started 2026-12-14T04:51:22.357325206
Skipped/null captures score 0.0
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/observations.txt

```text
Case TC-23 started 2026-12-14T04:51:22.368130535
Empty identical files score 0.0
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/observations.txt

```text
Case TC-24 started 2026-12-14T04:51:22.378127051
isMatchPassed(0.75)=false
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/observations.txt

```text
Case TC-25 started 2026-12-14T04:51:22.390226593
isMatchPassed(0.74)=false
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/observations.txt

```text
Case TC-26 started 2026-12-14T04:51:22.400785852
isMatchPassed(0.76)=true
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/observations.txt

```text
Case TC-27 started 2026-12-14T04:51:22.407347025
Score=0.75
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/observations.txt

```text
Case TC-28 started 2026-12-14T04:51:22.413682685
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Log #1 | Student: 1002 | Status: ACCEPTED_WITH_OVERRIDE | Score: 0.20 | Reason: Verified physical ID | Time: 2026-12-14T04:51:22.426043542
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/observations.txt

```text
Case TC-29 started 2026-12-14T04:51:22.440953978
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
[Log #1 | Student: 1001 | Status: FLAGGED | Score: 0.10 | Reason: A | Time: 2026-12-14T04:51:22.456961861, Log #2 | Student: 1002 | Status: FLAGGED | Score: 0.20 | Reason: B | Time: 2026-12-14T04:51:22.457512993]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/observations.txt

```text
Case TC-30 started 2026-12-14T04:51:22.466120279
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
[Log #2 | Student: 1002 | Status: FLAGGED | Score: 0.10 | Reason: B | Time: 2026-12-14T04:51:22.479886427, Log #3 | Student: 1003 | Status: ACCEPTED_WITH_OVERRIDE | Score: 0.20 | Reason: C | Time: 2026-12-14T04:51:22.48029729]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/cli-console.txt

```text
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
====================================================
   I-C-U Offline Exam Verification Terminal (v0.5)  
====================================================

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Enter ANY single student identifier (ID, First Name, Last Name, or Email): Matched Student: [1002] Bob Smith | Email: bob.smith@university.edu | Section: CS101-B
Stored Reference Image: /tmp/junit-2161950486246007366/fixture/photos/1002.jpg
Enter path to live capture image file (or press Enter to skip image): Computed Image Similarity Score: 1.00 (Threshold: 0.75)
VERIFICATION PASSED -> Submission ACCEPTED (Log #1).

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: 
--- SESSION AUDIT LOGS ---
Log #1 | Student: 1002 | Status: ACCEPTED | Score: 1.00 | Reason: N/A | Time: 2026-12-14T04:51:22.940352918

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Shutting down I-C-U terminal.
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/cli-input.txt

```text
2
1002
/tmp/junit-2161950486246007366/sample_captures/1002_bob_match.jpg
3
5
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/observations.txt

```text
Case TC-31 started 2026-12-14T04:51:22.488706754
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
CLI exit=0; submissions=[Log #1 | Student: 1002 | Status: ACCEPTED | Score: 1.00 | Reason: N/A | Time: 2026-12-14T04:51:22.940352918]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/cli-console.txt

```text
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
====================================================
   I-C-U Offline Exam Verification Terminal (v0.5)  
====================================================

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Enter ANY single student identifier (ID, First Name, Last Name, or Email): Matched Student: [1002] Bob Smith | Email: bob.smith@university.edu | Section: CS101-B
Stored Reference Image: /tmp/junit-6194124908908423059/fixture/photos/1002.jpg
Enter path to live capture image file (or press Enter to skip image): Computed Image Similarity Score: 0.16 (Threshold: 0.75)
VERIFICATION FLAGGED -> Score below threshold (0.75).
Do you want to perform a Manual Override? (y/n): SUBMISSION FLAGGED -> Logged for OCS review (Log #1).

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Shutting down I-C-U terminal.
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/cli-input.txt

```text
2
1002
/tmp/junit-6194124908908423059/sample_captures/bob_imposter.jpg
n
5
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/observations.txt

```text
Case TC-32 started 2026-12-14T04:51:22.988810890
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
CLI exit=0; submissions=[Log #1 | Student: 1002 | Status: FLAGGED | Score: 0.16 | Reason: Operator declined override | Time: 2026-12-14T04:51:23.38849923]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/cli-console.txt

```text
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
====================================================
   I-C-U Offline Exam Verification Terminal (v0.5)  
====================================================

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Enter ANY single student identifier (ID, First Name, Last Name, or Email): Matched Student: [1002] Bob Smith | Email: bob.smith@university.edu | Section: CS101-B
Stored Reference Image: /tmp/junit-11470395463910735042/fixture/photos/1002.jpg
Enter path to live capture image file (or press Enter to skip image): Computed Image Similarity Score: 0.16 (Threshold: 0.75)
VERIFICATION FLAGGED -> Score below threshold (0.75).
Do you want to perform a Manual Override? (y/n): Enter mandatory override justification reason: OVERRIDE LOGGED -> Submission ACCEPTED_WITH_OVERRIDE (Log #1).

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Shutting down I-C-U terminal.
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/cli-input.txt

```text
2
1002
/tmp/junit-11470395463910735042/sample_captures/bob_imposter.jpg
y
Verified physical ID
5
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/observations.txt

```text
Case TC-33 started 2026-12-14T04:51:23.420470539
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
CLI exit=0; submissions=[Log #1 | Student: 1002 | Status: ACCEPTED_WITH_OVERRIDE | Score: 0.16 | Reason: Verified physical ID | Time: 2026-12-14T04:51:24.006199478]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/cli-console.txt

```text
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
====================================================
   I-C-U Offline Exam Verification Terminal (v0.5)  
====================================================

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Enter ANY single student identifier (ID, First Name, Last Name, or Email): Matched Student: [1002] Bob Smith | Email: bob.smith@university.edu | Section: CS101-B
Stored Reference Image: /tmp/junit-8139878508404278899/fixture/photos/1002.jpg
Enter path to live capture image file (or press Enter to skip image): Computed Image Similarity Score: 0.16 (Threshold: 0.75)
VERIFICATION FLAGGED -> Score below threshold (0.75).
Do you want to perform a Manual Override? (y/n): Enter mandatory override justification reason: OVERRIDE LOGGED -> Submission ACCEPTED_WITH_OVERRIDE (Log #1).

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Invalid option. Please enter 1-5.

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Shutting down I-C-U terminal.
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/cli-input.txt

```text
2
1002
/tmp/junit-8139878508404278899/sample_captures/bob_imposter.jpg
y
   
Verified physical ID
5
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/observations.txt

```text
Case TC-34 started 2026-12-14T04:51:24.052632791
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
CLI exit=0; submissions=[Log #1 | Student: 1002 | Status: ACCEPTED_WITH_OVERRIDE | Score: 0.16 | Reason: N/A | Time: 2026-12-14T04:51:24.516142334]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/cli-console.txt

```text
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
====================================================
   I-C-U Offline Exam Verification Terminal (v0.5)  
====================================================

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Enter ANY single student identifier (ID, First Name, Last Name, or Email): Matched Student: [1002] Bob Smith | Email: bob.smith@university.edu | Section: CS101-B
Stored Reference Image: /tmp/junit-2674928060669568427/fixture/photos/1002.jpg
Enter path to live capture image file (or press Enter to skip image): Image file not found. Would you like to retry entering the path? (y/n): Retry unavailable in current session. Exiting intake...

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Invalid option. Please enter 1-5.

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Shutting down I-C-U terminal.
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/cli-input.txt

```text
2
1002
missing.jpg
y
/tmp/junit-2674928060669568427/sample_captures/1002_bob_match.jpg
5
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/observations.txt

```text
Case TC-35 started 2026-12-14T04:51:24.547456207
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
CLI exit=0; submissions=[]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/cli-console.txt

```text
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
====================================================
   I-C-U Offline Exam Verification Terminal (v0.5)  
====================================================

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Enter ANY single student identifier (ID, First Name, Last Name, or Email): Matched Student: [0000] Default Student | Email: unassigned@university.edu | Section: GEN-000
Stored Reference Image: [NONE]
Enter path to live capture image file (or press Enter to skip image): Computed Image Similarity Score: 0.00 (Threshold: 0.75)
VERIFICATION FLAGGED -> Score below threshold (0.75).
Do you want to perform a Manual Override? (y/n): SUBMISSION FLAGGED -> Logged for OCS review (Log #1).

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Shutting down I-C-U terminal.
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/cli-input.txt

```text
2
NO-SUCH-STUDENT

n
5
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/observations.txt

```text
Case TC-36 started 2026-12-14T04:51:25.019184540
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
CLI exit=0; submissions=[Log #1 | Student: 0000 | Status: FLAGGED | Score: 0.00 | Reason: Operator declined override | Time: 2026-12-14T04:51:25.417239222]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/cli-console.txt

```text
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
====================================================
   I-C-U Offline Exam Verification Terminal (v0.5)  
====================================================

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Enter ANY single student identifier (ID, First Name, Last Name, or Email): Matched Student: [1001] Alice Smith | Email: alice.smith@university.edu | Section: CS101-A
Stored Reference Image: /tmp/junit-5985980424691440052/fixture/photos/1001.jpg
Enter path to live capture image file (or press Enter to skip image): Image file not found. Would you like to retry entering the path? (y/n): 
--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Invalid option. Please enter 1-5.

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Shutting down I-C-U terminal.
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/cli-input.txt

```text
2
Smith
2
/tmp/junit-5985980424691440052/sample_captures/1002_bob_match.jpg
n
5
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/observations.txt

```text
Case TC-37 started 2026-12-14T04:51:25.446882426
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
CLI exit=0; submissions=[]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/cli-console.txt

```text
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
====================================================
   I-C-U Offline Exam Verification Terminal (v0.5)  
====================================================

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Invalid option. Please enter 1-5.

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Shutting down I-C-U terminal.
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/cli-input.txt

```text
x
5
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/observations.txt

```text
Case TC-38 started 2026-12-14T04:51:25.861567072
CLI exit=0; submissions=[]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/observations.txt

```text
Case TC-39 started 2026-12-14T04:51:26.288012877
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Export entries=[ocs_flagged_report.csv]
CSV=log_id,student_id,status,match_score,override_reason,timestamp
1,1002,FLAGGED,0.10,,2026-12-14T04:51:26.305413802
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/observations.txt

```text
Case TC-40 started 2026-12-14T04:51:26.321798677
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Export entries=[ocs_flagged_report.csv]
CSV=log_id,student_id,status,match_score,override_reason,timestamp
2,1002,ACCEPTED_WITH_OVERRIDE,0.20,,2026-12-14T04:51:26.33342925
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/observations.txt

```text
Case TC-41 started 2026-12-14T04:51:26.344921238
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Export entries=[ocs_flagged_report.csv]
CSV=log_id,student_id,status,match_score,override_reason,timestamp
1,1002,ACCEPTED_WITH_OVERRIDE,0.20,,2026-12-14T04:51:26.352692261
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/observations.txt

```text
Case TC-42 started 2026-12-14T04:51:26.362107648
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Export entries=[ocs_flagged_report.csv]
CSV=log_id,student_id,status,match_score,override_reason,timestamp
1,1002,FLAGGED,0.20,,2026-12-14T04:51:26.374997223
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/fixture/roster.csv

Identical to `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv`.

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/observations.txt

```text
Case TC-43 started 2026-12-14T04:51:26.381841708
Seeded 12 official sample records using test fixture insertion; importer was not exercised here.
Export entries=[ocs_flagged_report.csv]
CSV=log_id,student_id,status,match_score,override_reason,timestamp
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/observations.txt

```text
Case TC-44 started 2026-12-14T04:51:26.395057056
Export entries=[ocs_flagged_report.csv]
CSV=log_id,student_id,status,match_score,override_reason,timestamp
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/compile.log

```text
warning: [options] system modules path not set in conjunction with -source 17
1 warning
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/execution.log

```text

Thanks for using JUnit! Support its development at https://junit.org/sponsoring

SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
╷
├─ JUnit Platform Suite ✔
├─ JUnit Jupiter ✔
│  └─ P4AssessmentTest ✔
│     ├─ TC-01 Existing roster ZIP imports all 12 students ✘ Roster ZIP file not found: /tmp/junit-9708303529270481643/roster.zip
│     ├─ TC-02 First roster data row is retained ■ BLOCKED by B01: importer rejects an existing ZIP before parsing
│     ├─ TC-03 Imported section is preserved ■ BLOCKED by B01: importer rejects an existing ZIP before parsing
│     ├─ TC-04 Imported reference photo matches roster photo ■ BLOCKED by B01: importer rejects an existing ZIP before parsing
│     ├─ TC-05 Missing roster ZIP produces a file error ✔
│     ├─ TC-06 Archive without roster CSV reports missing CSV ■ BLOCKED by B01: importer rejects an existing ZIP before parsing
│     ├─ TC-07 ZIP traversal is rejected before writing outside storage ■ BLOCKED by B01: importer rejects an existing ZIP before parsing
│     ├─ TC-08 Student ID lookup ✔
│     ├─ TC-09 Unique first name lookup ✔
│     ├─ TC-10 Unique last name lookup ✔
│     ├─ TC-11 Email lookup ignores case ✔
│     ├─ TC-12 Shared first name returns every candidate ✘ expected: <[1001, 1012]> but was: <[1001]>
│     ├─ TC-13 Shared last name returns every candidate ✘ expected: <[1001, 1002]> but was: <[1001]>
│     ├─ TC-14 Last name lookup ignores case, pending EARS policy ✘ expected: <[1003]> but was: <[0000]>
│     ├─ TC-15 Unknown identifier returns no candidate ✘ Unknown query must not create a Default Student ==> expected: <true> but was: <false>
│     ├─ TC-16 Blank identifier returns no candidate ✘ expected: <true> but was: <false>
│     ├─ TC-17 Null identifier returns no candidate ✘ expected: <true> but was: <false>
│     ├─ TC-18 Identifier whitespace is trimmed ✔
│     ├─ TC-19 Identical files score 1.0 ✔
│     ├─ TC-20 Different byte fixtures score 0.0 ✔
│     ├─ TC-21 Missing reference or live file scores 0.0 ✔
│     ├─ TC-22 Skipped or null capture scores 0.0 ✔
│     ├─ TC-23 Empty file scores 0.0 ✔
│     ├─ TC-24 Score at threshold passes, pending EARS boundary policy ✘ Expected inclusive >= 0.75; confirm against approved EARS ==> expected: <true> but was: <false>
│     ├─ TC-25 Score below threshold is flagged ✔
│     ├─ TC-26 Score above threshold passes ✔
│     ├─ TC-27 Three matching bytes out of four score 0.75 ✔
│     ├─ TC-28 Audit fields persist after database reopen ✔
│     ├─ TC-29 Audit log ordering follows submission IDs ✔
│     ├─ TC-30 Export query selects flagged and override records ✔
│     ├─ TC-31 CLI identical capture accepts and saves submission ✔
│     ├─ TC-32 CLI mismatch with declined override is flagged ✔
│     ├─ TC-33 CLI override stores a supplied reason ✔
│     ├─ TC-34 CLI rejects a blank mandatory override reason ✘ Blank justification must not authorize an override ==> expected: <false> but was: <true>
│     ├─ TC-35 CLI retry accepts a corrected capture path ✘ The offered retry must accept a corrected path ==> expected: <false> but was: <true>
│     ├─ TC-36 CLI unknown lookup does not log a fictitious student ✘ Unknown identifier must use the no-match branch ==> expected: <true> but was: <false>
│     ├─ TC-37 CLI shared name displays candidate selection ✘ All Smith candidates must be shown before selecting a capture ==> expected: <true> but was: <false>
│     ├─ TC-38 CLI invalid menu input returns to menu ✔
│     ├─ TC-39 Single flagged record is exported ✔
│     ├─ TC-40 Every flagged and override record is exported ✘ Multiple Failures (2 failures)
│     │        	org.opentest4j.AssertionFailedError: First flagged row missing ==> expected: <true> but was: <false>
│     │        	org.opentest4j.AssertionFailedError: expected: <3> but was: <2>
│     ├─ TC-41 Override justification is included in OCS report ✘ Export must preserve the recorded override reason ==> expected: <true> but was: <false>
│     ├─ TC-42 OCS archive includes reference and live evidence images ✘ Multiple Failures (2 failures)
│     │        	org.opentest4j.AssertionFailedError: Reference image missing ==> expected: <true> but was: <false>
│     │        	org.opentest4j.AssertionFailedError: Live image missing ==> expected: <true> but was: <false>
│     ├─ TC-43 Clean accepted submissions are excluded from OCS report ✔
│     └─ TC-44 Empty OCS export contains only the CSV header ✔
└─ JUnit Vintage ✔

Failures (15):
  JUnit Jupiter:P4AssessmentTest:TC-01 Existing roster ZIP imports all 12 students
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc01_validRoster', methodParameterTypes = '']
    => java.io.FileNotFoundException: Roster ZIP file not found: /tmp/junit-9708303529270481643/roster.zip
       edu.icu.service.ZipService.importRosterZip(ZipService.java:39)
       edu.icu.P4AssessmentTest.tc01_validRoster(P4AssessmentTest.java:136)
       java.base/java.lang.reflect.Method.invoke(Method.java:580)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
  JUnit Jupiter:P4AssessmentTest:TC-12 Shared first name returns every candidate
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc12_sharedFirst', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: expected: <[1001, 1012]> but was: <[1001]>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
       org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
       org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
       org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
       edu.icu.P4AssessmentTest.tc12_sharedFirst(P4AssessmentTest.java:170)
       java.base/java.lang.reflect.Method.invoke(Method.java:580)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
  JUnit Jupiter:P4AssessmentTest:TC-13 Shared last name returns every candidate
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc13_sharedLast', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: expected: <[1001, 1002]> but was: <[1001]>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
       org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
       org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
       org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
       edu.icu.P4AssessmentTest.tc13_sharedLast(P4AssessmentTest.java:171)
       java.base/java.lang.reflect.Method.invoke(Method.java:580)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
  JUnit Jupiter:P4AssessmentTest:TC-14 Last name lookup ignores case, pending EARS policy
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc14_lastNameCase', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: expected: <[1003]> but was: <[0000]>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
       org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
       org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
       org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
       edu.icu.P4AssessmentTest.tc14_lastNameCase(P4AssessmentTest.java:172)
       java.base/java.lang.reflect.Method.invoke(Method.java:580)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
  JUnit Jupiter:P4AssessmentTest:TC-15 Unknown identifier returns no candidate
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc15_unknown', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: Unknown query must not create a Default Student ==> expected: <true> but was: <false>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
       org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
       org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
       edu.icu.P4AssessmentTest.tc15_unknown(P4AssessmentTest.java:173)
       java.base/java.lang.reflect.Method.invoke(Method.java:580)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
  JUnit Jupiter:P4AssessmentTest:TC-16 Blank identifier returns no candidate
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc16_blank', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: expected: <true> but was: <false>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
       org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
       org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:31)
       org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:183)
       edu.icu.P4AssessmentTest.tc16_blank(P4AssessmentTest.java:174)
       java.base/java.lang.reflect.Method.invoke(Method.java:580)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
  JUnit Jupiter:P4AssessmentTest:TC-17 Null identifier returns no candidate
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc17_null', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: expected: <true> but was: <false>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
       org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
       org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:31)
       org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:183)
       edu.icu.P4AssessmentTest.tc17_null(P4AssessmentTest.java:175)
       java.base/java.lang.reflect.Method.invoke(Method.java:580)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
  JUnit Jupiter:P4AssessmentTest:TC-24 Score at threshold passes, pending EARS boundary policy
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc24_threshold', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: Expected inclusive >= 0.75; confirm against approved EARS ==> expected: <true> but was: <false>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
       org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
       org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
       edu.icu.P4AssessmentTest.tc24_threshold(P4AssessmentTest.java:182)
       java.base/java.lang.reflect.Method.invoke(Method.java:580)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
  JUnit Jupiter:P4AssessmentTest:TC-34 CLI rejects a blank mandatory override reason
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc34_blankOverride', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: Blank justification must not authorize an override ==> expected: <false> but was: <true>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertFalse.failNotFalse(AssertFalse.java:63)
       org.junit.jupiter.api.AssertFalse.assertFalse(AssertFalse.java:36)
       org.junit.jupiter.api.Assertions.assertFalse(Assertions.java:239)
       edu.icu.P4AssessmentTest.tc34_blankOverride(P4AssessmentTest.java:197)
       java.base/java.lang.reflect.Method.invoke(Method.java:580)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
  JUnit Jupiter:P4AssessmentTest:TC-35 CLI retry accepts a corrected capture path
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc35_retry', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: The offered retry must accept a corrected path ==> expected: <false> but was: <true>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertFalse.failNotFalse(AssertFalse.java:63)
       org.junit.jupiter.api.AssertFalse.assertFalse(AssertFalse.java:36)
       org.junit.jupiter.api.Assertions.assertFalse(Assertions.java:239)
       edu.icu.P4AssessmentTest.tc35_retry(P4AssessmentTest.java:198)
       java.base/java.lang.reflect.Method.invoke(Method.java:580)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
  JUnit Jupiter:P4AssessmentTest:TC-36 CLI unknown lookup does not log a fictitious student
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc36_cliUnknown', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: Unknown identifier must use the no-match branch ==> expected: <true> but was: <false>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
       org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
       org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
       edu.icu.P4AssessmentTest.tc36_cliUnknown(P4AssessmentTest.java:199)
       java.base/java.lang.reflect.Method.invoke(Method.java:580)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
  JUnit Jupiter:P4AssessmentTest:TC-37 CLI shared name displays candidate selection
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc37_cliDisambiguation', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: All Smith candidates must be shown before selecting a capture ==> expected: <true> but was: <false>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
       org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
       org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
       edu.icu.P4AssessmentTest.tc37_cliDisambiguation(P4AssessmentTest.java:200)
       java.base/java.lang.reflect.Method.invoke(Method.java:580)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
  JUnit Jupiter:P4AssessmentTest:TC-40 Every flagged and override record is exported
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc40_completeExport', methodParameterTypes = '']
    => org.opentest4j.MultipleFailuresError: Multiple Failures (2 failures)
	org.opentest4j.AssertionFailedError: First flagged row missing ==> expected: <true> but was: <false>
	org.opentest4j.AssertionFailedError: expected: <3> but was: <2>
       org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:80)
       org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:44)
       org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:38)
       org.junit.jupiter.api.Assertions.assertAll(Assertions.java:2944)
       edu.icu.P4AssessmentTest.tc40_completeExport(P4AssessmentTest.java:203)
       [...]
       Suppressed: org.opentest4j.AssertionFailedError: First flagged row missing ==> expected: <true> but was: <false>
         org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
         org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
         org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
         org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
         org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
         [...]
       Suppressed: org.opentest4j.AssertionFailedError: expected: <3> but was: <2>
         org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
         org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
         org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
         org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:166)
         org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:161)
         [...]
  JUnit Jupiter:P4AssessmentTest:TC-41 Override justification is included in OCS report
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc41_exportReason', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: Export must preserve the recorded override reason ==> expected: <true> but was: <false>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
       org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
       org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
       edu.icu.P4AssessmentTest.tc41_exportReason(P4AssessmentTest.java:204)
       java.base/java.lang.reflect.Method.invoke(Method.java:580)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
  JUnit Jupiter:P4AssessmentTest:TC-42 OCS archive includes reference and live evidence images
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc42_exportImages', methodParameterTypes = '']
    => org.opentest4j.MultipleFailuresError: Multiple Failures (2 failures)
	org.opentest4j.AssertionFailedError: Reference image missing ==> expected: <true> but was: <false>
	org.opentest4j.AssertionFailedError: Live image missing ==> expected: <true> but was: <false>
       org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:80)
       org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:44)
       org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:38)
       org.junit.jupiter.api.Assertions.assertAll(Assertions.java:2944)
       edu.icu.P4AssessmentTest.tc42_exportImages(P4AssessmentTest.java:205)
       [...]
       Suppressed: org.opentest4j.AssertionFailedError: Reference image missing ==> expected: <true> but was: <false>
         org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
         org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
         org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
         org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
         org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
         [...]
       Suppressed: org.opentest4j.AssertionFailedError: Live image missing ==> expected: <true> but was: <false>
         org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
         org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
         org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
         org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
         org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
         [...]

Test run finished after 5615 ms
[         4 containers found      ]
[         0 containers skipped    ]
[         4 containers started    ]
[         0 containers aborted    ]
[         4 containers successful ]
[         0 containers failed     ]
[        44 tests found           ]
[         0 tests skipped         ]
[        44 tests started         ]
[         5 tests aborted         ]
[        24 tests successful      ]
[        15 tests failed          ]
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/setup-console.txt

```text
Generated sample roster ZIP (12 students + photos): /workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_usb/roster.zip
Generated 14 viewable JPEG test images in: /workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_captures
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/junit/TEST-junit-jupiter.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<testsuite name="JUnit Jupiter" tests="44" skipped="5" failures="14" errors="1" time="5.48" hostname="370b015bb2a2" timestamp="2026-12-14T04:51:26">
<properties>
<property name="evidence.root" value="/workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z"/>
<property name="file.encoding" value="UTF-8"/>
<property name="file.separator" value="/"/>
<property name="java.awt.headless" value="true"/>
<property name="java.class.path" value="/workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z/classes:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/sqlite-jdbc-3.45.3.0.jar:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/slf4j-api-1.7.36.jar:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/junit-platform-console-standalone-1.11.4.jar"/>
<property name="java.class.version" value="65.0"/>
<property name="java.home" value="/usr/lib/jvm/java-21-openjdk-amd64"/>
<property name="java.io.tmpdir" value="/tmp"/>
<property name="java.library.path" value="/usr/java/packages/lib:/usr/lib/x86_64-linux-gnu/jni:/lib/x86_64-linux-gnu:/usr/lib/x86_64-linux-gnu:/usr/lib/jni:/lib:/usr/lib"/>
<property name="java.runtime.name" value="OpenJDK Runtime Environment"/>
<property name="java.runtime.version" value="21.0.13.1+2-1-deb13u1-Debian"/>
<property name="java.specification.name" value="Java Platform API Specification"/>
<property name="java.specification.vendor" value="Oracle Corporation"/>
<property name="java.specification.version" value="21"/>
<property name="java.vendor" value="Debian"/>
<property name="java.vendor.url" value="https://tracker.debian.org/openjdk-21"/>
<property name="java.vendor.url.bug" value="https://bugs.debian.org/openjdk-21"/>
<property name="java.version" value="21.0.13.1"/>
<property name="java.version.date" value="2026-11-17"/>
<property name="java.vm.compressedOopsMode" value="Zero based"/>
<property name="java.vm.info" value="mixed mode, sharing"/>
<property name="java.vm.name" value="OpenJDK 64-Bit Server VM"/>
<property name="java.vm.specification.name" value="Java Virtual Machine Specification"/>
<property name="java.vm.specification.vendor" value="Oracle Corporation"/>
<property name="java.vm.specification.version" value="21"/>
<property name="java.vm.vendor" value="Debian"/>
<property name="java.vm.version" value="21.0.13.1+2-1-deb13u1-Debian"/>
<property name="jdk.debug" value="release"/>
<property name="junit.docs.version" value="1.11.4"/>
<property name="line.separator" value="&#10;"/>
<property name="native.encoding" value="UTF-8"/>
<property name="os.arch" value="amd64"/>
<property name="os.name" value="Linux"/>
<property name="os.version" value="6.18.64"/>
<property name="path.separator" value=":"/>
<property name="stderr.encoding" value="UTF-8"/>
<property name="stdout.encoding" value="UTF-8"/>
<property name="sun.arch.data.model" value="64"/>
<property name="sun.boot.library.path" value="/usr/lib/jvm/java-21-openjdk-amd64/lib"/>
<property name="sun.cpu.endian" value="little"/>
<property name="sun.io.unicode.encoding" value="UnicodeLittle"/>
<property name="sun.java.command" value="org.junit.platform.console.ConsoleLauncher execute --scan-class-path --disable-ansi-colors --fail-if-no-tests --reports-dir /workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z/junit"/>
<property name="sun.java.launcher" value="SUN_STANDARD"/>
<property name="sun.jnu.encoding" value="UTF-8"/>
<property name="sun.management.compiler" value="HotSpot 64-Bit Tiered Compilers"/>
<property name="user.dir" value="/workspace/scratch/372173f2626d/work/p4-icu/assessment"/>
<property name="user.home" value="/home/agent"/>
<property name="user.language" value="en"/>
<property name="user.name" value="agent"/>
<property name="user.timezone" value="America/Chicago"/>
</properties>
<testcase name="tc07_zipTraversal()" classname="edu.icu.P4AssessmentTest" time="0.01">
<skipped><![CDATA[org.opentest4j.TestAbortedException: BLOCKED by B01: importer rejects an existing ZIP before parsing
	at org.junit.jupiter.api.Assumptions.abort(Assumptions.java:295)
	at edu.icu.P4AssessmentTest.importOrBlock(P4AssessmentTest.java:79)
	at edu.icu.P4AssessmentTest.tc07_zipTraversal(P4AssessmentTest.java:160)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></skipped>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc07_zipTraversal()]
display-name: TC-07 ZIP traversal is rejected before writing outside storage
]]></system-out>
</testcase>
<testcase name="tc38_menu()" classname="edu.icu.P4AssessmentTest" time="0.425">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc38_menu()]
display-name: TC-38 CLI invalid menu input returns to menu
]]></system-out>
</testcase>
<testcase name="tc15_unknown()" classname="edu.icu.P4AssessmentTest" time="0.025">
<failure message="Unknown query must not create a Default Student ==&gt; expected: &lt;true&gt; but was: &lt;false&gt;" type="org.opentest4j.AssertionFailedError"><![CDATA[org.opentest4j.AssertionFailedError: Unknown query must not create a Default Student ==> expected: <true> but was: <false>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
	at org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
	at org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
	at edu.icu.P4AssessmentTest.tc15_unknown(P4AssessmentTest.java:173)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></failure>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc15_unknown()]
display-name: TC-15 Unknown identifier returns no candidate
]]></system-out>
</testcase>
<testcase name="tc41_exportReason()" classname="edu.icu.P4AssessmentTest" time="0.016">
<failure message="Export must preserve the recorded override reason ==&gt; expected: &lt;true&gt; but was: &lt;false&gt;" type="org.opentest4j.AssertionFailedError"><![CDATA[org.opentest4j.AssertionFailedError: Export must preserve the recorded override reason ==> expected: <true> but was: <false>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
	at org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
	at org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
	at edu.icu.P4AssessmentTest.tc41_exportReason(P4AssessmentTest.java:204)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></failure>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc41_exportReason()]
display-name: TC-41 Override justification is included in OCS report
]]></system-out>
</testcase>
<testcase name="tc30_exportFilter()" classname="edu.icu.P4AssessmentTest" time="0.022">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc30_exportFilter()]
display-name: TC-30 Export query selects flagged and override records
]]></system-out>
</testcase>
<testcase name="tc13_sharedLast()" classname="edu.icu.P4AssessmentTest" time="0.022">
<failure message="expected: &lt;[1001, 1002]&gt; but was: &lt;[1001]&gt;" type="org.opentest4j.AssertionFailedError"><![CDATA[org.opentest4j.AssertionFailedError: expected: <[1001, 1002]> but was: <[1001]>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at edu.icu.P4AssessmentTest.tc13_sharedLast(P4AssessmentTest.java:171)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></failure>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc13_sharedLast()]
display-name: TC-13 Shared last name returns every candidate
]]></system-out>
</testcase>
<testcase name="tc24_threshold()" classname="edu.icu.P4AssessmentTest" time="0.011">
<failure message="Expected inclusive &gt;= 0.75; confirm against approved EARS ==&gt; expected: &lt;true&gt; but was: &lt;false&gt;" type="org.opentest4j.AssertionFailedError"><![CDATA[org.opentest4j.AssertionFailedError: Expected inclusive >= 0.75; confirm against approved EARS ==> expected: <true> but was: <false>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
	at org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
	at org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
	at edu.icu.P4AssessmentTest.tc24_threshold(P4AssessmentTest.java:182)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></failure>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc24_threshold()]
display-name: TC-24 Score at threshold passes, pending EARS boundary policy
]]></system-out>
</testcase>
<testcase name="tc36_cliUnknown()" classname="edu.icu.P4AssessmentTest" time="0.427">
<failure message="Unknown identifier must use the no-match branch ==&gt; expected: &lt;true&gt; but was: &lt;false&gt;" type="org.opentest4j.AssertionFailedError"><![CDATA[org.opentest4j.AssertionFailedError: Unknown identifier must use the no-match branch ==> expected: <true> but was: <false>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
	at org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
	at org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
	at edu.icu.P4AssessmentTest.tc36_cliUnknown(P4AssessmentTest.java:199)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></failure>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc36_cliUnknown()]
display-name: TC-36 CLI unknown lookup does not log a fictitious student
]]></system-out>
</testcase>
<testcase name="tc26_aboveThreshold()" classname="edu.icu.P4AssessmentTest" time="0.006">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc26_aboveThreshold()]
display-name: TC-26 Score above threshold passes
]]></system-out>
</testcase>
<testcase name="tc22_skippedCapture()" classname="edu.icu.P4AssessmentTest" time="0.009">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc22_skippedCapture()]
display-name: TC-22 Skipped or null capture scores 0.0
]]></system-out>
</testcase>
<testcase name="tc37_cliDisambiguation()" classname="edu.icu.P4AssessmentTest" time="0.413">
<failure message="All Smith candidates must be shown before selecting a capture ==&gt; expected: &lt;true&gt; but was: &lt;false&gt;" type="org.opentest4j.AssertionFailedError"><![CDATA[org.opentest4j.AssertionFailedError: All Smith candidates must be shown before selecting a capture ==> expected: <true> but was: <false>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
	at org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
	at org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
	at edu.icu.P4AssessmentTest.tc37_cliDisambiguation(P4AssessmentTest.java:200)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></failure>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc37_cliDisambiguation()]
display-name: TC-37 CLI shared name displays candidate selection
]]></system-out>
</testcase>
<testcase name="tc35_retry()" classname="edu.icu.P4AssessmentTest" time="0.47">
<failure message="The offered retry must accept a corrected path ==&gt; expected: &lt;false&gt; but was: &lt;true&gt;" type="org.opentest4j.AssertionFailedError"><![CDATA[org.opentest4j.AssertionFailedError: The offered retry must accept a corrected path ==> expected: <false> but was: <true>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertFalse.failNotFalse(AssertFalse.java:63)
	at org.junit.jupiter.api.AssertFalse.assertFalse(AssertFalse.java:36)
	at org.junit.jupiter.api.Assertions.assertFalse(Assertions.java:239)
	at edu.icu.P4AssessmentTest.tc35_retry(P4AssessmentTest.java:198)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></failure>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc35_retry()]
display-name: TC-35 CLI retry accepts a corrected capture path
]]></system-out>
</testcase>
<testcase name="tc43_acceptedExcluded()" classname="edu.icu.P4AssessmentTest" time="0.012">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc43_acceptedExcluded()]
display-name: TC-43 Clean accepted submissions are excluded from OCS report
]]></system-out>
</testcase>
<testcase name="tc44_emptyExport()" classname="edu.icu.P4AssessmentTest" time="0.005">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc44_emptyExport()]
display-name: TC-44 Empty OCS export contains only the CSV header
]]></system-out>
</testcase>
<testcase name="tc03_section()" classname="edu.icu.P4AssessmentTest" time="0.01">
<skipped><![CDATA[org.opentest4j.TestAbortedException: BLOCKED by B01: importer rejects an existing ZIP before parsing
	at org.junit.jupiter.api.Assumptions.abort(Assumptions.java:295)
	at edu.icu.P4AssessmentTest.importOrBlock(P4AssessmentTest.java:79)
	at edu.icu.P4AssessmentTest.tc03_section(P4AssessmentTest.java:142)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></skipped>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc03_section()]
display-name: TC-03 Imported section is preserved
]]></system-out>
</testcase>
<testcase name="tc33_cliOverride()" classname="edu.icu.P4AssessmentTest" time="0.615">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc33_cliOverride()]
display-name: TC-33 CLI override stores a supplied reason
]]></system-out>
</testcase>
<testcase name="tc34_blankOverride()" classname="edu.icu.P4AssessmentTest" time="0.51">
<failure message="Blank justification must not authorize an override ==&gt; expected: &lt;false&gt; but was: &lt;true&gt;" type="org.opentest4j.AssertionFailedError"><![CDATA[org.opentest4j.AssertionFailedError: Blank justification must not authorize an override ==> expected: <false> but was: <true>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertFalse.failNotFalse(AssertFalse.java:63)
	at org.junit.jupiter.api.AssertFalse.assertFalse(AssertFalse.java:36)
	at org.junit.jupiter.api.Assertions.assertFalse(Assertions.java:239)
	at edu.icu.P4AssessmentTest.tc34_blankOverride(P4AssessmentTest.java:197)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></failure>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc34_blankOverride()]
display-name: TC-34 CLI rejects a blank mandatory override reason
]]></system-out>
</testcase>
<testcase name="tc11_email()" classname="edu.icu.P4AssessmentTest" time="0.026">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc11_email()]
display-name: TC-11 Email lookup ignores case
]]></system-out>
</testcase>
<testcase name="tc12_sharedFirst()" classname="edu.icu.P4AssessmentTest" time="0.03">
<failure message="expected: &lt;[1001, 1012]&gt; but was: &lt;[1001]&gt;" type="org.opentest4j.AssertionFailedError"><![CDATA[org.opentest4j.AssertionFailedError: expected: <[1001, 1012]> but was: <[1001]>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at edu.icu.P4AssessmentTest.tc12_sharedFirst(P4AssessmentTest.java:170)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></failure>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc12_sharedFirst()]
display-name: TC-12 Shared first name returns every candidate
]]></system-out>
</testcase>
<testcase name="tc05_missingZip()" classname="edu.icu.P4AssessmentTest" time="0.008">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc05_missingZip()]
display-name: TC-05 Missing roster ZIP produces a file error
]]></system-out>
</testcase>
<testcase name="tc31_cliAccepted()" classname="edu.icu.P4AssessmentTest" time="0.498">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc31_cliAccepted()]
display-name: TC-31 CLI identical capture accepts and saves submission
]]></system-out>
</testcase>
<testcase name="tc18_trim()" classname="edu.icu.P4AssessmentTest" time="0.021">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc18_trim()]
display-name: TC-18 Identifier whitespace is trimmed
]]></system-out>
</testcase>
<testcase name="tc04_referencePhoto()" classname="edu.icu.P4AssessmentTest" time="0.013">
<skipped><![CDATA[org.opentest4j.TestAbortedException: BLOCKED by B01: importer rejects an existing ZIP before parsing
	at org.junit.jupiter.api.Assumptions.abort(Assumptions.java:295)
	at edu.icu.P4AssessmentTest.importOrBlock(P4AssessmentTest.java:79)
	at edu.icu.P4AssessmentTest.tc04_referencePhoto(P4AssessmentTest.java:145)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></skipped>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc04_referencePhoto()]
display-name: TC-04 Imported reference photo matches roster photo
]]></system-out>
</testcase>
<testcase name="tc17_null()" classname="edu.icu.P4AssessmentTest" time="0.025">
<failure message="expected: &lt;true&gt; but was: &lt;false&gt;" type="org.opentest4j.AssertionFailedError"><![CDATA[org.opentest4j.AssertionFailedError: expected: <true> but was: <false>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
	at org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
	at org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:31)
	at org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:183)
	at edu.icu.P4AssessmentTest.tc17_null(P4AssessmentTest.java:175)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></failure>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc17_null()]
display-name: TC-17 Null identifier returns no candidate
]]></system-out>
</testcase>
<testcase name="tc19_identical()" classname="edu.icu.P4AssessmentTest" time="0.008">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc19_identical()]
display-name: TC-19 Identical files score 1.0
]]></system-out>
</testcase>
<testcase name="tc42_exportImages()" classname="edu.icu.P4AssessmentTest" time="0.019">
<failure message="Multiple Failures (2 failures)&#10;&#9;org.opentest4j.AssertionFailedError: Reference image missing ==&gt; expected: &lt;true&gt; but was: &lt;false&gt;&#10;&#9;org.opentest4j.AssertionFailedError: Live image missing ==&gt; expected: &lt;true&gt; but was: &lt;false&gt;" type="org.opentest4j.MultipleFailuresError"><![CDATA[org.opentest4j.MultipleFailuresError: Multiple Failures (2 failures)
	org.opentest4j.AssertionFailedError: Reference image missing ==> expected: <true> but was: <false>
	org.opentest4j.AssertionFailedError: Live image missing ==> expected: <true> but was: <false>
	at org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:80)
	at org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:44)
	at org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:38)
	at org.junit.jupiter.api.Assertions.assertAll(Assertions.java:2944)
	at edu.icu.P4AssessmentTest.tc42_exportImages(P4AssessmentTest.java:205)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	Suppressed: org.opentest4j.AssertionFailedError: Reference image missing ==> expected: <true> but was: <false>
		at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
		at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
		at org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
		at org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
		at org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
		at edu.icu.P4AssessmentTest.lambda$tc42_exportImages$15(P4AssessmentTest.java:205)
		at org.junit.jupiter.api.AssertAll.lambda$assertAll$0(AssertAll.java:68)
		at java.base/java.util.stream.ReferencePipeline$3$1.accept(ReferencePipeline.java:197)
		at java.base/java.util.Spliterators$ArraySpliterator.forEachRemaining(Spliterators.java:1024)
		at java.base/java.util.stream.AbstractPipeline.copyInto(AbstractPipeline.java:509)
		at java.base/java.util.stream.AbstractPipeline.wrapAndCopyInto(AbstractPipeline.java:499)
		at java.base/java.util.stream.ReduceOps$ReduceOp.evaluateSequential(ReduceOps.java:921)
		at java.base/java.util.stream.AbstractPipeline.evaluate(AbstractPipeline.java:234)
		at java.base/java.util.stream.ReferencePipeline.collect(ReferencePipeline.java:682)
		at org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:77)
		... 7 more
	Suppressed: org.opentest4j.AssertionFailedError: Live image missing ==> expected: <true> but was: <false>
		at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
		at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
		at org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
		at org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
		at org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
		at edu.icu.P4AssessmentTest.lambda$tc42_exportImages$17(P4AssessmentTest.java:205)
		at org.junit.jupiter.api.AssertAll.lambda$assertAll$0(AssertAll.java:68)
		at java.base/java.util.stream.ReferencePipeline$3$1.accept(ReferencePipeline.java:197)
		at java.base/java.util.Spliterators$ArraySpliterator.forEachRemaining(Spliterators.java:1024)
		at java.base/java.util.stream.AbstractPipeline.copyInto(AbstractPipeline.java:509)
		at java.base/java.util.stream.AbstractPipeline.wrapAndCopyInto(AbstractPipeline.java:499)
		at java.base/java.util.stream.ReduceOps$ReduceOp.evaluateSequential(ReduceOps.java:921)
		at java.base/java.util.stream.AbstractPipeline.evaluate(AbstractPipeline.java:234)
		at java.base/java.util.stream.ReferencePipeline.collect(ReferencePipeline.java:682)
		at org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:77)
		... 7 more
]]></failure>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc42_exportImages()]
display-name: TC-42 OCS archive includes reference and live evidence images
]]></system-out>
</testcase>
<testcase name="tc20_distinct()" classname="edu.icu.P4AssessmentTest" time="0.006">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc20_distinct()]
display-name: TC-20 Different byte fixtures score 0.0
]]></system-out>
</testcase>
<testcase name="tc16_blank()" classname="edu.icu.P4AssessmentTest" time="0.021">
<failure message="expected: &lt;true&gt; but was: &lt;false&gt;" type="org.opentest4j.AssertionFailedError"><![CDATA[org.opentest4j.AssertionFailedError: expected: <true> but was: <false>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
	at org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
	at org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:31)
	at org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:183)
	at edu.icu.P4AssessmentTest.tc16_blank(P4AssessmentTest.java:174)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></failure>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc16_blank()]
display-name: TC-16 Blank identifier returns no candidate
]]></system-out>
</testcase>
<testcase name="tc08_id()" classname="edu.icu.P4AssessmentTest" time="0.038">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc08_id()]
display-name: TC-08 Student ID lookup
]]></system-out>
</testcase>
<testcase name="tc39_singleExport()" classname="edu.icu.P4AssessmentTest" time="0.033">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc39_singleExport()]
display-name: TC-39 Single flagged record is exported
]]></system-out>
</testcase>
<testcase name="tc01_validRoster()" classname="edu.icu.P4AssessmentTest" time="0.292">
<error message="Roster ZIP file not found: /tmp/junit-9708303529270481643/roster.zip" type="java.io.FileNotFoundException"><![CDATA[java.io.FileNotFoundException: Roster ZIP file not found: /tmp/junit-9708303529270481643/roster.zip
	at edu.icu.service.ZipService.importRosterZip(ZipService.java:39)
	at edu.icu.P4AssessmentTest.tc01_validRoster(P4AssessmentTest.java:136)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></error>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc01_validRoster()]
display-name: TC-01 Existing roster ZIP imports all 12 students
]]></system-out>
</testcase>
<testcase name="tc29_logOrder()" classname="edu.icu.P4AssessmentTest" time="0.024">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc29_logOrder()]
display-name: TC-29 Audit log ordering follows submission IDs
]]></system-out>
</testcase>
<testcase name="tc23_emptyFile()" classname="edu.icu.P4AssessmentTest" time="0.009">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc23_emptyFile()]
display-name: TC-23 Empty file scores 0.0
]]></system-out>
</testcase>
<testcase name="tc02_firstRow()" classname="edu.icu.P4AssessmentTest" time="0.017">
<skipped><![CDATA[org.opentest4j.TestAbortedException: BLOCKED by B01: importer rejects an existing ZIP before parsing
	at org.junit.jupiter.api.Assumptions.abort(Assumptions.java:295)
	at edu.icu.P4AssessmentTest.importOrBlock(P4AssessmentTest.java:79)
	at edu.icu.P4AssessmentTest.tc02_firstRow(P4AssessmentTest.java:139)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></skipped>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc02_firstRow()]
display-name: TC-02 First roster data row is retained
]]></system-out>
</testcase>
<testcase name="tc10_lastName()" classname="edu.icu.P4AssessmentTest" time="0.023">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc10_lastName()]
display-name: TC-10 Unique last name lookup
]]></system-out>
</testcase>
<testcase name="tc09_firstName()" classname="edu.icu.P4AssessmentTest" time="0.024">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc09_firstName()]
display-name: TC-09 Unique first name lookup
]]></system-out>
</testcase>
<testcase name="tc21_missingImages()" classname="edu.icu.P4AssessmentTest" time="0.01">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc21_missingImages()]
display-name: TC-21 Missing reference or live file scores 0.0
]]></system-out>
</testcase>
<testcase name="tc14_lastNameCase()" classname="edu.icu.P4AssessmentTest" time="0.018">
<failure message="expected: &lt;[1003]&gt; but was: &lt;[0000]&gt;" type="org.opentest4j.AssertionFailedError"><![CDATA[org.opentest4j.AssertionFailedError: expected: <[1003]> but was: <[0000]>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at edu.icu.P4AssessmentTest.tc14_lastNameCase(P4AssessmentTest.java:172)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></failure>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc14_lastNameCase()]
display-name: TC-14 Last name lookup ignores case, pending EARS policy
]]></system-out>
</testcase>
<testcase name="tc06_missingCsv()" classname="edu.icu.P4AssessmentTest" time="0.011">
<skipped><![CDATA[org.opentest4j.TestAbortedException: BLOCKED by B01: importer rejects an existing ZIP before parsing
	at org.junit.jupiter.api.Assumptions.abort(Assumptions.java:295)
	at edu.icu.P4AssessmentTest.importOrBlock(P4AssessmentTest.java:79)
	at edu.icu.P4AssessmentTest.tc06_missingCsv(P4AssessmentTest.java:153)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
]]></skipped>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc06_missingCsv()]
display-name: TC-06 Archive without roster CSV reports missing CSV
]]></system-out>
</testcase>
<testcase name="tc28_logRoundTrip()" classname="edu.icu.P4AssessmentTest" time="0.025">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc28_logRoundTrip()]
display-name: TC-28 Audit fields persist after database reopen
]]></system-out>
</testcase>
<testcase name="tc40_completeExport()" classname="edu.icu.P4AssessmentTest" time="0.022">
<failure message="Multiple Failures (2 failures)&#10;&#9;org.opentest4j.AssertionFailedError: First flagged row missing ==&gt; expected: &lt;true&gt; but was: &lt;false&gt;&#10;&#9;org.opentest4j.AssertionFailedError: expected: &lt;3&gt; but was: &lt;2&gt;" type="org.opentest4j.MultipleFailuresError"><![CDATA[org.opentest4j.MultipleFailuresError: Multiple Failures (2 failures)
	org.opentest4j.AssertionFailedError: First flagged row missing ==> expected: <true> but was: <false>
	org.opentest4j.AssertionFailedError: expected: <3> but was: <2>
	at org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:80)
	at org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:44)
	at org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:38)
	at org.junit.jupiter.api.Assertions.assertAll(Assertions.java:2944)
	at edu.icu.P4AssessmentTest.tc40_completeExport(P4AssessmentTest.java:203)
	at java.base/java.lang.reflect.Method.invoke(Method.java:580)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1596)
	Suppressed: org.opentest4j.AssertionFailedError: First flagged row missing ==> expected: <true> but was: <false>
		at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
		at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
		at org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
		at org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
		at org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
		at edu.icu.P4AssessmentTest.lambda$tc40_completeExport$11(P4AssessmentTest.java:203)
		at org.junit.jupiter.api.AssertAll.lambda$assertAll$0(AssertAll.java:68)
		at java.base/java.util.stream.ReferencePipeline$3$1.accept(ReferencePipeline.java:197)
		at java.base/java.util.Spliterators$ArraySpliterator.forEachRemaining(Spliterators.java:1024)
		at java.base/java.util.stream.AbstractPipeline.copyInto(AbstractPipeline.java:509)
		at java.base/java.util.stream.AbstractPipeline.wrapAndCopyInto(AbstractPipeline.java:499)
		at java.base/java.util.stream.ReduceOps$ReduceOp.evaluateSequential(ReduceOps.java:921)
		at java.base/java.util.stream.AbstractPipeline.evaluate(AbstractPipeline.java:234)
		at java.base/java.util.stream.ReferencePipeline.collect(ReferencePipeline.java:682)
		at org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:77)
		... 7 more
	Suppressed: org.opentest4j.AssertionFailedError: expected: <3> but was: <2>
		at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
		at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
		at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
		at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:166)
		at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:161)
		at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:632)
		at edu.icu.P4AssessmentTest.lambda$tc40_completeExport$13(P4AssessmentTest.java:203)
		at org.junit.jupiter.api.AssertAll.lambda$assertAll$0(AssertAll.java:68)
		at java.base/java.util.stream.ReferencePipeline$3$1.accept(ReferencePipeline.java:197)
		at java.base/java.util.Spliterators$ArraySpliterator.forEachRemaining(Spliterators.java:1024)
		at java.base/java.util.stream.AbstractPipeline.copyInto(AbstractPipeline.java:509)
		at java.base/java.util.stream.AbstractPipeline.wrapAndCopyInto(AbstractPipeline.java:499)
		at java.base/java.util.stream.ReduceOps$ReduceOp.evaluateSequential(ReduceOps.java:921)
		at java.base/java.util.stream.AbstractPipeline.evaluate(AbstractPipeline.java:234)
		at java.base/java.util.stream.ReferencePipeline.collect(ReferencePipeline.java:682)
		at org.junit.jupiter.api.AssertAll.assertAll(AssertAll.java:77)
		... 7 more
]]></failure>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc40_completeExport()]
display-name: TC-40 Every flagged and override record is exported
]]></system-out>
</testcase>
<testcase name="tc25_belowThreshold()" classname="edu.icu.P4AssessmentTest" time="0.009">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc25_belowThreshold()]
display-name: TC-25 Score below threshold is flagged
]]></system-out>
</testcase>
<testcase name="tc32_cliFlagged()" classname="edu.icu.P4AssessmentTest" time="0.431">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc32_cliFlagged()]
display-name: TC-32 CLI mismatch with declined override is flagged
]]></system-out>
</testcase>
<testcase name="tc27_scoreFraction()" classname="edu.icu.P4AssessmentTest" time="0.005">
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]/[class:edu.icu.P4AssessmentTest]/[method:tc27_scoreFraction()]
display-name: TC-27 Three matching bytes out of four score 0.75
]]></system-out>
</testcase>
<system-out><![CDATA[
unique-id: [engine:junit-jupiter]
display-name: JUnit Jupiter
]]></system-out>
</testsuite>
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/junit/TEST-junit-platform-suite.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<testsuite name="JUnit Platform Suite" tests="0" skipped="0" failures="0" errors="0" time="0.004" hostname="370b015bb2a2" timestamp="2026-12-14T04:51:20">
<properties>
<property name="evidence.root" value="/workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z"/>
<property name="file.encoding" value="UTF-8"/>
<property name="file.separator" value="/"/>
<property name="java.awt.headless" value="true"/>
<property name="java.class.path" value="/workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z/classes:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/sqlite-jdbc-3.45.3.0.jar:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/slf4j-api-1.7.36.jar:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/junit-platform-console-standalone-1.11.4.jar"/>
<property name="java.class.version" value="65.0"/>
<property name="java.home" value="/usr/lib/jvm/java-21-openjdk-amd64"/>
<property name="java.io.tmpdir" value="/tmp"/>
<property name="java.library.path" value="/usr/java/packages/lib:/usr/lib/x86_64-linux-gnu/jni:/lib/x86_64-linux-gnu:/usr/lib/x86_64-linux-gnu:/usr/lib/jni:/lib:/usr/lib"/>
<property name="java.runtime.name" value="OpenJDK Runtime Environment"/>
<property name="java.runtime.version" value="21.0.13.1+2-1-deb13u1-Debian"/>
<property name="java.specification.name" value="Java Platform API Specification"/>
<property name="java.specification.vendor" value="Oracle Corporation"/>
<property name="java.specification.version" value="21"/>
<property name="java.vendor" value="Debian"/>
<property name="java.vendor.url" value="https://tracker.debian.org/openjdk-21"/>
<property name="java.vendor.url.bug" value="https://bugs.debian.org/openjdk-21"/>
<property name="java.version" value="21.0.13.1"/>
<property name="java.version.date" value="2026-11-17"/>
<property name="java.vm.compressedOopsMode" value="Zero based"/>
<property name="java.vm.info" value="mixed mode, sharing"/>
<property name="java.vm.name" value="OpenJDK 64-Bit Server VM"/>
<property name="java.vm.specification.name" value="Java Virtual Machine Specification"/>
<property name="java.vm.specification.vendor" value="Oracle Corporation"/>
<property name="java.vm.specification.version" value="21"/>
<property name="java.vm.vendor" value="Debian"/>
<property name="java.vm.version" value="21.0.13.1+2-1-deb13u1-Debian"/>
<property name="jdk.debug" value="release"/>
<property name="junit.docs.version" value="1.11.4"/>
<property name="line.separator" value="&#10;"/>
<property name="native.encoding" value="UTF-8"/>
<property name="os.arch" value="amd64"/>
<property name="os.name" value="Linux"/>
<property name="os.version" value="6.18.64"/>
<property name="path.separator" value=":"/>
<property name="stderr.encoding" value="UTF-8"/>
<property name="stdout.encoding" value="UTF-8"/>
<property name="sun.arch.data.model" value="64"/>
<property name="sun.boot.library.path" value="/usr/lib/jvm/java-21-openjdk-amd64/lib"/>
<property name="sun.cpu.endian" value="little"/>
<property name="sun.io.unicode.encoding" value="UnicodeLittle"/>
<property name="sun.java.command" value="org.junit.platform.console.ConsoleLauncher execute --scan-class-path --disable-ansi-colors --fail-if-no-tests --reports-dir /workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z/junit"/>
<property name="sun.java.launcher" value="SUN_STANDARD"/>
<property name="sun.jnu.encoding" value="UTF-8"/>
<property name="sun.management.compiler" value="HotSpot 64-Bit Tiered Compilers"/>
<property name="user.dir" value="/workspace/scratch/372173f2626d/work/p4-icu/assessment"/>
<property name="user.home" value="/home/agent"/>
<property name="user.language" value="en"/>
<property name="user.name" value="agent"/>
<property name="user.timezone" value="America/Chicago"/>
</properties>
<system-out><![CDATA[
unique-id: [engine:junit-platform-suite]
display-name: JUnit Platform Suite
]]></system-out>
</testsuite>
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/junit/TEST-junit-vintage.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<testsuite name="JUnit Vintage" tests="0" skipped="0" failures="0" errors="0" time="0.001" hostname="370b015bb2a2" timestamp="2026-12-14T04:51:26">
<properties>
<property name="evidence.root" value="/workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z"/>
<property name="file.encoding" value="UTF-8"/>
<property name="file.separator" value="/"/>
<property name="java.awt.headless" value="true"/>
<property name="java.class.path" value="/workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z/classes:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/sqlite-jdbc-3.45.3.0.jar:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/slf4j-api-1.7.36.jar:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/junit-platform-console-standalone-1.11.4.jar"/>
<property name="java.class.version" value="65.0"/>
<property name="java.home" value="/usr/lib/jvm/java-21-openjdk-amd64"/>
<property name="java.io.tmpdir" value="/tmp"/>
<property name="java.library.path" value="/usr/java/packages/lib:/usr/lib/x86_64-linux-gnu/jni:/lib/x86_64-linux-gnu:/usr/lib/x86_64-linux-gnu:/usr/lib/jni:/lib:/usr/lib"/>
<property name="java.runtime.name" value="OpenJDK Runtime Environment"/>
<property name="java.runtime.version" value="21.0.13.1+2-1-deb13u1-Debian"/>
<property name="java.specification.name" value="Java Platform API Specification"/>
<property name="java.specification.vendor" value="Oracle Corporation"/>
<property name="java.specification.version" value="21"/>
<property name="java.vendor" value="Debian"/>
<property name="java.vendor.url" value="https://tracker.debian.org/openjdk-21"/>
<property name="java.vendor.url.bug" value="https://bugs.debian.org/openjdk-21"/>
<property name="java.version" value="21.0.13.1"/>
<property name="java.version.date" value="2026-11-17"/>
<property name="java.vm.compressedOopsMode" value="Zero based"/>
<property name="java.vm.info" value="mixed mode, sharing"/>
<property name="java.vm.name" value="OpenJDK 64-Bit Server VM"/>
<property name="java.vm.specification.name" value="Java Virtual Machine Specification"/>
<property name="java.vm.specification.vendor" value="Oracle Corporation"/>
<property name="java.vm.specification.version" value="21"/>
<property name="java.vm.vendor" value="Debian"/>
<property name="java.vm.version" value="21.0.13.1+2-1-deb13u1-Debian"/>
<property name="jdk.debug" value="release"/>
<property name="junit.docs.version" value="1.11.4"/>
<property name="line.separator" value="&#10;"/>
<property name="native.encoding" value="UTF-8"/>
<property name="os.arch" value="amd64"/>
<property name="os.name" value="Linux"/>
<property name="os.version" value="6.18.64"/>
<property name="path.separator" value=":"/>
<property name="stderr.encoding" value="UTF-8"/>
<property name="stdout.encoding" value="UTF-8"/>
<property name="sun.arch.data.model" value="64"/>
<property name="sun.boot.library.path" value="/usr/lib/jvm/java-21-openjdk-amd64/lib"/>
<property name="sun.cpu.endian" value="little"/>
<property name="sun.io.unicode.encoding" value="UnicodeLittle"/>
<property name="sun.java.command" value="org.junit.platform.console.ConsoleLauncher execute --scan-class-path --disable-ansi-colors --fail-if-no-tests --reports-dir /workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z/junit"/>
<property name="sun.java.launcher" value="SUN_STANDARD"/>
<property name="sun.jnu.encoding" value="UTF-8"/>
<property name="sun.management.compiler" value="HotSpot 64-Bit Tiered Compilers"/>
<property name="user.dir" value="/workspace/scratch/372173f2626d/work/p4-icu/assessment"/>
<property name="user.home" value="/home/agent"/>
<property name="user.language" value="en"/>
<property name="user.name" value="agent"/>
<property name="user.timezone" value="America/Chicago"/>
</properties>
<system-out><![CDATA[
unique-id: [engine:junit-vintage]
display-name: JUnit Vintage
]]></system-out>
</testsuite>
```

### ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/run-metadata.json

```json
{
  "started_at": "2026-12-14T10:51:17.532039+00:00",
  "baseline_commit": "53c3b5e4be0d7d56231cc12577a6230a609b65ae",
  "dependencies": {
    "sqlite-jdbc-3.45.3.0.jar": {
      "url": "https://repo.maven.apache.org/maven2/org/xerial/sqlite-jdbc/3.45.3.0/sqlite-jdbc-3.45.3.0.jar",
      "sha256": "cd55db695548e9b1ba38070109f809052e9ed377256f6218b9e4cd4ee603ab55"
    },
    "slf4j-api-1.7.36.jar": {
      "url": "https://repo.maven.apache.org/maven2/org/slf4j/slf4j-api/1.7.36/slf4j-api-1.7.36.jar",
      "sha256": "d3ef575e3e4979678dc01bf1dcce51021493b4d11fb7f1be8ad982877c16a1c0"
    },
    "junit-platform-console-standalone-1.11.4.jar": {
      "url": "https://repo.maven.apache.org/maven2/org/junit/platform/junit-platform-console-standalone/1.11.4/junit-platform-console-standalone-1.11.4.jar",
      "sha256": "b016ef6b1c3454d6d7c2c88ce081dabf289699686af6622d6e4e2e1b54b4a2fc"
    }
  },
  "java_version": "openjdk version \"21.0.13.1\" 2026-11-17\nOpenJDK Runtime Environment (build 21.0.13.1+2-1-deb13u1-Debian)\nOpenJDK 64-Bit Server VM (build 21.0.13.1+2-1-deb13u1-Debian, mixed mode, sharing)\n",
  "platform": "linux",
  "python_version": "3.12.16 (main, Oct 26 2026, 14:08:45) [Clang 23.1.3 ]",
  "compile_command": [
    "/usr/bin/java",
    "com.sun.tools.javac.Main",
    "-source",
    "17",
    "-target",
    "17",
    "-encoding",
    "UTF-8",
    "-cp",
    "/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/sqlite-jdbc-3.45.3.0.jar:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/slf4j-api-1.7.36.jar:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/junit-platform-console-standalone-1.11.4.jar",
    "-d",
    "/workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z/classes",
    "/workspace/scratch/372173f2626d/work/p4-icu/baseline/src/main/java/edu/icu/Main.java",
    "/workspace/scratch/372173f2626d/work/p4-icu/baseline/src/main/java/edu/icu/SetupSampleData.java",
    "/workspace/scratch/372173f2626d/work/p4-icu/baseline/src/main/java/edu/icu/data/DatabaseManager.java",
    "/workspace/scratch/372173f2626d/work/p4-icu/baseline/src/main/java/edu/icu/model/Student.java",
    "/workspace/scratch/372173f2626d/work/p4-icu/baseline/src/main/java/edu/icu/model/Submission.java",
    "/workspace/scratch/372173f2626d/work/p4-icu/baseline/src/main/java/edu/icu/service/ImageMatchService.java",
    "/workspace/scratch/372173f2626d/work/p4-icu/baseline/src/main/java/edu/icu/service/ZipService.java",
    "/workspace/scratch/372173f2626d/work/p4-icu/assessment/src/test/java/edu/icu/P4AssessmentTest.java"
  ],
  "test_command": [
    "/usr/bin/java",
    "-Djava.awt.headless=true",
    "-Devidence.root=/workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z",
    "-cp",
    "/workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z/classes:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/sqlite-jdbc-3.45.3.0.jar:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/slf4j-api-1.7.36.jar:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/junit-platform-console-standalone-1.11.4.jar",
    "org.junit.platform.console.ConsoleLauncher",
    "execute",
    "--scan-class-path",
    "--disable-ansi-colors",
    "--fail-if-no-tests",
    "--reports-dir",
    "/workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z/junit"
  ],
  "source_verification": "All baseline Git blob hashes verified",
  "compile_exit_code": 0,
  "test_exit_code": 1,
  "ended_at": "2026-12-14T10:51:26.462798+00:00"
}
```

### ICU_P4_Code_and_Tests/assessment/latest-run.json

```json
{
  "directory": "evidence/runs/20261214T105117527678Z",
  "started_at": "2026-12-14T10:51:17.532039+00:00",
  "baseline_commit": "53c3b5e4be0d7d56231cc12577a6230a609b65ae",
  "dependencies": {
    "sqlite-jdbc-3.45.3.0.jar": {
      "url": "https://repo.maven.apache.org/maven2/org/xerial/sqlite-jdbc/3.45.3.0/sqlite-jdbc-3.45.3.0.jar",
      "sha256": "cd55db695548e9b1ba38070109f809052e9ed377256f6218b9e4cd4ee603ab55"
    },
    "slf4j-api-1.7.36.jar": {
      "url": "https://repo.maven.apache.org/maven2/org/slf4j/slf4j-api/1.7.36/slf4j-api-1.7.36.jar",
      "sha256": "d3ef575e3e4979678dc01bf1dcce51021493b4d11fb7f1be8ad982877c16a1c0"
    },
    "junit-platform-console-standalone-1.11.4.jar": {
      "url": "https://repo.maven.apache.org/maven2/org/junit/platform/junit-platform-console-standalone/1.11.4/junit-platform-console-standalone-1.11.4.jar",
      "sha256": "b016ef6b1c3454d6d7c2c88ce081dabf289699686af6622d6e4e2e1b54b4a2fc"
    }
  },
  "java_version": "openjdk version \"21.0.13.1\" 2026-11-17\nOpenJDK Runtime Environment (build 21.0.13.1+2-1-deb13u1-Debian)\nOpenJDK 64-Bit Server VM (build 21.0.13.1+2-1-deb13u1-Debian, mixed mode, sharing)\n",
  "platform": "linux",
  "python_version": "3.12.16 (main, Oct 26 2026, 14:08:45) [Clang 23.1.3 ]",
  "compile_command": [
    "/usr/bin/java",
    "com.sun.tools.javac.Main",
    "-source",
    "17",
    "-target",
    "17",
    "-encoding",
    "UTF-8",
    "-cp",
    "/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/sqlite-jdbc-3.45.3.0.jar:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/slf4j-api-1.7.36.jar:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/junit-platform-console-standalone-1.11.4.jar",
    "-d",
    "/workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z/classes",
    "/workspace/scratch/372173f2626d/work/p4-icu/baseline/src/main/java/edu/icu/Main.java",
    "/workspace/scratch/372173f2626d/work/p4-icu/baseline/src/main/java/edu/icu/SetupSampleData.java",
    "/workspace/scratch/372173f2626d/work/p4-icu/baseline/src/main/java/edu/icu/data/DatabaseManager.java",
    "/workspace/scratch/372173f2626d/work/p4-icu/baseline/src/main/java/edu/icu/model/Student.java",
    "/workspace/scratch/372173f2626d/work/p4-icu/baseline/src/main/java/edu/icu/model/Submission.java",
    "/workspace/scratch/372173f2626d/work/p4-icu/baseline/src/main/java/edu/icu/service/ImageMatchService.java",
    "/workspace/scratch/372173f2626d/work/p4-icu/baseline/src/main/java/edu/icu/service/ZipService.java",
    "/workspace/scratch/372173f2626d/work/p4-icu/assessment/src/test/java/edu/icu/P4AssessmentTest.java"
  ],
  "test_command": [
    "/usr/bin/java",
    "-Djava.awt.headless=true",
    "-Devidence.root=/workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z",
    "-cp",
    "/workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z/classes:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/sqlite-jdbc-3.45.3.0.jar:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/slf4j-api-1.7.36.jar:/workspace/scratch/372173f2626d/work/p4-icu/assessment/.deps/junit-platform-console-standalone-1.11.4.jar",
    "org.junit.platform.console.ConsoleLauncher",
    "execute",
    "--scan-class-path",
    "--disable-ansi-colors",
    "--fail-if-no-tests",
    "--reports-dir",
    "/workspace/scratch/372173f2626d/work/p4-icu/assessment/evidence/runs/20261214T105117527678Z/junit"
  ],
  "source_verification": "All baseline Git blob hashes verified",
  "compile_exit_code": 0,
  "test_exit_code": 1,
  "ended_at": "2026-12-14T10:51:26.462798+00:00"
}
```

### ICU_P4_Code_and_Tests/assessment/pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>edu.icu.group14</groupId>
  <artifactId>p4-baseline-assessment</artifactId>
  <version>1.0-SNAPSHOT</version>
  <properties>
    <maven.compiler.release>17</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <maven.build.timestamp.format>yyyyMMddHHmmssSSS</maven.build.timestamp.format>
  </properties>
  <dependencies>
    <dependency><groupId>org.xerial</groupId><artifactId>sqlite-jdbc</artifactId><version>3.45.3.0</version></dependency>
    <dependency><groupId>org.junit.jupiter</groupId><artifactId>junit-jupiter</artifactId><version>5.11.4</version><scope>test</scope></dependency>
  </dependencies>
  <build>
    <sourceDirectory>${project.basedir}/../baseline/src/main/java</sourceDirectory>
    <plugins>
      <plugin><groupId>org.apache.maven.plugins</groupId><artifactId>maven-compiler-plugin</artifactId><version>3.13.0</version></plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId><artifactId>maven-surefire-plugin</artifactId><version>3.5.2</version>
        <configuration>
          <useModulePath>false</useModulePath>
          <systemPropertyVariables><evidence.root>${project.basedir}/evidence/maven-${maven.build.timestamp}</evidence.root><java.awt.headless>true</java.awt.headless></systemPropertyVariables>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

### ICU_P4_Code_and_Tests/assessment/run_assessment.py

```python
#!/usr/bin/env python3
"""Run the unmodified ICU baseline using JUnit, with isolated, timestamped evidence.

Requires Python 3.9+ and Java 17/21 with the jdk.compiler module.
The first run downloads three pinned dependencies from Maven Central over HTTPS.
Returns nonzero when a test fails. Failed expectations are kept in the JUnit report.
"""
from pathlib import Path
from datetime import datetime, timezone
import hashlib, json, os, shutil, subprocess, sys, urllib.request

ROOT = Path(__file__).resolve().parent
DEPS = [
    ('sqlite-jdbc-3.45.3.0.jar', 'org/xerial/sqlite-jdbc/3.45.3.0/sqlite-jdbc-3.45.3.0.jar'),
    ('slf4j-api-1.7.36.jar', 'org/slf4j/slf4j-api/1.7.36/slf4j-api-1.7.36.jar'),
    ('junit-platform-console-standalone-1.11.4.jar', 'org/junit/platform/junit-platform-console-standalone/1.11.4/junit-platform-console-standalone-1.11.4.jar'),
]

def utcnow(): return datetime.now(timezone.utc).isoformat()
def sha256(path): return hashlib.sha256(path.read_bytes()).hexdigest()

def main():
    java = shutil.which('java')
    if not java: raise SystemExit('Java 17 or 21 is required.')
    baseline = ROOT.parent / 'baseline'
    manifest = json.loads((ROOT.parent / 'source_manifest.json').read_text())
    for item in manifest['files']:
        data = (baseline / item['path']).read_bytes()
        actual = hashlib.sha1(b'blob ' + str(len(data)).encode() + b'\0' + data).hexdigest()
        if actual != item['git_blob_sha']:
            raise SystemExit('Baseline changed: ' + item['path'])
    cache = ROOT / '.deps'
    cache.mkdir(exist_ok=True)
    lockpath = ROOT / 'dependency-lock.json'
    lock = json.loads(lockpath.read_text()) if lockpath.exists() else {}
    for name, suffix in DEPS:
        target = cache / name
        url = 'https://repo.maven.apache.org/maven2/' + suffix
        if not target.exists():
            print('Downloading', name, flush=True)
            with urllib.request.urlopen(url, timeout=90) as source:
                with target.open('wb') as out: shutil.copyfileobj(source, out)
        digest = sha256(target)
        if name in lock and lock[name]['sha256'] != digest:
            raise SystemExit('Dependency checksum mismatch: ' + name)
        lock[name] = {'url': url, 'sha256': digest}
    lockpath.write_text(json.dumps(lock, indent=2) + '\n')
    if '--download-only' in sys.argv:
        print('Dependencies ready.')
        return 0
    run = ROOT / 'evidence' / 'runs' / datetime.now(timezone.utc).strftime('%Y%m%dT%H%M%S%fZ')
    run.mkdir(parents=True)
    classes = run / 'classes'
    classes.mkdir()
    sources = sorted((baseline / 'src/main/java').rglob('*.java')) + sorted((ROOT / 'src/test/java').rglob('*.java'))
    cp = os.pathsep.join(str(cache / name) for name, _ in DEPS)
    compile_cmd = [java, 'com.sun.tools.javac.Main', '-source', '17', '-target', '17', '-encoding', 'UTF-8', '-cp', cp, '-d', str(classes)] + [str(p) for p in sources]
    execute_cmd = [java, '-Djava.awt.headless=true', '-Devidence.root=' + str(run), '-cp', str(classes) + os.pathsep + cp,
                   'org.junit.platform.console.ConsoleLauncher', 'execute', '--scan-class-path', '--disable-ansi-colors',
                   '--fail-if-no-tests', '--reports-dir', str(run / 'junit')]
    meta = {'started_at': utcnow(), 'baseline_commit': manifest['commit_sha'], 'dependencies': lock,
            'java_version': subprocess.run([java, '-version'], capture_output=True, text=True).stderr,
            'platform': sys.platform, 'python_version': sys.version, 'compile_command': compile_cmd,
            'test_command': execute_cmd, 'source_verification': 'All baseline Git blob hashes verified'}
    with (run / 'compile.log').open('w') as out:
        compiled = subprocess.run(compile_cmd, stdout=out, stderr=subprocess.STDOUT)
    meta['compile_exit_code'] = compiled.returncode
    if compiled.returncode:
        print((run / 'compile.log').read_text())
        code = compiled.returncode
    else:
        with (run / 'execution.log').open('w') as out:
            executed = subprocess.run(execute_cmd, stdout=out, stderr=subprocess.STDOUT)
        code = executed.returncode
        print((run / 'execution.log').read_text())
    meta['test_exit_code'] = code if not compiled.returncode else None
    meta['ended_at'] = utcnow()
    (run / 'run-metadata.json').write_text(json.dumps(meta, indent=2) + '\n')
    (ROOT / 'latest-run.json').write_text(json.dumps({'directory': str(run.relative_to(ROOT)), **meta}, indent=2) + '\n')
    print('Evidence:', run)
    return code

if __name__ == '__main__':
    raise SystemExit(main())
```

### ICU_P4_Code_and_Tests/assessment/run_cli.py

```python
#!/usr/bin/env python3
"""Launch the original CLI in a disposable local sandbox after run_assessment.py.
--seed inserts the official sample roster as a test fixture, bypassing B01 for
isolated reproduction of lookup, intake, and export defects. It is not a bug fix.
"""
from pathlib import Path
from datetime import datetime, timezone
import argparse, csv, io, json, os, shutil, sqlite3, subprocess, zipfile

root = Path(__file__).resolve().parent
parser = argparse.ArgumentParser(description=__doc__)
parser.add_argument('--seed', action='store_true')
args = parser.parse_args()
latest = json.loads((root / 'latest-run.json').read_text())
run = root / latest['directory']
if latest['compile_exit_code'] != 0: raise SystemExit('Run run_assessment.py successfully through compilation first.')
session = root / 'manual-sessions' / datetime.now(timezone.utc).strftime('%Y%m%dT%H%M%S%fZ')
session.mkdir(parents=True)
shutil.copy2(run / 'fixtures/sample_usb/roster.zip', session / 'roster.zip')
shutil.copytree(run / 'fixtures/sample_captures', session / 'captures')
if args.seed:
    fixture = session / 'reference'
    with zipfile.ZipFile(session / 'roster.zip') as archive:
        archive.extractall(fixture)
    with sqlite3.connect(session / 'icu.db') as db:
        db.execute('CREATE TABLE students(student_id TEXT PRIMARY KEY,first_name TEXT NOT NULL,last_name TEXT NOT NULL,email TEXT NOT NULL,section TEXT NOT NULL,ref_image_path TEXT)')
        for row in csv.DictReader(io.StringIO((fixture / 'roster.csv').read_text())):
            db.execute('INSERT INTO students VALUES(?,?,?,?,?,?)', tuple(row[k] for k in ['student_id','first_name','last_name','email','section']) + (str(fixture / 'photos' / (row['student_id']+'.jpg')),))
    print('TEST FIXTURE: inserted 12 sample students; the broken importer was bypassed.')
cp = os.pathsep.join([str(run / 'classes')] + [str(root / '.deps' / name) for name in latest['dependencies']])
print('Original baseline CLI. Sandbox:', session)
print('Roster path: roster.zip. Capture examples: captures/1002_bob_match.jpg and captures/bob_imposter.jpg')
raise SystemExit(subprocess.run([shutil.which('java'), '-Djava.awt.headless=true', '-cp', cp, 'edu.icu.Main'], cwd=session).returncode)
```

### ICU_P4_Code_and_Tests/assessment/src/test/java/edu/icu/P4AssessmentTest.java

```java
package edu.icu;

import edu.icu.data.DatabaseManager;
import edu.icu.model.Student;
import edu.icu.model.Submission;
import edu.icu.service.ImageMatchService;
import edu.icu.service.ZipService;
import org.junit.jupiter.api.*;
import org.junit.jupiter.api.io.TempDir;

import java.io.*;
import java.nio.charset.StandardCharsets;
import java.nio.file.*;
import java.time.LocalDateTime;
import java.util.*;
import java.util.concurrent.TimeUnit;
import java.util.zip.*;

import static org.junit.jupiter.api.Assertions.*;

/** Tests assert intended behavior. Failures are retained as evidence of baseline defects. */
@TestMethodOrder(MethodOrderer.MethodName.class)
class P4AssessmentTest {
    @TempDir Path work;
    String caseId;
    DatabaseManager db;
    ZipService zip;
    final ImageMatchService matcher = new ImageMatchService();
    static Path evidence;
    static Path canonical;
    static String classpath;

    @BeforeAll static void prepare() throws Exception {
        evidence = Paths.get(System.getProperty("evidence.root")).toAbsolutePath();
        Files.createDirectories(evidence);
        canonical = evidence.resolve("fixtures");
        Files.createDirectories(canonical);
        classpath = System.getProperty("surefire.test.class.path", System.getProperty("java.class.path"));
        Process p = new ProcessBuilder(javaCommand(), "-Djava.awt.headless=true", "-cp", classpath,
                "edu.icu.SetupSampleData").directory(canonical.toFile()).redirectErrorStream(true)
                .redirectOutput(canonical.resolve("setup-console.txt").toFile()).start();
        assertTrue(p.waitFor(30, TimeUnit.SECONDS), "Sample generator timed out");
        assertEquals(0, p.exitValue(), "Sample generator must complete before assessment");
    }

    @BeforeEach void start(TestInfo info) throws Exception {
        caseId = "TC-" + info.getTestMethod().orElseThrow().getName().substring(2, 4);
        note("Case " + caseId + " started " + LocalDateTime.now());
        Files.copy(canonical.resolve("sample_usb/roster.zip"), work.resolve("roster.zip"));
        copyTree(canonical.resolve("sample_captures"), work.resolve("sample_captures"));
        db = new DatabaseManager(work.resolve("icu.db").toString());
        zip = new ZipService(db, work.resolve("icu_data").toString());
    }

    @AfterEach void keepEvidence() throws Exception {
        Path saved = evidence.resolve(caseId);
        if (Files.exists(saved)) throw new IllegalStateException("Use a fresh evidence directory for each run: " + saved);
        copyTree(work, saved);
    }

    static String javaCommand() { return Paths.get(System.getProperty("java.home"), "bin", "java").toString(); }
    static void copyTree(Path from, Path to) throws IOException {
        try (var paths = Files.walk(from)) {
            for (Path p : paths.toList()) {
                Path out = to.resolve(from.relativize(p));
                if (Files.isDirectory(p)) Files.createDirectories(out);
                else { Files.createDirectories(out.getParent()); Files.copy(p, out, StandardCopyOption.REPLACE_EXISTING); }
            }
        }
    }
    void note(String s) throws IOException {
        Files.writeString(work.resolve("observations.txt"), s + System.lineSeparator(),
                StandardCharsets.UTF_8, StandardOpenOption.CREATE, StandardOpenOption.APPEND);
    }
    int importOrBlock() throws Exception {
        try { return zip.importRosterZip(work.resolve("roster.zip").toString()); }
        catch (FileNotFoundException e) {
            note("BLOCKED by B01. Existing ZIP cannot be imported: " + e.getMessage());
            Assumptions.abort("BLOCKED by B01: importer rejects an existing ZIP before parsing");
            return -1;
        }
    }
    // Fixture insertion bypasses the broken importer solely to test other components in isolation.
    void seed() throws Exception {
        Path fixture = work.resolve("fixture");
        try (ZipInputStream in = new ZipInputStream(Files.newInputStream(work.resolve("roster.zip")))) {
            for (ZipEntry e; (e = in.getNextEntry()) != null;) {
                Path out = fixture.resolve(e.getName());
                Files.createDirectories(out.getParent());
                Files.copy(in, out);
            }
        }
        List<String> lines = Files.readAllLines(fixture.resolve("roster.csv"));
        for (String line : lines.subList(1, lines.size())) {
            String[] c = line.split(",", -1);
            db.upsertStudent(new Student(c[0], c[1], c[2], c[3], c[4],
                    fixture.resolve("photos/" + c[0] + ".jpg").toString()));
        }
        note("Seeded 12 official sample records using test fixture insertion; importer was not exercised here.");
    }
    List<String> ids(List<Student> rows) { return rows.stream().map(Student::getStudentId).toList(); }
    List<Student> lookup(String query) throws Exception {
        List<Student> rows = db.findStudentsByIdentifier(query);
        note("Query " + Objects.toString(query, "<null>") + " -> " + rows);
        return rows;
    }
    String cli(String input) throws Exception {
        Files.writeString(work.resolve("cli-input.txt"), input);
        Process p = new ProcessBuilder(javaCommand(), "-Djava.awt.headless=true", "-cp", classpath,
                "edu.icu.Main").directory(work.toFile()).redirectErrorStream(true)
                .redirectOutput(work.resolve("cli-console.txt").toFile()).start();
        try (OutputStream out = p.getOutputStream()) { out.write(input.getBytes(StandardCharsets.UTF_8)); }
        boolean exited = p.waitFor(20, TimeUnit.SECONDS);
        if (!exited) p.destroyForcibly();
        assertTrue(exited, "CLI should finish within 20 seconds");
        String output = Files.readString(work.resolve("cli-console.txt"));
        note("CLI exit=" + p.exitValue() + "; submissions=" + db.getAllSubmissions());
        assertEquals(0, p.exitValue(), "CLI crash; see cli-console.txt: " + output);
        return output;
    }
    Map<String, byte[]> exported() throws Exception {
        Path out = Paths.get(zip.exportOcsPackage(work.resolve("exports").toString()));
        Map<String, byte[]> entries = new TreeMap<>();
        try (ZipInputStream in = new ZipInputStream(Files.newInputStream(out))) {
            for (ZipEntry e; (e = in.getNextEntry()) != null;) entries.put(e.getName(), in.readAllBytes());
        }
        note("Export entries=" + entries.keySet());
        note("CSV=" + new String(entries.get("ocs_flagged_report.csv"), StandardCharsets.UTF_8));
        return entries;
    }
    String csv(Map<String, byte[]> entries) { return new String(entries.get("ocs_flagged_report.csv"), StandardCharsets.UTF_8); }
    String capture(String name) { return work.resolve("sample_captures/" + name).toString(); }

    @Test @DisplayName("TC-01 Existing roster ZIP imports all 12 students") void tc01_validRoster() throws Exception {
        note("Existing ZIP=" + Files.exists(work.resolve("roster.zip")));
        assertEquals(12, zip.importRosterZip(work.resolve("roster.zip").toString()));
    }
    @Test @DisplayName("TC-02 First roster data row is retained") void tc02_firstRow() throws Exception {
        importOrBlock(); assertEquals(List.of("1001"), ids(lookup("1001")));
    }
    @Test @DisplayName("TC-03 Imported section is preserved") void tc03_section() throws Exception {
        importOrBlock(); Student s = lookup("1002").get(0); note("Section=" + s.getSection()); assertEquals("CS101-B", s.getSection());
    }
    @Test @DisplayName("TC-04 Imported reference photo matches roster photo") void tc04_referencePhoto() throws Exception {
        importOrBlock(); Student s = lookup("1002").get(0);
        assertArrayEquals(Files.readAllBytes(Paths.get(capture("1002_bob_match.jpg"))), Files.readAllBytes(Paths.get(s.getRefImagePath())));
    }
    @Test @DisplayName("TC-05 Missing roster ZIP produces a file error") void tc05_missingZip() throws Exception {
        var ex = assertThrows(FileNotFoundException.class, () -> zip.importRosterZip(work.resolve("missing.zip").toString()));
        note(ex.toString()); assertTrue(ex.getMessage().contains("missing.zip"));
    }
    @Test @DisplayName("TC-06 Archive without roster CSV reports missing CSV") void tc06_missingCsv() throws Exception {
        importOrBlock();
        Path p = work.resolve("no-roster.zip");
        try (ZipOutputStream out = new ZipOutputStream(Files.newOutputStream(p))) { out.putNextEntry(new ZipEntry("readme.txt")); out.write(1); }
        var ex = assertThrows(IOException.class, () -> zip.importRosterZip(p.toString()));
        note(ex.toString()); assertTrue(ex.getMessage().contains("roster.csv"));
    }
    @Test @DisplayName("TC-07 ZIP traversal is rejected before writing outside storage") void tc07_zipTraversal() throws Exception {
        importOrBlock();
        Path p = work.resolve("unsafe.zip");
        try (ZipOutputStream out = new ZipOutputStream(Files.newOutputStream(p))) { out.putNextEntry(new ZipEntry("../outside.txt")); out.write(1); }
        var ex = assertThrows(IOException.class, () -> zip.importRosterZip(p.toString()));
        note(ex.toString()); assertTrue(ex.getMessage().contains("Unsafe ZIP")); assertFalse(Files.exists(work.resolve("outside.txt")));
    }
    @Test @DisplayName("TC-08 Student ID lookup") void tc08_id() throws Exception { seed(); assertEquals(List.of("1002"), ids(lookup("1002"))); }
    @Test @DisplayName("TC-09 Unique first name lookup") void tc09_firstName() throws Exception { seed(); assertEquals(List.of("1003"), ids(lookup("CHARLIE"))); }
    @Test @DisplayName("TC-10 Unique last name lookup") void tc10_lastName() throws Exception { seed(); assertEquals(List.of("1003"), ids(lookup("Brown"))); }
    @Test @DisplayName("TC-11 Email lookup ignores case") void tc11_email() throws Exception { seed(); assertEquals(List.of("1002"), ids(lookup("BOB.SMITH@UNIVERSITY.EDU"))); }
    @Test @DisplayName("TC-12 Shared first name returns every candidate") void tc12_sharedFirst() throws Exception { seed(); assertEquals(Set.of("1001", "1012"), new HashSet<>(ids(lookup("Alice")))); }
    @Test @DisplayName("TC-13 Shared last name returns every candidate") void tc13_sharedLast() throws Exception { seed(); assertEquals(Set.of("1001", "1002"), new HashSet<>(ids(lookup("Smith")))); }
    @Test @DisplayName("TC-14 Last name lookup ignores case, pending EARS policy") void tc14_lastNameCase() throws Exception { seed(); assertEquals(List.of("1003"), ids(lookup("bRoWn"))); }
    @Test @DisplayName("TC-15 Unknown identifier returns no candidate") void tc15_unknown() throws Exception { seed(); assertTrue(lookup("NO-SUCH-STUDENT").isEmpty(), "Unknown query must not create a Default Student"); }
    @Test @DisplayName("TC-16 Blank identifier returns no candidate") void tc16_blank() throws Exception { seed(); assertTrue(lookup("  ").isEmpty()); }
    @Test @DisplayName("TC-17 Null identifier returns no candidate") void tc17_null() throws Exception { seed(); assertTrue(lookup(null).isEmpty()); }
    @Test @DisplayName("TC-18 Identifier whitespace is trimmed") void tc18_trim() throws Exception { seed(); assertEquals(List.of("1002"), ids(lookup("  1002  "))); }
    @Test @DisplayName("TC-19 Identical files score 1.0") void tc19_identical() throws Exception { Path p=Paths.get(capture("1002_bob_match.jpg")); double s=matcher.computeSimilarityScore(p.toString(),p.toString()); note("Score="+s); assertEquals(1.0,s); }
    @Test @DisplayName("TC-20 Different byte fixtures score 0.0") void tc20_distinct() throws Exception { Path a=work.resolve("a.bin"),b=work.resolve("b.bin"); Files.write(a,new byte[]{0,0,0,0}); Files.write(b,new byte[]{1,1,1,1}); double s=matcher.computeSimilarityScore(a.toString(),b.toString()); note("Score="+s); assertEquals(0.0,s); }
    @Test @DisplayName("TC-21 Missing reference or live file scores 0.0") void tc21_missingImages() throws Exception { String valid=capture("1002_bob_match.jpg"),missing=work.resolve("missing.jpg").toString(); assertEquals(0.0,matcher.computeSimilarityScore(missing,valid)); assertEquals(0.0,matcher.computeSimilarityScore(valid,missing)); note("Both missing-file directions score 0.0"); }
    @Test @DisplayName("TC-22 Skipped or null capture scores 0.0") void tc22_skippedCapture() throws Exception { String p=capture("1002_bob_match.jpg"); assertEquals(0.0,matcher.computeSimilarityScore(p,"")); assertEquals(0.0,matcher.computeSimilarityScore(p,null)); assertEquals(0.0,matcher.computeSimilarityScore(null,p)); note("Skipped/null captures score 0.0"); }
    @Test @DisplayName("TC-23 Empty file scores 0.0") void tc23_emptyFile() throws Exception { Path p=Files.createFile(work.resolve("empty.jpg")); assertEquals(0.0,matcher.computeSimilarityScore(p.toString(),p.toString())); note("Empty identical files score 0.0"); }
    @Test @DisplayName("TC-24 Score at threshold passes, pending EARS boundary policy") void tc24_threshold() throws Exception { note("isMatchPassed(0.75)="+matcher.isMatchPassed(0.75)); assertTrue(matcher.isMatchPassed(0.75), "Expected inclusive >= 0.75; confirm against approved EARS"); }
    @Test @DisplayName("TC-25 Score below threshold is flagged") void tc25_belowThreshold() throws Exception { note("isMatchPassed(0.74)="+matcher.isMatchPassed(0.74)); assertFalse(matcher.isMatchPassed(0.74)); }
    @Test @DisplayName("TC-26 Score above threshold passes") void tc26_aboveThreshold() throws Exception { note("isMatchPassed(0.76)="+matcher.isMatchPassed(0.76)); assertTrue(matcher.isMatchPassed(0.76)); }
    @Test @DisplayName("TC-27 Three matching bytes out of four score 0.75") void tc27_scoreFraction() throws Exception { Path a=work.resolve("a.bin"),b=work.resolve("b.bin"); Files.write(a,new byte[]{0,0,0,0}); Files.write(b,new byte[]{0,0,0,1}); double s=matcher.computeSimilarityScore(a.toString(),b.toString()); note("Score="+s); assertEquals(0.75,s); }
    @Test @DisplayName("TC-28 Audit fields persist after database reopen") void tc28_logRoundTrip() throws Exception {
        seed(); LocalDateTime before=LocalDateTime.now(); String live=capture("bob_imposter.jpg");
        int id=db.logSubmission("1002","ACCEPTED_WITH_OVERRIDE",0.2,"Verified physical ID",live);
        Submission s=new DatabaseManager(work.resolve("icu.db").toString()).getAllSubmissions().get(0); note(s.toString());
        assertAll(()->assertEquals(id,s.getId()),()->assertEquals("1002",s.getStudentId()),()->assertEquals("ACCEPTED_WITH_OVERRIDE",s.getStatus()),()->assertEquals(0.2,s.getMatchScore()),()->assertEquals("Verified physical ID",s.getOverrideReason()),()->assertEquals(live,s.getLiveImagePath()),()->assertFalse(LocalDateTime.parse(s.getTimestamp()).isBefore(before)));
    }
    @Test @DisplayName("TC-29 Audit log ordering follows submission IDs") void tc29_logOrder() throws Exception { seed(); int a=db.logSubmission("1001","FLAGGED",0.1,"A",null),b=db.logSubmission("1002","FLAGGED",0.2,"B",null); List<Submission>s=db.getAllSubmissions();note(s.toString());assertEquals(List.of(a,b),s.stream().map(Submission::getId).toList()); }
    @Test @DisplayName("TC-30 Export query selects flagged and override records") void tc30_exportFilter() throws Exception { seed();db.logSubmission("1001","ACCEPTED",1,null,null);int b=db.logSubmission("1002","FLAGGED",0.1,"B",null),c=db.logSubmission("1003","ACCEPTED_WITH_OVERRIDE",0.2,"C",null);List<Submission>s=db.getFlaggedOrOverriddenSubmissions();note(s.toString());assertEquals(List.of(b,c),s.stream().map(Submission::getId).toList()); }
    @Test @DisplayName("TC-31 CLI identical capture accepts and saves submission") void tc31_cliAccepted() throws Exception { seed();String out=cli("2\n1002\n"+capture("1002_bob_match.jpg")+"\n3\n5\n");assertTrue(out.contains("VERIFICATION PASSED"));assertEquals("ACCEPTED",db.getAllSubmissions().get(0).getStatus()); }
    @Test @DisplayName("TC-32 CLI mismatch with declined override is flagged") void tc32_cliFlagged() throws Exception { seed();String out=cli("2\n1002\n"+capture("bob_imposter.jpg")+"\nn\n5\n");assertTrue(out.contains("SUBMISSION FLAGGED"));assertEquals("FLAGGED",db.getAllSubmissions().get(0).getStatus()); }
    @Test @DisplayName("TC-33 CLI override stores a supplied reason") void tc33_cliOverride() throws Exception { seed();cli("2\n1002\n"+capture("bob_imposter.jpg")+"\ny\nVerified physical ID\n5\n");Submission s=db.getAllSubmissions().get(0);assertEquals("ACCEPTED_WITH_OVERRIDE",s.getStatus());assertEquals("Verified physical ID",s.getOverrideReason()); }
    @Test @DisplayName("TC-34 CLI rejects a blank mandatory override reason") void tc34_blankOverride() throws Exception { seed();cli("2\n1002\n"+capture("bob_imposter.jpg")+"\ny\n   \nVerified physical ID\n5\n");assertFalse(db.getAllSubmissions().stream().anyMatch(s->s.getStatus().equals("ACCEPTED_WITH_OVERRIDE")&&(s.getOverrideReason()==null||s.getOverrideReason().isBlank())),"Blank justification must not authorize an override"); }
    @Test @DisplayName("TC-35 CLI retry accepts a corrected capture path") void tc35_retry() throws Exception { seed();String out=cli("2\n1002\nmissing.jpg\ny\n"+capture("1002_bob_match.jpg")+"\n5\n");assertFalse(out.contains("Retry unavailable"),"The offered retry must accept a corrected path");assertEquals(1,db.getAllSubmissions().size()); }
    @Test @DisplayName("TC-36 CLI unknown lookup does not log a fictitious student") void tc36_cliUnknown() throws Exception { seed();String out=cli("2\nNO-SUCH-STUDENT\n\nn\n5\n");assertTrue(out.contains("NO MATCH"),"Unknown identifier must use the no-match branch");assertTrue(db.getAllSubmissions().isEmpty()); }
    @Test @DisplayName("TC-37 CLI shared name displays candidate selection") void tc37_cliDisambiguation() throws Exception { seed();String out=cli("2\nSmith\n2\n"+capture("1002_bob_match.jpg")+"\nn\n5\n");assertTrue(out.contains("Please disambiguate"),"All Smith candidates must be shown before selecting a capture");assertEquals("1002",db.getAllSubmissions().get(0).getStudentId()); }
    @Test @DisplayName("TC-38 CLI invalid menu input returns to menu") void tc38_menu() throws Exception { String out=cli("x\n5\n");assertTrue(out.contains("Invalid option"));assertTrue(out.contains("Shutting down")); }
    @Test @DisplayName("TC-39 Single flagged record is exported") void tc39_singleExport() throws Exception { seed();int id=db.logSubmission("1002","FLAGGED",0.1,"Operator declined override",capture("bob_imposter.jpg"));String csv=csv(exported());assertTrue(csv.contains(id+",1002,FLAGGED,"));assertEquals(2,csv.lines().count()); }
    @Test @DisplayName("TC-40 Every flagged and override record is exported") void tc40_completeExport() throws Exception { seed();int a=db.logSubmission("1001","FLAGGED",0.1,"A",capture("unknown_imposter.jpg"));int b=db.logSubmission("1002","ACCEPTED_WITH_OVERRIDE",0.2,"B",capture("bob_imposter.jpg"));String csv=csv(exported());assertAll(()->assertTrue(csv.contains(a+",1001,FLAGGED,"),"First flagged row missing"),()->assertTrue(csv.contains(b+",1002,ACCEPTED_WITH_OVERRIDE,")),()->assertEquals(3,csv.lines().count())); }
    @Test @DisplayName("TC-41 Override justification is included in OCS report") void tc41_exportReason() throws Exception { seed();db.logSubmission("1002","ACCEPTED_WITH_OVERRIDE",0.2,"Verified physical ID",capture("bob_imposter.jpg"));assertTrue(csv(exported()).contains("Verified physical ID"),"Export must preserve the recorded override reason"); }
    @Test @DisplayName("TC-42 OCS archive includes reference and live evidence images") void tc42_exportImages() throws Exception { seed();db.logSubmission("1002","FLAGGED",0.2,"Review",capture("bob_imposter.jpg"));Map<String,byte[]> entries=exported();byte[] ref=Files.readAllBytes(work.resolve("fixture/photos/1002.jpg")),live=Files.readAllBytes(Paths.get(capture("bob_imposter.jpg")));assertAll(()->assertTrue(entries.values().stream().anyMatch(v->Arrays.equals(v,ref)),"Reference image missing"),()->assertTrue(entries.values().stream().anyMatch(v->Arrays.equals(v,live)),"Live image missing")); }
    @Test @DisplayName("TC-43 Clean accepted submissions are excluded from OCS report") void tc43_acceptedExcluded() throws Exception { seed();db.logSubmission("1001","ACCEPTED",1,null,capture("1001_alice_match.jpg"));String csv=csv(exported());assertFalse(csv.contains(",1001,"));assertEquals(1,csv.lines().count()); }
    @Test @DisplayName("TC-44 Empty OCS export contains only the CSV header") void tc44_emptyExport() throws Exception {String csv=csv(exported());assertEquals("log_id,student_id,status,match_score,override_reason,timestamp\n",csv);}
}
```

### ICU_P4_Code_and_Tests/assessment/test_cases.json

```json
[
  {
    "id": "TC-01",
    "workflows": [
      "F1"
    ],
    "title": "Import the existing 12-student ZIP",
    "description": "Import the existing 12-student ZIP.",
    "inputs": "roster.zip generated by SetupSampleData",
    "expected": "12 records import successfully.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program.",
    "steps": "Call importRosterZip with the existing ZIP. Check returned count is 12.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B01"
    ],
    "basis": "P2 EARS 2.2. Direct import requirement. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Direct import requirement",
    "approved_requirement_ids": [
      "R1",
      "R33"
    ],
    "ears_clauses": [
      "2.2"
    ],
    "trace_kind": "Direct import requirement"
  },
  {
    "id": "TC-02",
    "workflows": [
      "F1"
    ],
    "title": "Retain the first data row",
    "description": "Retain the first data row.",
    "inputs": "First CSV data row is Alice Smith, ID 1001",
    "expected": "Lookup of 1001 returns Alice after import.",
    "dependencies": "Blocked by B01 until a valid ZIP can reach the parser. These are JUnit-aborted, not passing tests.",
    "initialization": "Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program.",
    "steps": "Import the ZIP. Look up 1001. Check the returned student ID.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B02"
    ],
    "basis": "P2 EARS 2.2. Direct import requirement. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Direct import requirement",
    "approved_requirement_ids": [
      "R1"
    ],
    "ears_clauses": [
      "2.2"
    ],
    "trace_kind": "Direct import requirement"
  },
  {
    "id": "TC-03",
    "workflows": [
      "F1"
    ],
    "title": "Preserve imported sections",
    "description": "Preserve imported sections.",
    "inputs": "Bob Smith, ID 1002, section CS101-B",
    "expected": "Bob retains section CS101-B.",
    "dependencies": "Blocked by B01 until a valid ZIP can reach the parser. These are JUnit-aborted, not passing tests.",
    "initialization": "Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program.",
    "steps": "Import the ZIP. Look up 1002. Compare section with the input CSV.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B03"
    ],
    "basis": "P2 EARS 2.2. Direct import requirement. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Direct import requirement",
    "approved_requirement_ids": [
      "R1"
    ],
    "ears_clauses": [
      "2.2"
    ],
    "trace_kind": "Direct import requirement"
  },
  {
    "id": "TC-04",
    "workflows": [
      "F1"
    ],
    "title": "Associate the imported reference photo",
    "description": "Associate the imported reference photo.",
    "inputs": "photos/1002.jpg in the ZIP and 1002_bob_match.jpg",
    "expected": "The stored reference path points to the expected photo bytes.",
    "dependencies": "Blocked by B01 until a valid ZIP can reach the parser. These are JUnit-aborted, not passing tests.",
    "initialization": "Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program.",
    "steps": "Import the ZIP. Find 1002. Read the reference file and compare bytes with the sample capture.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B01"
    ],
    "basis": "P2 EARS 2.5. Direct photo mapping requirement. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Direct photo mapping requirement",
    "approved_requirement_ids": [
      "R2",
      "R33"
    ],
    "ears_clauses": [
      "2.5"
    ],
    "trace_kind": "Direct photo mapping requirement"
  },
  {
    "id": "TC-05",
    "workflows": [
      "F1"
    ],
    "title": "Report a missing ZIP",
    "description": "Report a missing ZIP.",
    "inputs": "A nonexistent path named missing.zip",
    "expected": "FileNotFoundException identifies the missing path.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program.",
    "steps": "Call importRosterZip for missing.zip. Inspect exception type and message.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 2.2. Derived file-error handling; prototype API contract. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Derived file-error handling; prototype API contract",
    "approved_requirement_ids": [
      "R1"
    ],
    "ears_clauses": [
      "2.2"
    ],
    "trace_kind": "Derived file-error handling; prototype API contract"
  },
  {
    "id": "TC-06",
    "workflows": [
      "F1"
    ],
    "title": "Reject a ZIP without roster.csv",
    "description": "Reject a ZIP without roster.csv.",
    "inputs": "Archive containing only readme.txt",
    "expected": "IOException explicitly identifies missing roster.csv.",
    "dependencies": "Blocked by B01 until a valid ZIP can reach the parser. These are JUnit-aborted, not passing tests.",
    "initialization": "Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program.",
    "steps": "Verify normal import can run. Create a ZIP without the CSV. Import and inspect the error.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B01"
    ],
    "basis": "P2 EARS 2.2. Derived malformed-input check; no exact archive clause. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Derived malformed-input check; no exact archive clause",
    "approved_requirement_ids": [
      "R1"
    ],
    "ears_clauses": [
      "2.2"
    ],
    "trace_kind": "Derived malformed-input check; no exact archive clause"
  },
  {
    "id": "TC-07",
    "workflows": [
      "F1"
    ],
    "title": "Reject a ZIP entry outside storage",
    "description": "Reject a ZIP entry outside storage.",
    "inputs": "Archive entry ../outside.txt",
    "expected": "Unsafe entry is rejected and outside.txt is not created.",
    "dependencies": "Blocked by B01 until a valid ZIP can reach the parser. These are JUnit-aborted, not passing tests.",
    "initialization": "Fresh temporary SQLite database and files for each test. Generate roster.zip with the original SetupSampleData program.",
    "steps": "Verify normal import can run. Import the crafted archive. Check error and storage boundary.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B01"
    ],
    "basis": "Security robustness check; no exact EARS archive-path clause. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Security robustness check; no exact EARS archive-path clause",
    "approved_requirement_ids": [],
    "ears_clauses": [],
    "trace_kind": "Security robustness check; no exact EARS archive-path clause"
  },
  {
    "id": "TC-08",
    "workflows": [
      "F2"
    ],
    "title": "Look up student ID",
    "description": "Look up student ID.",
    "inputs": "1002",
    "expected": "Only Bob Smith, ID 1002, is returned.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Call lookup with 1002. Compare returned IDs.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 7.1. Direct ID lookup requirement. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Direct ID lookup requirement",
    "approved_requirement_ids": [
      "R31"
    ],
    "ears_clauses": [
      "7.1"
    ],
    "trace_kind": "Direct ID lookup requirement"
  },
  {
    "id": "TC-09",
    "workflows": [
      "F2"
    ],
    "title": "Look up a unique first name",
    "description": "Look up a unique first name.",
    "inputs": "CHARLIE",
    "expected": "Only Charlie Brown, ID 1003, is returned.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Call lookup with CHARLIE. Compare returned IDs.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 7.1, 5.5. Name lookup; case normalization inferred for lookup. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Name lookup; case normalization inferred for lookup",
    "approved_requirement_ids": [
      "R31",
      "R14"
    ],
    "ears_clauses": [
      "7.1",
      "5.5"
    ],
    "trace_kind": "Name lookup; case normalization inferred for lookup"
  },
  {
    "id": "TC-10",
    "workflows": [
      "F2"
    ],
    "title": "Look up a unique last name",
    "description": "Look up a unique last name.",
    "inputs": "Brown",
    "expected": "Only Charlie Brown, ID 1003, is returned.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Call lookup with Brown. Compare returned IDs.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 7.1. Direct name lookup requirement. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Direct name lookup requirement",
    "approved_requirement_ids": [
      "R31"
    ],
    "ears_clauses": [
      "7.1"
    ],
    "trace_kind": "Direct name lookup requirement"
  },
  {
    "id": "TC-11",
    "workflows": [
      "F2"
    ],
    "title": "Look up an email",
    "description": "Look up an email.",
    "inputs": "BOB.SMITH@UNIVERSITY.EDU",
    "expected": "Only Bob Smith, ID 1002, is returned.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Call lookup with the uppercase email. Compare returned IDs.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "Prototype README email-lookup contract; email not enumerated in P2 7.1. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Prototype README email-lookup contract; email not enumerated in P2 7.1",
    "approved_requirement_ids": [],
    "ears_clauses": [],
    "trace_kind": "Prototype README email-lookup contract; email not enumerated in P2 7.1"
  },
  {
    "id": "TC-12",
    "workflows": [
      "F2"
    ],
    "title": "Return all shared first-name candidates",
    "description": "Return all shared first-name candidates.",
    "inputs": "Alice",
    "expected": "IDs 1001 and 1012 are both returned.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Call lookup with Alice. Compare the full candidate ID set.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B04"
    ],
    "basis": "P2 EARS 7.2. Direct multi-candidate requirement. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Direct multi-candidate requirement",
    "approved_requirement_ids": [
      "R31"
    ],
    "ears_clauses": [
      "7.2"
    ],
    "trace_kind": "Direct multi-candidate requirement"
  },
  {
    "id": "TC-13",
    "workflows": [
      "F2"
    ],
    "title": "Return all shared last-name candidates",
    "description": "Return all shared last-name candidates.",
    "inputs": "Smith",
    "expected": "IDs 1001 and 1002 are both returned.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Call lookup with Smith. Compare the full candidate ID set.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B04"
    ],
    "basis": "P2 EARS 7.2. Direct multi-candidate requirement. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Direct multi-candidate requirement",
    "approved_requirement_ids": [
      "R31"
    ],
    "ears_clauses": [
      "7.2"
    ],
    "trace_kind": "Direct multi-candidate requirement"
  },
  {
    "id": "TC-14",
    "workflows": [
      "F2"
    ],
    "title": "Apply consistent last-name case handling",
    "description": "Apply consistent last-name case handling.",
    "inputs": "bRoWn",
    "expected": "Return Charlie Brown (1003) under the consistent name-normalization expectation. EARS 5.5 explicitly normalizes matching names; its application to lookup is an interpretation to confirm with the team.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Call lookup with bRoWn. Compare returned IDs with 1003. Use the independent Brown result in TC-10 as a control and disclose the lookup-normalization interpretation.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B05"
    ],
    "basis": "P2 EARS 7.1, 5.5. Derived lookup normalization; 5.5 is in the matching section. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Derived lookup normalization; 5.5 is in the matching section",
    "approved_requirement_ids": [
      "R31",
      "R14"
    ],
    "ears_clauses": [
      "7.1",
      "5.5"
    ],
    "trace_kind": "Derived lookup normalization; 5.5 is in the matching section"
  },
  {
    "id": "TC-15",
    "workflows": [
      "F2"
    ],
    "title": "Handle an unknown identifier",
    "description": "Handle an unknown identifier.",
    "inputs": "NO-SUCH-STUDENT",
    "expected": "No candidate is returned. No fictitious student is created.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Call lookup with an unknown value. Verify the result list is empty.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B06"
    ],
    "basis": "P2 EARS 7.3. Direct no-match requirement. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Direct no-match requirement",
    "approved_requirement_ids": [
      "R31"
    ],
    "ears_clauses": [
      "7.3"
    ],
    "trace_kind": "Direct no-match requirement"
  },
  {
    "id": "TC-16",
    "workflows": [
      "F2"
    ],
    "title": "Handle a blank identifier",
    "description": "Handle a blank identifier.",
    "inputs": "Two spaces",
    "expected": "No candidate is returned.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Call lookup with two spaces. Verify the result list is empty.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B06"
    ],
    "basis": "P2 EARS 7.3. No-match requirement applied to blank input. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "No-match requirement applied to blank input",
    "approved_requirement_ids": [
      "R31"
    ],
    "ears_clauses": [
      "7.3"
    ],
    "trace_kind": "No-match requirement applied to blank input"
  },
  {
    "id": "TC-17",
    "workflows": [
      "F2"
    ],
    "title": "Handle a null identifier",
    "description": "Handle a null identifier.",
    "inputs": "Java null",
    "expected": "No candidate is returned and no exception occurs.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Call the database lookup API with null. Verify the result list is empty.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B06"
    ],
    "basis": "P2 EARS 7.3. Derived null-API robustness; no user-visible null requirement. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Derived null-API robustness; no user-visible null requirement",
    "approved_requirement_ids": [
      "R31"
    ],
    "ears_clauses": [
      "7.3"
    ],
    "trace_kind": "Derived null-API robustness; no user-visible null requirement"
  },
  {
    "id": "TC-18",
    "workflows": [
      "F2"
    ],
    "title": "Trim lookup whitespace",
    "description": "Trim lookup whitespace.",
    "inputs": "  1002  ",
    "expected": "Only ID 1002 is returned.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Call lookup with spaces around 1002. Compare returned IDs.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 7.1. Derived whitespace-tolerance check. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Derived whitespace-tolerance check",
    "approved_requirement_ids": [
      "R31"
    ],
    "ears_clauses": [
      "7.1"
    ],
    "trace_kind": "Derived whitespace-tolerance check"
  },
  {
    "id": "TC-19",
    "workflows": [
      "F3"
    ],
    "title": "Compare identical files",
    "description": "Compare identical files.",
    "inputs": "The same nonempty sample JPEG as both arguments",
    "expected": "Similarity score is 1.0.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test.",
    "steps": "Call computeSimilarityScore on the identical file pair. Check score.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 5.4. Prototype byte-similarity contract only; no face-accuracy claim. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Prototype byte-similarity contract only; no face-accuracy claim",
    "approved_requirement_ids": [
      "R14"
    ],
    "ears_clauses": [
      "5.4"
    ],
    "trace_kind": "Prototype byte-similarity contract only; no face-accuracy claim"
  },
  {
    "id": "TC-20",
    "workflows": [
      "F3"
    ],
    "title": "Compare entirely different byte fixtures",
    "description": "Compare entirely different byte fixtures.",
    "inputs": "a.bin=[0,0,0,0], b.bin=[1,1,1,1]",
    "expected": "Similarity score is 0.0.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test.",
    "steps": "Create the two byte fixtures. Compute their score. This tests arithmetic, not face recognition.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 5.4. Prototype byte-score arithmetic only; no face-accuracy claim. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Prototype byte-score arithmetic only; no face-accuracy claim",
    "approved_requirement_ids": [
      "R14"
    ],
    "ears_clauses": [
      "5.4"
    ],
    "trace_kind": "Prototype byte-score arithmetic only; no face-accuracy claim"
  },
  {
    "id": "TC-21",
    "workflows": [
      "F3"
    ],
    "title": "Handle a missing image file",
    "description": "Handle a missing image file.",
    "inputs": "One valid JPEG and one missing path, in each direction",
    "expected": "Similarity score is 0.0 for both calls.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test.",
    "steps": "Compute with missing reference, then missing live image. Check both scores.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 6.4. Partial missing-evidence check; manual fallback not established. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Partial missing-evidence check; manual fallback not established",
    "approved_requirement_ids": [
      "R22"
    ],
    "ears_clauses": [
      "6.4"
    ],
    "trace_kind": "Partial missing-evidence check; manual fallback not established"
  },
  {
    "id": "TC-22",
    "workflows": [
      "F3"
    ],
    "title": "Handle skipped or null image evidence",
    "description": "Handle skipped or null image evidence.",
    "inputs": "Blank live path, null live path, null reference path",
    "expected": "Each call returns 0.0.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test.",
    "steps": "Call the scorer for all three missing-evidence combinations.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 6.4. Partial missing-evidence check; manual fallback not established. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Partial missing-evidence check; manual fallback not established",
    "approved_requirement_ids": [
      "R22"
    ],
    "ears_clauses": [
      "6.4"
    ],
    "trace_kind": "Partial missing-evidence check; manual fallback not established"
  },
  {
    "id": "TC-23",
    "workflows": [
      "F3"
    ],
    "title": "Handle empty files",
    "description": "Handle empty files.",
    "inputs": "An existing zero-byte file used for both arguments",
    "expected": "Similarity score is 0.0.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test.",
    "steps": "Create an empty file. Compare it with itself.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 6.4. Derived empty-file score check. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Derived empty-file score check",
    "approved_requirement_ids": [
      "R22"
    ],
    "ears_clauses": [
      "6.4"
    ],
    "trace_kind": "Derived empty-file score check"
  },
  {
    "id": "TC-24",
    "workflows": [
      "F3"
    ],
    "title": "Test the exact threshold boundary",
    "description": "Test the exact threshold boundary.",
    "inputs": "Score 0.75",
    "expected": "isMatchPassed(0.75) is true: EARS 6.1 permits a match at or above the configured level. The 0.75 level is the prototype constant, not the P2 default.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test.",
    "steps": "Call isMatchPassed(0.75). Check true.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B07"
    ],
    "basis": "P2 EARS 6.1. Direct inclusive-boundary rule; 0.75 comes from prototype constant. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Direct inclusive-boundary rule; 0.75 comes from prototype constant",
    "approved_requirement_ids": [
      "R3",
      "R16",
      "R17"
    ],
    "ears_clauses": [
      "6.1"
    ],
    "trace_kind": "Direct inclusive-boundary rule; 0.75 comes from prototype constant"
  },
  {
    "id": "TC-25",
    "workflows": [
      "F3"
    ],
    "title": "Reject a score below the threshold",
    "description": "Reject a score below the threshold.",
    "inputs": "Score 0.74",
    "expected": "isMatchPassed returns false.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test.",
    "steps": "Call isMatchPassed(0.74). Check false.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 6.2. Direct below-threshold rule; prototype score scale. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Direct below-threshold rule; prototype score scale",
    "approved_requirement_ids": [
      "R3",
      "R16",
      "R19"
    ],
    "ears_clauses": [
      "6.2"
    ],
    "trace_kind": "Direct below-threshold rule; prototype score scale"
  },
  {
    "id": "TC-26",
    "workflows": [
      "F3"
    ],
    "title": "Accept a score above the threshold",
    "description": "Accept a score above the threshold.",
    "inputs": "Score 0.76",
    "expected": "isMatchPassed returns true.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test.",
    "steps": "Call isMatchPassed(0.76). Check true.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 6.1. Direct above-threshold rule; prototype score scale. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Direct above-threshold rule; prototype score scale",
    "approved_requirement_ids": [
      "R3",
      "R16",
      "R17"
    ],
    "ears_clauses": [
      "6.1"
    ],
    "trace_kind": "Direct above-threshold rule; prototype score scale"
  },
  {
    "id": "TC-27",
    "workflows": [
      "F3"
    ],
    "title": "Calculate a 75 percent byte match",
    "description": "Calculate a 75 percent byte match.",
    "inputs": "a.bin=[0,0,0,0], b.bin=[0,0,0,1]",
    "expected": "Computed similarity score is 0.75.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test.",
    "steps": "Create the two four-byte fixtures. Compare and check the numeric score.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 5.4. Prototype byte-score arithmetic; weighted P2 matching not tested. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Prototype byte-score arithmetic; weighted P2 matching not tested",
    "approved_requirement_ids": [
      "R14"
    ],
    "ears_clauses": [
      "5.4"
    ],
    "trace_kind": "Prototype byte-score arithmetic; weighted P2 matching not tested"
  },
  {
    "id": "TC-28",
    "workflows": [
      "F4"
    ],
    "title": "Persist and reload the prototype audit fields",
    "description": "Check the audit fields implemented by this prototype survive database reopen. This is partial coverage of EARS 8.1.",
    "inputs": "1002; ACCEPTED_WITH_OVERRIDE; score 0.2; reason Verified physical ID; live path",
    "expected": "ID, student, status, score, reason, live path and timestamp survive reopen.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Insert one submission. Reopen the database. Compare every field and parse its timestamp.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 8.1. Partial record-field coverage; TA and criterion fields not asserted. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Partial record-field coverage; TA and criterion fields not asserted",
    "approved_requirement_ids": [
      "R24"
    ],
    "ears_clauses": [
      "8.1"
    ],
    "trace_kind": "Partial record-field coverage; TA and criterion fields not asserted"
  },
  {
    "id": "TC-29",
    "workflows": [
      "F4"
    ],
    "title": "Keep submission order",
    "description": "Keep submission order.",
    "inputs": "Two submissions inserted in known order",
    "expected": "getAllSubmissions returns the generated IDs in insertion order.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Insert records for 1001 and 1002. Read all logs. Compare ID order.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 8.1. Derived persistence-order check; append-only changes not tested. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Derived persistence-order check; append-only changes not tested",
    "approved_requirement_ids": [
      "R24"
    ],
    "ears_clauses": [
      "8.1"
    ],
    "trace_kind": "Derived persistence-order check; append-only changes not tested"
  },
  {
    "id": "TC-30",
    "workflows": [
      "F4"
    ],
    "title": "Select records eligible for OCS export",
    "description": "Select records eligible for OCS export.",
    "inputs": "ACCEPTED, FLAGGED and ACCEPTED_WITH_OVERRIDE records",
    "expected": "Only flagged and overridden records are selected.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Insert the three statuses. Call getFlaggedOrOverriddenSubmissions. Compare IDs.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 9.1. Prototype flagged/overridden filter; P2 OCS authorization not tested. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Prototype flagged/overridden filter; P2 OCS authorization not tested",
    "approved_requirement_ids": [
      "R26"
    ],
    "ears_clauses": [
      "9.1"
    ],
    "trace_kind": "Prototype flagged/overridden filter; P2 OCS authorization not tested"
  },
  {
    "id": "TC-31",
    "workflows": [
      "F3",
      "F4"
    ],
    "title": "Accept and persist an identical capture through CLI",
    "description": "Accept and persist an identical capture through CLI.",
    "inputs": "2, 1002, sample_captures/1002_bob_match.jpg, 3, 5",
    "expected": "CLI reports a pass and the database contains an ACCEPTED record.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Start Main with those input lines. Check console and saved status.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 6.1, 8.1. Partial CLI acceptance and persistence; presenter display not tested. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Partial CLI acceptance and persistence; presenter display not tested",
    "approved_requirement_ids": [
      "R16",
      "R17",
      "R24"
    ],
    "ears_clauses": [
      "6.1",
      "8.1"
    ],
    "trace_kind": "Partial CLI acceptance and persistence; presenter display not tested"
  },
  {
    "id": "TC-32",
    "workflows": [
      "F3",
      "F4"
    ],
    "title": "Flag a mismatch when override is declined",
    "description": "Flag a mismatch when override is declined.",
    "inputs": "2, 1002, sample_captures/bob_imposter.jpg, n, 5",
    "expected": "CLI reports FLAGGED and saves that status.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Start Main with those input lines. Check console and saved status.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 6.2, 8.1. Partial CLI flagged decision and persistence. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Partial CLI flagged decision and persistence",
    "approved_requirement_ids": [
      "R16",
      "R19",
      "R24"
    ],
    "ears_clauses": [
      "6.2",
      "8.1"
    ],
    "trace_kind": "Partial CLI flagged decision and persistence"
  },
  {
    "id": "TC-33",
    "workflows": [
      "F4"
    ],
    "title": "Record a justified manual override",
    "description": "Record a justified manual override.",
    "inputs": "2, 1002, sample_captures/bob_imposter.jpg, y, Verified physical ID, 5",
    "expected": "ACCEPTED_WITH_OVERRIDE is saved with the supplied reason.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Start Main with those input lines. Read status and reason from SQLite.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 6.10, 8.1. Reason and saved result; role-policy enforcement not tested. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Reason and saved result; role-policy enforcement not tested",
    "approved_requirement_ids": [
      "R6",
      "R23",
      "R24"
    ],
    "ears_clauses": [
      "6.10",
      "8.1"
    ],
    "trace_kind": "Reason and saved result; role-policy enforcement not tested"
  },
  {
    "id": "TC-34",
    "workflows": [
      "F4"
    ],
    "title": "Reject a blank override justification",
    "description": "Reject a blank override justification.",
    "inputs": "2, 1002, sample_captures/bob_imposter.jpg, y, three spaces, Verified physical ID, 5",
    "expected": "No ACCEPTED_WITH_OVERRIDE record is authorized by a blank reason. A later valid reason is allowed if the CLI reprompts.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Start Main with those input lines. Check saved override reasons.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B08"
    ],
    "basis": "P2 EARS 6.10, 8.1. Direct mandatory-reason rule in available override workflow. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Direct mandatory-reason rule in available override workflow",
    "approved_requirement_ids": [
      "R6",
      "R23",
      "R24"
    ],
    "ears_clauses": [
      "6.10",
      "8.1"
    ],
    "trace_kind": "Direct mandatory-reason rule in available override workflow"
  },
  {
    "id": "TC-35",
    "workflows": [
      "F3",
      "F4"
    ],
    "title": "Retry a missing capture path",
    "description": "Retry a missing capture path.",
    "inputs": "2, 1002, missing.jpg, y, corrected matching capture path, 5",
    "expected": "The offered retry accepts the corrected path in the same intake.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Start Main with those input lines. Check retry output and saved submission.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B09"
    ],
    "basis": "P2 EARS 4.9. Partial repeat-step rule; prior-attempt history not tested. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Partial repeat-step rule; prior-attempt history not tested",
    "approved_requirement_ids": [
      "R21"
    ],
    "ears_clauses": [
      "4.9"
    ],
    "trace_kind": "Partial repeat-step rule; prior-attempt history not tested"
  },
  {
    "id": "TC-36",
    "workflows": [
      "F2",
      "F4"
    ],
    "title": "Stop an unknown lookup without a fictitious log",
    "description": "Stop an unknown lookup without a fictitious log.",
    "inputs": "2, NO-SUCH-STUDENT, blank, n, 5",
    "expected": "CLI takes its NO MATCH branch and saves no submission.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Start Main with those input lines. Inspect console and SQLite rows.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B06"
    ],
    "basis": "P2 EARS 7.3, 8.1. No-match CLI and invented-record regression. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "No-match CLI and invented-record regression",
    "approved_requirement_ids": [
      "R31",
      "R24"
    ],
    "ears_clauses": [
      "7.3",
      "8.1"
    ],
    "trace_kind": "No-match CLI and invented-record regression"
  },
  {
    "id": "TC-37",
    "workflows": [
      "F2",
      "F4"
    ],
    "title": "Select the second candidate for a shared name",
    "description": "Select the second candidate for a shared name.",
    "inputs": "2, Smith, 2, matching Bob capture, n, 5",
    "expected": "CLI displays disambiguation and selects Bob, ID 1002.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Start Main with those input lines. Inspect candidate prompt and saved student ID.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B04"
    ],
    "basis": "P2 EARS 7.2. Direct CLI disambiguation requirement. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Direct CLI disambiguation requirement",
    "approved_requirement_ids": [
      "R31"
    ],
    "ears_clauses": [
      "7.2"
    ],
    "trace_kind": "Direct CLI disambiguation requirement"
  },
  {
    "id": "TC-38",
    "workflows": [
      "F4"
    ],
    "title": "Recover from an invalid menu option",
    "description": "Recover from an invalid menu option.",
    "inputs": "x, 5",
    "expected": "CLI reports an invalid option and exits normally on 5.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test.",
    "steps": "Run Main with x then 5. Check output and process exit code.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "Prototype menu robustness; no exact EARS menu clause. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Prototype menu robustness; no exact EARS menu clause",
    "approved_requirement_ids": [],
    "ears_clauses": [],
    "trace_kind": "Prototype menu robustness; no exact EARS menu clause"
  },
  {
    "id": "TC-39",
    "workflows": [
      "F5"
    ],
    "title": "Export one flagged submission",
    "description": "Export one flagged submission.",
    "inputs": "One FLAGGED submission for 1002",
    "expected": "Report contains the header and that one data row.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Insert the record. Export a ZIP. Read ocs_flagged_report.csv and count lines.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 9.8. Partial export record check using prototype OCS subset. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Partial export record check using prototype OCS subset",
    "approved_requirement_ids": [
      "R27"
    ],
    "ears_clauses": [
      "9.8"
    ],
    "trace_kind": "Partial export record check using prototype OCS subset"
  },
  {
    "id": "TC-40",
    "workflows": [
      "F5"
    ],
    "title": "Export all eligible submissions",
    "description": "Export all eligible submissions.",
    "inputs": "One FLAGGED record for 1001 and one ACCEPTED_WITH_OVERRIDE record for 1002",
    "expected": "Report contains both records and its header.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Insert both records. Export. Compare both IDs and total line count.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B10"
    ],
    "basis": "P2 EARS 9.1, 9.8. All eligible records in prototype export; full-session export not tested. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "All eligible records in prototype export; full-session export not tested",
    "approved_requirement_ids": [
      "R26",
      "R27"
    ],
    "ears_clauses": [
      "9.1",
      "9.8"
    ],
    "trace_kind": "All eligible records in prototype export; full-session export not tested"
  },
  {
    "id": "TC-41",
    "workflows": [
      "F5"
    ],
    "title": "Keep the override reason in the export",
    "description": "Keep the override reason in the export.",
    "inputs": "Override reason Verified physical ID",
    "expected": "The exported CSV includes the saved reason.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Insert an override. Export. Search the CSV for its exact reason.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B11"
    ],
    "basis": "P2 EARS 8.1, 9.8. Saved reason retained in exported record. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Saved reason retained in exported record",
    "approved_requirement_ids": [
      "R24",
      "R27"
    ],
    "ears_clauses": [
      "8.1",
      "9.8"
    ],
    "trace_kind": "Saved reason retained in exported record"
  },
  {
    "id": "TC-42",
    "workflows": [
      "F5"
    ],
    "title": "Include the reference and live evidence images",
    "description": "Include the reference and live evidence images.",
    "inputs": "One flagged record with existing reference and live JPEGs",
    "expected": "The ZIP contains both images with unchanged bytes.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Insert the flagged record. Export. Compare archive contents to both source images.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [
      "B12"
    ],
    "basis": "P2 EARS 8.1, 9.8. Photos required; reference/live selection also follows README. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Photos required; reference/live selection also follows README",
    "approved_requirement_ids": [
      "R24",
      "R27"
    ],
    "ears_clauses": [
      "8.1",
      "9.8"
    ],
    "trace_kind": "Photos required; reference/live selection also follows README"
  },
  {
    "id": "TC-43",
    "workflows": [
      "F5"
    ],
    "title": "Exclude clean accepted submissions",
    "description": "Exclude clean accepted submissions.",
    "inputs": "One clean ACCEPTED record for 1001",
    "expected": "The OCS report has a header and no accepted data row.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test. Insert the 12 official sample roster records using the test fixture helper. This bypasses the blocked importer only for component isolation.",
    "steps": "Insert an accepted record. Export. Verify 1001 is excluded.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "Prototype OCS subset contract; not a test of P2 full-session export. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Prototype OCS subset contract; not a test of P2 full-session export",
    "approved_requirement_ids": [],
    "ears_clauses": [],
    "trace_kind": "Prototype OCS subset contract; not a test of P2 full-session export"
  },
  {
    "id": "TC-44",
    "workflows": [
      "F5"
    ],
    "title": "Export when no submissions exist",
    "description": "Export when no submissions exist.",
    "inputs": "Fresh SQLite submission log with no submission records; the common roster fixture may be seeded",
    "expected": "The ZIP contains ocs_flagged_report.csv with its header only.",
    "dependencies": "None; every test has an independent database.",
    "initialization": "Fresh temporary SQLite database and files for each test.",
    "steps": "Export from the empty database. Compare the complete CSV text.",
    "owner": "CSCI 4801 Group 14; named maintainer to be assigned by the team",
    "findings": [],
    "basis": "P2 EARS 9.8. Derived empty-session export robustness. README/TESTING_GUIDE and recorded prototype contracts supplement P2.",
    "policy": "Derived empty-session export robustness",
    "approved_requirement_ids": [
      "R27"
    ],
    "ears_clauses": [
      "9.8"
    ],
    "trace_kind": "Derived empty-session export robustness"
  }
]
```

### ICU_P4_Code_and_Tests/baseline/.gitignore

```text
# Compiled class file
*.class

# Log file
*.log

# BlueJ files
*.ctxt

# Mobile Tools for Java (J2ME)
.mtj.tmp/

# Package Files #
*.jar
*.war
*.nar
*.ear
*.zip
*.tar.gz
*.rar

# virtual machine crash logs, see http://www.java.com/en/download/help/error_hotspot.xml
hs_err_pid*
replay_pid*
```

### ICU_P4_Code_and_Tests/baseline/README.md

````markdown
# I-C-U Offline Exam Verification Terminal (v0.5 CLI)

## About the Project
**I-C-U** is an offline, air-gapped exam verification terminal prototype designed to authenticate student identities during in-person exams without relying on external network connections or cloud services. Built as a lightweight, CLI-driven Java application backed by an embedded SQLite database, this v0.5 prototype implements the core end-to-end intake workflow:

- **Offline Roster Ingestion:** Imports course rosters (`roster.csv`) and reference photos from a local ZIP bundle into SQLite.
- **Universal Single-Attribute Lookup:** Looks up students via keyboard using any single identifier (Student ID, First Name, Last Name, or Email) with multi-candidate disambiguation for shared attributes.
- **Image Similarity Verification:** Evaluates a provided live-capture test image against the student's stored reference image using a configurable similarity threshold (`0.75`).
- **Manual Override & Audit Logging:** Requires a mandatory justification reason when an operator overrides a flagged submission, recording a full session audit trail.
- **OCS Evidence Export:** Packages flagged and overridden submissions along with evidence images into a timestamped ZIP archive for review by the Office of Community Standards (OCS).

## Prerequisites
- Java 17 or 21 (LTS)
- Apache Maven 3.9+ (or IntelliJ IDEA / VS Code Java Pack)

## Quick Start
1. Open the `icu-v05-cli-student` folder in IntelliJ IDEA (as a Maven project) or run via terminal:
   ```bash
   mvn compile
   ```
2. Run `edu.icu.SetupSampleData` to generate `sample_usb/roster.zip` and `sample_captures/` test files:
   ```bash
   mvn exec:java -Dexec.mainClass="edu.icu.SetupSampleData"
   ```
3. Run `edu.icu.Main` to launch the interactive CLI terminal:
   ```bash
   mvn exec:java -Dexec.mainClass="edu.icu.Main"
   ```
4. See `TESTING_GUIDE.md` for instructions on testing workflows and writing bug reports.
````

### ICU_P4_Code_and_Tests/baseline/TESTING_GUIDE.md

```markdown
# Student Guide: Running I-C-U (v0.5) & Capturing Bug Reports

## 1. Environment Setup
1. **Install Prerequisites:** Ensure you have **Java 17 or 21 (LTS)** and an IDE (such as **IntelliJ IDEA Community Edition** or **VS Code** with the Java Extension Pack) installed.
2. **Extract & Open Project:** Unzip the provided archive and open the project folder in your IDE as a **Maven** project. Allow Maven a few seconds to download the `sqlite-jdbc` dependency.
3. **Verify JDK Version:** Ensure your IDE's Project SDK and Maven Runner JRE are both set to **Java 17** or **21**.

---

## 2. Generating Test Data & Launching the App
1. **Generate Sample Files:** Locate and run `src/main/java/edu/icu/SetupSampleData.java` (`SetupSampleData.main()`).
   - This creates `sample_usb/roster.zip` (containing `roster.csv` and reference photos) and `sample_captures/` (containing matching and mismatch test JPEGs).
2. **Start the Terminal Application:** Run `src/main/java/edu/icu/Main.java` (`Main.main()`).
   - Interact with the application directly in your IDE's **Run / Terminal** console by typing menu numbers (`1`–`5`) and pressing `Enter`.

---

## 3. Core Workflows to Test
Use the provided **System Requirements Specification (EARS)** as your oracle of expected behavior. Thoroughly test both normal paths and edge cases across all five system functions:

1. **Offline Roster Ingestion (Menu Option `1`):**
   - Import `sample_usb/roster.zip`.
   
2. **Universal Single-Attribute Lookup & Disambiguation (Menu Option `2`):**
   - Search using different single attributes: Student ID , First Name , Last Name , or Email.
   
3. **Image Similarity Matching & Threshold (Menu Option `2`):**

4. **Manual Override & Session Logging (Menu Options `2` & `3`):**

5. **OCS Evidence Package Export (Menu Option `4`):**
   - Export flagged/overridden records.

---

## 4. How to Capture & Submit Bug Reports
For every defect you uncover where the system's actual behavior violates the **System Specification** or causes data loss/corruption, submit a structured bug report containing:

- **Bug ID & Title:** Clear, concise summary.
- **Traced Requirement ID:** The specific EARS requirement violated.
- **Severity:** `Critical` (crash / data loss), `Major` (broken core requirement), or `Minor` (cosmetic / edge-case formatting).
- **Environment:** OS, JDK version, and IDE used.
- **Preconditions:** Initial state required before running the test (e.g., `sample_usb/roster.zip` imported into a fresh `icu.db`).
- **Steps to Reproduce:** Exact, numbered keyboard inputs from launch to failure so a grader can reproduce the bug 100% of the time.
- **Expected Result:** What the system *should* do according to the specification.
- **Actual Result:** What the system *actually* did (include exact console output, stack traces, or snippets of corrupted CSV/DB records).

---

*Tip for Resetting State Between Tests:* Delete `icu.db` and the `icu_data/` folder in your project root whenever you want to restart with a clean database.
```

### ICU_P4_Code_and_Tests/baseline/pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>edu.icu</groupId>
    <artifactId>icu-v05-cli</artifactId>
    <version>0.5.0</version>

    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.xerial</groupId>
            <artifactId>sqlite-jdbc</artifactId>
            <version>3.45.3.0</version>
        </dependency>
    </dependencies>
</project>
```

### ICU_P4_Code_and_Tests/baseline/src/main/java/edu/icu/Main.java

```java
package edu.icu;

import edu.icu.data.DatabaseManager;
import edu.icu.model.Student;
import edu.icu.model.Submission;
import edu.icu.service.ImageMatchService;
import edu.icu.service.ZipService;

import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.List;
import java.util.Scanner;

public class Main {
    private static final String DB_PATH = "icu.db";
    private static final String STORAGE_DIR = "icu_data";

    public static void main(String[] args) {
        DatabaseManager db = new DatabaseManager(DB_PATH);
        ZipService zipService = new ZipService(db, STORAGE_DIR);
        ImageMatchService matchService = new ImageMatchService();
        Scanner scanner = new Scanner(System.in);

        System.out.println("====================================================");
        System.out.println("   I-C-U Offline Exam Verification Terminal (v0.5)  ");
        System.out.println("====================================================");

        boolean running = true;
        while (running) {
            printMenu();
            System.out.print("Select option: ");
            String choice = scanner.nextLine().trim();

            switch (choice) {
                case "1" -> handleRosterImport(scanner, zipService);
                case "2" -> handleStudentIntake(scanner, db, matchService);
                case "3" -> handleViewLogs(db);
                case "4" -> handleOcsExport(scanner, zipService);
                case "5" -> {
                    running = false;
                    System.out.println("Shutting down I-C-U terminal.");
                }
                default -> System.out.println("Invalid option. Please enter 1-5.");
            }
        }
        scanner.close();
    }

    private static void printMenu() {
        System.out.println("\n--- MAIN MENU ---");
        System.out.println("1. Import Offline Roster ZIP");
        System.out.println("2. Student Lookup & Exam Intake");
        System.out.println("3. View All Session Logs");
        System.out.println("4. Export Flagged Evidence for OCS (ZIP)");
        System.out.println("5. Exit");
    }

    private static void handleRosterImport(Scanner scanner, ZipService zipService) {
        System.out.print("Enter path to roster ZIP file (e.g., sample_usb/roster.zip): ");
        String path = scanner.nextLine();
        try {
            int count = zipService.importRosterZip(path);
            System.out.println("SUCCESS: Imported " + count + " student records into local SQLite database.");
        } catch (Exception e) {
            System.out.println("ERROR importing roster: " + e.getMessage());
        }
    }

    private static void handleStudentIntake(Scanner scanner, DatabaseManager db, ImageMatchService matchService) {
        System.out.print("Enter ANY single student identifier (ID, First Name, Last Name, or Email): ");
        String query = scanner.nextLine();

        List<Student> matches = db.findStudentsByIdentifier(query);
        if (matches.isEmpty()) {
            System.out.println("NO MATCH: No student found matching '" + query + "'.");
            return;
        }

        Student selectedStudent;
        if (matches.size() == 1) {
            selectedStudent = matches.get(0);
            System.out.println("Matched Student: " + selectedStudent);
        } else {
            System.out.println("\nMultiple students matched '" + query + "'. Please disambiguate:");
            for (int i = 0; i < matches.size(); i++) {
                System.out.printf("  [%d] %s%n", i + 1, matches.get(i));
            }
            System.out.print("Select candidate number (1-" + matches.size() + "): ");
            try {
                int selection = Integer.parseInt(scanner.nextLine().trim());
                if (selection < 1 || selection > matches.size()) {
                    System.out.println("Invalid selection. Intake cancelled.");
                    return;
                }
                selectedStudent = matches.get(selection - 1);
            } catch (NumberFormatException e) {
                System.out.println("Invalid number format. Intake cancelled.");
                return;
            }
        }

        System.out.println("Stored Reference Image: " +
                (selectedStudent.getRefImagePath().isEmpty() ? "[NONE]" : selectedStudent.getRefImagePath()));
        System.out.print("Enter path to live capture image file (or press Enter to skip image): ");
        String liveImagePath = scanner.nextLine().trim();

        if (!liveImagePath.isEmpty() && !Files.exists(Paths.get(liveImagePath))) {
            System.out.print("Image file not found. Would you like to retry entering the path? (y/n): ");
            String retry = scanner.nextLine().trim().toLowerCase();
            if (retry.equals("y")) {
                System.out.println("Retry unavailable in current session. Exiting intake...");
            }
            return;
        }

        double score = matchService.computeSimilarityScore(selectedStudent.getRefImagePath(), liveImagePath);
        System.out.printf("Computed Image Similarity Score: %.2f (Threshold: %.2f)%n",
                score, ImageMatchService.MATCH_THRESHOLD);

        if (matchService.isMatchPassed(score)) {
            int logId = db.logSubmission(selectedStudent.getStudentId(), "ACCEPTED", score, null, liveImagePath);
            System.out.println("VERIFICATION PASSED -> Submission ACCEPTED (Log #" + logId + ").");
        } else {
            System.out.println("VERIFICATION FLAGGED -> Score below threshold (" + ImageMatchService.MATCH_THRESHOLD + ").");
            System.out.print("Do you want to perform a Manual Override? (y/n): ");
            String overrideChoice = scanner.nextLine().trim().toLowerCase();

            if (overrideChoice.equals("y")) {
                System.out.print("Enter mandatory override justification reason: ");
                String reason = scanner.nextLine().trim();
                int logId = db.logSubmission(selectedStudent.getStudentId(), "ACCEPTED_WITH_OVERRIDE", score, reason, liveImagePath);
                System.out.println("OVERRIDE LOGGED -> Submission ACCEPTED_WITH_OVERRIDE (Log #" + logId + ").");
            } else {
                int logId = db.logSubmission(selectedStudent.getStudentId(), "FLAGGED", score, "Operator declined override", liveImagePath);
                System.out.println("SUBMISSION FLAGGED -> Logged for OCS review (Log #" + logId + ").");
            }
        }
    }

    private static void handleViewLogs(DatabaseManager db) {
        List<Submission> logs = db.getAllSubmissions();
        if (logs.isEmpty()) {
            System.out.println("No submissions logged yet.");
            return;
        }
        System.out.println("\n--- SESSION AUDIT LOGS ---");
        for (Submission log : logs) {
            System.out.println(log);
        }
    }

    private static void handleOcsExport(Scanner scanner, ZipService zipService) {
        System.out.print("Enter output directory for OCS export ZIP (e.g., ocs_exports): ");
        String outDir = scanner.nextLine();
        if (outDir.isBlank()) {
            outDir = "ocs_exports";
        }
        try {
            String exportedFile = zipService.exportOcsPackage(outDir);
            System.out.println("SUCCESS: Exported OCS evidence ZIP to: " + exportedFile);
        } catch (Exception e) {
            System.out.println("ERROR exporting OCS package: " + e.getMessage());
        }
    }
}
```

### ICU_P4_Code_and_Tests/baseline/src/main/java/edu/icu/SetupSampleData.java

```java
package edu.icu;

import javax.imageio.ImageIO;
import java.awt.*;
import java.awt.image.BufferedImage;
import java.io.ByteArrayOutputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.*;
import java.util.zip.ZipEntry;
import java.util.zip.ZipOutputStream;

public class SetupSampleData {
    public static void main(String[] args) throws IOException {
        Path usbDir = Paths.get("sample_usb");
        Path captureDir = Paths.get("sample_captures");
        Files.createDirectories(usbDir);
        Files.createDirectories(captureDir);

        String[][] students = {
            {"1001", "Alice",   "Smith",    "alice.smith@university.edu",    "CS101-A"},
            {"1002", "Bob",     "Smith",    "bob.smith@university.edu",      "CS101-B"},
            {"1003", "Charlie", "Brown",    "charlie.brown@university.edu",  "CS101-A"},
            {"1004", "Diana",   "Prince",   "diana.prince@university.edu",   "CS101-B"},
            {"1005", "Evan",    "Wright",   "evan.wright@university.edu",    "CS101-A"},
            {"1006", "Fiona",   "Gallagher","fiona.g@university.edu",        "CS101-C"},
            {"1007", "George",  "Miller",   "george.miller@university.edu",  "CS101-B"},
            {"1008", "Hannah",  "Abbott",   "hannah.abbott@university.edu",  "CS101-C"},
            {"1009", "Ian",     "Malcolm",  "ian.malcolm@university.edu",    "CS101-A"},
            {"1010", "Julia",   "Roberts",  "julia.roberts@university.edu",  "CS101-B"},
            {"1011", "Kevin",   "Malone",   "kevin.malone@university.edu",   "CS101-C"},
            {"1012", "Alice",   "Johnson",  "alice.johnson@university.edu",  "CS101-B"}
        };

        Color[] palette = {
            new Color(70, 130, 180),
            new Color(60, 179, 113),
            new Color(218, 165, 32),
            new Color(123, 104, 238),
            new Color(205, 92, 92),
            new Color(72, 209, 204),
            new Color(199, 21, 133),
            new Color(255, 140, 0),
            new Color(46, 139, 87),
            new Color(106, 90, 205),
            new Color(178, 34, 34),
            new Color(0, 139, 139)
        };

        Path zipPath = usbDir.resolve("roster.zip");
        StringBuilder csvBuilder = new StringBuilder();
        csvBuilder.append("student_id,first_name,last_name,email,section\n");

        byte[][] refImages = new byte[students.length][];

        for (int i = 0; i < students.length; i++) {
            String[] s = students[i];
            csvBuilder.append(String.join(",", s)).append("\n");
            String label = s[1] + " " + s[2] + " (" + s[0] + ")";
            refImages[i] = createSampleJpeg(label, palette[i % palette.length]);
        }

        try (ZipOutputStream zos = new ZipOutputStream(new FileOutputStream(zipPath.toFile()))) {
            zos.putNextEntry(new ZipEntry("roster.csv"));
            zos.write(csvBuilder.toString().getBytes(StandardCharsets.UTF_8));
            zos.closeEntry();

            for (int i = 0; i < students.length; i++) {
                addBytesToZip(zos, "photos/" + students[i][0] + ".jpg", refImages[i]);
            }
        }

        for (int i = 0; i < students.length; i++) {
            String fileName = String.format("%s_%s_match.jpg", students[i][0], students[i][1].toLowerCase());
            Files.write(captureDir.resolve(fileName), refImages[i]);
        }

        byte[] imposter1 = createSampleJpeg("UNKNOWN PERSON (9998)", new Color(220, 20, 60));
        byte[] imposter2 = createSampleJpeg("UNKNOWN PERSON (9999)", new Color(40, 40, 40));
        Files.write(captureDir.resolve("bob_imposter.jpg"), imposter1);
        Files.write(captureDir.resolve("unknown_imposter.jpg"), imposter2);

        System.out.println("Generated sample roster ZIP (" + students.length + " students + photos): " + zipPath.toAbsolutePath());
        System.out.println("Generated " + (students.length + 2) + " viewable JPEG test images in: " + captureDir.toAbsolutePath());
    }

    private static byte[] createSampleJpeg(String label, Color bgColor) throws IOException {
        BufferedImage img = new BufferedImage(320, 240, BufferedImage.TYPE_INT_RGB);
        Graphics2D g = img.createGraphics();
        g.setColor(bgColor);
        g.fillRect(0, 0, 320, 240);
        g.setColor(Color.WHITE);
        g.setFont(new Font("SansSerif", Font.BOLD, 18));
        g.drawString(label, 25, 125);
        g.dispose();

        ByteArrayOutputStream baos = new ByteArrayOutputStream();
        ImageIO.write(img, "jpg", baos);
        return baos.toByteArray();
    }

    private static void addBytesToZip(ZipOutputStream zos, String entryName, byte[] data) throws IOException {
        zos.putNextEntry(new ZipEntry(entryName));
        zos.write(data);
        zos.closeEntry();
    }
}
```

### ICU_P4_Code_and_Tests/baseline/src/main/java/edu/icu/data/DatabaseManager.java

```java
package edu.icu.data;

import edu.icu.model.Student;
import edu.icu.model.Submission;

import java.sql.*;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.List;

public class DatabaseManager {
    private final String dbUrl;

    public DatabaseManager(String dbFilePath) {
        this.dbUrl = "jdbc:sqlite:" + dbFilePath;
        initDatabase();
    }

    private void initDatabase() {
        String createStudentsTable = """
            CREATE TABLE IF NOT EXISTS students (
                student_id TEXT PRIMARY KEY,
                first_name TEXT NOT NULL,
                last_name TEXT NOT NULL,
                email TEXT NOT NULL,
                section TEXT NOT NULL,
                ref_image_path TEXT
            );
            """;

        String createSubmissionsTable = """
            CREATE TABLE IF NOT EXISTS submissions (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                student_id TEXT NOT NULL,
                status TEXT NOT NULL,
                match_score REAL NOT NULL,
                override_reason TEXT,
                live_image_path TEXT,
                timestamp TEXT NOT NULL,
                FOREIGN KEY (student_id) REFERENCES students(student_id)
            );
            """;

        try (Connection conn = DriverManager.getConnection(dbUrl);
             Statement stmt = conn.createStatement()) {
            stmt.execute(createStudentsTable);
            stmt.execute(createSubmissionsTable);
        } catch (SQLException e) {
            throw new RuntimeException("Failed to initialize SQLite database: " + e.getMessage(), e);
        }
    }

    public void upsertStudent(Student student) {
        String sql = """
            INSERT INTO students (student_id, first_name, last_name, email, section, ref_image_path)
            VALUES (?, ?, ?, ?, ?, ?)
            ON CONFLICT(student_id) DO UPDATE SET
                first_name = excluded.first_name,
                last_name = excluded.last_name,
                email = excluded.email,
                section = excluded.section,
                ref_image_path = excluded.ref_image_path;
            """;

        try (Connection conn = DriverManager.getConnection(dbUrl);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            pstmt.setString(1, student.getStudentId());
            pstmt.setString(2, student.getFirstName());
            pstmt.setString(3, student.getLastName());
            pstmt.setString(4, student.getEmail());
            pstmt.setString(5, student.getSection());
            pstmt.setString(6, student.getRefImagePath());
            pstmt.executeUpdate();
        } catch (SQLException e) {
            throw new RuntimeException("Error saving student record: " + e.getMessage(), e);
        }
    }

    /**
     * Universal Single-Attribute Lookup: matches Student ID, First Name, Last Name, or Email.
     */
    public List<Student> findStudentsByIdentifier(String query) {
        List<Student> results = new ArrayList<>();
        String trimmed = (query == null) ? "" : query.trim();

        String sql = """
            SELECT student_id, first_name, last_name, email, section, ref_image_path
            FROM students
            WHERE LOWER(student_id) = LOWER(?)
               OR LOWER(first_name) = LOWER(?)
               OR last_name = ?
               OR LOWER(email) = LOWER(?)
            LIMIT 1;
            """;

        try (Connection conn = DriverManager.getConnection(dbUrl);
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            pstmt.setString(1, trimmed);
            pstmt.setString(2, trimmed);
            pstmt.setString(3, trimmed);
            pstmt.setString(4, trimmed);

            try (ResultSet rs = pstmt.executeQuery()) {
                while (rs.next()) {
                    results.add(new Student(
                            rs.getString("student_id"),
                            rs.getString("first_name"),
                            rs.getString("last_name"),
                            rs.getString("email"),
                            rs.getString("section"),
                            rs.getString("ref_image_path")
                    ));
                }
            }
        } catch (SQLException e) {
            throw new RuntimeException("Error querying student records: " + e.getMessage(), e);
        }

        if (results.isEmpty()) {
            results.add(new Student("0000", "Default", "Student", "unassigned@university.edu", "GEN-000", ""));
        }

        return results;
    }

    public int logSubmission(String studentId, String status, double matchScore,
                             String overrideReason, String liveImagePath) {
        String sql = """
            INSERT INTO submissions (student_id, status, match_score, override_reason, live_image_path, timestamp)
            VALUES (?, ?, ?, ?, ?, ?);
            """;
        String now = LocalDateTime.now().format(DateTimeFormatter.ISO_LOCAL_DATE_TIME);

        try (Connection conn = DriverManager.getConnection(dbUrl);
             PreparedStatement pstmt = conn.prepareStatement(sql, Statement.RETURN_GENERATED_KEYS)) {
            pstmt.setString(1, studentId);
            pstmt.setString(2, status);
            pstmt.setDouble(3, matchScore);
            pstmt.setString(4, overrideReason);
            pstmt.setString(5, liveImagePath);
            pstmt.setString(6, now);
            pstmt.executeUpdate();

            try (ResultSet keys = pstmt.getGeneratedKeys()) {
                if (keys.next()) {
                    return keys.getInt(1);
                }
            }
        } catch (SQLException e) {
            throw new RuntimeException("Error logging submission: " + e.getMessage(), e);
        }
        return -1;
    }

    public List<Submission> getAllSubmissions() {
        List<Submission> list = new ArrayList<>();
        String sql = "SELECT id, student_id, status, match_score, override_reason, live_image_path, timestamp FROM submissions ORDER BY id ASC;";

        try (Connection conn = DriverManager.getConnection(dbUrl);
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {
            while (rs.next()) {
                list.add(new Submission(
                        rs.getInt("id"),
                        rs.getString("student_id"),
                        rs.getString("status"),
                        rs.getDouble("match_score"),
                        rs.getString("override_reason"),
                        rs.getString("live_image_path"),
                        rs.getString("timestamp")
                ));
            }
        } catch (SQLException e) {
            throw new RuntimeException("Error fetching submissions: " + e.getMessage(), e);
        }
        return list;
    }

    public List<Submission> getFlaggedOrOverriddenSubmissions() {
        List<Submission> list = new ArrayList<>();
        String sql = """
            SELECT id, student_id, status, match_score, override_reason, live_image_path, timestamp
            FROM submissions
            WHERE status IN ('FLAGGED', 'ACCEPTED_WITH_OVERRIDE')
            ORDER BY id ASC;
            """;

        try (Connection conn = DriverManager.getConnection(dbUrl);
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {
            while (rs.next()) {
                list.add(new Submission(
                        rs.getInt("id"),
                        rs.getString("student_id"),
                        rs.getString("status"),
                        rs.getDouble("match_score"),
                        rs.getString("override_reason"),
                        rs.getString("live_image_path"),
                        rs.getString("timestamp")
                ));
            }
        } catch (SQLException e) {
            throw new RuntimeException("Error fetching flagged submissions: " + e.getMessage(), e);
        }
        return list;
    }
}
```

### ICU_P4_Code_and_Tests/baseline/src/main/java/edu/icu/model/Student.java

```java
package edu.icu.model;

public class Student {
    private final String studentId;
    private final String firstName;
    private final String lastName;
    private final String email;
    private final String section;
    private final String refImagePath;

    public Student(String studentId, String firstName, String lastName, String email, String section, String refImagePath) {
        this.studentId = studentId;
        this.firstName = firstName;
        this.lastName = lastName;
        this.email = email;
        this.section = section;
        this.refImagePath = refImagePath;
    }

    public String getStudentId() { return studentId; }
    public String getFirstName() { return firstName; }
    public String getLastName() { return lastName; }
    public String getEmail() { return email; }
    public String getSection() { return section; }
    public String getRefImagePath() { return refImagePath; }

    @Override
    public String toString() {
        return String.format("[%s] %s %s | Email: %s | Section: %s",
                studentId, firstName, lastName, email, section);
    }
}
```

### ICU_P4_Code_and_Tests/baseline/src/main/java/edu/icu/model/Submission.java

```java
package edu.icu.model;

public class Submission {
    private final int id;
    private final String studentId;
    private final String status;
    private final double matchScore;
    private final String overrideReason;
    private final String liveImagePath;
    private final String timestamp;

    public Submission(int id, String studentId, String status, double matchScore,
                      String overrideReason, String liveImagePath, String timestamp) {
        this.id = id;
        this.studentId = studentId;
        this.status = status;
        this.matchScore = matchScore;
        this.overrideReason = overrideReason;
        this.liveImagePath = liveImagePath;
        this.timestamp = timestamp;
    }

    public int getId() { return id; }
    public String getStudentId() { return studentId; }
    public String getStatus() { return status; }
    public double getMatchScore() { return matchScore; }
    public String getOverrideReason() { return overrideReason; }
    public String getLiveImagePath() { return liveImagePath; }
    public String getTimestamp() { return timestamp; }

    @Override
    public String toString() {
        return String.format("Log #%d | Student: %s | Status: %s | Score: %.2f | Reason: %s | Time: %s",
                id, studentId, status, matchScore,
                (overrideReason == null || overrideReason.isEmpty() ? "N/A" : overrideReason),
                timestamp);
    }
}
```

### ICU_P4_Code_and_Tests/baseline/src/main/java/edu/icu/service/ImageMatchService.java

```java
package edu.icu.service;

import java.io.File;
import java.io.IOException;
import java.nio.file.Files;
import java.util.Arrays;

public class ImageMatchService {
    public static final double MATCH_THRESHOLD = 0.75;

    /**
     * Compares the reference image file against a provided live capture image file.
     * Returns a similarity score in [0.0, 1.0].
     */
    public double computeSimilarityScore(String refImagePath, String liveImagePath) {
        if (refImagePath == null || liveImagePath == null || liveImagePath.isBlank()) {
            return 0.0;
        }

        File refFile = new File(refImagePath);
        File liveFile = new File(liveImagePath.trim());

        if (!refFile.exists() || !refFile.isFile() || !liveFile.exists() || !liveFile.isFile()) {
            return 0.0;
        }

        try {
            byte[] refBytes = Files.readAllBytes(refFile.toPath());
            byte[] liveBytes = Files.readAllBytes(liveFile.toPath());

            if (refBytes.length == 0 || liveBytes.length == 0) {
                return 0.0;
            }

            if (Arrays.equals(refBytes, liveBytes)) {
                return 1.0;
            }

            int minLen = Math.min(refBytes.length, liveBytes.length);
            int maxLen = Math.max(refBytes.length, liveBytes.length);
            int matchingBytes = 0;

            for (int i = 0; i < minLen; i++) {
                if (refBytes[i] == liveBytes[i]) {
                    matchingBytes++;
                }
            }

            double rawScore = (double) matchingBytes / maxLen;
            return Math.round(rawScore * 100.0) / 100.0;
        } catch (IOException e) {
            return 0.0;
        }
    }

    public boolean isMatchPassed(double score) {
        return score > MATCH_THRESHOLD;
    }
}
```

### ICU_P4_Code_and_Tests/baseline/src/main/java/edu/icu/service/ZipService.java

```java
package edu.icu.service;

import edu.icu.data.DatabaseManager;
import edu.icu.model.Student;
import edu.icu.model.Submission;

import java.io.*;
import java.nio.charset.StandardCharsets;
import java.nio.file.*;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.List;
import java.util.zip.ZipEntry;
import java.util.zip.ZipInputStream;
import java.util.zip.ZipOutputStream;

public class ZipService {
    private final DatabaseManager db;
    private final Path extractedStorageDir;

    public ZipService(DatabaseManager db, String storageDir) {
        this.db = db;
        this.extractedStorageDir = Paths.get(storageDir);
    }

    /**
     * Imports a roster.zip containing roster.csv and photos/<studentId>.jpg (or .png).
     * CSV Format: student_id,first_name,last_name,email,section
     */
    public int importRosterZip(String zipFilePath) throws IOException {
        Path zipPath = Paths.get(zipFilePath.trim());
        /*
        if (!Files.exists(zipPath)) {
            throw new FileNotFoundException("Roster ZIP file not found: " + zipFilePath);
        }
        */

        if (true) {
            throw new FileNotFoundException("Roster ZIP file not found: " + zipFilePath);
        }

        Files.createDirectories(extractedStorageDir);
        Path csvFile = null;

        try (ZipInputStream zis = new ZipInputStream(new FileInputStream(zipPath.toFile()))) {
            ZipEntry entry;
            while ((entry = zis.getNextEntry()) != null) {
                Path outPath = extractedStorageDir.resolve(entry.getName()).normalize();
                if (!outPath.startsWith(extractedStorageDir)) {
                    throw new IOException("Unsafe ZIP entry detected: " + entry.getName());
                }

                if (entry.isDirectory()) {
                    Files.createDirectories(outPath);
                } else {
                    Files.createDirectories(outPath.getParent());
                    Files.copy(zis, outPath, StandardCopyOption.REPLACE_EXISTING);
                    if (entry.getName().endsWith("roster.csv")) {
                        csvFile = outPath;
                    }
                }
                zis.closeEntry();
            }
        }

        if (csvFile == null || !Files.exists(csvFile)) {
            throw new IOException("Invalid roster ZIP: 'roster.csv' not found inside archive.");
        }

        int importedCount = 0;
        List<String> lines = Files.readAllLines(csvFile, StandardCharsets.UTF_8);
        for (int i = 0; i < lines.size(); i++) {
            String line = lines.get(i).trim();
            if (line.isEmpty() || i <= 1) {
                continue;
            }

            String[] parts = line.split(",");
            if (parts.length < 5) {
                continue;
            }

            String studentId = parts[0].trim();
            String firstName = parts[1].trim();
            String lastName = parts[2].trim();
            String email = parts[3].trim();
            String section = "";

            String refPhotoPath = locateReferencePhoto(studentId);
            Student student = new Student(studentId, firstName, lastName, email, section, refPhotoPath);
            db.upsertStudent(student);
            importedCount++;
        }

        return importedCount;
    }

    private String locateReferencePhoto(String studentId) {
        String[] extensions = {".jpg", ".jpeg", ".png", ".txt"};
        for (String ext : extensions) {
            Path candidate = extractedStorageDir.resolve("photos").resolve(studentId + ext);
            if (Files.exists(candidate)) {
                return candidate.toAbsolutePath().toString();
            }
        }
        return "";
    }

    /**
     * Exports all FLAGGED and ACCEPTED_WITH_OVERRIDE submissions + evidence files into an OCS ZIP package.
     */
    public String exportOcsPackage(String outputDir) throws IOException {
        List<Submission> flaggedList = db.getFlaggedOrOverriddenSubmissions();
        Path outFolder = Paths.get(outputDir.trim());
        Files.createDirectories(outFolder);

        String timestamp = LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyyMMdd_HHmmss"));
        Path exportZipPath = outFolder.resolve("OCS_Evidence_Export_" + timestamp + ".zip");

        try (ZipOutputStream zos = new ZipOutputStream(new FileOutputStream(exportZipPath.toFile()))) {
            StringBuilder reportCsv = new StringBuilder();
            reportCsv.append("log_id,student_id,status,match_score,override_reason,timestamp\n");

            int startIndex = (flaggedList.size() > 1) ? 1 : 0;

            for (int i = startIndex; i < flaggedList.size(); i++) {
                Submission sub = flaggedList.get(i);
                reportCsv.append(String.format("%d,%s,%s,%.2f,,%s\n",
                        sub.getId(), sub.getStudentId(), sub.getStatus(),
                        sub.getMatchScore(), sub.getTimestamp()));
            }

            ZipEntry reportEntry = new ZipEntry("ocs_flagged_report.csv");
            zos.putNextEntry(reportEntry);
            zos.write(reportCsv.toString().getBytes(StandardCharsets.UTF_8));
            zos.closeEntry();
        }

        return exportZipPath.toAbsolutePath().toString();
    }
}
```

### ICU_P4_Code_and_Tests/source_manifest.json

```json
{
  "repository": "sahu0037/CSCI-4801-Fall26-ICU",
  "source": "GitHub connector fetch_file",
  "files": [
    {
      "path": ".gitignore",
      "git_blob_sha": "524f0963bd1d8c6149eb6f2dc52a5fc50c7637ad",
      "size": 290
    },
    {
      "path": "README.md",
      "git_blob_sha": "c46e817a6b599ebce4ad736eabf12d4898b130f5",
      "size": 1955
    },
    {
      "path": "TESTING_GUIDE.md",
      "git_blob_sha": "d167dc29b5bfb7886f9eaeca563439d8566090f5",
      "size": 3025
    },
    {
      "path": "pom.xml",
      "git_blob_sha": "4c9e6616e63b83a7a96b8ca48416a4f64e78c14a",
      "size": 855
    },
    {
      "path": "src/main/java/edu/icu/Main.java",
      "git_blob_sha": "d5642c037fa696acb5bb2126eae22826d381fa7b",
      "size": 7517
    },
    {
      "path": "src/main/java/edu/icu/SetupSampleData.java",
      "git_blob_sha": "da8a00ab7b74cb1e4018994de6c6cde9a01db19b",
      "size": 4865
    },
    {
      "path": "src/main/java/edu/icu/data/DatabaseManager.java",
      "git_blob_sha": "a91c2d4d3b68d40c73bb2c35a658d02964314471",
      "size": 8141
    },
    {
      "path": "src/main/java/edu/icu/model/Student.java",
      "git_blob_sha": "1fe44fd0d2f2bb2764d97513b26d2242df79966d",
      "size": 1110
    },
    {
      "path": "src/main/java/edu/icu/model/Submission.java",
      "git_blob_sha": "00e772a0d935dc7d7714a23d074e291d8ec4ca50",
      "size": 1443
    },
    {
      "path": "src/main/java/edu/icu/service/ImageMatchService.java",
      "git_blob_sha": "93f9851b10c710b26a90e853e2e99c6bad0db205",
      "size": 1808
    },
    {
      "path": "src/main/java/edu/icu/service/ZipService.java",
      "git_blob_sha": "7fb0c89fe1d5943fff4dd5af5df108525b87f2a7",
      "size": 5314
    }
  ],
  "approved_specification": "Team P2 submission version; specification/provenance.json records source and saved Markdown hashes",
  "commit_sha": "53c3b5e4be0d7d56231cc12577a6230a609b65ae",
  "tree_sha": "4e64fbc0aebe62edf4b19885e429ecb4072f7f81"
}
```

### ICU_P4_Code_and_Tests/specification/EARS_Spec.md

```markdown
# I-C-U Spec

## 1. Accounts and Auth

1. The I-C-U shall store each user account with a username, a password, and exactly one role: Instructor, TA, Departmental Staff, OCS, or Administrator. (R7)
2. When an Administrator creates a user account, the I-C-U shall require a unique username, a password, and a role. (R7, UC5)
3. While no user is signed in, the I-C-U shall display only the sign-in screen. (R8, R10)
4. When a user enters a valid username and password, the I-C-U shall sign the user in and enable only the functions permitted for that user's role. (R8, R9)
5. If a user enters an invalid username or password, then the I-C-U shall deny access and display a sign-in error. (R8)
6. If a user attempts a function not permitted for their role, then the I-C-U shall block the function. (R9)
7. When a user signs out, the I-C-U shall return to the sign-in screen. (R8)
8. The I-C-U shall record the identity of the signed-in user for every action it saves. (R10)

## 2. Exam Setup

1. When an Instructor or TA creates an exam session, the I-C-U shall require a course, a section, and an exam date. (UC3)
2. When an Instructor, TA, or Departmental Staff imports a roster file into an exam session, the I-C-U shall load each student's name, student ID number, section, and accommodations (if any). (R1, R33)
3. If a roster row is missing a name and/or student ID number, then the I-C-U shall skip that row and log it in an import report. (R1)
4. If a roster file contains a student ID number already loaded for that exam session, then the I-C-U shall keep the existing student record and log the duplicate in the import report. (R1)
5. When an Instructor, TA, or Departmental Staff imports photo files, the I-C-U shall map each photo to the student whose ID number matches the file name. (R2, R33)
6. If a photo file name does not match a student ID number on the roster, then the I-C-U shall leave the photo unmapped and log it in the import report. (R2)
7. When an accommodation is imported, the I-C-U shall store the accommodation type and the match criteria that accommodation exempts. (R32)
8. When an exam session is created, the I-C-U shall set the match level to 100%, the alert sound to off, and flagged exams to require instructor review. (R18, New defaults)
9. When an exam session is created, the I-C-U shall split the match level allocation equally across the configured match criteria: ID card, information on file, and presenter photo where a camera is connected. (R4)
10. When the Instructor sets the match level, the I-C-U shall accept a whole-number percentage from 0 to 100. (R3)
11. When the Instructor saves a new set of allocation values, the I-C-U shall only accept it if the allocations total 100%. (R5)
12. When the Instructor sets the override policy, the I-C-U shall store whether TAs may accept flagged exams or flagged exams must wait for instructor review. (R6)
13. When the Instructor turns the alert sound on or off, the I-C-U shall store the setting for that exam session. (R18)
14. If a TA or Departmental Staff attempts to change the match level, allocation, override policy, or alert sound, then the I-C-U shall block the change. (R9, UC3)

## 3. Peripherals and Offline Operation

1. The I-C-U shall perform all core functions using only a display, a mouse, and a keyboard. (R29)
2. The I-C-U shall perform all core functions without a network connection. (General Qualities)
3. The I-C-U shall move data onto and off the device only by file import and file export. (General Qualities)
4. When the Administrator turns an optional peripheral (camera, ID card reader, student-facing display, or audio output) on or off, the I-C-U shall apply the change. (R29)
5. If an enabled peripheral stops working or is disconnected during an exam session, then the I-C-U shall treat it as not connected for the rest of the session, notify the TA, and continue with manual entry. (R30, R22)
6. If the camera becomes unavailable during an exam session, then the I-C-U shall spread the presenter photo allocation across the remaining criteria in proportion to their current allocations and indicate to the TA that this happened. (R5, R30)
7. When an exam session is opened for collection with a camera connected and the presenter photo criterion has no allocation, the I-C-U shall give the presenter photo criterion an equal share of the allocation, reduce the remaining criteria in proportion to their current allocations so the total stays 100%, and indicate to the TA that this happened. (R4, R5, R29)

## 4. Exam Submissions

1. While no Instructor or TA is signed in with an exam session open for collection, the I-C-U shall not accept submissions. (R10)
2. When the TA starts a new submission, the I-C-U shall prompt for the exam, the ID card, and (where a camera is connected) the presenter photo. (R11–R13)
3. Where a camera is connected, when the TA scans the exam, the I-C-U shall read the name and student ID number written on it. (R11)
4. Where a card reader or camera is connected, when the TA scans the ID card, the I-C-U shall read the name and student ID number from the card. (R12)
5. Where a camera is connected, when the TA scans the ID card, the I-C-U shall capture the card's photo. (R12)
6. Where a camera is connected, when the TA selects capture, the I-C-U shall take one photo of the presenter. (R13)
7. Where no camera or card reader is connected for a step, the I-C-U shall provide fields for the TA to enter the name and student ID number manually. (R22)
8. If the I-C-U cannot read the text on the exam or ID card, then the I-C-U shall let the TA enter it manually and record that manual entry was used. (R22)
9. When the TA selects redo for a step, the I-C-U shall repeat only that step, mark the earlier attempt as replaced, and keep it in the record. (R21)
10. The I-C-U shall take photos only on TA action during a submission and shall not record video. (General Qualities)

## 5. Matching

1. When all inputs for a submission are captured, the I-C-U shall evaluate each configured criterion against the exam owner identified on the exam. (R14)
2. The I-C-U shall count the ID card criterion as matched when the card's student ID number and name equal the exam owner's. (R14)
3. The I-C-U shall count the information on file criterion as matched when the name and student ID number on the exam belong to the same student on the roster. (R4, R14)
4. Where a camera is connected, the I-C-U shall count the presenter photo criterion as matched when on-device face comparison finds the presenter photo matches the exam owner's official photo. (R14)
5. The I-C-U shall compare names ignoring case, extra spaces, and punctuation. (R14)
6. The I-C-U shall calculate the match percentage as the sum of the allocations of all matched criteria. (R5)
7. Where a camera is connected, if the exam owner has no official photo on file, then the I-C-U shall compare the presenter photo to the ID card photo and show the TA that the official photo is missing. (R15)
8. Where no camera is connected, the I-C-U shall show the TA the exam owner's official photo, or show that the official photo is missing if none is on file, and require the TA to record a manual identity check before showing the result. (R15, R22)
9. While the exam owner has an active accommodation, the I-C-U shall exclude the criteria that accommodation exempts and spread their allocation across the remaining criteria in proportion. (R32)
10. If every criterion is excluded for a submission, then the I-C-U shall require the TA to record a manual identity check and base the result on that check alone. (R32)
11. The I-C-U shall display the result within 10 seconds of the last scan or entry for 95% of submissions. (General Qualities)

## 6. Results and Flag Handling

1. When the match percentage is at or above the match level and no flag condition applies, the I-C-U shall display "Match" to the TA and allow the TA to accept the exam. (R16, R17)
2. When the match percentage is below the match level, the I-C-U shall display "Flagged" and a flag alert to the TA. (R16, R19)
3. If the same student ID number already has an accepted submission or one awaiting instructor review in the exam session, then the I-C-U shall flag the new submission. (R20)
4. If a connected camera fails to produce a usable photo, then the I-C-U shall flag the submission and allow the TA to record a manual identity check. (R22)
5. When a submission is flagged, the I-C-U shall show the TA each criterion that did not match, its allocation, and any other flag reason. (R16)
6. While the exam owner has an active accommodation, the I-C-U shall show the TA the accommodation type, but not its reason, with the result. (R32)
7. Where audio output is connected and the alert sound is on, when the match percentage is below the match level, the I-C-U shall play an alert sound. (R18)
8. When the TA dismisses a flag alert, the I-C-U shall close the alert and keep the submission flagged. (R19)
9. While a flagged submission is unresolved, the I-C-U shall not start the next submission. (R23)
10. While the override policy allows TA overrides, when the TA accepts a flagged submission, the I-C-U shall require an override reason. (R6, R23)
11. When the TA saves a flagged submission as "needs instructor review", the I-C-U shall record it and allow the next submission to start. (R23)
12. When a submission is accepted or saved for review, the I-C-U shall tell the presenter only that their exam was received, on the student-facing display where connected, otherwise by prompting the TA to tell them. (R17)
13. The I-C-U shall never show match scores, photos, flags, or accommodation details on the student-facing display. (General Qualities)
14. If the override policy requires instructor review and the TA attempts to accept a flagged submission, then the I-C-U shall block the acceptance. (R6, R23)
15. If the TA records a manual identity check that does not confirm the presenter is the exam owner, then the I-C-U shall flag the submission. (R16, R22)

## 7. Student Lookup

1. When a TA, Instructor, Departmental Staff, or OCS user enters a name or student ID number, or scans an ID card where a card reader or camera is connected, the I-C-U shall search the loaded rosters. (R31)
2. When the search finds more than one student, the I-C-U shall list all matches for the user to choose from. (R31)
3. If the search finds no student, then the I-C-U shall report that no match was found and prompt the user to search again. (R31)
4. The I-C-U shall show in lookup results only the fields the user's role is permitted to see. (R9, R31)

## 8. Records

1. When a submission is accepted or saved for review, the I-C-U shall record the exam owner, timestamp, result, match percentage, criterion breakdown, TA, override reason, manual entries, manual identity checks, and photos taken. (R24)
2. Except as permitted by 8.5, the I-C-U shall prevent any user from modifying or deleting a saved record or photo. (General Qualities)
3. When a later decision or retried step changes a submission, the I-C-U shall add it as a new record entry and keep the original. (R21, R26)
4. The I-C-U shall show, for each exam session, which roster students have and have not handed in an exam. (R25)
5. When the Administrator removes records for an exam session after its retention period ends, the I-C-U shall delete them and record the removal. (General Qualities)
6. If the Administrator attempts to remove records before the retention period ends, then the I-C-U shall block the removal. (General Qualities)
7. When the Administrator sets the record retention period, the I-C-U shall store it and treat each exam session's retention period as ending that long after the session's exam date. (General Qualities)

## 9. Post-Exam

1. When an Instructor or TA opens an exam session, the I-C-U shall list its flagged and overridden submissions with the date and time, failed criteria, and match percentage of each. (R26, UC4)
2. When the Instructor confirms or clears a flag, the I-C-U shall add the decision to the record as a new entry. (R26)
3. When the Instructor clears the flag on a submission awaiting review, the I-C-U shall mark the submission accepted. (R26)
4. If a TA attempts to confirm or clear a flag, then the I-C-U shall block the action. (R26)
5. When the Instructor marks a flagged submission for OCS review, the I-C-U shall make its records visible to OCS users. (R28)
6. While an OCS user is signed in, the I-C-U shall show only submissions marked for OCS review. (R28, UC4)
7. The I-C-U shall show only the accommodation type, never its reason, in records viewed after intake. (R32, General Qualities)
8. When the Instructor exports an exam session's records, the I-C-U shall write them, with their photos, to a file at the location the Instructor selects. (R27)
```

### ICU_P4_Code_and_Tests/specification/provenance.json

```json
{
  "team_repository": "MJrands/csci_4801_group_14",
  "snapshot_commit": "dbb07c080346f5ad23fe23db2b9633f0062bfa1b",
  "files": [
    {
      "file": "EARS_Spec.md",
      "source_url": "https://github.com/MJrands/csci_4801_group_14/blob/dbb07c080346f5ad23fe23db2b9633f0062bfa1b/project_deliverables/project_2/EARS%20Spec.md",
      "sha256": "b816fa4968f19295ffdfa82b25dbcedd3b3ce09d4ee13aa8f161e67653322b0c",
      "bytes": 12856
    },
    {
      "file": "requirements_document.md",
      "source_url": "https://github.com/MJrands/csci_4801_group_14/blob/dbb07c080346f5ad23fe23db2b9633f0062bfa1b/project_deliverables/project_2/requirements_document.md",
      "sha256": "15998379dc0a721024882437397be5a52d8664ba7a77ea372f98ecec5893ec49",
      "bytes": 21886
    }
  ],
  "method": "Read submitted team repository Markdown through signed-in GitHub file view; no Java baseline changes.",
  "note": "The submitted EARS Spec.pdf is listed as 82.5 KB both in the user Canvas screenshot and the team submission directory. The Canvas attachment itself was not downloaded or hash-compared.",
  "reviewed_at": "2026-12-14T17:02:28-06:00"
}
```

### ICU_P4_Code_and_Tests/specification/requirements_document.md

```markdown
**Deliverable**

**To:** CSCI4801, All Students

**From:** Wendt

**Date:** 9/21/2026

**Re:** Project Deliverable 1, ICU User Requirements.

## The Problem

In the before times, exams were delivered on paper, in person. Students would file into examination rooms with desks set apart. Pencil on paper answers were written across every field and course at the university. Then, the digital revolution. High-stakes exams went away in favor of low-stakes quizzes. In person fell out of favor and online exams became more prevalent. Even take-home exams become the norm for some courses. Then….AI came.

We stopped worrying about the difficulties and dangers of paper exams, since everything was moving online. Now, instructors are pulling students back into the classroom. We need to know that the students can actually do the work and make their own solutions. Writing with pencil on paper seems to be the easiest way to combat the digital assistance students might otherwise employ. But, we are back to the same old problems we thought we had avoided.

How do instructors recognize students when they turn in their exam? There are hundreds of students in some lecture sections, with many not attending in person except for exam day. How do we better protect against someone walking in and taking an exam on behalf of someone else?

## Essence of our task

Your mission, should you choose not to fail the assignment(s), is to document the solution’s requirements and provide the design for a stand-alone system that allows the stakeholders to complete their tasks. In essence, it should:

- Use the exam to identify information of the student that would receive credit
- Use a student ID card to identify information about the person submitting the exam
- Use digital sources for additional information about the student
- Use cameras to identify information about the exam and person submitting
- Combine the information presented and gathered to determine the likelihood that the person presenting the exam is the student it will be credited to.

## Identity Certification for Universities (I-C-U, aye-see-you)

Here you will get a set of informal “user requests” of what this system shall do. Note that this is purposely incomplete and vague, and the assignment is to sort it all out. This will evolve as the project progresses.

Users: Instructors, TAs, students, fellow students, departmental staff, OCS, system administrators

The system shall…

1. Allow the user to add roster info
2. Allow the user to add photo files
3. Allow the user to gather information from the exam presented
4. Allow the user to compare provided information with presented information
5. Allow the user to retry any verification step
6. Sound an alert if the person presenting the exam does not match the provided details to some reasonable threshold
7. Track exam submission and acceptance, including who accepted the exam
8. Allow the system to have optional components

## System Requirements Specification (SRS): Identity Certification for Universities (I-C-U)

### 1. Purpose

When a student hands in a paper exam, I-C-U helps the TA collecting it confirm that the person handing it in is actually the student who will get credit for it. It does this by comparing the name and ID number on the exam, the student’s ID card, a photo taken at the desk (when a camera is connected), and the information the university already has on file. If something does not match, the system flags the exam for the TA, and instructors and OCS can review these flags after the exam.

Physically, I-C-U is a single stand-alone device that sits at the exam turn-in desk, and all users use this same device. The device is not connected to the internet and so all core functions work offline; data is moved onto and off the device by importing and exporting files. The only guaranteed peripherals are a display, a mouse, and a keyboard. Cameras (one or more), ID card readers, a second student-facing display, and audio output are optional peripherals. This document outlines what functionality the system must provide for its users.

### 2. Users

| **User** | **System Interaction** |
| --- | --- |
| **Instructor** | Set up the exam, configure the match level, review flagged exams. |
| **Teaching Assistant (TA)** | Set up the exam, collect exams at the desk, check each student, and handle any flags. |
| **Student** | Hand in their exam and ID card, have their photo taken (when a camera is connected), and know their exam was received. |
| **Fellow students** | Not direct users. Their privacy must be protected while they wait in line. |
| **Departmental staff** | Load the class list, student photos, and accommodation information onto the device before exam day. |
| **OCS** | View records for a flagged exam on the device when investigating possible cheating. |
| **System administrator** | Set up user accounts and turn optional peripherals on or off. |

### 3. Use Cases

**UC1** Student Submits a Good Exam

- ***Users:*** TA/Instructor, Student, Fellow Students
- ***Goal:*** The instructor or TA is told that the exam has no issues
- ***Flow:***
  1. The student provides their identification information and the TA enters it into the ICU
  2. The instructor or TA is told that the exam has no identity concerns
  3. The next student is ready to submit their information

**UC2** Student Submits a Flagged Exam

- ***Users:*** TA/Instructor, Student, Fellow Students
- ***Goal:*** The instructor or TA is silently alerted of the flagged exam without the student or fellow students being aware.
- ***Flow:***
  1. The student provides their identification information and the TA enters it into the ICU
  2. The flag is shown silently on the TA’s screen, without the student and fellow students knowing
  3. The ICU records the flag for the exam
  4. The next student is ready to submit their information
- ***Alternate Flow #1:***
  1. The student provides their identification information and the TA enters it into the ICU
  2. The instructor turned on the alert sound, so an alert sound plays in addition to the flag shown on the TA’s screen
  3. The ICU records the flag for the exam
  4. The next student is ready to submit their information

**UC3** Instructor, TA, or Departmental Staff configures an exam

- ***Users:*** Instructor, TA, Department Staff
- ***Goal:*** The instructor or TA is able to configure an upcoming exam
- ***Flow:***
  1. The instructor is able to create a new exam, set the section, upload the roster, and upload/load any additional student information (pictures, IDs)
  2. The instructor configures the match percentage threshold for identity flagged exams
- ***Alternate Flow #1:***
  1. The TA is able to create a new exam, set the section, upload the roster, and upload/load any additional student information (pictures, IDs)
  2. The TA is unable to configure the match percentage threshold for identity flagged exams
- ***Alternate Flow #2:***
  1. The Department Staff is able to upload additional student information to existing exams created by TAs/Instructors such as student profile pictures, student rosters, and accommodation information, and pre-load it onto the I-C-U device.
  2. The Departmental Staff is unable to configure the match percentage threshold for identity flagged exams

**UC4** Reviewing Flagged Exams

- ***Users:*** Instructor, TA, OCS
- ***Goal:*** The Instructor, TA, or OCS staff are able to review flagged exams
- ***Flow:***
  1. The Instructor or TA are able to view a previous exam for flagged exams
  2. All flagged exams are viewable from the exam with a date and time of the exam and flag
  3. The flagged exam lists what was flagged, what the match percentage on the exam was, and where the concerns are
  4. The Instructor can mark the exam for OCS review for academic dishonesty
- ***Alternate Flow #1:***
  1. OCS signs in to the I-C-U device and sees the exams marked for OCS review
  2. OCS is able to pull up the flagged exam and review the submitted information for academic dishonesty

**UC5** Creating ICU Users

- ***Users:*** Administrators
- ***Goal:*** The system Administrators are able to create users with permissions of Instructor, Teaching Assistant (TA), Departmental Staff, OCS Staff, and Administrators
- ***Flow:***
  1. The Administrator is able to create an account for a new user with a username and password
  2. The Administrator is able to designate a User role of Instructor, TA, Departmental Staff, OCS staff, or Administrator

**UC6** Logging In

- ***Users:*** Administrator, Instructor, TA, Departmental Staff, OCS Staff
- ***Goal:*** Users are able to log in with their account to the ICU
- ***Flow:***
  1. The user logs in with their username/password provided by the administrator
  2. The user is logged in and only allowed to act within their permissions

**UC7** Looking Up a Student

- ***Users:*** TA, Instructor, Departmental Staff, OCS Staff
- ***Goal:*** The user finds a student’s information from any one piece of identifying information
- ***Flow:***
  1. The user enters or scans one piece of identifying information: name, student ID number, or ID card
  2. The ICU shows the matching student’s information that the user’s role is allowed to see
- ***Alternate Flow #1:***
  1. The information matches more than one student, and the ICU lists all matches to choose from
- ***Alternate Flow #2:***
  1. No student matches, and the ICU says so and lets the user search again

### 4. Keywords

- **Exam owner:** The student whose name and ID number are written on the exam, and who will get credit for it.
- **Presenter:** The person physically handing the exam in at the desk.
- **TA (at the desk):** Where this is used in context of collecting exams, "TA" refers to whoever is collecting exams at the desk. This is usually a TA, but it could also be an instructor.
- **Match level:** How closely the presenter must match the exam owner before the exam is accepted without a flag. Configured by the instructor.
- **Flag:** A warning that the presenter may not be the exam owner.
- **Override:** When a TA accepts a flagged exam anyway and records why.

### 5. What the System Must Do

#### 5.1 Before the Exam

**R1** The system shall allow staff, the instructor, or a TA to load and manage the class roster for an exam from standard file formats or roster files exported from the LMS, including each student’s name, student ID number, section, and any exam accommodation.

**R2** The system shall allow staff, the instructor, or a TA to add an official photo for each student, such as the student’s ID card photo from university records, including batch upload of student photo files linked to student ID numbers.

**R3** The system shall allow the instructor to set the match level, from 0% to 100%, for each exam session. A match below this level shall produce a “Flagged” result.

**R4** The system shall set a default percentage allocation that is spread equally across all configured match criteria: the ID card, the presenter’s photo, and the information on file (the name and ID number on the exam belong to the same student on the roster). The exam itself is not a distinct criterion; its name and ID number identify the exam owner that each criterion is compared against. The presenter’s photo criterion is configured only when a camera is connected. The ID card and information on file criteria are always configured, since their details can be entered manually (R22).

**R5** The system shall allow the Instructor to configure a new percentage allocation across all configured match criteria (R4) that totals 100%. The match percentage shall be the sum of the allocations of each criterion that matches the exam owner. If a criterion becomes unavailable during an exam session (R30), the system shall spread its allocation across the remaining criteria in proportion to their current allocations, so the total stays 100%, and show the TA that this happened.

**R6** The system shall allow the instructor to choose whether TAs may accept a flagged exam immediately, or whether flagged exams must wait for the instructor to review them.

**R7** The system shall allow the system administrator to create user accounts and give each person a role (instructor, TA, staff, OCS, or administrator).

**R8** The system shall require created users to sign in before using the I-C-U.

**R9** The system shall limit user functionality to their role permissions.

**R33** The system shall allow Departmental Staff to pre-load course data and reference photo databases onto the I-C-U device before the exam.

#### 5.2 When a Student Hands In an Exam

**R10** The system shall require the TA to sign in to I-C-U before collecting exams, so every action is associated with a person.

**R11** When a camera is connected, the system shall read the student’s name and ID number from the exam. Otherwise, the TA enters them manually (R22).

**R12** When a card reader or camera is connected, the system shall read the name and ID number from the student ID card the presenter hands over; when a camera is connected, it shall also capture the card’s photo. Otherwise, the TA enters them manually (R22).

**R13** When a camera is connected, the system shall take a photo of the presenter.

**R14** The system shall compare the ID card, the presenter’s photo, and the information on file against the exam owner identified on the exam, using the configured match criteria (R4), and decide whether the presenter matches the exam owner at or above the match level.

**R15** If a student has no official photo on file, the system shall compare the presenter’s photo to the ID card photo only, and show the TA that the official photo was missing.

**R16** The system shall show the TA either “Match” or “Flagged”, where “Flagged” is displayed on any ICU check that is under the configured match level or is flagged under R20 or R22, except for differences explained by an accommodation (R32). When flagged, it shall show the breakdown of which details did not match, and their weight on the result.

**R17** When the result is a match, the system shall allow the TA to accept the exam. For every submission, matched or flagged, the system shall tell the presenter only that their exam was received: on the student-facing display when one is connected, or otherwise by the TA telling them.

**R31** The system shall allow a signed-in user to look up a student in the loaded rosters by any one piece of identifying information: name, student ID number, or ID card (if a card reader or camera is connected). The system shall list all students that match (if there are multiple) or report that no match was found. Results shall show only what the user’s role is allowed to see (R9).

**R32** When the exam owner has an active accommodation recorded on the roster, the system shall discreetly show the accommodation type to the TA with the result (e.g., “Authorized Scribe / Alternate Testing Location”). Differences the accommodation explains, such as an exam written by a scribe or handed in by a testing-center proctor, shall not flag the submission on their own; the criteria they affect are excluded from the match percentage, with their allocation spread across the remaining criteria as in R5. The indicator shall show the accommodation type only, not the reason for it.

#### 5.3 When an Exam Is Flagged

**R18** When audio output is connected and the alert sound is turned on, the system shall sound an alert to the TA when the presenter does not meet the match level. The alert sound shall be off by default so flags stay silent (UC2), and the instructor may turn it on or off.

**R19** The system shall display an alert and show a flag to the TA when the presenter does not meet the match level. The system shall allow the TA to dismiss the alert.

**R20** The system shall flag a new submission if the same student ID number already has an accepted submission or a submission awaiting instructor review in the same exam session. Retrying a step within the current submission shall not count as a new submission.

**R21** The system shall allow the TA to redo any single step (re-read the exam, re-read the ID card, or retake the photo) without starting over. Earlier attempts are kept in the record and marked as replaced.

**R22** If the system cannot read text from the exam or student ID card, or the needed camera or card reader is not connected, it shall allow the TA to enter the required text manually and record that manual entry was used. If a connected camera cannot capture a required photo, the system shall flag the submission and allow the TA to record a manual identity check and accept it when authorized under R6, or mark it “needs instructor review.” If no camera is connected, the system shall show the TA the official photo and require the TA to record a manual identity check; this alone shall not flag the submission. A camera that stops working or is disconnected during a session is treated as not connected from that point on (R30); “cannot capture” applies only when a working camera fails to produce a usable photo.

**R23** Before starting the next student’s submission, the system shall require the TA to either accept a flagged submission with an override and a provided reason when allowed by the instructor (R6), or save it as “needs instructor review.” Saving a submission as “needs instructor review” shall allow the TA to continue without waiting for the instructor’s decision.

#### 5.4 Keeping Records

**R24** The system shall record every exam handed in, including who the exam belongs to, when it was handed in, the result, which TA accepted it, any override reason, and any photos taken.

**R25** The system shall show which students on the roster have and have not handed in an exam.

#### 5.5 After the Exam

**R26** The system shall allow the instructor to review all flagged and overridden exams and either confirm or clear each flag. TAs may view flagged exams but not confirm or clear them. Each confirmation or clearing shall be added to the record as a new entry, keeping the original.

**R27** The system shall allow the instructor to view and save a copy of the records for an exam.

**R28** The system shall allow the instructor to mark the records for a flagged exam for OCS review, and allow OCS to view them when they sign in to the device.

#### 5.6 Optional Equipment

**R29** The system shall work with only the guaranteed peripherals (a display, mouse, and keyboard). Cameras (one or more), ID card readers (NFC, RFID, or HID), a second student-facing display, and audio output shall be supported as optional plug-in peripherals that the system administrator can turn on or off.

**R30** If a piece of optional equipment stops working or is disconnected, the system shall keep working using the guaranteed peripherals and manual entry (R5, R22).

### 6. General Qualities

- **Fast:** Checking one student must take 10 seconds or less from the last scan or entry to the result, for 95% of submissions, so lines do not back up in large classes.
- **Intuitive:** A TA must be able to use the device with little or no training, and the Match/Flagged result must be readable at a glance.
- **Works offline:** The system must perform all core functions with no network connection, using the information loaded before the exam. Data enters and leaves the device only by importing and exporting files.
- **Private:** Match scores, official photos, flags, and accommodation details must not be readable by the presenter or people in line. If a second, student-facing display is connected (R29), it must never show any of these. The system shall take photos only when an exam is handed in and must not record video of the room or the line.
- **Least privilege:** People are required to see only what their role needs. Students and fellow students must not see any records. Accommodation information is visible only to staff, the instructor, and the TA at intake; records viewed later, including by OCS, show only the accommodation type (R32).
- **Record authenticity:** No one, including the instructor and administrator, shall alter or delete exam records or photos once saved. Later decisions and retried steps (R21) are added as new entries. Records may be removed only by an administrator after the university’s retention period for that exam session has ended, and the removal itself is recorded.

### 7. Exclusions

To keep the system focused and lightweight, the following are out of scope:

- Grading exams or storing exam answers.
- Deciding whether a student cheated. The system only raises flags; people make the decisions.
- Handwriting analysis or comparing against a student’s past work. Reading the name and ID number written on the exam (R11) is not handwriting analysis.
- Checking identity at the start of the exam. I-C-U is used only when exams are handed in.
- Network and internet connectivity. This may be a future feature, along with direct LMS import (R1).

### Traceability Chart

U1–U8 are the numbered user requests above. OC is the owners' clarifications from the P2 writeup; C is P1 corrections.

| Req | Source |
| --- | --- |
| R1 | U1, UC3, C |
| R2 | U2, UC3, C |
| R3 | U6, UC3 |
| R4 | U4, UC3 |
| R5 | U4, UC3 |
| R6 | UC2, UC3 |
| R7 | UC5 |
| R8 | UC6 |
| R9 | UC6 |
| R10 | U7, UC1, UC2 |
| R11 | U3, UC1 |
| R12 | U4, UC1 |
| R13 | U4, UC1 |
| R14 | U4, UC1, UC2 |
| R15 | U4, UC1 |
| R16 | UC1, UC2 |
| R17 | UC1, UC2 |
| R18 | U6, UC2 |
| R19 | U6, UC2 |
| R20 | UC2 |
| R21 | U5 |
| R22 | U5, U8 |
| R23 | U7, UC2 |
| R24 | U7 |
| R25 | U7 |
| R26 | UC4 |
| R27 | UC4 |
| R28 | UC4 |
| R29 | U8, OC (optional peripherals) |
| R30 | U8 |
| R31 | UC7, OC (lookup) |
| R32 | C |
| R33 | UC3, C, OC (single device) |
```

## File listing

| File | Bytes | SHA-256 |
| --- | --- | --- |
| `ICU_P4_Code_and_Tests/README.md` | 2679 | `f485e73d6a14aa71d39bd0400221fa4a1731b42f0f3933a504fa07f06beb7e6d` |
| `ICU_P4_Code_and_Tests/SUBMISSION_SHA256.json` | 182439 | `4a8292232926376a43d91394117cc3dd180286a96e4c214c7626b1904b776955` |
| `ICU_P4_Code_and_Tests/assessment/dependency-lock.json` | 736 | `eefc5a244d742363929925cf6598adac5ec59481f2c2ab692f2b5d05dcca66d9` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/observations.txt` | 67 | `42b21e3df52b7f2eab3fbdc6d2482f42c1100174390e0c84b1200c3abbf3bddf` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-01/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/observations.txt` | 167 | `492f74a739256a6ac65d144deb3fc34acaaeadead23356d990d469f201f75fa4` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-02/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/observations.txt` | 167 | `d95554b3ad44e678f2a9c2ba6b07eae6befa0683023f999114137f4b5dd012a9` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-03/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/observations.txt` | 167 | `15f8d8668f841a4da4e07a1fb9f74aae90c8628ec2a9de623c9470fd1e05dfb6` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-04/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/observations.txt` | 151 | `c8589d84eae8b497a749c0764178d025da28cfb75e9fde4ff1a901a2c567a63c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-05/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/observations.txt` | 167 | `eb163399fa20a0926e4ee97ce6fac2802c9822158db4d37af5010cd058284669` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-06/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/observations.txt` | 168 | `ebefa93228d513d5d5eade2757e6a2a06c35b421df8a2c72fc6bc9c4e1b535b4` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-07/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/icu.db` | 20480 | `443546833be984d8ff7ede40a62b88ab3e683a367a970707e4a6518443b5735d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/observations.txt` | 232 | `dfcb7492a28d95c88e766a1fec3e536aa6ccea168c9cc1dc09e3a2014682fcc3` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-08/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/icu.db` | 20480 | `44929701bf2d305fc16a8a9c9616593e345c61b18e7d9a45d448abad3dc4c42e` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/observations.txt` | 243 | `45ff7e33fad08b87c451dfc7796bb998d1ceff776305837a77c662e293e9b789` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-09/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/icu.db` | 20480 | `a72d734620d4366816ef3cb507756c15481c8632f307226e295ef5ecec9c3159` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/observations.txt` | 241 | `02075a27e0433bcfc8168d98ebe6794a3266225a97ab2f0a99c0815358976f9d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-10/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/icu.db` | 20480 | `d5a9f5edacdb1e3b0d9b2952dd1a3cf96d4665a6e5b0d258bb72e079a7277046` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/observations.txt` | 252 | `1f430faf20d24a97e77d5deb724c935541a277af2a366c39d737c47b7b075d26` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-11/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/icu.db` | 20480 | `555595575c00ff2b5d428f512fecb79b7337b9fa28f51c87971ecbc95195d8b8` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/observations.txt` | 237 | `c2180c7b31abb472f7eb57de75dc144151fb77c6914e519dd169cce8f9aaddd2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-12/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/icu.db` | 20480 | `ce926c9ef54abcdc531d10be009ce39b79c0d83cdb40b9d140716de8da722885` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/observations.txt` | 237 | `eac81cd21745a70b881de4efdf90df3963c47bb9da9dba22f268b7804a360593` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-13/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/icu.db` | 20480 | `fe9332523fdfb09602418d48b13496cd6ecf650fedd32011f73674738c4f0c6f` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/observations.txt` | 240 | `85a486481724013e742ed27f10f6c30591a686a43bc292cdcadc77799e02567f` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-14/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/icu.db` | 20480 | `a8248bc8a6e7da844be358b55d981adb4c336ac562eeb7b84d4967e827bbc25e` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/observations.txt` | 250 | `b337b687c8631fbbc29677a81e017532f25ffdee75260c32b25948e1c309b02b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-15/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/icu.db` | 20480 | `04a19ffcdf167702503c62c6a3cb4526fa70d9b5f9e187c2c4d8683de3a9dfee` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/observations.txt` | 237 | `e3988c936e5cba96f44e475f299fcb6149fe12bd02cb48fffd17394ffa0b8911` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-16/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/icu.db` | 20480 | `4797ae8826878fb59b9cab1f40d38efa38151a2a382d96168a368f00b3b7e263` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/observations.txt` | 241 | `9d99e45b9a99c019e6be55c8ccac2f0daaf180f11ecd49a9c3db8bcc63bea499` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-17/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/icu.db` | 20480 | `c1e2e6be4ff465f5abe37c2d9ab2fa0d410381f800a8c95b2d3997df1645c5aa` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/observations.txt` | 236 | `8e5b371de3e122f37e1cb80a2ec1e108729a47c5b0885619c8607cae4f8ed31d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-18/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/observations.txt` | 59 | `fdd8550dfe464688ed5fcec61f6822b8e8e9ff8bcdcc29b1e2c56006dd9aedb4` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-19/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/a.bin` | 4 | `df3f619804a92fdb4057192dc43dd748ea778adc52bc498ce80524c014b81119` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/b.bin` | 4 | `27ecd0a598e76f8a2fd264d427df0a119903e8eae384e478902541756f089dd1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/observations.txt` | 59 | `5a962c168af3a33f0beb6c2faedc01839d4c402dcfb6fbac792ff6c5bf5de5fd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-20/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/observations.txt` | 88 | `663d9d643d321dae5349b50c1b91978039046faaa8bdc122a56a5b3f95b27793` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-21/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/observations.txt` | 81 | `a4d631be7211887d7c2d98d82172a941dabb71c8693869da4d9555c8287ac336` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-22/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/empty.jpg` | 0 | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/observations.txt` | 81 | `879f81f26175dd2ef2a614b95492ddbb5333b04ba6d1c96ef9aea5c5527c04a3` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-23/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/observations.txt` | 75 | `5ed971b79ba021729cbf2c0cf8392b2a24832050946a81e6c823bbde8e07aca3` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-24/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/observations.txt` | 75 | `ea774edc2107441024cfed6e4b658b62fa02c514359e3976a1e4278942728640` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-25/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/observations.txt` | 74 | `dbf1d4ec73e0f773eae72a2a84d5debd2524b682799b1c0963b37dd0995e6291` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-26/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/a.bin` | 4 | `df3f619804a92fdb4057192dc43dd748ea778adc52bc498ce80524c014b81119` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/b.bin` | 4 | `b40711a88c7039756fb8a73827eabe2c0fe5a0346ca7e0a104adc0fc764f528d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/observations.txt` | 60 | `4a9a253c82e9bacee19748f7491e9a136e3b0c101e73cdd768ff217ffc036471` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-27/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/icu.db` | 20480 | `d65a8a70dd327a74343057e4c6d05a28d65de0435bd020f53767b32f04e612ff` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/observations.txt` | 285 | `06e87abdf8444459838281f558dd5af48ee5e125c9c58d3ac622f974337f1d98` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-28/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/icu.db` | 20480 | `beadb18a24632f7346270d7442b13f0c19067e2395b307c87e9e0e1be9544ed5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/observations.txt` | 359 | `3d1fb32a21c91526bb060a6424960b37667a88dcd0bcf091c1ed2f957490406d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-29/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/icu.db` | 20480 | `726b0afd09e0c67d5fe29b04c2c889f7da6fe44c84e325d4616c588a5d4a6166` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/observations.txt` | 373 | `a0a65933c62cd1e515023b19b97f5fda7850ea9e7d25a5a58a58f65dcf238697` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-30/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/cli-console.txt` | 1462 | `f60aadd4a70593e29179108ab25f933845ad2c4334b1d83d264ca65901519eac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/cli-input.txt` | 77 | `5198bd9ebc48ed2adda98cb8e09ffb87659e3898781c48d724a32277df553cb9` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/icu.db` | 20480 | `e047877c64c5eec6f80ecaa8eb5a0ab0fdb5e2be4264770f68dc5bf436d0b58d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/observations.txt` | 280 | `3bdde8f3ebde7ee9579ce846800b88b0d76c8b39b95dd241e4fbaa38e9a8ce84` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-31/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/cli-console.txt` | 1261 | `30f6677af123d1513f1c4239b06b995cd7204d2e21f6e04218a3a349feb74324` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/cli-input.txt` | 75 | `70330a96b5929aef9693acc46fb845397b16f09c223568fd2905ef321ba45570` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/icu.db` | 20480 | `53384111e93f01aa729b01fee39109680200ada592b44603fee29d4530e3bfda` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/observations.txt` | 301 | `2fc7dba06810a6ea0225531f4ebba58a09da6f721135c089e5522cd4dcf7765b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-32/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/cli-console.txt` | 1318 | `fb69cac1a25fd6fb964366db37dc4718f91aacf1e01ea9d5faef95ffecf36e2f` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/cli-input.txt` | 97 | `9d3c472e3fcf5a8394b71d7f73e7cda73458252a41a5235b17f50ebec211f126` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/icu.db` | 20480 | `c718b46a1194f89c2a5efc04ab3ba4b6fb0d6e4f0b4549ecb9321d79f3fcd785` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/observations.txt` | 311 | `00b423f80342a71156980fa5b9f5864100c4f665cdd0474b01f7abcc31089936` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-33/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/cli-console.txt` | 1520 | `58ced24ed4cde269ade632b0bee80b58070288de20b11b25741116003399f35e` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/cli-input.txt` | 100 | `73f40f1a47cb873d51ee4e17277a251161d6655fe28ce5bbf43a4593d2e84309` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/icu.db` | 20480 | `8e8c206deb79a1f17d2b896f0cf1d165eb389b6575f823c7d3fcda3d471b04e2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/observations.txt` | 294 | `b3e3e8f752a8ee10b532fb288c3c254aa082a14eed4afcd1ce31ad170f77b6ec` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-34/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/cli-console.txt` | 1379 | `7c9ebdf17ef184982f22969f5e68538205130fc0ed6c5e2d1eccdb23677fc158` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/cli-input.txt` | 89 | `528accf7db5c7c7614f1b734b5bb09edca8c33e2f5908a24575c0bd99021313b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/icu.db` | 20480 | `f61e4b6c4582bc34c367f145610a6e36a5a06aaeb7ddb4a51a3d101985e03334` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/observations.txt` | 173 | `a9cafdad9e43a3c222516f51c94beaa511f13497e7c32ae0c2ec45b4012cab23` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-35/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/cli-console.txt` | 1220 | `fe1770fc9d1125dccebebec4081bd4216d217a09f615571d8b926aa8c46289ec` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/cli-input.txt` | 23 | `4ff63ba5b1307569358154e13711baffb36830828af6a0552a74c3fabce473ae` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/icu.db` | 20480 | `a8a6ebc7fcbc52f1e0daca558af3f000eee8c42a81ef5099399a2291ccabf966` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/observations.txt` | 302 | `30a37159ca9768fc83f0cd427b597bf9214b1e49b5afc003103b8784c30c23f9` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-36/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/cli-console.txt` | 1327 | `3389ce863b55ef10e266e4e50e3753b39d1ce79da76c89c4267110a4b7cff618` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/cli-input.txt` | 80 | `708ad76d5024cc1fd69e900af8a1a22527aebbbdf663bc9cde43474c24f3e52b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/icu.db` | 20480 | `1025c9e184989394a95efdfb5820ca6b2f625631cdbf07f779717e2ce5933fbc` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/observations.txt` | 173 | `c24edd8e875ca725dcebc2a49b46620b7e1b1b3700481031e013d83470196c58` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-37/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/cli-console.txt` | 771 | `bc5f5a14e03ef2b343d6f46267f940a719a5a89c9afc2489de0fa445bed965b8` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/cli-input.txt` | 4 | `dce7f8237fbaacc5e341cb6f2a2d9523ec2a36870003d7f18b7ce1ac111d9f27` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/observations.txt` | 76 | `5a605c48f12f5e6475258410377854c6a6fe3ce77cf7169b2599699958dab70e` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-38/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/exports/OCS_Evidence_Export_20261214_045126.zip` | 263 | `a74bfc9d2a28f3a9801a8b1e6b377fe4eabeafc8a8809db6f4cee586ef188742` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/icu.db` | 20480 | `3b7f4de818b7ace9ccd94363d4e4d70309c1391c9b4a8118b0a27c5a25425015` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/observations.txt` | 305 | `f6596bbba3df662699c48878246f9963e3e07ed15d33ad5f10ec88aebd420fb9` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-39/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/exports/OCS_Evidence_Export_20261214_045126.zip` | 277 | `8d40b603d6527f46f445e83b53580d90319ecc7d022cdc96f5d6717a5f075f8f` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/icu.db` | 20480 | `096405db0e6cd04c7143420738345027ea81b8cd74a41399f03016cc79f922cc` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/observations.txt` | 319 | `12c1c6579c483cc9c2121333d3ede95d2c0055f621dccfb3c464fb3fb72e8f36` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-40/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/exports/OCS_Evidence_Export_20261214_045126.zip` | 277 | `3974cfa734df01407da0d0cc844b66a89e1160ddcb1ef1c3db300cdb3e478579` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/icu.db` | 20480 | `67b7e543815fb27364170c0f049123548710299befb6b35c66b644f5a17842b9` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/observations.txt` | 320 | `5836d27de206cb380bca301c3bb43b1fc16f8dd10ea632dfbf907bb4c4efadc0` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-41/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/exports/OCS_Evidence_Export_20261214_045126.zip` | 264 | `ba1edbb9515d345a9014deaaf9e2addbba26a51a8a13fc29f892a5636b99eee5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/icu.db` | 20480 | `d03d5e9b2db8c43e0091ab3fdbc0fc630bb87036bd7a0b42d4943c30fe211fbb` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/observations.txt` | 305 | `06988b34a7bc2afd9dde3a08253bfb813cf694ee1efa5615d32dacfb462e337a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-42/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/exports/OCS_Evidence_Export_20261214_045126.zip` | 216 | `eb45c5ec233bb715452d01564acd7d5a05ba258c1d9ecabc96676f051a5a5a0e` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/fixture/photos/1001.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/fixture/photos/1002.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/fixture/photos/1003.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/fixture/photos/1004.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/fixture/photos/1005.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/fixture/photos/1006.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/fixture/photos/1007.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/fixture/photos/1008.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/fixture/photos/1009.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/fixture/photos/1010.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/fixture/photos/1011.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/fixture/photos/1012.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/fixture/roster.csv` | 690 | `df971b3aee6f18edf622ba8319769e940f905b467d5ae1ca0626102c7d458486` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/icu.db` | 20480 | `bb4b9329fd660a10ec7edfb434cd4d1bb6f0fb49816b8752c2e5fde1e8364b2e` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/observations.txt` | 254 | `879c270b94aef0d2a0d99c1fa1154c04f502f67ca2f84cb3ae066d282f41b597` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-43/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/exports/OCS_Evidence_Export_20261214_045126.zip` | 216 | `eb45c5ec233bb715452d01564acd7d5a05ba258c1d9ecabc96676f051a5a5a0e` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/icu.db` | 20480 | `048e808daa533ab8be146dc704f3152b3009b1a8dec133c81992896d801f3cc5` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/observations.txt` | 157 | `245b11bbf275b5534e3a3a0b73d1b515bf2d93d158e9d1c906213b9f1ed893f2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/TC-44/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/compile.log` | 88 | `e6719c4e7b4d72693fd71e32dd4c25cf4475c27a9e38f3ed822ef1a327375b1b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/execution.log` | 22365 | `f0337531c5673721aa5381596938125ec24aa505efb74c95921228e7d32e15f3` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_captures/1001_alice_match.jpg` | 3228 | `2b023562419a3aff3a7a048db7031a56d56cc36d871d5cb4411bd7f08895d025` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_captures/1002_bob_match.jpg` | 3070 | `260880c44e561f6968949b04c40f3ade4ede798a6b6dd0a036c87cf2b40510bd` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_captures/1003_charlie_match.jpg` | 3232 | `27de1b43dbaa3a3cdf452d10e66be7880372e64020440319c804ddd5fa3e535b` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_captures/1004_diana_match.jpg` | 3185 | `a74e80fbfbff6ceb09fee381bb98243a7a96c800b9e07755af3381028982c882` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_captures/1005_evan_match.jpg` | 3260 | `48230db186062b4e1c9f4b02cf93ec54a9e1cd5f47a3f7258d5260e9c0c0d8d2` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_captures/1006_fiona_match.jpg` | 3343 | `2c83a3c1079b010a806fd286db582837914a5a49bf01e0400423b3e33676953c` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_captures/1007_george_match.jpg` | 3555 | `5e68ba8ed9b8b8ea38d2c4211a2f22251da276638c44f5e357c882c33be2cdc1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_captures/1008_hannah_match.jpg` | 3489 | `5ff2a7eaca36f0ba366b08c7b6eb5be123c4b29ccf28b14dbda2cb2d75d00d28` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_captures/1009_ian_match.jpg` | 3260 | `acdf202f41e7de38a77c2d404dc1e05f43781d32e7698fa6d1ebf0fa51b24a39` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_captures/1010_julia_match.jpg` | 3291 | `e49c5f3fcc2c2ded550309df87cabc4b84844ec0c7d7d1a5a27eb215d6d95763` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_captures/1011_kevin_match.jpg` | 3522 | `acecdf26090238d0a67cb972d19e9898fb5ea38bc8797d31f93be8cfae1837ac` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_captures/1012_alice_match.jpg` | 3470 | `fab4d78a188f36df1d368c3d804b01cd541aab24ddf96e9a9939824890e8066d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_captures/bob_imposter.jpg` | 4000 | `452a0a687ffa17f802c9b089d7035db2b2ca1326c7da3d53e30ebe05b2c65784` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_captures/unknown_imposter.jpg` | 3851 | `11ae65d7b96843077fbb7a2a65e4e3de7eb595e771e03b379f48f6d272219f6a` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/sample_usb/roster.zip` | 26920 | `c6f2bf18fc3fe4fa888f70a8a8509e0188a2e7836f3dd987781fa1b145b94b4d` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/fixtures/setup-console.txt` | 335 | `0e679a316d88552b891b586e24fc9acc5f02cd0a28864912e424535c940df7b3` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/junit/TEST-junit-jupiter.xml` | 39411 | `278c76d0638d9661a90add22b43a04c0922ec1d2abff7709b51c5b3c5baa2233` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/junit/TEST-junit-platform-suite.xml` | 4053 | `5cacf000806d0e57d30459fc5e4cff4008a4957f5480aecb6301867b4bb4317f` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/junit/TEST-junit-vintage.xml` | 4032 | `fc7841b9a0d244286a02ba339482268c214b8885e673d49b9b66577d4c1035d1` |
| `ICU_P4_Code_and_Tests/assessment/evidence/runs/20261214T105117527678Z/run-metadata.json` | 3637 | `d41267092131d6e4cf2fbb1a5ad5a62e05e1b3be8e03b393ee85a100896a4056` |
| `ICU_P4_Code_and_Tests/assessment/latest-run.json` | 3692 | `b79383131e79967b44ce3f64d7c47b919377405f2014707a4b979bd69955e591` |
| `ICU_P4_Code_and_Tests/assessment/pom.xml` | 1675 | `f3ecf755d61a9162a7439338d1c502e3b55b6575a361060ad375a924bce1e0f0` |
| `ICU_P4_Code_and_Tests/assessment/run_assessment.py` | 4606 | `91d4d52976d7403368f03bb8ab9eb18fa12e34d1c301e6ac5b0c3a719d20b10b` |
| `ICU_P4_Code_and_Tests/assessment/run_cli.py` | 2235 | `d9e9704acf9df13ef7d2d55423d48dfe8beea1c14d70a2188d2a257fd1e6a280` |
| `ICU_P4_Code_and_Tests/assessment/src/test/java/edu/icu/P4AssessmentTest.java` | 20608 | `fae45225d01798ebce31d5b9a340159fd83ebc6aa4839d058ae00e5a9805cb21` |
| `ICU_P4_Code_and_Tests/assessment/test_cases.json` | 49751 | `dbe132cd5cb325e5ddfdb072a230fafa5305011bc3dcd8dea755d5c66e5b483e` |
| `ICU_P4_Code_and_Tests/baseline/.gitignore` | 290 | `affbdc2a83b7d656b98cb2f77f6c33e8ce8221919ea1a50d803b19647588f07d` |
| `ICU_P4_Code_and_Tests/baseline/README.md` | 1955 | `d413228b9c5f27c87f1c1065a9cb1a2abd2bb3daf2db55b1309eaf40ec6ef819` |
| `ICU_P4_Code_and_Tests/baseline/TESTING_GUIDE.md` | 3025 | `515a695c279b25c5dc7a4adf94e76de882c0fe39a1779897dfa147313a07ea4f` |
| `ICU_P4_Code_and_Tests/baseline/pom.xml` | 855 | `bec17c5e677ee01445ccc8c5989683be696fafe08eec46f1a46bc1cb7f089c3f` |
| `ICU_P4_Code_and_Tests/baseline/src/main/java/edu/icu/Main.java` | 7517 | `95f13789282238854e3d65938c357981ef6ff4b0f27490e1f2fa283b3b48aa93` |
| `ICU_P4_Code_and_Tests/baseline/src/main/java/edu/icu/SetupSampleData.java` | 4865 | `8d0e747eb8c589e21f5122dc963701b1101e5c414403759d6d5f2b002d4970ab` |
| `ICU_P4_Code_and_Tests/baseline/src/main/java/edu/icu/data/DatabaseManager.java` | 8141 | `307af2d6aff5bd212fe1ea830487b7ecf405960e49c21b8ed71b571f11918087` |
| `ICU_P4_Code_and_Tests/baseline/src/main/java/edu/icu/model/Student.java` | 1110 | `619f2b861830e133fc98787c0e38e1b707834f7b1ddfabaf96929c8262442cc5` |
| `ICU_P4_Code_and_Tests/baseline/src/main/java/edu/icu/model/Submission.java` | 1443 | `68c08d995742daec331553057ee8d25949c1702a017ebc0f15f64d75d88a6b70` |
| `ICU_P4_Code_and_Tests/baseline/src/main/java/edu/icu/service/ImageMatchService.java` | 1808 | `9b52ca3264bdb414c19d9ee06928b424b80705230679fa99d97232ce7fa81e72` |
| `ICU_P4_Code_and_Tests/baseline/src/main/java/edu/icu/service/ZipService.java` | 5314 | `b29d6af5f86e847e86ad0d0b1d87af8fdd0bd75ea223be353797c82d2dd4b8f1` |
| `ICU_P4_Code_and_Tests/source_manifest.json` | 1976 | `eddce60bfb9f4ed223565fad53ccb90ba58305e7c49c52cb1edea3a58357b6ee` |
| `ICU_P4_Code_and_Tests/specification/EARS_Spec.md` | 12856 | `b816fa4968f19295ffdfa82b25dbcedd3b3ce09d4ee13aa8f161e67653322b0c` |
| `ICU_P4_Code_and_Tests/specification/provenance.json` | 1137 | `ccf1c637853b723c0a5d027fb39bef20bd32e8f3ddb25198de90379cd4e1f440` |
| `ICU_P4_Code_and_Tests/specification/requirements_document.md` | 21886 | `15998379dc0a721024882437397be5a52d8664ba7a77ea372f98ecec5893ec49` |
