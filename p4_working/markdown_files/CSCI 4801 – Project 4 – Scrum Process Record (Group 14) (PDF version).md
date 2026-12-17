# CSCI 4801 – Project 4 

# Day 1 – Sprint Planning, Roster and Lookup 

Team: I-C-U (Group 14) 

Date: December 14, 2026 

Team Members: Matthew, Jeffrey, Dash, Lixin 

Proposed Sprint Period: December 14–16, 2026 

## 1. Sprint Goal 

Our goal is to test the I-C-U v0.5 prototype based on the approved P2 EARS specification, identify bugs, and document our testing results. 

We plan to divide the project into three stages: 

- Day 1: Roster import and student lookup 

- Day 2: Image verification, manual override, and audit logging 

- Day 3: OCS export and final review 

## 2. Scrum Roles 

Matthew – Product Owner 

Review the requirements, determine priorities, and review the final deliverables. 

Jeffrey – Scrum Master and Tester 

Organize meetings, track progress, maintain Scrum documentation, and test roster import and student lookup. 

Dash – Tester 

Test image verification, manual override, retry behavior, and audit logging. 

Lixin – Tester 

Test OCS export and evidence package completeness. 

These roles are initial suggestions and can be adjusted based on the team's preferences. 

## 3. Product Backlog 

PB-01: Roster Import and Student Lookup 

User Story: As an exam operator, I want to import a roster and search for students so that I can identify the correct student during exam intake. 

Definition of Done: Student information and reference photos are imported correctly. Student lookup returns all matching students and handles invalid inputs properly. 

Priority: High 

Proposed Initial Status: Not started 

PB-02: Verification and OCS Export 

User Story: As an exam operator, I want to verify student identities, record manual overrides, and export evidence so that exam submissions can be reviewed. 

Definition of Done: Verification follows the correct threshold, manual overrides require justification, audit records are saved, and OCS exports contain all required information and images. 

Priority: High 

Proposed Initial Status: Not started 

## 4. Sprint Backlog 

The following assignments and estimated working hours are proposed for team discussion. 

Day 1 

SB-01: Prepare preliminary testing materials 

Owner: Jeffrey  
Estimate: 2 hours  
Status: Completed  
Done when: Test cases, testing code, and preliminary reports are available. 

SB-02: Upload materials to GitHub 

Owner: Jeffrey  
Estimate: 30 minutes  
Status: Completed  
Done when: All preliminary materials are available on the team repository.

SB-03: Review P2 EARS specification 

Owner: Matthew  
Estimate: 1 hour  
Status: Not started  
Done when: The relevant requirements and test coverage are reviewed. 

SB-04: Verify roster import and student metadata bugs 

Owner: Jeffrey  
Estimate: 1 hour  
Status: Not started  
Done when: Import defects, test results, and blockers are documented.

SB-05: Verify student lookup bugs 

Owner: Jeffrey  
Estimate: 1 hour  
Status: Not started  
Done when: Lookup, disambiguation, and invalid input results are verified.

Day 2

SB-06: Verify image matching and threshold behavior 

Owner: Dash  
Estimate: 1 hour  
Status: Not started  
Done when: Image matching and threshold test results are verified.

SB-07: Verify manual override, retry, and audit logging 

Owner: Dash  
Estimate: 1 hour  
Status: Not started  
Done when: Related defects and supporting evidence are documented.

Day 3

SB-08: Verify OCS export and evidence completeness 

Owner: Lixin  
Estimate: 1.5 hours  
Status: Not started  
Done when: Exported records, override reasons, and evidence images are checked.

SB-09: Review final testing reports 

Owner: Matthew  
Estimate: 1 hour  
Status: Not started  
Done when: Test coverage and bug documentation are reviewed. 

SB-10: Finalize and submit deliverables 

Owner: All members  
Estimate: 1 hour  
Status: Not started  
Done when: All required materials are reviewed and submitted.

Scrum Documentation

SB-11A: Record Sprint Planning and Daily Scrum 1 

Owner: Jeffrey  
Estimate: 1.5 hours  
Planned Day: Day 1  
Status: In progress

