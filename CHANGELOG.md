# Changelog

## v1.2.9 — 2026-12-01

Three consecutive successful Windows CI runs at the close of Part 1, on commit `ea06bf5` of the private main repository (tag `part1-final`; the version label 1.13.0 did not change), whose base is commit `1dca8a0`. The judgments, audits and run figures are in the private specification repository at commit `b43e36b`.

- `RELEASE_NOTES_v1.2.9.md`: English, with a Korean summary.
  - The runs: 46642471764, 46645596150 and 46649636346, all success, all with the long soak (300-second engine soak and joint sub-module soak). Before them, run 46610563059 on `1dca8a0` failed on three defects in steps that had not run on CI since mid-November, and run 46634134837 on `3ccf9d5` was cut by the board job's 15-minute limit.
  - Fixed: the spinal integration check sees all seven layers again (the session process reports its routes and the controller counts them again), the live-fire step's working folders and exit condition, and the board job's limit (30 minutes only with the long soak; every other run keeps 15).
  - Judgments (Opus / Sonnet / Fable, blocking / major / minor): the defect fixes reached 0 / 0 in round 2 for all three models, with a round 3 read by Opus alone; the time limit reached 0 / 0 in round 2. The guard kernel's re-examination had no whole-change signal and 0 strikes. The author is Claude Opus 5.5, so the Opus judgments are not independent of it.
  - Measured in the three runs: kill switch p90 742,300 / 969,700 / 743,800 ns (budget 1,000,000), wire upper median 22,500 / 36,000 / 28,700 ns (under the 38,000 ns budget in all three runs, measured on the helper's own path; whether that is the product's path is not run), joint soak 3 of 3, job memory 3 of 3, seven of seven layers 3 of 3.
  - Not met: none of the carried items closed (kill-switch item not run, owner-path wire and the smallest program's memory headroom carried, the second reduction refuted, wire identity not run). A successful run means every step succeeded, not that these items are met.
  - Local: full regression PASS 6,792 / FAIL 39 / ERROR 40 / SKIP 17 with 0 new failures; native test directory 1,219 run with one failure in an unchanged memory test that passed 5 of 5 alone.
  - Release gates: leak scan 0, private cross-match 0, wording check 0, SHA-256 list 5 of 5; a separate reader model read earlier versions and its findings were applied (it did not approve this version).
- `evidence/13-2026-12-01-part1-final-ci.json`: the figures, machine readable.
- `SHA256SUMS_v1.2.9.txt`: the SHA-256 of the five files of this release (release notes, evidence JSON, README, CHANGELOG, VERSION); the list does not contain its own hash.
- `README.md`: section #13; the repository table names the commits and the tag of this release.
- Not run: the project's own programs on the development PC (Smart App Control), a YAML parse of the workflow, the specification's round protocol for judged runs, production data, long-duration operation.
- No source code of the private repositories is published. Nothing here is a certification, and the judgments are by AI models, not by people or an outside organisation.

## v1.2.8 — 2026-11-28

The final Part 1 refactor, judged step by step by three AI models. Measured on commit `1dca8a0` of the private main repository, whose base is commit `8262adb`. The design record is in the private specification repository at commit `cae009c` (written before the main repository was changed) and the measurements at commit `9048770`.

- `RELEASE_NOTES_v1.2.8.md`: English, with a Korean summary.
  - Stopped by the Owner's rule (a step that fails twice in a row is stopped): the rewrite of the command log reader. The existing reader is unchanged and the gaps the judges found in it stay open, recorded privately.
  - Changed: a faster Green judgment for plain ASCII text with the same answers, slot texts must be plain text values, three unused internal definitions removed.
  - Judgments (Opus / Sonnet / Fable): design rounds 4 / 6 / 4, 6 / 3 / 6, 0 / 0 / 1 then 0; implementation 1 / 0 / 0 then 0. The author is Claude Opus 5.5, so the Opus judgments are not independent of it.
  - Measurements: guard judgment median 0.0157 ms to 0.0059 ms for ASCII slot text (Korean slot text unchanged within noise); full regression run 2 PASS 6,792 / FAIL 39 / ERROR 40 / SKIP 17 with 0 new regressions; native test directory 1,212 run, OK (23 skipped); combined cases and the joint chain the same as v1.2.7.
  - Disk of the main repository 7.93 GB to 5.97 GB: history repacked with nothing lost, an allow-list compressed transparently with every file hashed before and after, no record deleted. The builder's early size measurement read sensitive-looking files and recorded their size and SHA-256 only, against the project's rule; deleting that record is an Owner decision.
- `evidence/12-2026-11-28-final-refactor.json`: the figures, machine readable.
- `SHA256SUMS_v1.2.8.txt`: the SHA-256 of the five files of this release (release notes, evidence JSON, README, CHANGELOG, VERSION); the list does not contain its own hash.
- `README.md`: section #12; the repository table names the commits of this release.
- Not run: the full YAML parse of the CI workflow, production data, remote CI, long-duration operation. No remote CI run was started.
- No source code of the private repositories is published. Nothing here is a certification, and the judgments are by AI models, not by people or an outside organisation.

## v1.2.7 — 2026-11-27

The guard's Owner acts bound to a Windows Hello key: the Owner's decision on the item v1.2.6 left open. Measured on commits `5291823` and `8262adb` (final) of the private main repository, whose base is commit `b41c685`. The ledger is archived in the private specification repository at commit `82b948b`.

- `RELEASE_NOTES_v1.2.7.md`: English, with a Korean summary.
  - Two safety checks were made before any code and reported to the Owner: the first option would have made zero checkpoints, and the second does not close the three same-user rewrites. The Owner chose to proceed.
  - Built: one Windows Hello gesture per Owner act signs the position the act follows; an unsigned Owner line, or a chain that does not start with a signed creation or recovery, is refused.
  - Live check by the Owner: key created (RSA 2048), test signature verified.
  - Judgments: round 1 3 / 1 / 2, rounds 2 to 4 0 / 0 / 0.
  - Measurements: full regression PASS 6,792 / FAIL 39 / ERROR 40 / SKIP 17 with 0 new regressions on both commits; native test directory 1,208 run, OK (20 skipped); v1.2.6 had 1,182; 2,264 combined cases and the joint chain identical to v1.2.6; guard judgment median 0.0157 ms against a 0.4 ms budget. One engine benchmark was not run (Windows Smart App Control blocked this build's image).
- `evidence/11-2026-11-27-owner-route.json`: the figures, machine readable.
- `SHA256SUMS_v1.2.7.txt`: the SHA-256 of the five files of this release (release notes, evidence JSON, README, CHANGELOG, VERSION); the list does not contain its own hash.
- `README.md`: section #11; the repository table names the commits of this release.
- Not run: production data, remote CI, long-duration operation. No remote CI run was started.
- No source code of the private repositories is published. Nothing here is a certification, and the attacks and judgments are by AI models, not by people or an outside organisation.

## v1.2.6 — 2026-11-27

The Owner's decision on the two items v1.2.5 left open. Measured on commit `b41c685` of the private main repository, whose base is commit `9aea59e`. The ledger is archived in the private specification repository at commit `387cc2f`.

- `RELEASE_NOTES_v1.2.6.md`: English, with a Korean summary.
  - Alternate data stream check: implemented. The Owner's condition (a dedicated, minimum-privilege, read-only interface) passed in a narrower form than first offered. The two hidden-stream attacks of v1.2.5 are now held for judgment.
  - Keyed witness: stopped before implementation. A key protected for the current user opened in a second process of the same user in 2.25 ms with no prompt, and a key that stops a forgery needs the Owner's Windows Hello on every write. The Owner has three options.
  - Judgments: three implementation rounds, ending at 0 blocking findings from each of the three judging models.
  - Measurements: full regression PASS 6,792 / FAIL 39 / ERROR 40 / SKIP 17 with 0 new regressions (the first run on the same commit had 1 error in a connection-worker test that does not use the guard code; both runs kept); native test directory 1,182 run, OK; 2,264 combined cases identical to v1.2.5 case by case; guard judgment median 0.0153 ms against a 0.4 ms budget.
- `evidence/10-2026-11-27-owner-decision.json`: the figures, machine readable.
- `SHA256SUMS_v1.2.6.txt`: the SHA-256 of the five files of this release (release notes, evidence JSON, README, CHANGELOG, VERSION); the list does not contain its own hash.
- `README.md`: section #10; the repository table names the commits of this release.
- Not run: production data, remote CI, long-duration operation. No remote CI run was started.
- No source code of the private repositories is published. Nothing here is a certification, and the attacks and judgments are by AI models, not by people or an outside organisation.

## v1.2.5 — 2026-11-26

New attack variables against the guard kernel of the private main repository, a joint chain attack by three AI models and 2,264 combined cases, measured at commit `553d82b`, with the defects fixed in commits `08da2c5`, `cb0cefa` and `9aea59e`.

- `REVIEW_SCORECARD_2026-11-26.md`: Korean and English, with a table of terms.
  - Attack variables: Claude Opus 5.5 19, Claude Sonnet 5.5 116, Claude Fable 5.2 14, the builder 9; the four-step joint chain passed on the baseline commit and stops at its first step on the final commit.
  - Combined cases: 2,264 with 0 duplicate ids; misses 590 and false positives 5 on the baseline commit, misses 54 and false positives 3 on the final commit; 0 crash, 0 lost receipt and 0 lock left behind on both.
  - Judgments: 8 design rounds and 6 implementation rounds, ending at 0 blocking findings from each of the three judging models.
  - Measurements on the final commit: full regression PASS 6,792 / FAIL 39 / ERROR 40 / SKIP 17 with 0 new regressions; native test directory 1,167 run, OK; guard judgment median 0.016 ms against a 0.4 ms budget.
- `evidence/09-2026-11-26-joint-chain.json`: the figures, machine readable.
- `SHA256SUMS_v1.2.5.txt`: the SHA-256 of the six files of this release (scorecard, release notes, evidence JSON, README, CHANGELOG, VERSION); the list does not contain its own hash.
- `README.md`: section #9; the repository table names the commits of this release.
- Not fixed: two items that need the Owner's decision. Not run: production data, remote CI, long-duration operation. No remote CI run was started.
- No source code of the private repositories is published. Nothing here is a certification, and the attacks and judgments are by AI models, not by people or an outside organisation.

## v1.2.4 — 2026-11-25

Measured scorecard, adversarial review by three AI models and a 1,732-case stress test of the private main repository at commit `083af88`, with the four defects it found fixed in commit `2d08614`.

- `REVIEW_SCORECARD_2026-11-25.md`: Korean and English, with a table of terms.
  - Measurements: the Owner's one identity check; full regression PASS 6,792 / FAIL 39 / ERROR 40 / SKIP 17 with 0 new regressions on the final commit (PASS 6,792 / FAIL 39 / ERROR 40 / SKIP 17 with 0 new regressions on the measured commit); command round trip median 0.205 ms; C-only pipe meter upper medians 16.5 – 26.3 µs.
  - Attack: Claude Opus 5.5 (23 attacks: 0 breached, 8 partial, 15 blocked), Claude Sonnet 5.5 (not run: stopped by its safety classifier before it started; the request was not sent again with different wording), Claude Fable 5.2 (12 attacks: 3 breached, 4 partial, 5 blocked; the three breaches are one defect).
  - Four defects and their fixes, judged in three design rounds and in the implementation rounds.
  - Stress: 1,732 cases with 0 crash, 0 lost acknowledged receipt and 0 lock left behind; 21 vaccine tests; the Demo classification measured by import relations; the four release gates; the recorded residual risks.
- `evidence/08-2026-11-25-measured-review.json`: the figures, machine readable, with the SHA-256 of every measurement command.
- `SHA256SUMS_v1.2.4.txt`: the SHA-256 of the six files of this release (scorecard, release notes, evidence JSON, README, CHANGELOG, VERSION); the list does not contain its own hash.
- `README.md`: section #8; the repository table now names the two private repositories without links.
- Not run: the second-tier (assume-breach) attack; core DLL throughput (Smart App Control). No remote CI run was started.
- No source code of the private repositories is published. Nothing here is a certification, and the attacks and judgments are by AI models, not by people or an outside organisation.

## v1.2.3 — 2026-11-14

Closed-lexicon gate (Ultra Brain v1.8.4), Legacy v1.69 and the 9th adversarial judgment with a second independent review.

- `BENCHMARK_V1.8.4.md`: measured figures of Ultra Brain v1.8.4 and Ultra-Brain-Legacy v1.69. Five CI runs failed before four passed, and the causes are listed; one full-regression run, 6,790 / 41 / 40 / 17 with 0 new regressions; four soak samples (1,224,704 to 1,339,392 B), two of them above the 1.25 MiB figure of the headquarters specification. The 43 counterexamples of the 8th judgment are listed one by one: all 43 ran a cycle without the Owner on v1.8.3 and none does on v1.8.4.
- `EVALUATION_STAGE8_V184.md`: the builder's record (Claude Fable 5.2), the unedited 9th adversarial judgment by Claude Opus 5.5 and the unedited cross verification by Claude Sonnet 5.5. Verdicts: Opus partly / partly / not established; Sonnet partly / not established / not established. Of the thirteen 8th-judgment defects (Opus): 1 resolved, 5 partly, 6 not. New findings: commands made of registered words only pass without the Owner (write verbs on nouns classed public, 312 of 2,380 verb-noun commands; reads of protected nouns, 120), the version literal accepts IP addresses, the monitor console's probe button skips the clause dialog, raw paths remain outside the gate. The builder reproduced the claims and accepts nine sentences of its notes and specification as overclaims or errors.
- `evidence/07-v184-v169-benchmark.json`: the same figures in machine-readable form, with every one of the 43 commands and the builder's reproduction of the reviewers' claims.
- `README.md`: repository table (v1.8.4, v1.69), new #7 section.
- Corrections recorded: the 8th judgment ran 41 inputs, 43 is the builder's count; "32 clauses" is the window, the waiting evidence lists every clause; the gate is on two typed-command entry points, not on every path; "control tower" names a different component in the code; 187,486 is the check count of the pre-implementation prototype; nothing here is a certification.
- Not run: Claude Fable 5.1, named in the Owner's line-up "if possible", could not be run in this environment. No other model's output is presented as its view.
- No source code of the private repository is published.

## v1.2.2 — 2026-11-13

Compound-command gate (Ultra Brain v1.8.2), registered character set (v1.8.3) and the 8th adversarial judgment.

- `BENCHMARK_V1.8.3.md`: measured figures of Ultra Brain v1.8.2 and v1.8.3 and Ultra-Brain-Legacy v1.68. Four CI runs per version, all success; one full-regression run per version, both 6,790 / 41 / 40 / 17 with 0 new regressions; eight soak samples (1,220,608 to 1,306,624 B) shown individually because the same binary varies by tens of thousands of bytes between runs.
- `EVALUATION_STAGE8_V183.md`: the builder's record (Claude Fable 5.2) and the unedited 8th adversarial judgment by Claude Opus 5.5. Verdicts: partly / partly (established inside the commander path) / not established. Of the ten 7th-judgment defects none is resolved, two are partly resolved, eight are not. New findings: variants of radar words pass, a connective can weaken the judgment, three entry points bypass the gate, the waiting evidence lists only eight clauses. The builder reproduced the claims and lists eight overclaims of its own release notes and R&D report.
- `evidence/06-v183-v168-benchmark.json`: the same figures in machine-readable form.
- `README.md`: repository table (v1.8.3, v1.68), new #6 section.
- Corrections recorded: 228,057 is the check count of the pre-implementation design prototype, not of the product; 1,232,896 B is 1.18 MiB and one sample of eight; the 7th judgment's Unicode-space finding concerns the R0 prover, not the command entrance; "ALL PASS" applies to the CI unit tests only; this repository has no CI of its own.
- Legacy v1.68 mounts the v1.8.2 headers; the v1.8.3 headers are not mounted (on hold by Owner decision).
- No source code of the private repository is published. Nothing here is a certification.

## v1.2.1 — 2026-11-13

6th-judgment fixes (Ultra Brain v1.8.1) and the 7th adversarial re-judgment.

- `BENCHMARK_V1.8.1.md`: measured figures of Ultra Brain v1.8.1, Ultra-Brain-Legacy v1.67 and Ultra-Brain-Labs v1.1.0. Both full-regression runs are recorded: the first ended 6,789 / 42 / 40 / 17 because an existing product test searches a JSON dump for the port string `9443` and a random SHA-256 digest contained it; the second ended 6,790 / 41 / 40 / 17 with 0 new regressions. The slower host-cost sample of v1.8.1 is recorded as measured.
- `EVALUATION_STAGE8_V181.md`: the builder's record (Claude Fable 5.2) and the unedited 7th adversarial judgment by Claude Opus 5.5. Verdicts are unchanged from the 6th: partly / partly / not established. Of the ten 6th-judgment defects one is resolved, eight partly, one not; new defects were found in v1.8.1. The builder reproduced the claims and lists six overclaims of the v1.8.1 release notes.
- `evidence/05-v181-v167-benchmark.json`: the same figures in machine-readable form.
- `README.md`: repository table (v1.8.1, v1.67), new #5 section.
- Corrections recorded: 1,286,144 B is 1.23 MiB; the 6th judgment ranked ten defects, not nine; "0 % hallucination closed loop" is not what the slot-bound rule gives.
- No source code of the private repository is published. Nothing here is a certification.

## v1.2.0 — 2026-11-13

Stage 8 Small Intelligence Commander: benchmark ledger and the 6th cross-appraisal.

- `BENCHMARK_V1.8.0.md`: measured figures of Ultra Brain v1.8.0, Ultra-Brain-Legacy v1.65 and Ultra-Brain-Labs v1.1.0, each with its CI run or measurement condition. Sections on latency, memory, determinism, regression, compilers, headquarters docking, a table that corrects the Owner directive's figures against the measurements, and the verified scope of the non-CI integrity mechanisms.
- `EVALUATION_STAGE8.md`: the builder's record (Claude Fable 5.2) and the unedited 6th adversarial judgment by Claude Opus 5.5, which answered the Owner's three questions with partly / partly / not established, plus the builder's reproduction of the judgment's counterexamples.
- `evidence/04-v180-v165-benchmark.json`: the same figures in machine-readable form.
- `README.md`: repository table, the #4 section with the benchmark table and the appraisal summary.
- Corrections recorded: 1,273,856 B is 1.21 MiB (not 1.27 MiB); no cloud-model latency ratio is published; DPAPI binds to the Windows user profile, not to a hardware key; SourceSeal was not verified for v1.8.0; no sandbox run exists for v1.8.0.
- No source code of the private repository is published. Nothing here is a certification.

## v1.1.0 — 2026-11-13

- `03_CORTEX_BENCHMARK_AND_CROSS_APPRAISAL.md`: C-Seed-1 Cortex benchmark receipts (Ultra Brain v1.7.90, Legacy v1.60) and the Fable 5.1 / Opus 5.5 cross-appraisal (5th judgment).

## Earlier

- `02_C-SEED-0_VS_CLAUDE.md` with four Opus 5.5 judgments, and the C-Seed-0 execution receipts and sandbox recordings (2026-11-11).
