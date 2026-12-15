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
