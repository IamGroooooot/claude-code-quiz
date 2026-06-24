# 퀴즈 05 — Evaluating Skills (eval)

> - 출처: https://agentskills.io/skill-creation/evaluating-skills
> - 유형: 개념 MCQ · 메커니즘 서술 · 시나리오 적용 · 오개념 함정
> - 문항 수: 26개 (함정 5개, 메커니즘 6개)
> - 사용법: 정답·해설은 접혀 있으니 먼저 풀고 펼쳐서 채점하세요.

## 이 문서에서 반드시 알아야 할 것 (커버리지 맵)

- Intro: 왜 eval을 실행하는가 (신뢰성·엣지케이스·스킬 없음 대비 비교, 피드백 루프)
- Designing test cases: 테스트 케이스 3요소 (prompt / expected output / input files)
- Designing test cases: evals/evals.json 위치와 구조
- Designing test cases: 좋은 테스트 프롬프트 작성 팁 (2-3개로 시작, 다양화, 엣지케이스, 현실적 맥락)
- Designing test cases: assertions는 첫 실행 결과를 본 뒤 추가
- Running evals: with skill vs without skill (baseline) 핵심 패턴
- Running evals > Workspace structure: iteration-N / with_skill / without_skill / outputs / timing.json / grading.json / benchmark.json
- Running evals > Workspace structure: 손으로 작성하는 파일(evals.json) vs 생성되는 파일
- Running evals > Spawning runs: clean context / subagent 격리 / 제공 항목
- Running evals > Spawning runs: 기존 스킬 개선 시 snapshot 베이스라인 (old_skill)
- Running evals > Capturing timing data: timing.json (total_tokens, duration_ms), task completion notification
- Writing assertions: good vs weak assertions, assertion이 필요없는 경우
- Grading outputs: PASS/FAIL + evidence, LLM vs verification script, grading.json
- Grading outputs > Grading principles: concrete evidence 요구, assertion 자체 검토
- Grading outputs > blind comparison (두 버전 비교, LLM judge, holistic 품질)
- Aggregating results: benchmark.json, delta(시간/토큰 비용 vs pass rate 이득), stddev 의미
- Analyzing patterns: 항상 통과/항상 실패 assertion 처리, 스킬이 가치 추가하는 지점, flaky/모호성, time·token 이상치
- Reviewing results with a human: 사람 리뷰의 역할, feedback.json, actionable feedback
- Iterating on the skill: 세 가지 신호(failed assertions, human feedback, execution transcripts)
- Iterating on the skill: LLM에 개선 제안 요청 시 가이드라인 (generalize, keep lean, explain why, bundle scripts)
- Iterating on the skill > The loop: 5단계 루프와 중단 조건
- skill-creator 스킬이 워크플로 자동화

## 문항

### Q1. [개념·basic] Intro: 왜 eval을 실행하는가

이 문서에 따르면, 스킬에 대해 structured evaluations(evals)를 실행하는 주된 이유는 무엇인가?

- (A) 스킬이 대표 프롬프트 한 번에서 의도대로 동작하는지를 최종 확인하고, 그 단발 실행이 통과하면 배포 준비가 됐다고 판단하기 위해
- (B) 스킬이 다양한 프롬프트·엣지케이스에서 신뢰성 있게, 그리고 스킬이 없을 때보다 더 잘 동작하는지 확인하고 체계적 개선을 위한 피드백 루프를 얻기 위해
- (C) 스킬의 frontmatter description과 토큰 길이를 측정해, 모델이 스킬을 더 자주 자동 트리거하도록 메타데이터를 최적화하기 위해
- (D) 스킬을 마켓플레이스에 게시하기 전 라이선스·의존성·버전 호환성을 점검해 배포 규정을 통과시키기 위해

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 스킬이 다양한 프롬프트·엣지케이스에서 신뢰성 있게, 그리고 스킬이 없을 때보다 더 잘 동작하는지 확인하고 체계적 개선을 위한 피드백 루프를 얻기 위해
- 해설: 문서 도입부는 '한 프롬프트에서 동작한 것처럼 보였지만 다양한 프롬프트·엣지케이스에서·스킬 없음 대비 신뢰성 있게 동작하는가?'라는 질문을 evals가 답해주며, 스킬을 systematically 개선하는 feedback loop를 준다고 명시한다. 단발성 확인(A)이 아니라 신뢰성·비교·반복 개선이 핵심이다.
- 문서 근거: Intro: "does it work reliably — across varied prompts, in edge cases, better than no skill at all? Running structured evaluations (evals) answers these questions and gives you a feedback loop for improving the skill systematically."

</details>

---

### Q2. [개념·basic] Designing test cases: 테스트 케이스 3요소

문서가 말하는 test case의 세 가지 구성 요소로 올바른 것은?

- (A) Prompt, Assertions, Grading
- (B) Prompt, Expected output, Input files(optional)
- (C) SKILL.md, description, frontmatter
- (D) with_skill, without_skill, benchmark

<details>
<summary>정답·해설 보기</summary>

