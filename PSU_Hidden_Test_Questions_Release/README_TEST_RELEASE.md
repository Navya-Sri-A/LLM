# Final 50 PSU test questions — release after methods freeze

Test A: T001–T025 (familiar S01–S08 sources). Test B: T026–T050 (new S09–S15 policy topics).

No gold labels are included. Use the identical **frozen** method in both parts. Rebuild indexes when switching policy corpora; this is data loading, not a method change.

- For Test A, use `PSU_Original_Policy_Excerpts_S01-S08_v1.csv` (23 excerpts).
- For Test B, use `PSU_Combined_Policy_Excerpts_S01-S15_v1.csv` (55 excerpts).

Submit a CSV with columns `id,prediction,retrieved_ids,raw_output` and 50 rows. The prediction must be one of YES, NO, INSUFFICIENT_INFO (INVALID is scored wrong). Evidence IDs are semicolon-separated, and raw output is the unedited Qwen output. Do not manually correct or replace predictions.

