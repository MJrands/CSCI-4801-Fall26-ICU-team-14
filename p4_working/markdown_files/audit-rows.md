# audit-rows.csv

Converted from `evidence/ocs-export-2026-12-16/audit-rows.csv`.

| id | student_id | status | match_score | override_reason | live_image_path | timestamp | ref_image_path | reference_exists | live_exists |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1001 | ACCEPTED | 1.0 |  | sample_captures/1001_alice_match.jpg | 2026-12-16T16:42:27.39792506 | reference/1001.jpg | True | True |
| 2 | 1001 | FLAGGED | 0.16 | Operator declined override | sample_captures/unknown_imposter.jpg | 2026-12-16T16:42:33.964702941 | reference/1001.jpg | True | True |
| 3 | 1002 | ACCEPTED_WITH_OVERRIDE | 0.16 | Sample ID checked | sample_captures/bob_imposter.jpg | 2026-12-16T16:42:38.014119015 | reference/1002.jpg | True | True |