- 정답: B) Prompt, Expected output, Input files(optional)
- 해설: Designing test cases 섹션은 test case가 Prompt(현실적 사용자 메시지), Expected output(성공이 어떤 모습인지에 대한 사람이 읽을 수 있는 설명), Input files(선택, 스킬이 다룰 파일) 세 부분으로 구성된다고 명시한다. Assertions는 첫 실행 결과를 본 뒤에 추가하는 별도 단계다.
- 문서 근거: Designing test cases: "A test case has three parts: Prompt: a realistic user message... Expected output: a human-readable description of what success looks like. Input files (optional): files the skill needs to work with."

</details>

---

### Q3. [함정·intermediate] Designing test cases: assertions 작성 시점

한 엔지니어가 "테스트 케이스를 만들 때 prompt와 expected output과 함께 구체적인 pass/fail assertions까지 처음부터 모두 정의해야 한다"고 주장한다. 문서에 비춰 이 주장의 무엇이 틀렸는가?

- (A) 맞다. 문서는 처음부터 모든 assertion을 정의하라고 한다.
- (B) 틀렸다. 문서는 처음에는 prompt와 expected output만 정하고, 첫 실행 결과를 본 뒤에 assertions를 추가하라고 한다 — 무엇이 'good'인지 실행 전엔 모르는 경우가 많기 때문이다.
- (C) 틀렸다. assertions는 절대 사용하지 말고 human review만 쓰라고 한다.
- (D) 틀렸다. assertions는 expected output을 대체하므로 expected output을 쓰지 말아야 한다.

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀렸다. 문서는 처음에는 prompt와 expected output만 정하고, 첫 실행 결과를 본 뒤에 assertions를 추가하라고 한다 — 무엇이 'good'인지 실행 전엔 모르는 경우가 많기 때문이다.
- 해설: Designing test cases 섹션은 '아직 구체적 pass/fail 체크를 정의하려 애쓰지 말라 — 첫 실행이 무엇을 내놓는지 본 뒤 assertions를 추가하라'고 명시한다. Writing assertions 섹션도 'you often don't know what good looks like until the skill has run'이라며 사후 추가를 강조한다. 처음부터 모두 정의하라는 주장은 이 순서를 뒤집은 오개념이다.
- 문서 근거: Designing test cases: "Don't worry about defining specific pass/fail checks yet — just the prompts and expected outputs. You'll add detailed checks (called assertions) after you see what the first run produces."

</details>

---

### Q4. [개념·basic] Designing test cases: 좋은 프롬프트 작성 팁

문서가 권장하는 '좋은 테스트 프롬프트' 작성 지침이 아닌 것은?

- (A) 2-3개의 테스트 케이스로 시작하고 나중에 확장한다.
- (B) 프롬프트의 표현·상세도·격식을 다양화한다 (캐주얼한 것과 정밀한 것 섞기).
- (C) 최소 하나는 엣지케이스(잘못된 입력, 비정상 요청, 모호한 경우)를 다룬다.
- (D) "process this data" 같이 최대한 모호하고 일반적인 프롬프트를 쓴다.

<details>
<summary>정답·해설 보기</summary>

- 정답: D) "process this data" 같이 최대한 모호하고 일반적인 프롬프트를 쓴다.
- 해설: 문서는 오히려 'process this data' 같은 프롬프트는 너무 모호해서 아무것도 유용하게 테스트하지 못한다고 명시하며, 실제 사용자처럼 파일 경로·컬럼명·개인적 맥락을 담은 현실적 프롬프트를 쓰라고 한다. A, B, C는 모두 문서가 권장하는 팁이다.
- 문서 근거: Designing test cases > Tips: "Use realistic context. Real users mention file paths, column names, and personal context. Prompts like 'process this data' are too vague to test anything useful."

</details>

---

### Q5. [메커니즘·intermediate] Running evals: with/without skill 핵심 패턴

문서가 말하는 evals의 'core pattern'은 무엇이며, 그것이 무엇을 가능하게 하는지 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: 각 test case를 두 번 실행하는 것이다: 한 번은 with the skill, 한 번은 without it(또는 이전 버전으로). 이렇게 하면 스킬의 효과를 견줄 baseline이 생겨, 스킬이 실제로 결과를 개선하는지 비교할 수 있다.
- 해설: Running evals 섹션의 핵심: 'run each test case twice: once with the skill and once without it (or with a previous version). This gives you a baseline to compare against.' baseline 대비 비교가 스킬의 가치를 측정하는 메커니즘이다.
- 문서 근거: Running evals: "The core pattern is to run each test case twice: once with the skill and once without it (or with a previous version). This gives you a baseline to compare against."

</details>

---

### Q6. [메커니즘·intermediate] Spawning runs: clean context / subagent 격리

각 eval run을 'clean context'에서 시작해야 하는 이유는 무엇이고, subagent를 지원하는 환경(예: Claude Code)에서는 이 격리가 어떻게 달성되는가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: 이전 run이나 스킬 개발 과정의 잔여 state가 없어야 agent가 오직 SKILL.md가 시키는 것만 따르기 때문이다. subagent를 지원하는 환경에서는 각 child task가 fresh하게 시작하므로 이 격리가 자연스럽게 이뤄지고, subagent가 없으면 각 run마다 별도 session을 쓴다.
- 해설: Spawning runs 섹션: clean context는 'the agent follows only what the SKILL.md tells it'을 보장한다. Claude Code 같은 subagent 환경에서는 'each child task starts fresh'로 격리가 자연히 성립하고, 없으면 separate session을 쓰라고 한다. 즉 context 오염 방지가 스킬 효과를 깨끗이 측정하는 메커니즘이다.
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*
- 문서 근거: Spawning runs: "Each eval run should start with a clean context... This ensures the agent follows only what the SKILL.md tells it. In environments that support subagents (Claude Code, for example), this isolation comes naturally: each child task starts fresh. Without subagents, use a separate session for each run."