SB-11B: Record Daily Scrum 2 

Owner: Jeffrey  
Estimate: 30 minutes  
Planned Day: Day 2  
Status: Not started

SB-11C: Record Daily Scrum 3 

Owner: Jeffrey  
Estimate: 30 minutes  
Planned Day: Day 3  
Status: Not started

Definition of Done for SB-11A–C: Meeting participants, discussion, individual progress, blockers, and backlog updates are recorded. 

SB-12: Sprint Review and Retrospective 

Owner: All members  
Estimate: 2 hours  
Planned Day: Day 3  
Status: Not started  
Done when: Sprint results, remaining work, and team feedback are documented. 

## 5. Sprint Planning Meeting 

Date: December 14, 2026 (Planned) 

Meeting Time:December 14, 2026 

Participants:Jeffrey, Matthew, Dash, Lixin 

Proposed discussion: 

- Confirm Scrum roles and task assignments. 

- Review the project requirements and bug list. 

- Review the preliminary testing materials. 

- Divide the testing work into three stages. 

- Confirm the Product Backlog and Sprint Backlog. 

- Use Google Docs and GitHub to track progress. 

Team Decisions: 

## 6. Day 1 – Testing Results 

The preliminary testing materials include 20 test cases related to roster import and student lookup. 

Baseline Results: 

- Passed: 6 

- Failed: 8 

- Error: 1 

- Blocked: 5 

- Total: 20 

These results are from the preliminary baseline execution on December 14 and are available for team verification. 

Preliminary Bugs: 

B01 – Roster Import Failure (Critical) 

The application rejects a valid roster ZIP file even though the file exists. 

B02 – Missing First Student Record (Major) 

The roster parser skips the first student data row. 

B03 – Missing Section Information (Major) 

The parser does not preserve student section information. 

B04 – Multi-Candidate Lookup Issue (Major) 

The application returns only the first matching student instead of displaying all matching candidates. 

B05 – Last Name Capitalization Issue (Minor) 

Last-name searches produce inconsistent results when different capitalization is used. The applicability of the name-normalization requirement to lookup needs confirmation. 

B06 – Invalid Lookup Input Issue (Major) 

Invalid or empty searches return a fictitious default student instead of reporting that no match was found. 

Current Blockers: 

B01 prevents several roster import tests from completing. B02 and B03 were identified through source-code inspection but have not been verified at runtime. 

The preliminary tests use directly initialized sample student data to test other functionality independently. 

Team Verification Results: 

## 7. Daily Scrum 1 

Matthew 

Work Update: Identified the requirements and test coverage that need to be reviewed before the team proceeds with testing. 

Next Steps: Review the EARS specification and preliminary testing materials once they are available in the team repository. 

Blockers: Awaiting the EARS specification and test coverage documents. 

Jeffrey 

Work Update: Prepared testing materials, uploaded the files to GitHub, and drafted the Scrum documentation and initial Sprint Backlog. 

Next Steps: Review roster import and student lookup defects and document the supporting test results. 

Blockers: The roster import failure prevents several dependent tests from completing. 

Dash 

Work Update: Assigned to image verification, manual override, retry behavior, and audit logging testing for Day 2. 

Next Steps: Review the relevant test cases, execute the tests, and document any identified defects. 

Blockers: N/A 

Lixin 

Work Update: Assigned to OCS export and evidence package completeness testing. The main testing scope includes exported records, override reasons, and evidence images. 

Next Steps: Review the relevant EARS requirements and prepare for OCS export testing. 

Blockers: OCS export verification is scheduled for Day 3. 

Meeting Summary and Proposed Decisions: 

- Divide the testing work into three stages based on system functionality. 

- Assign testing responsibilities to each team member. 

- Review identified defects and collect additional testing evidence. 

- Document blocked test cases caused by the roster import failure. 

- Use GitHub and Google Docs to share materials and track sprint progress. 

- Focus on image verification and audit logging on Day 2. 

End-of-Day Backlog Updates: 

