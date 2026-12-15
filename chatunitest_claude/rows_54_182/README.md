
# ChatUniTest with Claude Opus 5.5: rows 54-182, subset flakiness checks

Second part of `../README.md` (rows 1-53). Same tools, same checks, same machine (Windows laptop, WSL2 Ubuntu 24.04, 16 CPUs, JDK 8/11/17, Maven). The folder `../` is commit 1 and is not changed.

## What was run

The flakiness checks ran on a **subset**, not on all passing rows of 54-182: rows >= 54, at most **2 rows per project**, lowest row numbers first (`task_csvs/subset_lane1-4.csv`, made by `make_subset_tests.py`). This is not a random sample.

- 48 rows, 52 generated test files, **369 test methods**, 40 projects, 4 lanes in parallel.
- Checks per row: iDFlakies (20 rounds) with od_confirm and od_recheck, NIO (100 runs), NonDex (100 runs), 100 reruns of each test alone.
- Every stage has all 48 rows. Rerun and NIO have 100 runs for every method they cover.

## Result: 10 of 369 methods are flaky

Flaky = fails in the 100 plain reruns or under NonDex (rerun 5, NonDex 9, 4 in both).

| Project (row) | Methods | Found by | Cause |
|---|---|---|---|
| mercury (104), `EventEmitter_getJournaledRoutes_8_0_Test` | 7 | 5 in plain reruns, 6 under NonDex; 4 in both, 1 only reruns, 2 only NonDex | The EventEmitter constructor loads `journal.yaml` in a background task. The test `setUp()` clears the shared `journaledRoutes` map while that task still runs, so extra routes appear (`expected:<2> but was:<4>`). One bug in one test class. |
| weblogic-monitoring-exporter (179), `MBeanSelector_getRequest_17_0_Test` | 2 (`requestIsRepeatable`, `sameSelectorsProduceSameRequest`) | NonDex only | JSON field order differs |
| typescript-generator (174), `TypeScriptGenerator_generateTypeScript_3_0_Test#testGenerateIsDeterministic` | 1 | NonDex only | output order differs |

- Mercury plain reruns of the first run: 5 methods failed 17, 36, 44, 49 and 62 of 100. On an idle machine later the rates were different (for example 19 and 97 of 100 for two methods), so the rate depends on timing. Load during the lanes was not the cause.
- By cause (my classification, not from a tool): 7 async wait (mercury), 3 ID (unordered output). OD: 0 confirmed. NIO: 0.
- The mercury methods that failed only under NonDex (`emptyWhenNoRoutes`, `returnsAllJournaledRoutes`) are in the same class with the same `setUp()`. I assumed the same cause and did not check them one by one.
- iDFlakies flagged 3 methods as OD (ormlite row 107, `RuntimeExceptionDao_commit_86_0_Test`). od_confirm did not reproduce them, so they are not counted.
- 37 more methods were flagged only as suspected polluters of existing tests (40 methods have `idflakies_polluter_of` > 0). od_confirm: 98 of 101 `not_by_generated`, 3 `not_reproduced`.
- `summary.txt` says "flagged by any check: 50". This is **not** a flaky count (it includes the suspected polluters). Use the 10 above.

## Not covered (read the numbers above with this)

- **iDFlakies: 101 of 369 methods have no result.** 88 methods in 11 rows were not run (4 rows ran 0 of 20 rounds, 4 rows the iDFlakies test runner failed, 3 rows have mixed JUnit 4/5, which it does not support). 13 methods in 2 rows timed out. So OD is probably a lower bound.
- **NIO: 7 methods have no result** (pac4j row 152, `JsonHelper_toJSONString_3_0_Test`, every run errored with "no testrunner result"). Status `inconclusive`.
- **NonDex: 6 methods were not checked** (zookeeper row 067, `RequestThrottler_setMaxRequests_2_0_Test`). The forked JVM crashed at start ("Error occurred in starting fork"), no test ran, in the lane and again in a rerun on an idle machine. The tool still wrote `no_flaky_found` and the summary files show `nondex_flaky = false` for these 6 methods. That `false` means "not checked".
- Coverage: rerun 369 of 369, NonDex 363, NIO 362, iDFlakies 268.

## Comparison with rows 1-53

Rows 1-53 had 26 flaky of 257 methods (19 of them confirmed OD). Here it is 10 of 369 (about 2.7%). These are not comparable: this is a sample of the first 2 rows per project, and iDFlakies covered less.

## What is in this folder

    rows_54_182/
      README.md                       this file
      results/
        summary.txt, summary_all.csv  counts, and one row per method with every check (use summary_all.csv)
        od_confirm_all.csv, od_recheck_all.csv
        generation_results.csv        generation status per focal method (rows 1-182)
        proxy_usage.csv               every Claude request (rows 1-182)
        expansion_passing.csv         the archives where a flaky-side test generated with Opus passes alone
      task_csvs/
        generate_54_182.csv           focal methods of rows 54-182
        subset_lane1-4.csv            the methods that went into each check lane
      logs/
        generate.log, replay.log, replay_fix.log   newer than ../logs/ (the files differ)
        subset_lane1-4.log            output of the four check lanes
      replay/                         newer than ../replay/ (the files differ); rows.zip = per-row folders
      generated_tests_rows_54_182.zip out/runs rows 54-182: generated tests, other_overloads, build.log, maven.log
      checks_light/lane1-4/           small result files of each check (same layout as ../checks_light)

Not included: raw check output `out_checks_subset/` (13 GB, stays on the laptop), the `tmp/` folders of each row (left out of the zip, test-run leftovers), `out/extracted/`, `venv/`, `maven-m8/`. The raw output of the first run (`out_checks`, 49 GB) is on Suzzana's Drive as `out_checks_raw.zip`.