</details>

---

### Q7. [개념·intermediate] Spawning runs: run에 제공하는 항목

문서에 따르면, 각 eval run을 위해 agent에게 제공해야 하는 항목으로 명시된 것은?

- (A) 스킬의 git 커밋 해시, 작성자, 라이선스, 버전 태그
- (B) skill path(베이스라인은 스킬 없음), test prompt, input files, output directory
- (C) allow/ask/deny 권한 목록, MCP 서버 설정, 환경 변수
- (D) 이전 iteration의 benchmark.json, stddev, pass_rate 전체

<details>
<summary>정답·해설 보기</summary>

- 정답: B) skill path(베이스라인은 스킬 없음), test prompt, input files, output directory
- 해설: Spawning runs 섹션은 각 run에 대해 'The skill path (or no skill for the baseline), The test prompt, Any input files, The output directory'를 제공하라고 나열한다. 나머지 보기는 문서에 없는 항목이다.
- 문서 근거: Spawning runs: "For each run, provide: The skill path (or no skill for the baseline) · The test prompt · Any input files · The output directory"

</details>

---

### Q8. [시나리오·advanced] Spawning runs: 기존 스킬 개선 시 snapshot 베이스라인

당신은 이미 배포된 csv-analyzer 스킬을 '개선'하려고 SKILL.md를 편집하려 한다. 이때 베이스라인을 어떻게 설정하고 출력은 어디에 저장해야 하는지, 문서의 절차대로 구체적으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: 편집하기 전에 현재 스킬을 snapshot으로 떠둔다 (cp -r <skill-path> <workspace>/skill-snapshot/). 베이스라인 run은 그 snapshot(이전 버전)을 가리키게 하고, 출력은 without_skill/ 대신 old_skill/outputs/ 에 저장한다. 즉 '스킬 없음'이 아니라 '이전 버전'이 베이스라인이 된다.
- 해설: 기존 스킬 개선은 baseline이 '스킬 없음'이 아니라 '이전 버전'이다. 문서는 편집 전 snapshot을 뜨고(cp -r 명령), baseline run을 snapshot에 맞추고, old_skill/outputs/에 저장하라고 명시한다. 이렇게 해야 새 버전 vs 이전 버전의 개선폭을 측정할 수 있다.
- 문서 근거: Spawning runs: "When improving an existing skill, use the previous version as your baseline. Snapshot it before editing (cp -r <skill-path> <workspace>/skill-snapshot/), point the baseline run at the snapshot, and save to old_skill/outputs/ instead of without_skill/."

</details>

---

### Q9. [메커니즘·intermediate] Capturing timing data: timing.json / task completion notification

timing.json은 무엇을 기록하며, Claude Code 환경에서 이 값들은 어디서 오고 왜 즉시 저장해야 하는지 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: timing.json은 각 run의 total_tokens와 duration_ms를 기록한다. Claude Code에서는 subagent task가 끝날 때 task completion notification에 total_tokens와 duration_ms가 포함되는데, 이 값들은 다른 곳에 보존(persist)되지 않으므로 즉시 저장해야 한다.
- 해설: Capturing timing data 섹션과 Tip: timing.json은 {total_tokens, duration_ms}를 담는다. Claude Code의 subagent task가 끝나면 task completion notification이 이 값들을 주며 'they aren't persisted anywhere else'라서 즉시 저장하라고 명시한다. timing은 스킬이 드는 시간·토큰 비용을 baseline과 비교하기 위한 데이터다.
- 문서 근거: Capturing timing data / Tip: "In Claude Code, when a subagent task finishes, the task completion notification includes total_tokens and duration_ms. Save these values immediately — they aren't persisted anywhere else."
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*

</details>

---

### Q10. [함정·intermediate] Workspace structure: 손으로 작성 vs 생성되는 파일

한 동료가 "benchmark.json, grading.json, timing.json, evals.json 네 파일을 모두 내가 손으로 작성해야 한다"고 말한다. 문서에 비춰 무엇이 틀렸는가?

- (A) 맞다. 네 파일 모두 사람이 손으로 작성한다.
- (B) 틀렸다. 손으로 작성하는 주 파일은 evals/evals.json 하나뿐이고, grading.json·timing.json·benchmark.json은 eval 과정에서 agent·script·사람에 의해 생성된다.
- (C) 틀렸다. 네 파일 모두 스킬이 런타임에 자동 생성하므로 사람은 아무것도 작성하지 않는다.
- (D) 틀렸다. evals.json은 자동 생성되고 benchmark.json만 손으로 작성한다.

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀렸다. 손으로 작성하는 주 파일은 evals/evals.json 하나뿐이고, grading.json·timing.json·benchmark.json은 eval 과정에서 agent·script·사람에 의해 생성된다.
- 해설: Workspace structure 섹션은 'The main file you author by hand is evals/evals.json. The other JSON files (grading.json, timing.json, benchmark.json) are produced during the eval process — by the agent, by scripts, or by you.'라고 명확히 구분한다. 모두 손으로 쓴다는 주장은 이 구분을 무시한 오개념이다.
- 문서 근거: Workspace structure: "The main file you author by hand is evals/evals.json. The other JSON files (grading.json, timing.json, benchmark.json) are produced during the eval process — by the agent, by scripts, or by you."