- SB-03: Not started – Awaiting the EARS specification and test coverage documents.
- SB-04: In progress – Preliminary roster import and student metadata defects have been identified. Further verification is required. 

- SB-05: In progress – Preliminary student lookup test results are available for review. 

- SB-11A: In progress – Sprint Planning and Daily Scrum documentation has been drafted. 

## 8. Plan for Day 2 

The main focus of Day 2 will be image verification, manual override, retry behavior, and audit logging. 

We plan to: 

- Review the 18 existing test cases related to verification and audit functionality. 

- Verify image similarity and threshold behavior. 

- Check whether empty override reasons are incorrectly accepted. 

- Investigate image capture retry behavior. 

- Review audit log records. 

- Update the testing documentation and Sprint Backlog. 

- Conduct Daily Scrum 2. 

# Day 2 – Image Verification, Manual Override and Audit Logging 

Team: I-C-U (Group 14) 

Date: December 15, 2026 

Team Members: Matthew, Jeffrey, Dash, Lixin 

Sprint Period: December 14–16, 2026 

## 1. Sprint Goal 

The goal of Day 2 is to review image verification, manual override, live-capture retry behavior, and audit logging based on the P2 EARS specification. 

We also plan to finish reviewing the testing results from Day 1 and prepare for OCS export testing on Day 3. 

## 2. Scrum Roles 

Matthew – Product Owner 

Review the requirements, test coverage, and bug documentation. 

Jeffrey – Scrum Master and Tester 

Track team progress, review roster import and student lookup defects, and maintain Scrum documentation. 

Dash – Tester 

Test image verification, manual override, retry behavior, and audit logging. 

Lixin – Tester 

Prepare for OCS export and evidence package testing. 

## 3. Product Backlog 

PB-01: Roster Import and Student Lookup 

User Story: As an exam operator, I want to import a roster and search for students so that I can identify the correct student during exam intake. 

Definition of Done: Student information and reference photos are imported correctly. Student lookup returns all matching students and handles invalid inputs properly. 

Priority: High 

Proposed Status: In progress 

PB-02: Verification and OCS Export 

User Story: As an exam operator, I want to verify student identities, record manual overrides, and export evidence so that exam submissions can be reviewed. 

Definition of Done: Verification follows the correct threshold, manual overrides require justification, audit records are saved, and OCS exports contain all required information and images. 

Priority: High 

Proposed Status: In progress 

## 4. Sprint Backlog
Day 1 

SB-01: Prepare preliminary testing materials 

Owner: Jeffrey  
Estimate: 2 hours  
Status: Completed  
Done when: Test cases, testing code, and preliminary reports are available. 

SB-02: Upload materials to GitHub 

Owner: Jeffrey  
Estimate: 30 minutes  
Status: Completed  
Done when: All preliminary materials are available on the team repository.

SB-03: Review P2 EARS specification 

Owner: Matthew  
Estimate: 1 hour  
Status: Completed  
Done when: The relevant requirements and test coverage are reviewed. 

SB-04: Verify roster import and student metadata bugs 

Owner: Jeffrey  
Estimate: 1 hour  
Status: Completed  
Done when: Import defects, test results, and blockers are documented.

SB-05: Verify student lookup bugs 

Owner: Jeffrey  
Estimate: 1 hour  
Status: Completed  
Done when: Lookup, disambiguation, and invalid input results are verified.

Day 2

SB-06: Verify image matching and threshold behavior 

Owner: Dash  
Estimate: 1 hour  
Status: Not started  
Done when: Image matching and threshold test results are verified.

SB-07: Verify manual override, retry, and audit logging 

Owner: Dash  
Estimate: 1 hour  
Status: Not started  
Done when: Related defects and supporting evidence are documented.

Day 3

SB-08: Verify OCS export and evidence completeness 

Owner: Lixin  
Estimate: 1.5 hours  
Status: Not started  
Done when: Exported records, override reasons, and evidence images are checked.

SB-09: Review final testing reports 

Owner: Matthew  
Estimate: 1 hour  
Status: Not started  
Done when: Test coverage and bug documentation are reviewed. 

