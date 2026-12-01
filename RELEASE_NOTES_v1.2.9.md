# Ultra-Brain-Showcase v1.2.9: Three Consecutive Successful Windows CI Runs at the Close of Part 1, with Five Items Carried into Part 2

Date: 2026-12-01.

- This release is not a certification by any accredited body. It records measured figures and judgments written by AI
  models.
- Every judgment came from AI models of one company (Anthropic). It is not an independent audit by people or by an
  outside organisation.
- No source code of the private repositories is published.
- The Owner is the individual user who makes the final decisions for this project.
- The CI runs below belong to the private main repository. Their links open only for accounts with access to it; the
  figures are copied here and in the evidence file.

Terms used below:

- **CI run:** one run of the main repository's Windows workflow on a GitHub-hosted Windows machine, where Windows Smart
  App Control does not block the project's own programs. It has three jobs: the board (the engine's own checks, its
  soak and the unit tests of the runner), the native core, and the sub-modules.
- **Part 1 / Part 2:** the project's work plan. Part 1 is the product's core and its guard; Part 2 is the next stage.
- **Engine / soak:** the engine is the product's native core program. A soak keeps a program under continuous load for a
  fixed time and records its memory (peak commit: the most memory it reserved) and CPU (idle CPU: CPU time used while
  idle).
- **Sub-modules / helper programs:** four small programs that run beside the engine as separate processes. The smallest
  of them has a memory budget of 524,288 bytes.
- **Long soak:** a CI option that runs the engine soak and the joint soak of the four sub-modules for 300 seconds each,
  instead of 30. The workflow itself names it the release verification.
- **Spinal integration check:** a check that every one of the seven layers of the product's internal message routes was
  used at least once during a run. The **controller** (the part that drives the sub-modules) keeps a **ledger**, a
  count of the routes used. A **site** is a place in the code that records a route; a static scan checks every site
  and counts the **bypasses**, places that send a message without recording it.
- **Kill switch p90:** the time to stop a helper program on command, at the 90th percentile of the samples.
- **Wire latency, upper median:** the round-trip time of one message through the helper program that carries
  messages, as the higher of the two middle values of the samples. The **owner-path wire** is the same round trip on the
  path that the Owner's commands use.
- **Held:** commands still waiting in the queue without an answer at the end of a soak.
- **Live-fire gate proofs:** tests that run the product's approval gate (the step that allows or refuses an act)
  against real attempts in an isolated folder.
- **Paired measurement:** two builds measured in the same run, one with a change and one without, so the change's
  effect can be told apart from the machine's.
- **Real-process checks:** the engine's own checks, each run as a separate process (15 kinds).
- **Carried item:** a measured requirement from an earlier stage that is not yet met. It stays open until a judged run
  meets it.
- **Guard kernel:** the main repository's own check layer, which judges each development act. Here it re-examined the
  builder's changes. A **whole-change signal** is a risk it reports for a change as a whole; a **strike** is a penalty
  point it records against a session.
- **Designated core:** a fixed set of 191 tests inside the full regression that must all pass.
- **Native test directory:** the main repository's own unit tests of its native and guard layer. They are not among the
  6,888 tests of the full regression.

Covered:

- The private main repository Ultra-Brain, commit `ea06bf5`, tagged `part1-final` and released there. Its base is
  commit `1dca8a0` from v1.2.8.
- The private specification repository Ultra-Brain-Legacy, commit `b43e36b`: the judgments, the guard kernel's results,
  the figures of the three runs and the logs of the two runs that did not succeed.

The main repository's version label (1.13.0) did not change. The tag marks the end of Part 1's work; it is not a new
version number, and it does not mean that every Part 1 requirement is met (see "Not met").

## Documents

- [evidence/13-2026-12-01-part1-final-ci.json](evidence/13-2026-12-01-part1-final-ci.json): the figures, machine readable.
- [SHA256SUMS_v1.2.9.txt](SHA256SUMS_v1.2.9.txt): the SHA-256 of the five files of this release (release notes,
  evidence JSON, README, CHANGELOG, VERSION). A list cannot hold its own hash.

## What was asked

After the monthly free CI minutes reset, the Owner asked for three things:

- three consecutive successful CI runs on one commit;
- if the Windows machine found new defects, fixes that remove no existing check, test or requirement, judged by three
  AI models and the guard kernel, then three consecutive successes again on the fixed commit;
- a release of the result, without lowering any requirement or gate.

Two of the Owner's rules applied throughout. The same failure is not retried more than twice; it is stopped and recorded.
No requirement, gate or threshold may be lowered.

## The runs

All runs use the long soak and run all three jobs.