</details>

---

### Q11. [개념·basic] Workspace structure: 디렉터리 구조

문서의 workspace 구조에서 eval loop를 한 바퀴 돌 때마다 새로 만들어지는 디렉터리와, 각 test case 안의 두 하위 디렉터리는 무엇인가?

- (A) iteration-N/ 디렉터리, 그리고 그 안의 with_skill/ 과 without_skill/
- (B) evals/ 디렉터리, 그리고 그 안의 pass/ 와 fail/
- (C) snapshot/ 디렉터리, 그리고 그 안의 input/ 과 output/
- (D) benchmark/ 디렉터리, 그리고 그 안의 mean/ 과 stddev/

<details>
<summary>정답·해설 보기</summary>

- 정답: A) iteration-N/ 디렉터리, 그리고 그 안의 with_skill/ 과 without_skill/
- 해설: Workspace structure: 'Each pass through the full eval loop gets its own iteration-N/ directory'이고, 각 eval(test case) 디렉터리 안에 with_skill/과 without_skill/ 하위 디렉터리가 있으며 각각 outputs/, timing.json, grading.json을 담는다. benchmark.json은 iteration 디렉터리에 집계되어 놓인다.
- 문서 근거: Workspace structure: "Each pass through the full eval loop gets its own iteration-N/ directory. Within that, each test case gets an eval directory with with_skill/ and without_skill/ subdirectories"

</details>

---

### Q12. [개념·intermediate] Writing assertions: good vs weak

문서 기준으로 '좋은 assertion'에 해당하는 것은?

- (A) "The output is good"
- (B) "The output uses exactly the phrase 'Total Revenue: $X'"
- (C) "The report includes at least 3 recommendations"
- (D) "The writing feels right"

<details>
<summary>정답·해설 보기</summary>

- 정답: C) "The report includes at least 3 recommendations"
- 해설: 문서는 좋은 assertion 예로 valid JSON(programmatically verifiable), labeled axes(specific·observable), 'at least 3 recommendations'(countable)를 든다. 'The output is good'은 too vague해서 weak assertion, 'exactly the phrase ...'는 too brittle해서 weak assertion, 'feels right'는 assertion으로 분해하기 어려운(human review용) 항목이다.
- 문서 근거: Writing assertions: "Good assertions: ... 'The report includes at least 3 recommendations' — countable. Weak assertions: 'The output is good' — too vague to grade. 'The output uses exactly the phrase ...' — too brittle"

</details>

---

### Q13. [함정·intermediate] Writing assertions: 모든 것에 assertion이 필요한가

"출력의 모든 품질 — writing style, visual design, '느낌이 맞는지' 까지 — 을 빠짐없이 pass/fail assertion으로 만들어야 좋은 eval이다"라는 믿음은 왜 문서와 어긋나는가?

- (A) 맞다. 문서는 모든 품질을 assertion으로 만들라고 한다.
- (B) 틀렸다. 문서는 writing style·visual design·'feels right' 같은 품질은 pass/fail로 분해하기 어려우니 assertion 대신 human review에서 잡는 게 낫다고 한다. assertion은 객관적으로 체크 가능한 것에 한정한다.
- (C) 틀렸다. 그런 품질은 verification script로 항상 자동 측정 가능하다.
- (D) 틀렸다. assertion은 expected output에 이미 포함되므로 따로 쓸 필요가 없다.

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀렸다. 문서는 writing style·visual design·'feels right' 같은 품질은 pass/fail로 분해하기 어려우니 assertion 대신 human review에서 잡는 게 낫다고 한다. assertion은 객관적으로 체크 가능한 것에 한정한다.
- 해설: Writing assertions 섹션은 'Not everything needs an assertion'이라며 writing style·visual design·output이 'feels right'인지 같은 것은 pass/fail로 분해하기 어렵고 human review에서 더 잘 잡힌다고 한다. assertion은 객관적으로 체크 가능한 것에 한정(reserve)하라고 명시한다. 따라서 모든 것을 assertion화하라는 믿음은 틀렸다.
- 문서 근거: Writing assertions: "Not everything needs an assertion. Some qualities — writing style, visual design, whether the output 'feels right' — are hard to decompose into pass/fail checks. These are better caught during human review. Reserve assertions for things that can be checked objectively."

</details>

---

### Q14. [메커니즘·intermediate] Grading outputs: LLM vs verification script