SB-10: Finalize and submit deliverables 

Owner: All members  
Estimate: 1 hour  
Status: Not started  
Done when: All required materials are reviewed and submitted.

Scrum Documentation

SB-11A: Record Sprint Planning and Daily Scrum 1 

Owner: Jeffrey  
Estimate: 1.5 hours  
Planned Day: Day 1  
Status: Completed

SB-11B: Record Daily Scrum 2 

Owner: Jeffrey  
Estimate: 30 minutes  
Planned Day: Day 2  
Status: In progress

SB-11C: Record Daily Scrum 3 

Owner: Jeffrey  
Estimate: 30 minutes  
Planned Day: Day 3  
Status: Not started

Definition of Done for SB-11A–C: Meeting participants, discussion, individual progress, blockers, and backlog updates are recorded. 

SB-12: Sprint Review and Retrospective 

Owner: All members  
Estimate: 2 hours  
Planned Day: Day 3  
Status: Not started  
Done when: Sprint results, remaining work, and team feedback are documented. 

## 5. Day 2 Testing Plan 

The main testing tasks for Day 2 are: 

- Review the testing results and documented defects from Day 1. 

- Verify image similarity matching and threshold behavior. 

- Test manual overrides with valid and empty justification reasons. 

- Review live-capture image retry behavior. 

- Check audit logging functionality. 

- Prepare for OCS export testing on Day 3. 

## 6. Day 2 – Testing Results 

The preliminary testing materials include 18 test cases related to image verification, manual override, retry behavior, and audit logging. 

Baseline Results: 

- Passed: 15 

- Failed: 3 

- Error: 0 

- Blocked: 0 

- Total: 18 

These results are from the preliminary baseline execution and are available for team verification. 

Preliminary Bugs: 

B07 – Image Similarity Threshold Issue (Minor) 

The application incorrectly rejects an image with a similarity score equal to 0.75 because the threshold comparison does not include equality. 

B08 – Manual Override Justification Issue (Major) 

The application allows an operator to manually override a flagged submission without providing a valid justification. 

B09 – Live-Capture Image Retry Issue (Major) 

When an invalid live-capture image is provided, the application exits the intake workflow instead of allowing the operator to retry. 

Current Blockers: 

The roster import issue identified during Day 1 remains unresolved. Directly initialized sample student data allows verification and audit logging tests to run independently. 

Overall Baseline Testing Results Covered by Day 1 and Day 2: 

- Passed: 21 

- Failed: 11 

- Error: 1 

- Blocked: 5 

- Total: 38 

- Identified Bugs: 9 

- Remaining Test Cases to Review: 6 

## 7. Daily Scrum 2 

Matthew 

Completed Work: Reviewed the P2 EARS specification, relevant requirements, and preliminary bug documentation from Day 1. 

Next Steps: Review verification-related defects and the final testing reports. Blockers: None expected. 

Jeffrey 

Completed Work: Reviewed roster import and student lookup defects, reviewed the supporting test results, and updated the Sprint Backlog and Scrum documentation. 

Next Steps: Organize Daily Scrum 3, prepare the Sprint Review and Retrospective documentation, and assist with final project submission. 

Blockers: The roster import failure prevents runtime verification of several dependent test cases. 

Dash 

Completed Work: moving this to Dec 16 due to availability. 

Lixin 

Completed Work: Not completed. I moved the OCS export checks to Dec 16. 

Next Steps: Verify OCS export functionality, check evidence package completeness, and review the related bug documentation. 

Blockers: None expected. 

Meeting Summary and Proposed Decisions: 

- Review and document all identified defects from Day 1 and Day 2. 

- Keep blocked roster import tests documented in the execution report. 

- Continue testing independent functionality 

- Complete OCS export testing on Day 3. 

- Prioritize bug documentation before attempting bug fixes. 

Proposed End-of-Day Backlog Updates: 

- SB-03: Completed 

- SB-04: Completed 

- SB-05: Completed 

- SB-11A: Completed 

- SB-11B: In progress 

## 8. Plan for Day 3 

The main focus of Day 3 will be OCS export, evidence package completeness, and final project review. 

