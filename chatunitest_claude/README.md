# ChatUniTest with Claude Opus 5.5: generated tests and flakiness checks

## The task

ChatUniTest is a tool that asks an LLM to write unit tests for one method. In the main study it used GPT-4o. Here it uses **Claude Opus 5.5** instead.

1. Take the focal method (the production method a flaky test is about) found by the earlier focal step for 53 flaky tests of the main study.
2. Let ChatUniTest + Claude generate tests for each focal method.
3. Run the generated tests that pass through the main study's flakiness checks and count how many are flaky.

## Result in one table

| Stage | Result |
|---|---|
| Focal methods given | 53 |
| Got generated tests | 39 of 53 (7 build_failed, 4 no_tests, 3 timeout) |
| Pass all their tests (replay) | 36 of 39 rows = 257 test methods |
| **Flaky generated test methods** | **26 of 257** |

The 26 flaky methods:

| Type | Methods | Where (full names in `results/summary_all.csv`) |
|---|---|---|
| OD (order dependent), confirmed | 19 | marineapi 16 (`AISMessageFactory_create_0_0_Test` 5, `AbstractAISMessageListener_sentenceRead_0_0_Test` 11), wikidata-toolkit 3 (`DirectoryManagerFactory_createDirectoryManager_2_0_Test`) |
| ID (NonDex) | 6 | eco-schema-catalog, `InheritingMetadataContainer_remove_4_0_Test` (2 rows, `testRemoveExisting` appears in both) |
| NIO | 1 | elasticjob, `GsonFactory_registerTypeAdapter_0_0_Test#assertRegisterTypeAdapter` |
| 100 reruns of each test alone | 0 | |


- All 19 OD cases are generated tests that fail only after an **existing** test of the project ran (polluter is not a generated test). No existing test was confirmed as a victim of a generated test.
- OD is probably a lower bound: iDFlakies gave no usable result for 51 of 257 methods (20 not_run, 21 timeout, 10 incomplete).
- iDFlakies flagged 37 generated methods as OD candidates. The confirmation step reproduced 19 and did not reproduce 18.
- `summary.txt` says "flagged by any check: 120". This is **not** a flaky count: it includes 110 methods that were only suspected polluters of existing tests, which the confirmation step did not confirm. Use the 26 above.
- Brittle: 1, an existing test (ormlite `LoggerTest#testNoArgs`), not a generated one.

## Generation details

- 53 rows. 39 generated (41 test files). Not generated: rows 5, 13 (graylog frontend build), 25, 28, 32, 34, 35 (wildfly-naming dependencies could not be resolved, even after merging the archive's Flakym2) = build_failed; rows 8, 9, 46, 47 = no_tests (ChatUniTest ran 9-18 min, 0 API errors, kept no test); rows 45, 48, 52 = timeout (1800 s limit).
- Replay (`mvn test` of each generated file): 39 rows, 36 passed all tests. Rows 6 and 14 ran 0 tests (no_tests_ran) and row 36 was partly_failed (3 of 4 methods passed), also with the Mockito fix, so they were not checked further.
- Claude through a proxy: 370 requests, 0 errors, all `end_turn`, none cut off at max_tokens. Output tokens up to 9801; 365 of 370 requests used more than ChatUniTest's 1024 limit, so the raised limit works. Cost **$21.04** (pilot included).
- All 41 generated test files parse as Java and end with a closing brace (checked with javalang).

## How i ran it

Machine: Windows laptop, WSL2 Ubuntu 24.04 (16 CPUs, 7 GB RAM seen by WSL), tmux.
Tools: OpenJDK 8, 11, 17; Maven 3.8.7 (installed natively in WSL); Python venv with `anthropic==2.8.0` and `javalang==0.13.0`; protoc 2.5.0 built from source for the hadoop rows (`HADOOP_PROTOC_FIX.txt`).
Code: `chatunitest_claude_package.zip` from Suzzana, and i didnt change anything. The API key was typed with `read -s` and only exported in the shell.

```
bash run.sh setup ~/focal_work/focal_package/out    # 182 rows built, one test call to Claude
bash run.sh generate --limit 1                      # pilot
bash run.sh generate --limit 53                     # the 53 main-study tests
LANES=2 bash run.sh checks                          # replay, then OD, NIO, NonDex, 100 reruns
```

Differences from the package README: `LANES=2` instead of 4 (WSL only has 7 GB RAM); Maven 3.8.7 from Ubuntu instead of the Windows Maven; protoc 2.5.0 and JDK 17 installed by hand.

Checks (the main study's tools):
1. Replay: each generated file with the module's own `mvn test` (Mockito fix tried once more for rows that failed).
2. OD: iDFlakies, 20 rounds, then `od_confirm.py` and `od_recheck.py`.
3. NIO: each test twice in one JVM, 100 times.
4. ID: NonDex, 100 seeds.
5. Reruns: each test alone, 100 times.

## Not done yet

- Rows 54-67 (the other 14 main-set tests) and the expansion (115 focal methods): waiting for Suzzana.
- Comparison with the gpt-4o results for the same 53 tests.
- The 14 rows without generated tests were not rerun.

## What is in this folder

```
chatunitest_claude/
  README.md                     this file
  results/
    generation_results.csv      one row per focal method: status, tests_generated, api_errors, build_status
    proxy_usage.csv             every Claude request: tokens, answer_chars, cost_usd, stop_reason, error
    summary.txt                 final counts printed by run.sh checks
    summary_all.csv             one row per generated test method with every check's result (use this one)
    od_confirm_all.csv          OD confirmation: category per tested test (victim, brittle, not_reproduced, ...)
    od_recheck_all.csv          the per-method re-check of the cases od_confirm rejected
  task_csvs/
    generate.csv                the 182 rows built from the focal results (row_number, zip, selected_method, ...)
    tests_lane1.csv             generated test methods that went into check lane 1
    tests_lane2.csv             same for lane 2
  logs/
    generate.log                output of the generation runs
    replay.log                  output of the replay
    replay_fix.log              output of the replay with the Mockito fix
    lane1.log, lane2.log        output of the two check lanes
  replay/
    genreplay_out/              replay results (results.csv, methods.csv; the per-row folders are zipped in rows.zip)
    genreplay_fix_out/          same, with the Mockito fix (also rows.zip)
  generated_tests.zip           out/runs: one folder per row with the generated tests and ChatUniTest's logs
  checks_light/                 small result files of each check, same layout as out_checks/
    lane1/, lane2/              summary.csv; idflakies/rows.csv; nio/rows.csv; nondex/rows.csv;
                                rerun/rows.csv and runs.csv; od_confirm/od_confirm.csv; od_recheck/recheck.csv;
                                per row: idflakies_flaky.csv, nio.csv, nondex_flaky.txt
```

Not included: the raw check output `out_checks/` (49 GB, mostly iDFlakies test output of one lane), `out/extracted/` (the downloaded projects), `venv/`, `maven-m8/`. The raw output stays on the laptop.