Grading에서 LLM 판정과 verification script 중 어떤 종류의 assertion에 script를 쓰는 것이 권장되며, 그 이유는 무엇인가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: valid JSON, correct row count, 기대 dimensions를 가진 파일 존재처럼 '코드로 체크 가능한 mechanical한' assertion에는 verification script를 쓴다. script가 mechanical check에서 LLM 판단보다 더 신뢰성 있고(more reliable) iteration 간 재사용 가능하기(reusable) 때문이다.
- 해설: Grading outputs 섹션: 가장 단순한 방법은 출력과 assertions를 LLM에 줘 각각 평가하게 하는 것이지만, 코드로 체크 가능한 것(valid JSON, correct row count, file exists with expected dimensions)은 verification script를 쓰라고 한다 — 'scripts are more reliable than LLM judgment for mechanical checks and reusable across iterations.'
- 문서 근거: Grading outputs: "For assertions that can be checked by code (valid JSON, correct row count, file exists with expected dimensions), use a verification script — scripts are more reliable than LLM judgment for mechanical checks and reusable across iterations."

</details>

---

### Q15. [시나리오·advanced] Grading outputs > Grading principles: concrete evidence

어떤 assertion이 "includes a summary"인데, 출력에는 'Summary'라는 제목의 섹션이 있고 그 아래에 모호한 한 문장만 들어 있다. 문서의 grading principle에 따르면 이 assertion은 PASS인가 FAIL인가, 그리고 그 이유는?

<details>
<summary>정답·해설 보기</summary>

- 정답: FAIL이다. 문서는 'Require concrete evidence for a PASS. Don't give the benefit of the doubt'고 하며, 정확히 이 예시 — 'Summary'라는 라벨은 있으나 substance가 없는 경우 — 를 FAIL로 든다. 라벨만 있고 내용이 부실하므로 의심의 이익을 주지 말고 FAIL 처리해야 한다.
- 해설: Grading principles 첫 항목이 바로 이 시나리오다. PASS에는 concrete evidence를 요구하고 'benefit of the doubt'를 주지 말라고 하며, 'Summary 제목 + 모호한 한 문장'은 라벨은 있지만 substance가 없으므로 FAIL이라고 명시한다.
- 문서 근거: Grading principles: "Require concrete evidence for a PASS. Don't give the benefit of the doubt. If an assertion says 'includes a summary' and the output has a section titled 'Summary' with one vague sentence, that's a FAIL — the label is there but the substance isn't."

</details>

---

### Q16. [메커니즘·advanced] Grading outputs > blind comparison

두 스킬 버전을 비교할 때 쓰는 'blind comparison'은 어떻게 동작하며, 그것이 assertion grading을 어떻게 보완하는지 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: 두 출력을 LLM judge에게 어느 버전에서 나왔는지 밝히지 않고 제시해, judge가 어느 쪽이 '더 나아야 한다'는 편향 없이 organization·formatting·usability·polish 같은 holistic 품질을 자체 rubric으로 채점하게 한다. 이는 두 출력이 모든 assertion을 통과하더라도 전반적 품질에서 크게 다를 수 있어, assertion grading을 보완한다.
- 해설: Grading principles 뒤 Tip: blind comparison은 두 출력을 어느 버전인지 숨긴 채 LLM judge에 제시해 holistic 품질을 judge 자신의 rubric으로 채점하며, 어느 쪽이 나아야 하는지에 대한 bias에서 자유롭다. 'two outputs might both pass all assertions but differ significantly in overall quality'라며 assertion grading을 complement한다고 한다.
- 문서 근거: Grading principles > Tip: "try blind comparison: present both outputs to an LLM judge without revealing which came from which version... free from bias about which version 'should' be better. This complements assertion grading: two outputs might both pass all assertions but differ significantly in overall quality."

</details>

---

### Q17. [개념·intermediate] Aggregating results: delta 해석

benchmark.json의 delta가 'pass_rate +0.50, time_seconds +13.0, tokens +1700'을 보일 때, 문서의 해석으로 가장 부합하는 것은?

- (A) 토큰이 늘었으므로 무조건 스킬을 폐기해야 한다.
- (B) 13초를 더 쓰지만 pass rate를 50%p 올렸으므로 이 스킬은 가질 가치가 있을 가능성이 높다(probably worth it).
- (C) delta는 stddev 없이는 아무 의미가 없으므로 해석할 수 없다.
- (D) pass_rate가 1.0이 아니므로 이 스킬은 실패한 것이다.

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 13초를 더 쓰지만 pass rate를 50%p 올렸으므로 이 스킬은 가질 가치가 있을 가능성이 높다(probably worth it).
- 해설: Aggregating results 섹션: delta는 스킬이 드는 비용(시간·토큰)과 사는 것(pass rate 상승)을 알려준다. '13초를 더하지만 pass rate를 50 percentage points 올리는 스킬은 probably worth it'이라고 명시한다. 반대로 토큰을 두 배 쓰면서 2점만 개선하는 스킬은 가치가 없을 수 있다고 대비시킨다.
- 문서 근거: Aggregating results: "A skill that adds 13 seconds but improves pass rate by 50 percentage points is probably worth it. A skill that doubles token usage for a 2-point improvement might not be."

</details>

---

### Q18. [함정·intermediate] Aggregating results: stddev 의미

한 사용자가 "첫 iteration에서 테스트 케이스 2-3개를 각각 한 번씩만 돌렸는데, benchmark의 stddev 값을 신뢰해 의사결정을 하겠다"고 한다. 문서에 비춰 무엇이 문제인가?