We plan to: 

- Review the six existing test cases related to OCS export. 

- Verify that all eligible submissions are exported. 

- Check whether override reasons and evidence images are included. 

- Review all identified bugs and testing results. 

- Finalize the test case documentation and execution report. 

- Update the Product Backlog and Sprint Backlog. 

- Conduct Daily Scrum 3. 

- Conduct the Sprint Review and Sprint Retrospective. 

- Finalize and submit all required deliverables. 

## 9. Daily Scrum 3 

Reviewed the 18 verification and audit logging test cases, including the image similarity threshold, manual override justification, and live-capture retry issues. Re-ran the full 44-case suite on a Windows machine and found that results matched the baseline from Dec 14. Traced B07 to ImageMatchService where a “>” was used instead of a “>=”. Reproduced B08 and B09 with manual tests in the CLI. 

Next Steps: Review the related bug documentation and assist with the final testing report. Blockers: N/A 

SB-06: Completed (Dec 16): Done when: Image matching and threshold test results are verified. 

SB-07: Completed (Dec 16): Done when: Supporting documentation is provided and related defects are scoped. 

# Day 3 – OCS Export and Final Review 

Team: I-C-U (Group 14) 

Date: December 16, 2026 

Team Members: Matthew, Jeffrey, Dash, Lixin 

Sprint Period: December 14–16, 2026 

## 1. Sprint Goal 

The goal of Day 3 is to complete OCS export testing, review all identified bugs, finalize the testing documentation, and prepare the project for submission. 

We also plan to conduct Daily Scrum 3, the Sprint Review, and the Sprint Retrospective. 

## 2. Scrum Roles 

Matthew – Product Owner 

Review the final deliverables, evaluate the sprint results, and update the Product Backlog. Jeffrey – Scrum Master and Tester 

Finalize Scrum documentation, track team progress, and coordinate the final submission. 

Dash – Tester 

Review verification and audit logging test results and assist with the final testing report. 

Lixin – Tester 

Complete OCS export testing and document the related defects and supporting evidence. 

## 3. Product Backlog 

PB-01: Roster Import and Student Lookup 

User Story: As an exam operator, I want to import a roster and search for students so that I can identify the correct student during exam intake. Definition of Done: Student information and reference photos are imported correctly. Student lookup returns all matching students and handles invalid inputs properly. 

Priority: High 

Proposed Final Status: In progress 

Testing and defect documentation are complete in the planned sprint outcome, but the identified defects still require fixes. 

PB-02: Verification and OCS Export 

User Story: As an exam operator, I want to verify student identities, record manual overrides, and export evidence so that exam submissions can be reviewed. 

Definition of Done: Verification follows the correct threshold, manual overrides require justification, audit records are saved, and OCS exports contain all required information and images. 

Priority: High 

Proposed Final Status: In progress 

Testing and defect documentation are complete in the planned sprint outcome, but the identified defects still require fixes. 

## 4. Sprint Backlog 

Proposed final statuses assuming all remaining sprint tasks are completed. 

Day 1 

SB-01: Prepare preliminary testing materials 

Owner: Jeffrey  
Estimate: 2 hours  
Status: Completed  
Done when: Test cases, testing code, and preliminary reports are available. 

SB-02: Upload materials to GitHub 

Owner: Jeffrey  
Estimate: 30 minutes  
Status: Completed  
Done when: All preliminary materials are available on the team repository. 

SB-03: Review P2 EARS specification 

Owner: Matthew  
Estimate: 1 hour 

Status: Completed  
Done when: The relevant requirements and test coverage are reviewed.

SB-04: Verify roster import and student metadata bugs 

Owner: Jeffrey  
Estimate: 1 hour  
Status: Completed  
Done when: Import defects, test results, and blockers are documented.

SB-05: Verify student lookup bugs 

Owner: Jeffrey  
Estimate: 1 hour  
Status: Completed  
Done when: Lookup, disambiguation, and invalid input results are verified.

Day 2

SB-06: Verify image matching and threshold behavior 

