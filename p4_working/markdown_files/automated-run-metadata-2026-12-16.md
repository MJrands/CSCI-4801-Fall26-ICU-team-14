# automated-run-metadata-2026-12-16.json

Converted from `evidence/automated-run-metadata-2026-12-16.json`.

```json
{
  "started_at": "2026-12-16T20:25:31.408385+00:00",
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
  "java_version": "openjdk version \"25.0.3\" 2026-04-21 LTS\nOpenJDK Runtime Environment Microsoft-13877124 (build 25.0.3+9-LTS)\nOpenJDK 64-Bit Server VM Microsoft-13877124 (build 25.0.3+9-LTS, mixed mode, sharing)\n",
  "platform": "win32",
  "python_version": "3.14.4 (tags/v3.14.4:23116f9, Apr  7 2026, 14:10:54) [MSC v.1944 64 bit (AMD64)]",
  "compile_command": [
    "C:\\Program Files\\Microsoft\\jdk-25.0.3.9-hotspot\\bin\\java.EXE",
    "com.sun.tools.javac.Main",
    "-source",
    "17",
    "-target",
    "17",
    "-encoding",
    "UTF-8",
    "-cp",
    "C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\assessment\\.deps\\sqlite-jdbc-3.45.3.0.jar;C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\assessment\\.deps\\slf4j-api-1.7.36.jar;C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\assessment\\.deps\\junit-platform-console-standalone-1.11.4.jar",
    "-d",
    "C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\assessment\\evidence\\runs\\20261216T202531405369Z\\classes",
    "C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\baseline\\src\\main\\java\\edu\\icu\\data\\DatabaseManager.java",
    "C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\baseline\\src\\main\\java\\edu\\icu\\Main.java",
    "C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\baseline\\src\\main\\java\\edu\\icu\\model\\Student.java",
    "C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\baseline\\src\\main\\java\\edu\\icu\\model\\Submission.java",
    "C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\baseline\\src\\main\\java\\edu\\icu\\service\\ImageMatchService.java",
    "C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\baseline\\src\\main\\java\\edu\\icu\\service\\ZipService.java",
    "C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\baseline\\src\\main\\java\\edu\\icu\\SetupSampleData.java",
    "C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\assessment\\src\\test\\java\\edu\\icu\\P4AssessmentTest.java"
  ],
  "test_command": [
    "C:\\Program Files\\Microsoft\\jdk-25.0.3.9-hotspot\\bin\\java.EXE",
    "-Djava.awt.headless=true",
    "-Devidence.root=C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\assessment\\evidence\\runs\\20261216T202531405369Z",
    "-cp",
    "C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\assessment\\evidence\\runs\\20261216T202531405369Z\\classes;C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\assessment\\.deps\\sqlite-jdbc-3.45.3.0.jar;C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\assessment\\.deps\\slf4j-api-1.7.36.jar;C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\assessment\\.deps\\junit-platform-console-standalone-1.11.4.jar",
    "org.junit.platform.console.ConsoleLauncher",
    "execute",
    "--scan-class-path",
    "--disable-ansi-colors",
    "--fail-if-no-tests",
    "--reports-dir",
    "C:\\Users\\dashe\\AppData\\Local\\Temp\\claude\\s\\661983818165\\scratchpad\\p4j\\pkg\\ICU_P4_Code_and_Tests\\assessment\\evidence\\runs\\20261216T202531405369Z\\junit"
  ],
  "source_verification": "All baseline Git blob hashes verified",
  "compile_exit_code": 0,
  "test_exit_code": 1,
  "ended_at": "2026-12-16T20:25:38.692604+00:00"
}
```