- (A) 문제 없다. stddev는 단일 run에서도 항상 신뢰할 수 있다.
- (B) stddev는 eval당 multiple runs가 있어야 의미가 있다. 초기 2-3개·단일 run 단계에서는 raw pass count와 delta에 집중하고, 테스트 세트를 확장해 각 eval을 여러 번 돌릴 때 통계 지표가 유용해진다.
- (C) stddev는 항상 무의미하므로 benchmark.json에서 제거해야 한다.
- (D) 단일 run에서는 stddev가 항상 0이므로 pass_rate를 대신 stddev로 써야 한다.

<details>
<summary>정답·해설 보기</summary>

- 정답: B) stddev는 eval당 multiple runs가 있어야 의미가 있다. 초기 2-3개·단일 run 단계에서는 raw pass count와 delta에 집중하고, 테스트 세트를 확장해 각 eval을 여러 번 돌릴 때 통계 지표가 유용해진다.
- 해설: Aggregating results의 Note: 'Standard deviation (stddev) is only meaningful with multiple runs per eval.' 초기 2-3개 테스트·단일 run 단계에서는 raw pass count와 delta에 집중하라고 하며, 테스트 세트를 확장하고 각 eval을 여러 번 돌릴 때 통계 지표가 유용해진다고 한다. 따라서 단일 run의 stddev를 신뢰하는 건 잘못이다.
- 문서 근거: Aggregating results > Note: "Standard deviation (stddev) is only meaningful with multiple runs per eval. In early iterations with just 2-3 test cases and single runs, focus on the raw pass counts and the delta — the statistical measures become useful as you expand the test set and run each eval multiple times."

</details>

---

### Q19. [시나리오·advanced] Analyzing patterns: 항상 통과/항상 실패 assertion

패턴 분석 중, 어떤 assertion이 with_skill과 without_skill '둘 다에서 항상 통과'하고, 또 다른 assertion은 '둘 다에서 항상 실패'한다. 문서 지침대로 각각 어떻게 처리해야 하는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: 둘 다 항상 통과하는 assertion은 제거하거나 교체한다(remove or replace) — 모델이 스킬 없이도 처리하므로 유용한 정보를 주지 않고 with-skill pass rate를 부풀린다. 둘 다 항상 실패하는 assertion은 조사한다(investigate) — assertion이 broken이거나(모델이 못 하는 것을 요구), 테스트 케이스가 너무 어렵거나, 엉뚱한 것을 체크하고 있는 것이므로 다음 iteration 전에 고친다.
- 해설: Analyzing patterns 섹션: '둘 다 항상 통과'하는 assertion은 remove or replace(가치 없는 정보·pass rate를 부풀림), '둘 다 항상 실패'하는 assertion은 investigate(assertion이 broken이거나 케이스가 too hard이거나 wrong thing을 체크 — 다음 iteration 전에 fix)하라고 한다.
- 문서 근거: Analyzing patterns: "Remove or replace assertions that always pass in both configurations... They inflate the with-skill pass rate... Investigate assertions that always fail in both configurations. Either the assertion is broken... the test case is too hard, or the assertion is checking for the wrong thing. Fix these before the next iteration."

</details>

---

### Q20. [시나리오·advanced] Analyzing patterns: flaky / 모호성 / 이상치

같은 eval이 어떤 run에서는 통과하고 어떤 run에서는 실패하며(benchmark에서 stddev가 높게 나타남), 또 하나의 eval은 다른 것들보다 3배 오래 걸린다. 문서는 각각 무엇을 의심하고 어떻게 하라고 하는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: 통과/실패가 들쭉날쭉한(높은 stddev) eval은 eval 자체가 flaky(모델 randomness에 민감)하거나 스킬 instruction이 모호해 모델이 매번 다르게 해석하는 것이므로, 예시나 더 구체적인 지침을 추가해 모호성을 줄인다. 한 eval이 3배 오래 걸리면 그 execution transcript(run 동안 모델이 한 일의 full log)를 읽어 병목(bottleneck)을 찾는다.
- 해설: Analyzing patterns: 결과가 run마다 inconsistent하면(높은 stddev) eval이 flaky하거나 instruction이 ambiguous한 것이니 examples/구체적 guidance를 더해 모호성을 줄이라고 한다. time/token 이상치(한 eval이 3x)면 execution transcript(모델이 run 동안 한 일의 full log)를 읽어 bottleneck을 찾으라고 한다.
- 문서 근거: Analyzing patterns: "Tighten instructions when results are inconsistent across runs... the eval may be flaky... or the skill's instructions may be ambiguous... Add examples or more specific guidance... Check time and token outliers. If one eval takes 3x longer than the others, read its execution transcript (the full log of what the model did during the run) to find the bottleneck."

</details>

---

### Q21. [개념·intermediate] Reviewing results with a human: 사람 리뷰의 역할 / feedback.json

human review와 feedback.json에 대한 문서의 설명으로 옳은 것은?

