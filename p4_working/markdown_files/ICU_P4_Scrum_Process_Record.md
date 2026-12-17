# P4 Scrum Process Record

CSCI 4801, Group 14. Working draft, December 14, 2026.

Confirm actual roles, sprint dates and meeting facts before treating this document as process evidence. Backlog estimates are proposals. Meeting sections are blank record forms.

## Sprint goal

Test the supplied v0.5 prototype across all five workflows and document reproducible defects, actual outcomes and blocked checks. Production bug fixes are optional bonus scope after defect assessment.

The recorded baseline run contains 44 cases: 24 PASS, 14 assertion FAIL, 1 application ERROR and 5 BLOCKED. The primary basis is the team P2 submitted EARS specification; prototype README/TESTING_GUIDE supplement its CLI scope. JUnit is optional under the instructor clarification.

## Roles and dates

|Item|Actual information to confirm|
|---|---|
|Product Owner|To be agreed by the team|
|Scrum Master|To be agreed by the team|
|Testers|To be agreed by the team|
|Sprint dates and submission<br>deadline|Record the actual dates|

## Product backlog

### PB-01 - High priority - In progress

As an exam operator, I want to import an offline roster and find every matching student so that I can select the correct person.

Product acceptance: Roster rows, sections and photos are preserved; single-attribute lookup returns all matching stored candidates; ambiguous matches can be selected; verification evidence is reviewed against the agreed behavior.

### PB-02 - High priority - In progress

As an exam operator, I want verification decisions, justified overrides and complete OCS evidence exports so that intake decisions can be reviewed offline.

Product acceptance: Matching policy is defined; mandatory override reasons and audit fields are preserved; required flagged/overridden records and available evidence images are exported; verification evidence is reviewed.

These stories describe product goals. This sprint supplies testing evidence for them. A failing product acceptance test can complete a testing task; unresolved product defects remain in the backlog. The full CSV preserves evidence and status details.

## Sprint backlog - technical tasks

Current technical work is evidenced in the package. Meeting-record tasks reflect records received; they do not assert whether teammates have already met. Task estimates are proposed, not measured effort.

|Task|Work and definition of done|Estimate|Current status|
|---|---|---|---|
|SB-01|Pin and verify the supplied source<br>Done when: Commit, file hashes and baseline provenance are<br>recorded.|0.5 h|Completed|
|SB-02|Map constructed cases to the submitted P2 specification<br>Done when: All constructed cases identify applicable P2 clauses or<br>prototype-only contracts. Direct, partial and inferred coverage is<br>distinguished; excluded P2 scope is recorded.|1 h|Completed|
|SB-03|Automate import and lookup tests<br>Done when: Cases TC-01 through TC-18 and CLI lookup checks<br>execute with failures and blockers preserved.|3 h|Completed|
|SB-04|Automate similarity, intake and audit tests<br>Done when: Numerical boundaries, intake decisions, overrides, retry<br>and persistence are asserted.|3 h|Completed|
|SB-05|Automate evidence export tests<br>Done when: ZIP row inclusion, reasons and available images are<br>checked against actual archive content.|2 h|Completed|
|SB-06|Prepare test-case documentation and baseline execution report<br>Done when: Every constructed case has template fields, actual result,<br>evidence and available-basis traceability. Coverage limitations are<br>explicit.|2 h|Completed|

Initial/current CSV snapshots were created during the same work session. The initial snapshot reconstructs scope and is not independent evidence of a prior sprint start. Replace or supplement it with real team history when available.

P2 EARS 6.1 confirms an inclusive threshold, including the prototype boundary 0.75. Applying the matching-name normalization rule in 5.5 to lookup is a disclosed interpretation. Keep that scope distinction in the findings.

## Sprint backlog - process tasks

Meeting work is split into single-activity tasks so each can be completed on its actual day. The three Daily Scrums must use separate dates over the week. Names, dates and decisions still require actual team information.

|Task|Work and definition of done|Estimate|Current status|
|---|---|---|---|
|SB-07A|Record sprint planning<br>Done when: Actual participants, time, sprint goal, selected items,<br>task owners, estimates and done criteria are recorded.|1.5 h|Not started|
|SB-07B|Record Daily Scrum 1<br>Done when: Actual participants, time, completed work, next tasks,<br>blockers and actions are recorded. The date differs from Daily<br>Scrums 2 and 3.|0.25 h|Not started|
|SB-07C|Record Daily Scrum 2<br>Done when: Actual participants, time, completed work, next tasks,<br>blockers and actions are recorded. The date differs from Daily<br>Scrums 1 and 3.|0.25 h|Not started|
|SB-07D|Record Daily Scrum 3<br>Done when: Actual participants, time, completed work, next tasks,<br>blockers and actions are recorded. The three Daily Scrums occur on<br>separate dates over the week.|0.25 h|Not started|
|SB-08A|Record sprint review<br>Done when: Actual results demonstrated, sprint goal assessment,<br>completed and remaining items, and backlog changes are recorded.|1 h|Not started|
|SB-08B|Record sprint retrospective<br>Done when: Actual participants and time, kudos, improvement<br>actions and owners are recorded.|1 h|Not started|
|SB-08C|Complete team review and Git evidence<br>Done when: Team roles and real records are complete; actual<br>initial/final backlog history and verifiable team Git commits are<br>linked; the submission file list is reviewed.|0.5 h|Not started|