| Run | Commit | Result | Board job | Sub-module job | Native job |
|---|---|---|---:|---:|---:|
| [46610563059](https://github.com/CSY8515/Ultra-Brain/actions/runs/46610563059) | `1dca8a0` | failure (three defects) | - | - | - |
| [46634134837](https://github.com/CSY8515/Ultra-Brain/actions/runs/46634134837) | `3ccf9d5` | cancelled (the board job's 15-minute limit) | - | - | - |
| [46642471764](https://github.com/CSY8515/Ultra-Brain/actions/runs/46642471764) | `ea06bf5` | **success** | 1,104 s | 1,076 s | 70 s |
| [46645596150](https://github.com/CSY8515/Ultra-Brain/actions/runs/46645596150) | `ea06bf5` | **success** | 1,034 s | 1,374 s | 58 s |
| [46649636346](https://github.com/CSY8515/Ultra-Brain/actions/runs/46649636346) | `ea06bf5` | **success** | 1,023 s | 1,346 s | 47 s |

Every push of the fixes was marked to skip CI, so no other run was started.

## What the first run found

The three defects were all in CI steps that had not run since mid-November. Every run in between was refused by GitHub
billing, and Smart App Control skips those steps on the development PC.

1. **The spinal integration check saw 6 of its 7 layers.** Since the previous stage, the part of the product that
   drives the four helper programs runs in a separate session process. That process recorded the routes it used in its
   own ledger, and the controller's ledger never saw them.
   - Fix: the session now reports the routes it used with each ordinary reply, and the controller counts them again in
     its own ledger. A malformed report ends the session and nothing is counted.
   - The timed sample replies used for the wire latency carry nothing more than before.
   - What remains: the controller's ledger now holds the session's own statement of its routes. The ledger only counts;
     no action is allowed or refused because of it.
2. **The live-fire gate step was refused by its own isolation rule.** The step wrote its working folders inside the
   repository, where the test tool must refuse them. The folders now go to the system's temporary directory; the
   uploaded files are unchanged.
3. **The same step's exit condition expected an older verdict.** A change adopted in an earlier stage replaced that
   verdict. The condition now matches the current one; every other condition is unchanged.

## What the second run found

The board job was stopped by its 15-minute limit in the middle of the unit tests; every earlier step had succeeded.
This was not a new defect:

- With the long soak, the engine soak takes 300 seconds plus 30 seconds idle instead of 30 plus 5.
- The same limit had cut long-soak board jobs three times on 2026-11-17.
- An earlier stage had kept the limit at 15 by judging the board job in a short-soak run instead. That route never runs
  the 300-second engine soak.

The fix raises the limit to 30 minutes (1,800 s), the sub-module job's limit, and only when the long soak is asked for.
Every other run keeps 15. No step, test or soak changed.

- The estimated worst case is about 1,260 s, from CI records: the longest time before the unit tests (475 s), the
  longest unit-test step seen since mid-November (655 s), the live-fire step's own limit (120 s) and about 10 s more.
- In the three runs above, the longest board job took 1,104 s. All three took longer than 900 s, the old limit.

## How it was judged

Three judging models read the fixes separately: Claude Opus 5.5, Claude Sonnet 5.5 and Claude Fable 5.2. The fixes and
this release were written by Claude Opus 5.5 as technical lead. The Opus judgments are therefore not independent of the
author; Sonnet and Fable are different models.

Findings per round (blocking / major / minor):

| Round | Opus | Sonnet | Fable |
|---|---|---|---|
| Defect fixes, round 1 | 0 / 0 / 5 | 0 / 1 / 3 | 0 / 1 / 6 |
| Defect fixes, round 2 | 0 / 0 / 2 | 0 / 0 / 3 | 0 / 0 / 2 |
| Defect fixes, round 3 (Opus only) | 0 / 0 / 1 | not read | not read |
| Time limit, round 1 | 0 / 1 / 3 | 0 / 0 / 3 | 0 / 1 / 3 |
| Time limit, round 2 | 0 / 0 / 1 | 0 / 0 / 1 | 0 / 0 / 1 |

- Round 3 of the defect fixes was read by Opus alone, the author. Sonnet and Fable last read round 2.
- Both major findings on the time limit were wrong figures in the new comment. Opus and Fable found them against the CI
  records, and they were corrected before the commit.
- The guard kernel re-examined each change. It reported no whole-change signal and recorded no strike.

## Scorecard (the three successful runs)

| Item | Run 1 | Run 2 | Run 3 | Verdict |
|---|---:|---:|---:|---|
| Spinal integration, layers seen of 7 | 7 | 7 | 7 | all 7 in every run; the scan found 29 sites and 0 bypasses |
| Kill switch, p90 (budget 1,000,000 ns) | 742,300 ns | 969,700 ns | 743,800 ns | within budget in every run |
| Wire latency, upper median (budget 38,000 ns) | 22,500 ns | 36,000 ns | 28,700 ns | under budget in all three runs |
| Job memory of the four sub-modules | 2,138,112 B | 2,166,784 B | 2,129,920 B | each within its own limit, 3 of 3 |
| Joint soak of the four sub-modules, 300 s | 102,768 commands, 0 held | 71,244, 0 held | 75,224, 0 held | 3 of 3 pass |
| Engine soak, 300 s (budget 1,572,864 B) | peak 880,640 B | 876,544 B | 876,544 B | within budget; idle CPU 0.0 s |
| Live-fire gate proofs | pass | pass | pass | |
| Real-process checks of the engine | 15 of 15 | 15 of 15 | 15 of 15 | |

- The project's own three-run aggregate reports the wire latency as met.
- The figure is measured on the helper's own path. This does not show that the product's path meets the budget; that
  is a separate item, "wire identity", which was not run (see "Not met").

## Not met

The project's own three-run aggregate over these runs closed **none** of the carried items. A successful run means
that every step of the workflow succeeded. It does not mean that these items are met:

- **The kill-switch item: not run.** The p90 was inside the budget in every run. The item's rule, however, counts only
  runs on a slow machine (a median call time of at least 50,000 ns) and needs three of them. Only run 2 was one
  (65,400 ns); runs 1 and 3 took 43,700 and 45,600 ns.
- **The owner-path wire latency: carried.** Upper medians were 49,500, 82,700 and 63,000 ns, over the 38,000 ns budget.
- **The memory headroom of the smallest helper program: carried.** It was short in all three runs. Its peak of 487,424
  bytes against a 524,288-byte budget leaves 36,864 bytes, below the required 49,152.
- **Two code changes meant to reduce that program's memory:** each is judged by a paired measurement. The first was
  met. The second stays carried because its paired measurement refuted it.
- **Wire identity: not run in any run.** The measured path is not the product's path.

## Local checks

- **Full regression, 6,888 tests, on `3ccf9d5`:** PASS 6,792 / FAIL 39 / ERROR 40 / SKIP 17.
  - The designated core passed 191 of 191.
  - New failures: 0.
  - The 79 failures and errors are inside the 81 tests the Owner exempted in earlier releases. Not every test passed.
- **Native test directory, on `3ccf9d5`:** 1,219 run, 1 failure, 19 skipped.
  - The failure was in an unchanged test that measures a process's committed memory. It measured one 4 KiB page more
    than it expects.
  - That test passed 5 of 5 when run again alone on the same commit.
- **`ea06bf5`:** it differs from `3ccf9d5` only in the CI workflow. The three test modules that read that file passed
  155 tests; nothing else was run again there.

## Release gates

Four automatic checks of the five files of this release, run before publishing:

| Check | What it looks for | Result |
|---|---|---|
| Leak scan | keys, tokens, email addresses, local paths, IP addresses, machine and account names, key files | 0 hits |
| Private cross-match | the private repositories' file names, code names and any shared 6-line block | 0 hits |
| Wording check | slang, exaggeration words and internal abbreviations | 0 hits |
| SHA-256 list | every file's hash recomputed against the list | 5 of 5 match |

A separate reader model that did not write the text read earlier versions for overstatement and unexplained terms, and
its findings were applied. It did not approve this version.

## Not run

- the project's own programs on the development PC (Smart App Control blocks them), including a local reproduction of
  the first defect;
- a parse of the workflow file by a YAML parser or linter (none is installed; the first run on the new commit was the
  parse);
- the specification's round protocol for judged CI runs (these three runs belong to no round);
- production data;
- long-duration operation.

## Carried into Part 2

- the five items under "Not met";
- the rewrite of the command log reader, stopped on 2026-11-28 by the Owner's rule;
- the trust placed in the session's own report of its routes (first defect);
- three small items the judges left open:
  - a duplicated comment in one test file;
  - a test name that no longer matches what it checks;
  - no time limit of its own on the unit-test step.

  The commit message of `3ccf9d5` says the duplicated comment was fixed. It was not.

## 한국어 요약

- **결과**: 비공개 본 저장소의 커밋 `ea06bf5`에서 Windows CI를 연속 3회 실행해 3회 모두 성공했습니다(장시간 소크 포함). 이 커밋에 태그 `part1-final`과 릴리즈를 냈습니다.
  - 버전 표기 1.13.0은 그대로입니다.
  - 태그는 Part 1 작업의 끝을 표시할 뿐, 모든 요구치가 충족됐다는 뜻이 아닙니다(아래 "닫히지 않은 것").
- **그 전의 두 실행**
  - 첫 실행(`1dca8a0`)은 결함 3건으로 실패했습니다. 셋 다 11월 중순 이후 결제 거부로 CI에서 한 번도 돌지 않은 단계였습니다.
    - 척수 통합 검사가 7층 중 6층만 보던 문제
    - 라이브파이어 단계가 자기 격리 규칙에 거절된 문제
    - 그 단계의 종료 조건이 옛 판정을 기대한 문제
  - 둘째 실행(`3ccf9d5`)은 보드 잡의 15분 제한에 잘렸습니다. 새 결함이 아니며, 11월 17일에도 같은 일이 세 번 있었습니다.
    - 장시간 소크를 요청할 때만 30분으로 늘렸고, 다른 실행은 15분 그대로입니다.
    - 세 실행의 보드 잡은 최대 1,104초였습니다.
- **판정(차단 / 주요 / 경미, Opus · Sonnet · Fable)**
  - 결함 수정 2회차: 0/0/2 · 0/0/3 · 0/0/2. 3회차는 Opus(작성자)만 읽었습니다(0/0/1).
  - 제한 수정 2회차: 세 모델 모두 0/0/1.
  - 가드 커널의 재검토: 전체 신호 없음, strike 0.
  - 수정과 이 릴리즈는 Claude Opus 5.5(기술 총괄)가 썼으므로 Opus의 판정은 작성자와 독립적이지 않습니다.
- **3회 측정**
  - 킬스위치 p90: 742,300 / 969,700 / 743,800 ns로 예산 1 ms 안.
  - 와이어 상위 중앙값: 22,500 / 36,000 / 28,700 ns로 3회 모두 예산 38,000 ns 미만. 보조 프로그램 자체 경로의 측정이며, 그것이 제품 경로인지(와이어 동일성)는 미실행입니다.
  - 합동 소크 300초 3/3, 잡 메모리 3/3, 척수 통합 7층 3/3.
- **닫히지 않은 것**: 이월 항목은 하나도 닫히지 않았습니다. "성공"은 모든 단계가 성공했다는 뜻이며, 이 항목들이 충족됐다는 뜻이 아닙니다.
  - 킬스위치 항목: 미실행. p90은 매번 예산 안이었지만, 항목 규칙은 느린 기계(호출 중앙값 50,000 ns 이상)에서 돈 실행 3회를 요구합니다. 그런 실행은 2회차(65,400 ns) 한 번뿐이었습니다.
  - 소유자 경로 와이어: 이월(49,500 / 82,700 / 63,000 ns, 예산 초과).
  - 가장 작은 보조 프로그램의 메모리 여유: 3회 모두 부족. 최대 487,424 B로, 예산 524,288 B에서 36,864 B가 남아 요구치 49,152 B보다 적습니다.
  - 그 프로그램의 메모리를 줄이는 두 변경: 첫째는 충족, 둘째는 짝 측정이 반박해 이월입니다.
  - 와이어 동일성: 미실행.
- **로컬**
  - 전수 회귀: 통과 6,792 / 실패 39 / 오류 40 / 건너뜀 17, 핵심 191/191, 신규 실패 0. 실패·오류 79건은 소유자가 면제한 81건 안에 있습니다.
  - 네이티브·가드 계층 단위 시험 디렉터리: 1,219건 중 실패 1건(바꾸지 않은 메모리 측정 시험의 4 KiB 차이, 단독 재실행 5/5 통과).
- **릴리즈 게이트 4종**: 유출 검사 0건, 비공개 원문 대조 0건, 문구 검사 0건, SHA-256 목록 5/5 일치. 글을 쓰지 않은 별도 모델이 앞선 판들을 읽고 과장과 설명 없는 용어를 지적했고, 그 지적을 반영했습니다. 그 모델이 이 판을 승인한 것은 아닙니다.
- **실행하지 않은 것**: 개발 PC에서의 자체 프로그램 실행(스마트 앱 컨트롤), 워크플로 파일의 YAML 파싱, 사양의 판정 회차 절차, 실제 데이터, 장시간 운용.
- **Part 2로 넘김**
  - 위 이월 5항목
  - 명령 기록 판독기 재작성(11월 28일 중단)
  - 세션이 보고하는 경로에 대한 신뢰
  - 판정관이 남긴 경미 3건: 시험 파일의 중복 주석, 실제와 맞지 않는 시험 이름, 단위 시험 단계 자체 제한 없음
  - `3ccf9d5`의 커밋 메시지는 중복 주석을 고쳤다고 적었지만 고쳐지지 않았습니다.