Owner: Dash  
Estimate: 1 hour  
Status: Completed  
Done when: Image matching and threshold test results are verified.

SB-07: Verify manual override, retry, and audit logging 

Owner: Dash  
Estimate: 1 hour  
Status: Completed  
Done when: Related defects and supporting evidence are documented.

Day 3

SB-08: Verify OCS export and evidence completeness 

Owner: Lixin  
Estimate: 1.5 hours  
Status: Completed  
Done when: Exported records, override reasons, and evidence images are checked.

SB-09: Review final testing reports  
Owner: Matthew  
Estimate: 1 hour 

Status: Completed  
Done when: Test coverage and bug documentation are reviewed.

SB-10: Finalize and submit deliverables 

Owner: All members  
Estimate: 1 hour  
Status: Completed  
Done when: All required materials are reviewed and submitted.

Scrum Documentation

SB-11A: Record Sprint Planning and Daily Scrum 1  
Owner: Jeffrey  
Estimate: 1.5 hours  
Planned Day: Day 1  
Status: Completed

SB-11B: Record Daily Scrum 2 

Owner: Jeffrey  
Estimate: 30 minutes  
Planned Day: Day 2  
Status: Completed

SB-11C: Record Daily Scrum 3 

Owner: Jeffrey  
Estimate: 30 minutes  
Planned Day: Day 3  
Status: Completed

Definition of Done for SB-11A–C: Meeting participants, discussion, individual progress, blockers, and backlog updates are recorded. 

SB-12: Sprint Review and Retrospective 

Owner: All members  
Estimate: 2 hours  
Planned Day: Day 3  
Status: Completed  
Done when: Sprint results, remaining work, and team feedback are documented. 

## 5. Day 3 Testing Plan 

The main testing tasks for Day 3 are: 

- Review the six existing OCS export test cases. 

- Verify that all eligible submissions are included in the exported package. 

- Check whether manual override reasons are included. 

- Verify the completeness of exported evidence images. 

- Review all testing results and bug documentation. 

- Finalize the testing documentation and execution report. 

## 6. Day 3 – Testing Results 

The preliminary testing materials include six test cases related to OCS export and evidence package completeness. 

Baseline Results: 

- Passed: 3 

- Failed: 3 

- Error: 0 

- Blocked: 0 

- Total: 6 

Preliminary Bugs: 

B10 – OCS Export Issue (Critical) 

The application omits the first eligible submission when exporting multiple records. 

B11 – Missing Override Justification (Major) 

The exported OCS evidence package does not include the manual override justification. 

B12 – Missing Evidence Images (Major) 

The exported OCS evidence package does not contain all required evidence images. 

Overall Testing Results: 

- Passed: 24 

- Failed: 14 

- Error: 1 

- Blocked: 5 

- Total: 44 

- Identified Bugs: 12 

Current Blockers: 

The roster import failure prevents several dependent test cases from completing. These blocked tests and their dependencies are documented in the execution report. 

The identified software defects will be addressed in future development. 

## 7. Daily Scrum 3 

Date: December 16, 2026 

Meeting Time: 

Participants: 

Expected final progress updates for team confirmation: 

Matthew 

Completed Work: Reviewed the final test cases, execution report, and identified bugs. Reviewed the requirements coverage and prepared the final Product Backlog updates. 

Next Steps: Confirm the sprint results and approve the final deliverables. 

Blockers: None expected. 

Jeffrey 

Completed Work: Reviewed the Scrum documentation for all three days, updated the Sprint Backlog, and organized the final project materials. 

Next Steps: Complete the final consistency check and coordinate project submission. 

Blockers: None expected. 

Dash 

Completed Work: Reviewed image verification, manual override, retry behavior, and audit logging. Executed the automated test suite and provided additional manual verification evidence. 

Next Steps: Assist with the final review and confirm that the testing evidence is included in the repository. 

Blockers: None expected. 

Lixin 

Completed Work: Reviewed the six OCS export test cases, verified defects B10–B12, checked the completeness of exported records and evidence images, and documented the corresponding test results. 

