# automated-test-output-2026-12-16.txt

Converted from `evidence/automated-test-output-2026-12-16.txt`.

```text
stty: /dev/tty: No such device or address

Thanks for using JUnit! Support its development at https://junit.org/sponsoring

SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
WARNING: A restricted method in java.lang.System has been called
WARNING: java.lang.System::load has been called by org.sqlite.SQLiteJDBCLoader in an unnamed module (file:/C:/Users/dashe/AppData/Local/Temp/claude/s/661983818165/scratchpad/p4j/pkg/ICU_P4_Code_and_Tests/assessment/.deps/sqlite-jdbc-3.45.3.0.jar)
WARNING: Use --enable-native-access=ALL-UNNAMED to avoid a warning for callers in this module
WARNING: Restricted methods will be blocked in a future release unless native access is enabled

╷
├─ JUnit Platform Suite ✔
├─ JUnit Jupiter ✔
│  └─ P4AssessmentTest ✔
│     ├─ TC-01 Existing roster ZIP imports all 12 students ✘ Roster ZIP file not found: C:\Users\dashe\AppData\Local\Temp\junit-12805472581563732483\roster.zip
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
│     ├─ TC-12 Shared first name returns every candidate ✘ expected: <[1012, 1001]> but was: <[1001]>
│     ├─ TC-13 Shared last name returns every candidate ✘ expected: <[1002, 1001]> but was: <[1001]>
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
    => java.io.FileNotFoundException: Roster ZIP file not found: C:\Users\dashe\AppData\Local\Temp\junit-12805472581563732483\roster.zip
       edu.icu.service.ZipService.importRosterZip(ZipService.java:39)
       edu.icu.P4AssessmentTest.tc01_validRoster(P4AssessmentTest.java:136)
       java.base/java.lang.reflect.Method.invoke(Method.java:565)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
  JUnit Jupiter:P4AssessmentTest:TC-12 Shared first name returns every candidate
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc12_sharedFirst', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: expected: <[1012, 1001]> but was: <[1001]>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
       org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
       org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
       org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
       edu.icu.P4AssessmentTest.tc12_sharedFirst(P4AssessmentTest.java:170)
       java.base/java.lang.reflect.Method.invoke(Method.java:565)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
  JUnit Jupiter:P4AssessmentTest:TC-13 Shared last name returns every candidate
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc13_sharedLast', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: expected: <[1002, 1001]> but was: <[1001]>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
       org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
       org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
       org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
       edu.icu.P4AssessmentTest.tc13_sharedLast(P4AssessmentTest.java:171)
       java.base/java.lang.reflect.Method.invoke(Method.java:565)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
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
       java.base/java.lang.reflect.Method.invoke(Method.java:565)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
  JUnit Jupiter:P4AssessmentTest:TC-15 Unknown identifier returns no candidate
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc15_unknown', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: Unknown query must not create a Default Student ==> expected: <true> but was: <false>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
       org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
       org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
       edu.icu.P4AssessmentTest.tc15_unknown(P4AssessmentTest.java:173)
       java.base/java.lang.reflect.Method.invoke(Method.java:565)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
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
       java.base/java.lang.reflect.Method.invoke(Method.java:565)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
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
       java.base/java.lang.reflect.Method.invoke(Method.java:565)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
  JUnit Jupiter:P4AssessmentTest:TC-24 Score at threshold passes, pending EARS boundary policy
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc24_threshold', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: Expected inclusive >= 0.75; confirm against approved EARS ==> expected: <true> but was: <false>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
       org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
       org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
       edu.icu.P4AssessmentTest.tc24_threshold(P4AssessmentTest.java:182)
       java.base/java.lang.reflect.Method.invoke(Method.java:565)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
  JUnit Jupiter:P4AssessmentTest:TC-34 CLI rejects a blank mandatory override reason
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc34_blankOverride', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: Blank justification must not authorize an override ==> expected: <false> but was: <true>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertFalse.failNotFalse(AssertFalse.java:63)
       org.junit.jupiter.api.AssertFalse.assertFalse(AssertFalse.java:36)
       org.junit.jupiter.api.Assertions.assertFalse(Assertions.java:239)
       edu.icu.P4AssessmentTest.tc34_blankOverride(P4AssessmentTest.java:197)
       java.base/java.lang.reflect.Method.invoke(Method.java:565)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
  JUnit Jupiter:P4AssessmentTest:TC-35 CLI retry accepts a corrected capture path
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc35_retry', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: The offered retry must accept a corrected path ==> expected: <false> but was: <true>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertFalse.failNotFalse(AssertFalse.java:63)
       org.junit.jupiter.api.AssertFalse.assertFalse(AssertFalse.java:36)
       org.junit.jupiter.api.Assertions.assertFalse(Assertions.java:239)
       edu.icu.P4AssessmentTest.tc35_retry(P4AssessmentTest.java:198)
       java.base/java.lang.reflect.Method.invoke(Method.java:565)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
  JUnit Jupiter:P4AssessmentTest:TC-36 CLI unknown lookup does not log a fictitious student
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc36_cliUnknown', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: Unknown identifier must use the no-match branch ==> expected: <true> but was: <false>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
       org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
       org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
       edu.icu.P4AssessmentTest.tc36_cliUnknown(P4AssessmentTest.java:199)
       java.base/java.lang.reflect.Method.invoke(Method.java:565)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
  JUnit Jupiter:P4AssessmentTest:TC-37 CLI shared name displays candidate selection
    MethodSource [className = 'edu.icu.P4AssessmentTest', methodName = 'tc37_cliDisambiguation', methodParameterTypes = '']
    => org.opentest4j.AssertionFailedError: All Smith candidates must be shown before selecting a capture ==> expected: <true> but was: <false>
       org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
       org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
       org.junit.jupiter.api.AssertTrue.failNotTrue(AssertTrue.java:63)
       org.junit.jupiter.api.AssertTrue.assertTrue(AssertTrue.java:36)
       org.junit.jupiter.api.Assertions.assertTrue(Assertions.java:214)
       edu.icu.P4AssessmentTest.tc37_cliDisambiguation(P4AssessmentTest.java:200)
       java.base/java.lang.reflect.Method.invoke(Method.java:565)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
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
       java.base/java.lang.reflect.Method.invoke(Method.java:565)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
       java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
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

Test run finished after 6169 ms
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