## 1. Sprint planning

Blank record form. Expected duration 1-2 hours.

Actual date ____________________  Start/end ____________________

Participants _________________________________________________

Record the sprint goal, selected product items, task assignments, estimates and definitions of done.

Goal and selected items ________________________________________

Roles, capacity and dependencies ________________________________

|Action / decision|Owner|Due date / outcome|
|---|---|---|
||||
||||

Git commit or other verifiable timestamp _________________________

## 2. Daily Scrum 1

Blank record form. Expected duration 10-15 minutes. Use an actual date different from Daily Scrums 2 and 3.

Date / start-end ______________  Participants _____________________

|Member|Completed since last meeting|Next task|Blocker|
|---|---|---|---|
|||||
|||||
|||||
|||||

Task status changes / actions ___________________________________

Git commit / timestamp _________________________________________

## 3. Daily Scrum 2

Blank record form. Expected duration 10-15 minutes. Record a different actual date for each Daily Scrum over the week.

Date / start-end ______________  Participants _____________________

|Member|Completed since last meeting|Next task|Blocker|
|---|---|---|---|
|||||
|||||
|||||
|||||

Task status changes / actions ___________________________________

Git commit / timestamp _________________________________________

## 4. Daily Scrum 3

Blank record form. Expected duration 10-15 minutes. Record a different actual date for each Daily Scrum over the week.

Date / start-end ______________  Participants _____________________

|Member|Completed since last meeting|Next task|Blocker|
|---|---|---|---|
|||||
|||||
|||||
|||||

Task status changes / actions ___________________________________

Git commit / timestamp _________________________________________

## 5. Sprint review

Blank record form. Expected duration about 1 hour.

Actual date ____________________  Start/end ____________________

Participants _________________________________________________

Record demonstrated results, whether the sprint goal was met, accepted work, incomplete work and new or carried-over backlog items.

Results demonstrated __________________________________________

Goal assessment / backlog changes _______________________________

|Action / decision|Owner|Due date / outcome|
|---|---|---|
||||
||||

Git commit or other verifiable timestamp _________________________

## 6. Sprint retrospective

Blank record form. Expected duration about 1 hour.

Actual date ____________________  Start/end ____________________

Participants _________________________________________________

Record what went well and what the team will change next time. Give improvement actions an owner.

Kudos / what worked well _______________________________________

Next time let us try ____________________________________________

|Action / decision|Owner|Due date / outcome|
|---|---|---|
||||
||||

Git commit or other verifiable timestamp _________________________

## Completion checklist

This checklist supports team review. It is not a record of approval or a promise of a grade.

|Item|Current position / action|
|---|---|
|Automated tests and<br>evidence|Prepared and actually executed. Keep expected failures, blocked checks, raw<br>logs and database/export evidence.|
|Test-case<br>documentation|Prepared for 44 cases using the supplied template. Submitted P2 clauses and<br>partial/derived coverage are recorded.|
|Execution report|Prepared with actual counts and twelve finding records. Two parser findings are<br>runtime-blocked; one lookup interpretation is disclosed.|
|Product backlog|Two feature stories drafted. Team confirms priorities, acceptance and<br>current/final status.|
|Sprint backlog|Thirteen tasks drafted with estimates, definitions of done and current status.<br>Team confirms owners and real history.|
|Meetings|Complete actual planning, three Daily Scrums on separate dates, review and<br>retrospective records.|
|Version-control timeline|Commit real work and record updates as they happen. Preserve actual server<br>timestamps and initial/final backlog history.|
|Final team review|Confirm the file list and remaining limitations before Canvas submission.|
|Bonus fixes|Optional after defect assessment. Passing every product test is not required<br>merely to document the buggy baseline.|

## Package map

baseline/ - original supplied source.  
assessment/ - JUnit code, runners and timestamped evidence.  
reports/ - test cases, execution report, result tables and findings.  
process/ - this record, backlog CSV snapshots and Markdown meeting forms. Start_Here_中文.md - current instructions for the user and team.

The supplied source is https://github.com/sahu0037/CSCI-4801-Fall26-ICU. The user-story format reference is https://agilealliance.org/glossary/user-story-template/. The current scope and meeting requirements come from the supplied P4 assignment text.

No meeting date, participant list or approval is prefilled. Nothing in this package has been pushed to team GitHub or submitted to Canvas by the assistant.