Next Steps: Review the final bug documentation and ensure all supporting evidence is included in the repository. 

Blockers: None expected. 

Meeting Summary and Proposed Decisions: 

- Confirm the completion of all planned testing tasks. 

- Review the 12 identified bugs and supporting evidence. 

- Confirm consistency between the test documentation and execution report. 

- Add the identified bugs to the Product Backlog for future development. 

- Finalize Scrum documentation. 

- Merge the completed branches into main and submit the project. 

Proposed End-of-Day Backlog Updates: 

- SB-08: Completed 

- SB-09: Completed 

- SB-10: Completed 

- SB-11A: Completed 

- SB-11B: Completed 

- SB-11C: Completed 

- SB-12: Completed 

## 8. Sprint Review 

Date: December 16, 2026 

Meeting Time: 

Participants: 

Proposed Sprint Review Summary: 

The planned testing sprint covers 44 test cases across roster import, student lookup, image verification, manual override, audit logging, and OCS export. 

The testing results identify 12 defects, including critical, major, and minor issues. 

The sprint goal is to identify and document defects rather than fix all identified bugs. 

The remaining software defects will be added to the Product Backlog for future development. 

Proposed Final Product Backlog Updates: 

PB-01: In progress 

PB-02: In progress 

New Product Backlog Items: 

- PB-03: Fix B01 – Roster Import Failure. 

- PB-04: Fix B02 – Missing First Student Record. 

- PB-05: Fix B03 – Missing Section Information. 

- PB-06: Fix B04 – Multi-Candidate Lookup Issue. 

- PB-07: Fix B05 – Last Name Capitalization Issue. 

- PB-08: Fix B06 – Invalid Lookup Input Issue. 

- PB-09: Fix B07 – Image Similarity Threshold Issue. 

- PB-10: Fix B08 – Manual Override Justification Issue. 

- PB-11: Fix B09 – Live-Capture Image Retry Issue. 

- PB-12: Fix B10 – OCS Export Issue. 

- PB-13: Fix B11 – Missing Override Justification. 

- PB-14: Fix B12 – Missing Evidence Images. 

Definition of Done: The corresponding defect is fixed, related test cases pass, and the fix is reviewed. 

Status: Not started 

## 9. Sprint Retrospective 

Date: December 16, 2026 

Meeting Time: 

Participants: 

Suggested Retrospective Summary: 

What Went Well: 

- Dividing the project into three testing stages helped organize the workload. 

- Finding and documenting the main defects was relatively straightforward. 

- Automated and manual testing provided supporting evidence. 

- GitHub and Google Docs helped the team share documents and track progress. 

What Could Be Improved: 

- The sprint could have started earlier to allow more time for testing and documentation.
- Recording testing progress and meeting details required more effort than expected. 

- Team members could have communicated their progress more consistently. 

- More time could have been reserved for the final review. 

Improvements for Future Sprints: 

- Start the sprint earlier. 

- Schedule meetings and testing activities in advance. 

- Record meeting decisions immediately after each meeting. 

- Update the Sprint Backlog more consistently. 

- Allow more time for reviewing the final deliverables. 

## 10. Final Submission 

Expected Deliverables: 

- Test cases. 

- Test case documentation. 

- Test execution report. 

- Automated and manual testing evidence. 

- Product Backlog. 

- Sprint Backlog. 

- Sprint Planning and Daily Scrum records. 

- Sprint Review and Retrospective records. 

# AI acknowledgement 

Used AI to generate the structure and formatting of the Scrum record. 

Timeline provement of 3 day scrum record

The PDF has a screenshot of the document version history here. Its contents:

| Group | Version | Editors |
| --- | --- | --- |
| Today | December 16, 5:16 PM (current version) | Yishuang Chen, All anonymous users |
| Today | December 16, 2:49 PM | Dashel Baldwin |
| Yesterday | December 15, 5:22 PM | Yishuang Chen |
| Yesterday | December 15, 4:09 PM | Matthew Rands |
| Monday | December 14, 6:18 PM | Yishuang Chen |
| Monday | December 14, 6:04 PM | Yishuang Chen |