- (A) 사람 리뷰는 assertion이 잡는 것만 재확인하므로 생략해도 무방하다.
- (B) 사람 리뷰는 작성자가 assertion으로 적어둔 것 외의 문제 — 예상 못한 이슈, 기술적으로는 맞지만 핵심을 놓친 출력 — 를 잡아내며, feedback.json에는 actionable한 구체 피드백을 적고 빈 문자열은 '리뷰 통과'를 뜻한다.
- (C) feedback.json은 자동 생성되며 사람이 손대면 안 된다.
- (D) feedback에는 'looks bad' 같은 총평을 적는 것이 가장 권장된다.

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 사람 리뷰는 작성자가 assertion으로 적어둔 것 외의 문제 — 예상 못한 이슈, 기술적으로는 맞지만 핵심을 놓친 출력 — 를 잡아내며, feedback.json에는 actionable한 구체 피드백을 적고 빈 문자열은 '리뷰 통과'를 뜻한다.
- 해설: Reviewing 섹션: assertion grading은 '네가 assertion으로 적어둔 것만' 체크하므로, 사람 리뷰가 예상 못한 이슈·기술적으로 맞지만 요점을 놓친 출력을 잡는다. feedback.json에 케이스별 구체 피드백을 적고, 'axis labels 누락'처럼 actionable하게, 'looks bad'는 부적절하며, 빈 피드백은 그 케이스가 리뷰를 통과했다는 뜻이다.
- 문서 근거: Reviewing results with a human: "they only check what you thought to write assertions for. A human reviewer... noticing when the output is technically correct but misses the point... 'The chart is missing axis labels' is actionable; 'looks bad' is not. Empty feedback means the output looked fine — that test case passed your review."

</details>

---

### Q22. [메커니즘·advanced] Iterating on the skill: 세 가지 신호와 LLM 개선

iteration 단계에서 스킬 개선의 신호가 되는 세 가지는 무엇이며, 문서가 가장 효과적이라고 말하는 활용법은? 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: 세 신호는 (1) Failed assertions — 구체적 gap(빠진 단계·불명확한 지시·미처리 케이스), (2) Human feedback — 더 넓은 품질 이슈(접근이 틀렸거나 구조가 나쁘거나 기술적으론 맞지만 도움 안 됨), (3) Execution transcripts — 왜 잘못됐는지(지시가 모호해 무시됐거나 비생산적 단계에 시간 낭비). 가장 효과적인 방법은 이 셋을 현재 SKILL.md와 함께 LLM에 주고 개선안을 제안하게 하는 것이다. LLM이 세 신호 전반의 패턴을 synthesize한다.
- 해설: Iterating 섹션: 세 신호는 failed assertions(구체 gap), human feedback(넓은 품질 이슈), execution transcripts(왜 잘못됐는지)다. 'The most effective way... is to give all three — along with the current SKILL.md — to an LLM and ask it to propose changes'며, LLM이 수동으로 잇기 어려운 패턴을 synthesize한다고 한다.
> 🔁 *Q25와 거의 같은 개념 — 시간이 없으면 하나만 푼다.*
- 문서 근거: Iterating on the skill: "Failed assertions point to specific gaps... Human feedback points to broader quality issues... Execution transcripts reveal why things went wrong... The most effective way... is to give all three — along with the current SKILL.md — to an LLM and ask it to propose changes."

</details>

---

### Q23. [함정·advanced] Iterating on the skill: 가이드라인 (keep lean / explain why)

한 작성자가 "pass rate가 정체되면 규칙을 더 많이 추가하고, 지시는 'ALWAYS do X, NEVER do Y'처럼 단호하게, 그리고 각 테스트 케이스마다 좁은 patch를 붙여야 한다"고 믿는다. 문서의 iteration 가이드라인에 비춰 무엇이 틀렸는가?

- (A) 맞다. 규칙을 많이 추가하고 단호한 directive를 쓰고 케이스별 patch를 붙이는 것이 권장된다.
- (B) 틀렸다. 문서는 정반대를 권한다: pass rate가 정체되면 over-constrained일 수 있으니 지시를 '제거'해보고, 'X를 하는 이유는 Z를 유발하기 때문' 같은 reasoning 기반 지시가 단호한 directive보다 낫고, 좁은 patch 대신 근본 문제를 '일반화'해 고쳐야 한다.
- (C) 틀렸다. 규칙을 추가하는 것 자체는 맞지만, 단호한 directive 대신 케이스별 narrow patch를 더 촘촘히 붙이는 게 핵심이라 patch 부분만 틀렸다.
- (D) 틀렸다. 단호한 directive와 케이스별 patch는 권장되지만, pass rate가 정체되면 규칙을 '추가'가 아니라 '더 강하게' 다시 써야 한다는 점만 틀렸다.

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀렸다. 문서는 정반대를 권한다: pass rate가 정체되면 over-constrained일 수 있으니 지시를 '제거'해보고, 'X를 하는 이유는 Z를 유발하기 때문' 같은 reasoning 기반 지시가 단호한 directive보다 낫고, 좁은 patch 대신 근본 문제를 '일반화'해 고쳐야 한다.
- 해설: Iterating 가이드라인은 (1) Generalize from feedback — 케이스별 narrow patch 대신 근본 문제를 broad하게 해결, (2) Keep the skill lean — 규칙이 많을수록 좋은 게 아니며 pass rate가 plateau면 over-constrained일 수 있으니 지시를 제거해보라, (3) Explain the why — reasoning 기반('Do X because Y...')이 'ALWAYS/NEVER' 단호한 directive보다 모델이 더 잘 따른다고 한다. 작성자의 믿음은 세 가이드라인 모두와 반대다.
- 문서 근거: Iterating on the skill: "Generalize from feedback... rather than adding narrow patches... Keep the skill lean. Fewer, better instructions often outperform exhaustive rules. If pass rates plateau despite adding more rules, the skill may be over-constrained — try removing instructions... Explain the why. Reasoning-based instructions ('Do X because Y tends to cause Z') work better than rigid directives ('ALWAYS do X, NEVER do Y')."

