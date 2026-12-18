# RQ1 Summary: ChatUniTest + Claude Opus 5.5 (Student 1)

The RQ1 table of `MEETING_SUMMARY.md` for my two runs of ChatUniTest with Claude Opus 5.5 instead of GPT-4o. The "Flaky alone" column is split per tool (Rerun / NonDex / NIO); each of these cells is files (methods). P / S / V / B = polluter / state-setter / victim / brittle.

| Experiment | What it is | Started with | Built | Tests generated | Pass alone (files) | OD-checked so far (methods) | P | S | V | B | Flaky alone: Rerun | Flaky alone: NonDex | Flaky alone: NIO | Developer tests broken | ...known OD tests in IDoFT |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ChatUniTest + Opus, first 53 | focal methods of 53 main-study flaky tests | 53 flaky tests, one focal method each | 46 | 39 | 37 | 206 of 257 | 0 | 1 | **3** | 0 | 0 | 1 (6) | 1 (1) | 0 | - |
| ChatUniTest + Opus, next 129 | focal methods of 129 more flaky tests (rows 54-182) | 129 flaky tests, one focal method each | 117 | 102 | 96 | 268 of 369 (checked subset) | 0 | 0 | 0 | 0 | 1 (5) | 3 (9) | 0 | 0 | - |

**What the columns mean here** (as in `MEETING_SUMMARY.md`; the counts are for these two runs):
- **Started with / Built / Tests generated:** one flaky test with its focal method = one generation task. Built = the project built (first run: 7 of 53 failed to build; next run: 7 failed to build and 5 were skipped with status `skipped_junit`). Tests generated = ChatUniTest produced a test file.
- **Pass alone:** test files whose methods all pass when the file is run alone with `mvn test`. Only these are checked further. First run: 36 tasks = 37 files = 257 methods. Next run: 91 tasks = 96 files.
- **OD-checked:** methods for which iDFlakies (20 rounds) and the confirmation step gave a result. Counted in methods, not files. First run: 257 - 51 (20 did not run, 21 timed out, 10 incomplete). Next run: 369 - 101 (88 did not run, 13 timed out).
- **S, V:** first run: S 1 file (`RuntimeExceptionDao_updateRaw_60_0_Test` makes the existing test `LoggerTest#testNoArgs` pass). V 3 files, 19 methods (marine-api 2 files / 16 methods, wikidata-toolkit 1 file / 3 methods). In all 19 the polluter is an existing developer test, not a generated one.
- **Flaky alone:** Rerun = 100 reruns of each test alone. NonDex = 100 runs. NIO = 100 runs.
- **Developer tests broken:** 0 in both runs, because no generated file is a polluter.

**Notes**
- Next run: the checks (OD, Rerun, NonDex, NIO) ran on a subset, not on all 96 passing files: 48 of the 91 passing tasks (at most 2 per project, lowest numbers first), 52 files, 369 methods. The other 43 passing tasks (all ormlite) are not checked yet.
- Next run: Rerun 5 = mercury. NonDex 9 = mercury 6, weblogic-monitoring-exporter 2, typescript-generator 1. 4 mercury methods are in both, so 10 methods are flaky by Rerun or NonDex.
- Next run: NonDex did not check 6 zookeeper methods (the JVM crashed at start). NIO is inconclusive for 7 methods.
- First run: NonDex = eco-schema-catalog `InheritingMetadataContainer_remove_4_0_Test`. NIO = elasticjob `GsonFactory_registerTypeAdapter_0_0_Test`. 26 methods are flaky in total (19 OD victim + 6 NonDex + 1 NIO).
- FlakeSync and stress-ng are not run on these tests yet.

Details: `chatunitest_claude/README.md` (first 53) and `chatunitest_claude/rows_54_182/README.md` (next 129).
