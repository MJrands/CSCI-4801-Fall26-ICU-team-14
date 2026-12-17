# cli-session.txt

Converted from `evidence/ocs-export-2026-12-16/cli-session.txt`.

```text
I-C-U v0.5 CLI manual session, December 16, 2026, 4:42 p.m. CST
The four export paths below are relative to the temporary test directory.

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
Select option: 4
exports/empty
2
1001
sample_captures/1001_alice_match.jpg
Enter output directory for OCS export ZIP (e.g., ocs_exports): SUCCESS: Exported OCS evidence ZIP to: exports/empty/OCS_Evidence_Export_20261216_164227.zip

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Enter ANY single student identifier (ID, First Name, Last Name, or Email): Matched Student: [1001] Alice Smith | Email: alice.smith@university.edu | Section: CS101-A
Stored Reference Image: reference/1001.jpg
Enter path to live capture image file (or press Enter to skip image): Computed Image Similarity Score: 1.00 (Threshold: 0.75)
VERIFICATION PASSED -> Submission ACCEPTED (Log #1).

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: 4
exports/accepted_only
2
1001
sample_captures/unknown_imposter.jpg
n
Enter output directory for OCS export ZIP (e.g., ocs_exports): SUCCESS: Exported OCS evidence ZIP to: exports/accepted_only/OCS_Evidence_Export_20261216_164233.zip

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Enter ANY single student identifier (ID, First Name, Last Name, or Email): Matched Student: [1001] Alice Smith | Email: alice.smith@university.edu | Section: CS101-A
Stored Reference Image: reference/1001.jpg
Enter path to live capture image file (or press Enter to skip image): Computed Image Similarity Score: 0.16 (Threshold: 0.75)
VERIFICATION FLAGGED -> Score below threshold (0.75).
Do you want to perform a Manual Override? (y/n): SUBMISSION FLAGGED -> Logged for OCS review (Log #2).

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: 4
exports/one_flagged
2
1002
sample_captures/bob_imposter.jpg
y
Sample ID checked
Enter output directory for OCS export ZIP (e.g., ocs_exports): SUCCESS: Exported OCS evidence ZIP to: exports/one_flagged/OCS_Evidence_Export_20261216_164238.zip

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Enter ANY single student identifier (ID, First Name, Last Name, or Email): Matched Student: [1002] Bob Smith | Email: bob.smith@university.edu | Section: CS101-B
Stored Reference Image: reference/1002.jpg
Enter path to live capture image file (or press Enter to skip image): Computed Image Similarity Score: 0.16 (Threshold: 0.75)
VERIFICATION FLAGGED -> Score below threshold (0.75).
Do you want to perform a Manual Override? (y/n): Enter mandatory override justification reason: OVERRIDE LOGGED -> Submission ACCEPTED_WITH_OVERRIDE (Log #3).

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: 3
4
exports/two_eligible
5

--- SESSION AUDIT LOGS ---
Log #1 | Student: 1001 | Status: ACCEPTED | Score: 1.00 | Reason: N/A | Time: 2026-12-16T16:42:27.39792506
Log #2 | Student: 1001 | Status: FLAGGED | Score: 0.16 | Reason: Operator declined override | Time: 2026-12-16T16:42:33.964702941
Log #3 | Student: 1002 | Status: ACCEPTED_WITH_OVERRIDE | Score: 0.16 | Reason: Sample ID checked | Time: 2026-12-16T16:42:38.014119015

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Enter output directory for OCS export ZIP (e.g., ocs_exports): SUCCESS: Exported OCS evidence ZIP to: exports/two_eligible/OCS_Evidence_Export_20261216_164241.zip

--- MAIN MENU ---
1. Import Offline Roster ZIP
2. Student Lookup & Exam Intake
3. View All Session Logs
4. Export Flagged Evidence for OCS (ZIP)
5. Exit
Select option: Shutting down I-C-U terminal.

Process exit: 0
```