</details>

---

### Q24. [시나리오·intermediate] Iterating on the skill: bundle repeated work

eval 분석 결과, 거의 모든 test run이 각자 비슷한 차트 빌더 helper script를 독립적으로 새로 작성하고 있었다. 문서는 이 신호를 어떻게 해석하고 무엇을 하라고 하는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: 이것은 그 script를 스킬에 bundle하라는 신호다. 반복되는 helper(차트 빌더, 데이터 파서 등)는 스킬의 scripts/ 디렉터리에 묶어 넣어, 매 run이 같은 작업을 재발명하지 않게 한다.
- 해설: Iterating 가이드라인 'Bundle repeated work': 'If every test run independently wrote a similar helper script (a chart builder, a data parser), that's a signal to bundle the script into the skill's scripts/ directory.' 반복되는 작업을 스킬에 내장하라는 신호로 해석한다.
- 문서 근거: Iterating on the skill: "Bundle repeated work. If every test run independently wrote a similar helper script (a chart builder, a data parser), that's a signal to bundle the script into the skill's scripts/ directory."

</details>

---

### Q25. [개념·basic] Iterating on the skill > The loop: 단계와 중단 조건

문서가 제시한 iteration 'loop'와 그 중단(stop) 조건으로 옳은 것은?

- (A) 루프는 'LLM에 신호+SKILL.md를 줘 개선안 받기 → 변경 검토·적용 → 새 iteration-<N+1>/에서 전체 재실행 → 채점·집계 → 사람 리뷰, 반복'이며, 결과에 만족하거나 피드백이 일관되게 비어 있거나 iteration 간 의미 있는 개선이 더는 안 보일 때 멈춘다.
- (B) 루프는 단 한 번만 돌리며, 첫 iteration에서 pass rate가 100%면 멈춘다.
- (C) 루프는 매 iteration마다 새 신호를 LLM에 주지 않고 같은 개선안을 반복 적용하며, 미리 정한 고정 횟수(예: 5회)를 채우면 멈춘다.
- (D) 루프는 사람 리뷰를 건너뛰고 LLM 채점만 반복하며, 토큰 예산이 소진되면 멈춘다.

<details>
<summary>정답·해설 보기</summary>

- 정답: A) 루프는 'LLM에 신호+SKILL.md를 줘 개선안 받기 → 변경 검토·적용 → 새 iteration-<N+1>/에서 전체 재실행 → 채점·집계 → 사람 리뷰, 반복'이며, 결과에 만족하거나 피드백이 일관되게 비어 있거나 iteration 간 의미 있는 개선이 더는 안 보일 때 멈춘다.
- 해설: The loop: (1) 신호+현재 SKILL.md를 LLM에 줘 개선안 받기, (2) 변경 검토·적용, (3) 새 iteration-<N+1>/에서 전체 재실행, (4) 채점·집계, (5) 사람 리뷰 후 반복. 중단 조건은 'when you're satisfied... feedback is consistently empty, or you're no longer seeing meaningful improvement between iterations.'
> 🔁 *Q22와 거의 같은 개념 — 시간이 없으면 하나만 푼다.*
- 문서 근거: The loop: "1. Give the eval signals and current SKILL.md to an LLM... 2. Review and apply the changes. 3. Rerun all test cases in a new iteration-<N+1>/ directory. 4. Grade and aggregate... 5. Review with a human. Repeat. Stop when you're satisfied with the results, feedback is consistently empty, or you're no longer seeing meaningful improvement between iterations."

</details>

---

### Q26. [개념·basic] skill-creator 자동화

문서에 따르면 evals 실행, assertion 채점, benchmark 집계, 사람 리뷰용 결과 제시 등 이 워크플로의 상당 부분을 자동화하는 것은?

- (A) skill-creator Skill
- (B) progressive disclosure 메커니즘
- (C) allow/ask/deny 권한 모델
- (D) frontmatter description 필드

<details>
<summary>정답·해설 보기</summary>

- 정답: A) skill-creator Skill
- 해설: 문서 마지막 Tip: 'The skill-creator Skill automates much of this workflow — running evals, grading assertions, aggregating benchmarks, and presenting results for human review.' 나머지 보기는 이 페이지가 자동화 주체로 언급하지 않는다.
- 문서 근거: Final Tip: "The skill-creator Skill automates much of this workflow — running evals, grading assertions, aggregating benchmarks, and presenting results for human review."

</details>

---

## 난이도/유형 분포

- 난이도: basic 6개 / intermediate 13개 / advanced 7개
- 유형: 개념(concept-mcq) 10개 / 메커니즘(mechanism) 6개 / 시나리오(scenario) 5개 / 함정(trap) 5개
