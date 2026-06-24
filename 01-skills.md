# 퀴즈 01 — Skills 기본기

> 출처: https://code.claude.com/docs/en/skills
> 유형: 개념 MCQ · 메커니즘 서술 · 시나리오 적용 · 오개념 함정
> 문항 수: 35문항 (함정 8문항 · 메커니즘 9문항 포함)
> 사용법: 정답·해설은 접혀 있으니 먼저 풀고, 펼쳐서 채점하라.

## 이 문서에서 반드시 알아야 할 것 (커버리지 맵)

- Skill이란 무엇이며 언제 만드는가 (SKILL.md, CLAUDE.md와의 차이)
- Custom commands가 skills로 병합됨 (.claude/commands vs .claude/skills)
- Agent Skills 오픈 표준 + Claude Code 확장 기능
- Bundled skills (/code-review, /batch, /debug, /loop, /claude-api, /run, /verify, /run-skill-generator, disableBundledSkills)
- 첫 skill 만들기 / SKILL.md 구조 (frontmatter + markdown body)
- Where skills live (Enterprise/Personal/Project/Plugin 위치와 override 우선순위)
- Nested/monorepo skills와 directory-qualified name (apps/web:deploy)
- Live change detection
- 부모/중첩 디렉터리 자동 discovery
- Skills from additional directories (--add-dir / permissions.additionalDirectories)
- Types of skill content (reference content vs task content)
- Skill body 간결성과 context 토큰 비용
- Frontmatter reference (name, description, when_to_use, allowed-tools 등)
- How a skill gets its command name
- Available string substitutions ($ARGUMENTS, $N, ${CLAUDE_SKILL_DIR} 등)
- Add supporting files / progressive disclosure
- Control who invokes a skill (disable-model-invocation, user-invocable) + context 로딩
- Skill content lifecycle / auto-compaction
- Pre-approve tools (allowed-tools / disallowed-tools)
- Pass arguments to skills
- Inject dynamic context (!`command` preprocessing)
- Run skills in a subagent (context: fork, agent)
- Restrict Claude's skill access (Skill tool permissions)
- Override skill visibility from settings (skillOverrides)
- Evaluate and iterate / skill-creator
- Generate visual output (bundled scripts 실행 vs 로드)
- Troubleshooting (not triggering, triggers too often, descriptions cut short)

## 문항

### Q1. [개념·basic] Skill이란 무엇이며 언제 만드는가

이 문서에 따르면 skill을 만들기 좋은 신호로 가장 적절한 것은 무엇인가?

- (A) 같은 instructions/checklist/multi-step 절차를 반복해서 chat에 붙여넣고 있을 때, 또는 CLAUDE.md의 한 섹션이 사실(fact)이 아니라 절차(procedure)로 자라났을 때
- (B) 코드베이스에 테스트가 부족해서 자동으로 테스트를 생성하고 싶을 때
- (C) Claude가 특정 파일을 읽지 못하게 영구적으로 차단하고 싶을 때
- (D) 세션이 시작될 때마다 항상 전체 reference 문서를 context에 강제로 로드하고 싶을 때

<details>
<summary>정답·해설 보기</summary>

- 정답: A) 같은 instructions/checklist/multi-step 절차를 반복해서 chat에 붙여넣고 있을 때, 또는 CLAUDE.md의 한 섹션이 사실(fact)이 아니라 절차(procedure)로 자라났을 때
- 해설: 문서는 동일한 지시/체크리스트/다단계 절차를 반복적으로 붙여넣거나 CLAUDE.md의 한 섹션이 'fact'가 아니라 'procedure'로 커졌을 때 skill을 만들라고 권한다. 그리고 CLAUDE.md와 달리 skill body는 '사용될 때만' 로드되어 긴 reference도 필요 전까지 거의 비용이 들지 않는다고 설명한다.
- 문서 근거: 도입부: "Create a skill when you keep pasting the same instructions, checklist, or multi-step procedure into chat, or when a section of CLAUDE.md has grown into a procedure rather than a fact. Unlike CLAUDE.md content, a skill's body loads only when it's used, so long reference material costs almost nothing until you need it."

</details>

---

### Q2. [메커니즘·intermediate] Control who invokes a skill + context 로딩 (무엇이 언제 context에 로드되는가)

기본(default) skill의 경우, 무엇이 '항상' context에 들어가고 무엇이 '사용 시에만' 로드되는가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: 기본 skill에서는 description(이름 포함)만 항상 context에 로드되어 Claude가 무엇이 사용 가능한지 알게 하고, full skill content(SKILL.md body)는 skill이 실제로 invoke될 때만 context에 로드된다. (대용량 reference인 supporting file은 그보다 더 나아가 필요할 때만 별도로 로드된다.)
- 해설: 이것이 progressive disclosure의 핵심이다. regular session에서는 description이 항상 들어가지만 full content는 invoke 시에만 들어간다. 다만 'Subagents with preloaded skills'는 다르게 동작해서 시작 시 full content가 주입된다는 점도 문서가 명시한다.
- 문서 근거: Control who invokes a skill / Note: "In a regular session, skill descriptions are loaded into context so Claude knows what's available, but full skill content only loads when invoked." 표: "(default) ... Description always in context, full skill loads when invoked"

</details>

---

### Q3. [함정·intermediate] Generate visual output (bundled scripts 실행 vs 로드)

한 동료가 이렇게 말한다: "skill이 bundled script(예: scripts/visualize.py)를 실행하면, 그 스크립트의 전체 소스 코드가 context에 로드되니까 큰 스크립트는 토큰을 많이 잡아먹어." 이 믿음이 왜 틀렸는가?

- (A) 옳은 믿음이다 — script를 실행하려면 Claude가 먼저 전체 소스를 읽어 context에 로드해야 하므로 스크립트를 짧게 유지해야 한다
- (B) 틀리다 — supporting 디렉터리의 script는 'executed, not loaded'다. Claude는 스크립트를 실행만 하며 소스 자체가 context를 차지하지 않는다 (bundled script가 일을 하고 Claude는 orchestration만 한다)
- (C) script는 SKILL.md가 invoke될 때 함께 context에 로드되지만, 실행 후 출력만 남고 소스는 다음 turn에 자동으로 제거되므로 비용이 일시적이다
- (D) script 소스는 로드되지 않지만 그 실행 출력(stdout) 전체가 context에 들어가므로, 출력이 큰 스크립트는 결국 토큰을 많이 잡아먹는다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀리다 — supporting 디렉터리의 script는 'executed, not loaded'다. Claude는 스크립트를 실행만 하며 소스 자체가 context를 차지하지 않는다 (bundled script가 일을 하고 Claude는 orchestration만 한다)
- 해설: 문서의 supporting files 다이어그램은 helper.py를 'executed, not loaded'로 명시한다. skill은 어떤 언어로든 script를 번들·실행할 수 있고, 'The bundled script does the work while Claude handles orchestration.' 즉 소스가 아니라 실행 결과/오케스트레이션만 관여한다.
- 문서 근거: Add supporting files: "scripts/ └── helper.py (utility script - executed, not loaded)" / Generate visual output: "The bundled script does the work while Claude handles orchestration."

</details>

---

### Q4. [메커니즘·intermediate] Inject dynamic context (!`command` preprocessing)

SKILL.md 안의 `` !`git diff HEAD` `` 같은 dynamic context injection은 어떻게 동작하는가? 명령의 '소스'가 들어가는가 아니면 '출력'이 들어가는가, 그리고 누가 그것을 보는가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: Claude가 skill content를 보기 '전에' Claude Code가 그 shell command를 실행하고, placeholder를 명령의 출력(output)으로 치환한다. 즉 명령 자체(소스)가 아니라 실제 출력 데이터가 prompt에 인라인되어 들어가며, Claude는 최종적으로 fully-rendered된 결과만 본다. 이것은 Claude가 실행하는 것이 아니라 preprocessing이다.
- 해설: 이것은 Claude의 tool 호출이 아니라 전처리다. 각 `` !`<command>` ``는 Claude가 무엇이든 보기 전에 즉시 실행되고, 출력이 placeholder를 대체한 뒤 Claude는 fully-rendered prompt만 받는다. 그래서 'actual data, not the command itself'를 받는다.
- 문서 근거: Inject dynamic context: "The command output replaces the placeholder, so Claude receives actual data, not the command itself." / "This is preprocessing, not something Claude executes. Claude only sees the final result."

</details>

---

### Q5. [함정·advanced] Inject dynamic context (!`command`) 인식 규칙

한 작성자가 SKILL.md에 `` KEY=!`printenv SECRET` `` 라고 적고 "명령이 실행되어 환경변수 값이 들어갈 것"이라 기대한다. 실제로 어떻게 되는가?

- (A) 명령이 실행되어 SECRET 값이 KEY= 뒤에 치환된다
- (B) 명령이 실행되지만 출력은 버려지고 placeholder만 사라진다
- (C) inline form은 `!`가 줄 시작이나 whitespace 바로 뒤에 올 때만 인식된다. `!`가 다른 문자(`=`) 뒤에 오므로 placeholder는 literal 텍스트로 남고 명령은 실행되지 않는다
- (D) `KEY=` 부분이 frontmatter 변수로 해석되어 에러가 발생한다

<details>
<summary>정답·해설 보기</summary>

- 정답: C) inline form은 `!`가 줄 시작이나 whitespace 바로 뒤에 올 때만 인식된다. `!`가 다른 문자(`=`) 뒤에 오므로 placeholder는 literal 텍스트로 남고 명령은 실행되지 않는다
- 해설: 문서는 inline form이 `!`가 줄 시작 또는 whitespace 직후일 때만 인식된다고 명시하며, `` KEY=!`cmd` ``처럼 다른 문자 뒤에 오면 literal 텍스트로 남고 실행되지 않는다는 정확한 예를 든다.
- 문서 근거: Inject dynamic context: "The inline form is only recognized when `!` appears at the start of a line or immediately after whitespace. If `!` follows another character, as in `KEY=!`cmd``, the placeholder is left as literal text and the command does not run."

</details>

---

### Q6. [함정·intermediate] Skill content lifecycle

"Claude는 매 turn마다 SKILL.md 파일을 다시 읽으므로, 파일을 수정하면 같은 세션 안에서 다음 응답부터 새 instructions가 바로 반영된다" — 이 믿음의 무엇이 틀렸는가?

- (A) Claude는 매 turn마다 SKILL.md를 디스크에서 re-read하므로, 파일을 수정하면 같은 세션의 다음 응답부터 새 instructions가 바로 반영된다
- (B) invoke된 skill의 렌더된 content는 하나의 message로 conversation에 들어가 세션 내내 머물며, Claude Code는 이후 turn에 skill 파일을 re-read하지 않는다. 따라서 task 전반에 적용될 지침은 일회성 단계가 아니라 standing instructions로 작성해야 한다
- (C) Live change detection이 SKILL.md 텍스트 변경을 감지하므로, 이미 invoke된 skill의 content도 같은 세션 안에서 즉시 갱신되어 다음 turn에 반영된다
- (D) 수정한 내용은 frontmatter의 description에만 반영되고, 이미 로드된 body는 해당 skill을 다시 invoke해야만 갱신된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) invoke된 skill의 렌더된 content는 하나의 message로 conversation에 들어가 세션 내내 머물며, Claude Code는 이후 turn에 skill 파일을 re-read하지 않는다. 따라서 task 전반에 적용될 지침은 일회성 단계가 아니라 standing instructions로 작성해야 한다
- 해설: Skill content lifecycle 섹션은 invoke 시 렌더된 SKILL.md가 single message로 대화에 들어가 세션 내내 유지되고, Claude Code는 이후 turn에 파일을 re-read하지 않는다고 명시한다. (참고로 Live change detection은 '새로 invoke할 때' SKILL.md 텍스트 변경을 반영하는 별개 메커니즘이다.)
- 문서 근거: Skill content lifecycle: "the rendered SKILL.md content enters the conversation as a single message and stays there for the rest of the session. Claude Code does not re-read the skill file on later turns, so write guidance that should apply throughout a task as standing instructions..."

</details>

---

### Q7. [개념·advanced] Skill content lifecycle / auto-compaction

Auto-compaction이 일어날 때 invoke된 skill들은 어떻게 처리되는가?

- (A) 모든 invoke된 skill이 full content 그대로 무제한 보존된다
- (B) summary 이후 각 skill의 가장 최근 invocation을 re-attach하되 각각 처음 5,000 tokens만 유지하며, re-attach된 skill들은 합쳐서 25,000 tokens의 budget을 공유한다. budget은 가장 최근 invoke된 skill부터 채워지므로 오래된 skill은 통째로 drop될 수 있다
- (C) compaction 시 모든 skill이 context에서 영구히 제거되며 다시 쓸 수 없다
- (D) skill description만 남고 어떤 body content도 보존되지 않는다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) summary 이후 각 skill의 가장 최근 invocation을 re-attach하되 각각 처음 5,000 tokens만 유지하며, re-attach된 skill들은 합쳐서 25,000 tokens의 budget을 공유한다. budget은 가장 최근 invoke된 skill부터 채워지므로 오래된 skill은 통째로 drop될 수 있다
- 해설: 문서는 compaction 시 각 skill의 최근 invocation을 summary 뒤에 re-attach하고 각 5,000 tokens, 합계 25,000 tokens budget을 공유하며, 최근 invoke 순으로 채워 오래된 것은 drop될 수 있다고 정확히 설명한다. 그래서 큰 skill이나 이후 여러 개를 invoke했다면 compaction 후 re-invoke를 권한다.
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*
- 문서 근거: Skill content lifecycle: "Claude Code re-attaches the most recent invocation of each skill after the summary, keeping the first 5,000 tokens of each. Re-attached skills share a combined budget of 25,000 tokens. Claude Code fills this budget starting from the most recently invoked skill, so older skills can be dropped entirely..."

</details>

---

### Q8. [개념·basic] Where skills live (위치와 override 우선순위)

같은 이름의 skill이 여러 level에 존재할 때 문서가 명시하는 override 우선순위는?

- (A) project가 personal을, personal이 enterprise를 override한다
- (B) enterprise가 personal을, personal이 project를 override한다. 그리고 어느 level의 skill이든 같은 이름의 bundled skill을 override한다
- (C) plugin이 항상 다른 모든 level을 override한다
- (D) bundled skill이 항상 우선하며 사용자 정의 skill로 덮어쓸 수 없다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) enterprise가 personal을, personal이 project를 override한다. 그리고 어느 level의 skill이든 같은 이름의 bundled skill을 override한다
- 해설: 문서는 enterprise > personal > project 순으로 override되고, 어느 level이든 같은 이름의 bundled skill을 덮어쓴다고 한다. plugin skill은 `plugin-name:skill-name` namespace를 써서 다른 level과 충돌하지 않는다.
- 문서 근거: Where skills live: "enterprise overrides personal, and personal overrides project. A skill at any of these levels also overrides a bundled skill with the same name."

</details>

---

### Q9. [시나리오·advanced] Nested/monorepo skills와 directory-qualified name

monorepo에서 project root에 `deploy` skill이 있고, `apps/web/.claude/skills/deploy/SKILL.md`에도 `deploy` skill이 있다. (1) 두 skill이 어떤 이름으로 노출되며 둘 다 사용 가능한가? (2) `/deploy`를 입력하면 어느 것이 실행되고, nested 변형을 명시적으로 실행하려면 무엇을 입력하는가? (3) Claude는 어느 변형을 자동으로 고르는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: (1) 이름이 겹치면 둘 다 사용 가능한 상태로 남고, nested 변형은 directory-qualified name인 `apps/web:deploy`로 나타난다. (2) `/deploy`를 입력하면 project-root skill이 실행되고, nested 변형을 명시적으로 실행하려면 qualified name `/apps/web:deploy`를 입력한다. (3) Claude는 자신이 작업 중인 파일에 맞는 변형을 고르며, nested skill의 description이 어느 디렉터리에 적용되는지 알려준다.
- 해설: 문서는 nested skill이 이름 충돌 시 directory-qualified name(`apps/web:deploy`)으로 나타나고 둘 다 살아있으며, `/deploy`는 root skill을, `/apps/web:deploy`는 nested 변형을 실행한다고 명시한다. Claude는 작업 중인 파일에 매칭되는 변형을 선택한다.
- 문서 근거: Where skills live: "If a nested skill shares a name with another skill, both stay available... The nested one appears under a directory-qualified name, `apps/web:deploy`... Claude picks the variant that matches the files it is working on. Typing `/deploy` runs the project-root skill. Type the qualified name `/apps/web:deploy` to run the nested variant explicitly."

</details>

---

### Q10. [함정·advanced] Skills from additional directories

"`settings.json`의 `permissions.additionalDirectories`에 디렉터리를 추가하면 그 안의 `.claude/skills/`도 자동으로 로드된다 — `--add-dir`과 똑같이 동작하니까"라는 가정의 무엇이 틀렸는가?

- (A) `--add-dir`과 `permissions.additionalDirectories`는 같은 파일 접근 메커니즘이므로, 둘 다 그 디렉터리의 `.claude/skills/`를 동일하게 자동 로드한다
- (B) skills 자동 로드 예외는 오직 `--add-dir` flag와 `/add-dir` command에만 적용된다. `settings.json`의 `permissions.additionalDirectories` 설정은 파일 접근만 부여하고 skills는 로드하지 않는다
- (C) `permissions.additionalDirectories`는 그 디렉터리의 `.claude/skills/`뿐 아니라 commands와 output styles까지 함께 로드하므로 `--add-dir`보다 더 많이 로드한다
- (D) `permissions.additionalDirectories`로 추가하면 personal skills만 로드되고 project `.claude/skills/`는 무시된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) skills 자동 로드 예외는 오직 `--add-dir` flag와 `/add-dir` command에만 적용된다. `settings.json`의 `permissions.additionalDirectories` 설정은 파일 접근만 부여하고 skills는 로드하지 않는다
- 해설: 문서는 `.claude/skills/` 자동 로드 예외가 `--add-dir`/`/add-dir`에만 적용되며, `permissions.additionalDirectories` 설정은 파일 접근만 부여하고 skills는 로드하지 않는다고 분명히 구분한다. commands나 output styles 같은 다른 `.claude/` 설정도 additional directory에서 로드되지 않는다.
- 문서 근거: Skills from additional directories: "This exception applies only to `--add-dir` and `/add-dir`. The `permissions.additionalDirectories` setting in `settings.json` grants file access only and does not load skills."

</details>

---

### Q11. [개념·intermediate] Frontmatter reference (description / when_to_use 1,536자 cap)

`description`과 `when_to_use` 필드에 대해 문서가 말하는 내용으로 옳은 것은?

- (A) description은 필수(Required) 필드이며 생략하면 skill이 로드되지 않는다
- (B) description은 skill이 무엇을 하고 언제 쓰는지를 담아 Claude가 적용 시점을 결정하는 데 쓰인다. 생략하면 markdown content의 첫 문단을 사용한다. key use case를 먼저 두라 — `description`+`when_to_use` 합산 텍스트는 skill listing에서 1,536자에서 truncate된다
- (C) when_to_use는 description을 완전히 대체하며 둘을 동시에 쓸 수 없다
- (D) description은 5,000자까지 허용되며 truncate되지 않는다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) description은 skill이 무엇을 하고 언제 쓰는지를 담아 Claude가 적용 시점을 결정하는 데 쓰인다. 생략하면 markdown content의 첫 문단을 사용한다. key use case를 먼저 두라 — `description`+`when_to_use` 합산 텍스트는 skill listing에서 1,536자에서 truncate된다
- 해설: description은 'Recommended'(필수 아님)이며 Claude가 언제 skill을 적용할지 결정하는 데 쓰인다. 생략 시 첫 문단을 쓰고, description+when_to_use 합산이 1,536자에서 잘리므로 핵심 use case를 앞에 둬야 한다.
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*
- 문서 근거: Frontmatter reference: "description ... What the skill does and when to use it. Claude uses this to decide when to apply the skill. If omitted, uses the first paragraph of markdown content. Put the key use case first: the combined `description` and `when_to_use` text is truncated at 1,536 characters in the skill listing..."

</details>

---

### Q12. [메커니즘·basic] description이 자동 호출을 트리거하는 방식

Claude가 skill을 '자동으로' load/invoke할지 결정하는 메커니즘은 무엇에 의존하는가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: Claude는 frontmatter의 description(및 when_to_use) 텍스트를 보고 그것이 현재 대화/요청과 관련 있는지로 자동 호출 여부를 결정한다. description은 항상 context에 들어가 있어 Claude가 무엇이 available한지 알게 하며, 사용자가 자연스럽게 말할 keyword가 포함되어 있어야 매칭이 잘 된다.
- 해설: description은 Claude가 'when to apply the skill'을 결정하는 핵심 신호다. troubleshooting 섹션도 자동 트리거가 안 되면 description에 사용자가 쓸 keyword를 넣고, 너무 자주 트리거되면 description을 더 specific하게 만들라고 한다.
- 문서 근거: Frontmatter reference: "Claude uses this to decide when to apply the skill." / Troubleshooting: "Check the description includes keywords users would naturally say" / "Make the description more specific"

</details>

---

### Q13. [개념·intermediate] Control who invokes a skill (disable-model-invocation, user-invocable)

invocation 제어 두 필드의 효과로 옳게 짝지은 것은?

- (A) `disable-model-invocation: true` → 오직 당신만 invoke 가능, description이 context에 들어가지 않음 / `user-invocable: false` → 오직 Claude만 invoke 가능, description은 항상 context에 있음
- (B) `disable-model-invocation: true` → 오직 Claude만 invoke 가능 / `user-invocable: false` → 오직 당신만 invoke 가능
- (C) 두 필드 모두 누가 invoke하는지에는 영향을 주지 않고 `/` 메뉴 표시 여부만 바꾼다
- (D) `disable-model-invocation: true`는 skill을 영구 삭제하고 `user-invocable: false`는 frontmatter를 무시한다

<details>
<summary>정답·해설 보기</summary>

- 정답: A) `disable-model-invocation: true` → 오직 당신만 invoke 가능, description이 context에 들어가지 않음 / `user-invocable: false` → 오직 Claude만 invoke 가능, description은 항상 context에 있음
- 해설: 표 그대로다. disable-model-invocation:true는 사용자만 invoke 가능하고 description이 context에 안 들어가며(=Claude 자동 호출 차단), user-invocable:false는 Claude만 invoke 가능하고 description은 항상 context에 있되 `/` 메뉴에서는 숨겨진다. 둘 다 full skill은 invoke 시 로드된다.
> 🔁 *Q2와 거의 같은 개념 — 시간이 없으면 하나만 푼다.*
- 문서 근거: Control who invokes a skill 표: "disable-model-invocation: true | Yes | No | Description not in context, full skill loads when you invoke" / "user-invocable: false | No | Yes | Description always in context, full skill loads when invoked"

</details>

---

### Q14. [시나리오·intermediate] Control who invokes a skill (side-effect 워크플로)

당신은 `/deploy` skill을 두었는데, Claude가 코드가 '준비된 것처럼 보인다'는 이유로 스스로 배포를 실행할까봐 걱정된다. 문서에 따르면 어떤 frontmatter를 설정해야 하며 그 이유는 무엇인가?

<details>
<summary>정답·해설 보기</summary>

- 정답: `disable-model-invocation: true`를 설정해야 한다. 그러면 오직 사용자만 `/deploy`로 직접 invoke할 수 있고 Claude는 자동으로 실행하지 못한다. 문서는 side effect가 있거나 타이밍을 통제하고 싶은 워크플로(`/commit`, `/deploy`, `/send-slack-message`)에 이 필드를 쓰라고 권하며, "코드가 준비돼 보인다고 Claude가 배포를 결정하게 두고 싶지 않다"고 명시한다.
- 해설: 정확히 이 시나리오를 문서가 예로 든다. disable-model-invocation:true는 model의 자동 invocation을 막고 manual `/deploy`만 허용한다. 또한 이 필드는 subagent로의 preload도 막는다.
- 문서 근거: Control who invokes a skill: "`disable-model-invocation: true`: Only you can invoke the skill. Use this for workflows with side effects or that you want to control timing, like `/commit`, `/deploy`, or `/send-slack-message`. You don't want Claude deciding to deploy because your code looks ready."

</details>

---

### Q15. [메커니즘·intermediate] Pre-approve tools (allowed-tools / disallowed-tools)

`allowed-tools` 필드는 무엇을 하는가? 그것이 '사용 가능한 tool을 제한'하는지 여부를 포함해 1~2문장으로 설명하라. 또 `disallowed-tools`와의 차이는?

<details>
<summary>정답·해설 보기</summary>

- 정답: `allowed-tools`는 skill이 active일 때 나열된 tool에 대해 권한을 미리 부여해 Claude가 매번 승인 요청 없이 쓸 수 있게 한다. 사용 가능한 tool을 '제한'하지는 않는다 — 모든 tool은 여전히 호출 가능하고 나열되지 않은 tool은 기존 permission settings를 따른다. 반면 `disallowed-tools`는 skill이 active인 동안 해당 tool을 Claude의 available pool에서 '제거'하며, 그 제한은 다음 메시지를 보내면 풀린다.
- 해설: 문서는 allowed-tools가 'grants permission ... without prompting'이지 'does not restrict which tools are available'라고 명확히 한다. 반대로 disallowed-tools는 pool에서 제거하고 다음 메시지에 clear된다. project 체크인 skill의 allowed-tools는 workspace trust dialog 수락 후에 적용된다.
- 문서 근거: Pre-approve tools: "The `allowed-tools` field grants permission for the listed tools while the skill is active... It does not restrict which tools are available: every tool remains callable..." / "To remove tools from Claude's available pool while a skill is active, list them in `disallowed-tools`... The restriction clears when you send your next message."

</details>

---

### Q16. [함정·advanced] Pre-approve tools 보안 (project skills + workspace trust)

"project의 `.claude/skills/`에 체크인된 skill의 `allowed-tools`는 repo를 clone하자마자 즉시 효력이 생기므로, 신뢰하지 않는 repo에서도 자동으로 tool 권한이 부여되어 위험하다" — 이 진술에서 사실과 다른 부분은?

- (A) 진술이 옳다 — clone 즉시 `.claude/skills/`의 allowed-tools가 적용되어 trust 여부와 무관하게 권한이 부여된다
- (B) project skills의 `allowed-tools`는 그 폴더에 대한 workspace trust dialog를 수락한 후에야 효력이 생긴다(`.claude/settings.json`의 permission rule과 동일). 그래서 문서는 repo를 trust하기 전에 project skill을 review하라고 권한다
- (C) project skills의 allowed-tools는 trust 없이도 적용되지만, 위험한 tool(Bash 등)은 자동으로 제외되고 read-only tool만 pre-approve된다
- (D) allowed-tools는 settings.json의 permission rule보다 항상 우선하므로, repo를 trust하면 settings.json의 deny rule도 무시된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) project skills의 `allowed-tools`는 그 폴더에 대한 workspace trust dialog를 수락한 후에야 효력이 생긴다(`.claude/settings.json`의 permission rule과 동일). 그래서 문서는 repo를 trust하기 전에 project skill을 review하라고 권한다
- 해설: 문서는 project 체크인 skill의 allowed-tools가 workspace trust dialog 수락 후에 적용되며, skill이 스스로 broad한 tool 접근을 부여할 수 있으니 trust 전에 review하라고 경고한다. 즉 clone 즉시 자동 부여가 아니다.
- 문서 근거: Pre-approve tools: "For skills checked into a project's `.claude/skills/` directory, `allowed-tools` takes effect after you accept the workspace trust dialog for that folder, the same as permission rules in `.claude/settings.json`. Review project skills before trusting a repository, since a skill can grant itself broad tool access."

</details>

---

### Q17. [메커니즘·advanced] Run skills in a subagent (context: fork)

`context: fork`를 지정한 skill을 실행하면 무엇이 그 subagent의 prompt가 되며, conversation history에 대한 접근은 어떻게 되는가? 또 `agent` 필드는 무슨 역할을 하는가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: `context: fork`이면 SKILL.md content가 subagent를 구동하는 prompt(task)가 되고, 그 subagent는 격리된 새 context에서 실행되어 메인 conversation history에 접근하지 못한다. `agent` 필드는 어떤 subagent type(예: Explore, Plan, general-purpose 또는 .claude/agents/의 커스텀 agent)을 쓸지 — 즉 model/tools/permissions 실행 환경을 — 지정하며, 생략하면 general-purpose를 쓴다.
- 해설: 문서는 forked skill에서 SKILL.md가 prompt가 되고 conversation history 접근이 없음을 명시한다. agent 필드는 실행 환경(model/tools/permissions)을 결정한다. 또한 explicit instruction이 있는 skill에서만 fork가 의미 있다는 Warning도 있다(가이드라인만 있고 task가 없으면 의미 있는 출력 없이 반환).
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*
- 문서 근거: Run skills in a subagent: "The skill content becomes the prompt that drives the subagent. It won't have access to your conversation history." / "The `agent` field specifies which subagent configuration to use... If omitted, uses `general-purpose`."

</details>

---

### Q18. [함정·advanced] Run skills in a subagent (reference-only skill을 fork)

한 팀이 "use these API conventions" 같은 reference-only 가이드라인만 담은 skill에 `context: fork`를 붙였다. 문서에 따르면 무슨 일이 일어나며 왜 잘못된 선택인가?

- (A) subagent가 가이드라인을 모든 후속 메인 세션 turn에 자동 적용한다
- (B) `context: fork`는 explicit instruction(task)이 있는 skill에서만 의미가 있다. task 없이 가이드라인만 있으면 subagent는 가이드라인을 받지만 actionable prompt가 없어서 의미 있는 출력 없이 반환한다
- (C) fork된 reference skill은 자동으로 CLAUDE.md를 무시하므로 더 빠르다
- (D) 에러가 발생하며 skill 자체가 로드되지 않는다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) `context: fork`는 explicit instruction(task)이 있는 skill에서만 의미가 있다. task 없이 가이드라인만 있으면 subagent는 가이드라인을 받지만 actionable prompt가 없어서 의미 있는 출력 없이 반환한다
- 해설: Warning이 정확히 이 점을 경고한다. fork는 task가 있는 skill용이다. reference content는 inline으로 메인 대화에 적용되어야 하는 종류이며(Types of skill content), task가 없는 fork는 빈손으로 돌아온다.
- 문서 근거: Run skills in a subagent / Warning: "`context: fork` only makes sense for skills with explicit instructions. If your skill contains guidelines like 'use these API conventions' without a task, the subagent receives the guidelines but no actionable prompt, and returns without meaningful output."

</details>

---

### Q19. [개념·advanced] Run skills in a subagent (Explore/Plan과 CLAUDE.md 로딩)

`context: fork`와 `agent: Explore`를 함께 쓴 forked skill은 무엇을 보게 되는가?

- (A) SKILL.md content + 메인 conversation 전체 history + CLAUDE.md
- (B) SKILL.md content와 agent 자신의 system prompt만 본다. built-in Explore/Plan agent는 context를 작게 유지하려고 CLAUDE.md와 git status를 skip하기 때문이다
- (C) 오직 CLAUDE.md만 보고 SKILL.md content는 보지 못한다
- (D) 아무것도 보지 못하며 항상 빈 출력을 반환한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) SKILL.md content와 agent 자신의 system prompt만 본다. built-in Explore/Plan agent는 context를 작게 유지하려고 CLAUDE.md와 git status를 skip하기 때문이다
- 해설: 표에서 'Skill with context: fork'는 system prompt를 agent type에서 가져오고 task는 SKILL.md content이며 CLAUDE.md를 함께 로드하되 'except when the agent is Explore or Plan'이라고 한다. 본문도 Explore/Plan은 CLAUDE.md와 git status를 skip해 forked skill이 SKILL.md content와 agent system prompt만 본다고 명시한다.
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*
- 문서 근거: Run skills in a subagent: "The built-in Explore and Plan agents skip CLAUDE.md and git status to keep their context small, so a forked skill using `agent: Explore` sees only the SKILL.md content and the agent's own system prompt." / 표: "Skill with context: fork ... Also loads: CLAUDE.md, except when the agent is Explore or Plan"

</details>

---

### Q20. [개념·intermediate] Restrict Claude's skill access (Skill tool permissions)

Claude가 invoke할 수 있는 skill을 제어하는 방법으로 문서가 제시한 것이 아닌 것은?

- (A) `/permissions`에서 `Skill` tool을 deny rule에 추가해 모든 skill을 비활성화한다
- (B) permission rule로 특정 skill만 allow/deny: `Skill(commit)`(exact), `Skill(review-pr *)`(prefix), `Skill(deploy *)`(deny)
- (C) frontmatter에 `disable-model-invocation: true`를 추가해 개별 skill을 Claude의 context에서 완전히 제거한다
- (D) `user-invocable: false`를 설정하면 Skill tool을 통한 programmatic invocation까지 차단된다

<details>
<summary>정답·해설 보기</summary>

- 정답: D) `user-invocable: false`를 설정하면 Skill tool을 통한 programmatic invocation까지 차단된다
- 해설: 문서의 Note는 user-invocable이 '메뉴 표시(menu visibility)'만 제어하고 Skill tool 접근은 막지 못하며, programmatic invocation을 막으려면 disable-model-invocation: true를 쓰라고 명시한다. 나머지 세 방법(Skill deny, Skill(name) rule, disable-model-invocation)은 모두 문서가 제시한 정확한 방법이다.
- 문서 근거: Restrict Claude's skill access / Note: "The `user-invocable` field only controls menu visibility, not Skill tool access. Use `disable-model-invocation: true` to block programmatic invocation."

</details>

---

### Q21. [개념·intermediate] Override skill visibility from settings (skillOverrides)

`skillOverrides` 설정의 네 가지 state에 대해 옳은 것은?

- (A) `"name-only"`는 Claude에게 name만 listing하지만 `/` 메뉴에는 여전히 표시된다
- (B) `"off"`는 Claude에게 name과 description을 모두 listing한다
- (C) `skillOverrides`에 없는 skill은 기본으로 `"off"` 취급된다
- (D) `skillOverrides`는 plugin skills에도 그대로 적용된다

<details>
<summary>정답·해설 보기</summary>

- 정답: A) `"name-only"`는 Claude에게 name만 listing하지만 `/` 메뉴에는 여전히 표시된다
- 해설: 표에 따르면 name-only는 'Name only'를 Claude에 listing하고 `/` 메뉴에는 Yes. off는 둘 다 Hidden. 부재 시 기본은 'on'으로 취급된다. 그리고 plugin skills는 skillOverrides의 영향을 받지 않고 `/plugin`으로 관리한다.
- 문서 근거: Override skill visibility 표: "name-only | Name only | Yes" / "A skill that is absent from `skillOverrides` is treated as `"on"`." / "Plugin skills are not affected by `skillOverrides`. Manage those through `/plugin` instead."

</details>

---

### Q22. [메커니즘·intermediate] Add supporting files / progressive disclosure

progressive disclosure 관점에서, SKILL.md 외의 supporting file(예: reference.md, examples.md)은 언제 context에 로드되며, 작성자는 무엇을 해야 Claude가 그것들을 알게 되는가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: supporting file은 항상 로드되지 않고 '필요할 때만(loaded when needed)' 로드된다. 작성자는 SKILL.md 안에서 이 파일들을 명시적으로 참조(링크)하여 각 파일이 무엇을 담고 언제 로드해야 하는지 Claude가 알게 해야 한다. 이렇게 하면 큰 reference 문서가 skill이 실행될 때마다 context에 들어가지 않는다.
- 해설: 이것이 progressive disclosure의 실천이다: SKILL.md는 essentials/navigation에 집중하고, 큰 reference는 별도 파일로 빼서 필요 시에만 로드한다. SKILL.md에서 참조해야 Claude가 내용·로드 시점을 안다.
> 🔁 *Q2와 거의 같은 개념 — 시간이 없으면 하나만 푼다.*
- 문서 근거: Add supporting files: "Large reference docs, API specifications, or example collections don't need to load into context every time the skill runs." / "Reference supporting files from `SKILL.md` so Claude knows what each file contains and when to load it"

</details>

---

### Q23. [메커니즘·intermediate] Available string substitutions (${CLAUDE_SKILL_DIR})

`${CLAUDE_SKILL_DIR}`는 무엇으로 확장되며, 왜 bundled script를 실행하는 `` !`...` `` 명령에서 이것을 쓰는 것이 중요한가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: `${CLAUDE_SKILL_DIR}`는 해당 skill의 SKILL.md가 들어 있는 디렉터리(plugin skill의 경우 plugin root가 아니라 그 skill의 subdirectory)로 확장된다. 이를 쓰면 현재 작업 디렉터리(cwd)가 무엇이든 skill에 번들된 script/파일을 정확히 참조할 수 있어서, skill이 personal/project/plugin 어느 level에 설치되든 경로가 올바르게 resolve된다.
- 해설: codebase-visualizer 예시가 `python3 ${CLAUDE_SKILL_DIR}/scripts/visualize.py .`를 쓰는 이유가 바로 이것이다. cwd와 무관하게 번들 파일을 참조하고 설치 level에 관계없이 경로가 resolve된다.
- 문서 근거: Available string substitutions: "${CLAUDE_SKILL_DIR} | The directory containing the skill's `SKILL.md` file. For plugin skills, this is the skill's subdirectory within the plugin, not the plugin root. Use this in bash injection commands to reference scripts or files bundled with the skill, regardless of the current working directory."

</details>

---

### Q24. [시나리오·intermediate] Pass arguments to skills ($ARGUMENTS 부재 시 동작)

당신이 만든 skill의 SKILL.md에는 `$ARGUMENTS` placeholder가 없다. 그런데 사용자가 `/my-skill fix the login bug`처럼 인자를 붙여 invoke했다. 무슨 일이 일어나는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: Claude Code는 인자를 버리지 않고, skill content 끝에 `ARGUMENTS: fix the login bug` 형태로 덧붙여서 Claude가 사용자가 입력한 내용을 여전히 볼 수 있게 한다.
- 해설: 문서는 `$ARGUMENTS`가 content에 없으면 인자를 `ARGUMENTS: <value>`로 끝에 append한다고 두 곳(substitutions 표, Pass arguments 섹션)에서 명시한다. 위치 인자는 `$ARGUMENTS[N]` 또는 `$N`으로 접근하며, 인덱스 인자는 shell-style quoting을 따른다.
- 문서 근거: Pass arguments to skills: "If you invoke a skill with arguments but the skill doesn't include `$ARGUMENTS`, Claude Code appends `ARGUMENTS: <your input>` to the end of the skill content so Claude still sees what you typed."

</details>

---

### Q25. [함정·intermediate] How a skill gets its command name

"frontmatter의 `name` 필드를 바꾸면 항상 `/`로 입력하는 command 이름이 바뀐다" — 이 믿음은 대부분의 경우 왜 틀렸으며, 단 하나의 예외는 무엇인가?

- (A) frontmatter의 `name` 필드가 모든 경우에 command 이름을 결정하며, directory 이름은 파일 시스템 정리용일 뿐 invoke에는 쓰이지 않는다
- (B) 대부분의 경우 command 이름은 skill 파일이 사는 '위치'(보통 directory 이름)에서 오고, `name`은 listing에 보이는 display label일 뿐 `/` 뒤에 입력하는 것을 바꾸지 않는다. 유일한 예외는 plugin-root `SKILL.md`로, 거기서는 디렉터리가 없어 `name`이 command 이름을 결정한다(없으면 plugin 디렉터리 이름이 fallback)
- (C) command 이름은 `name` 필드를 우선 쓰되 그것이 없을 때만 directory 이름으로 fallback하므로, `name`을 지정하면 어떤 위치의 skill이든 입력 이름이 바뀐다
- (D) directory 이름이 display label이 되고 `name` 필드가 실제 입력하는 command 이름을 결정하므로, 둘의 역할은 서로 반대다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 대부분의 경우 command 이름은 skill 파일이 사는 '위치'(보통 directory 이름)에서 오고, `name`은 listing에 보이는 display label일 뿐 `/` 뒤에 입력하는 것을 바꾸지 않는다. 유일한 예외는 plugin-root `SKILL.md`로, 거기서는 디렉터리가 없어 `name`이 command 이름을 결정한다(없으면 plugin 디렉터리 이름이 fallback)
- 해설: 문서는 command 이름이 skill 파일 위치에서 오고 frontmatter name은 display label이며 plugin-root SKILL.md를 제외하고 `/` 뒤 입력을 바꾸지 않는다고 명시한다. plugin-root는 가져올 skill 디렉터리가 없어 name이 command 이름이 되며, 없으면 plugin 디렉터리 이름을 쓴다.
- 문서 근거: How a skill gets its command name: "The frontmatter `name` field sets the display label shown in skill listings and, except for a plugin-root `SKILL.md`, does not change what you type after `/`." / "The plugin-root case is the one place where `name` does set the command name, because there is no skill directory to take it from. If `name` is not set in the frontmatter, the plugin's directory name is used instead."

</details>

---

### Q26. [개념·basic] Bundled skills (/code-review, /debug, /loop, disableBundledSkills)

bundled skill에 대한 설명으로 옳은 것은?

- (A) bundled skill은 fixed logic을 직접 실행하는 built-in command와 동일하다
- (B) bundled skill은 prompt-based다 — Claude에게 상세한 instructions를 주고 Claude가 자기 tool로 작업을 orchestrate하게 한다. `disableBundledSkills` 설정으로 비활성화하지 않는 한 모든 세션에서 사용 가능하다
- (C) bundled skill은 `/` 메뉴에 나타나지 않으며 오직 Claude만 자동 호출할 수 있다
- (D) bundled skill은 매 세션 시작 시 full content가 context에 preload되므로, 끄지 않으면 토큰을 항상 소비한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) bundled skill은 prompt-based다 — Claude에게 상세한 instructions를 주고 Claude가 자기 tool로 작업을 orchestrate하게 한다. `disableBundledSkills` 설정으로 비활성화하지 않는 한 모든 세션에서 사용 가능하다
- 해설: 문서는 bundled skill이 fixed logic을 직접 실행하는 대부분의 built-in command와 달리 prompt-based이며, 상세 instructions를 주고 Claude가 tool로 orchestrate한다고 한다. `/`로 invoke하고 disableBundledSkills로 끌 수 있다. 예시로 `/code-review`, `/batch`, `/debug`, `/loop`, `/claude-api` 등이 있다.
- 문서 근거: Bundled skills: "Claude Code includes a set of bundled skills that are available in every session unless disabled with the `disableBundledSkills` setting... Unlike most built-in commands, which execute fixed logic directly, bundled skills are prompt-based: they give Claude detailed instructions and let it orchestrate the work using its tools."

</details>

---

### Q27. [함정·basic] Custom commands가 skills로 병합됨

"custom commands는 이제 deprecated되어서 기존 `.claude/commands/deploy.md` 파일은 더 이상 동작하지 않는다. 반드시 skill로 마이그레이션해야 한다" — 이 믿음의 무엇이 틀렸는가?

- (A) 기존 `.claude/commands/deploy.md`는 즉시 동작을 멈추므로, 같은 이름의 skill을 만들어 마이그레이션하지 않으면 `/deploy`를 전혀 쓸 수 없다
- (B) custom commands는 skills로 merge되었고, `.claude/commands/deploy.md`와 `.claude/skills/deploy/SKILL.md`는 둘 다 `/deploy`를 만들고 동일하게 동작한다. 기존 `.claude/commands/` 파일은 계속 동작한다. 다만 skill과 command가 같은 이름이면 skill이 우선한다
- (C) commands와 skills가 merge되면서 같은 이름이 충돌하면 command가 skill을 override하므로, deploy를 skill로 옮겨도 기존 command 파일이 그대로 실행된다
- (D) `.claude/commands/`의 파일은 계속 동작하지만 supporting files나 invocation control을 쓰려면 반드시 `.claude/skills/`의 SKILL.md 형식으로 다시 작성해야만 `/deploy`가 인식된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) custom commands는 skills로 merge되었고, `.claude/commands/deploy.md`와 `.claude/skills/deploy/SKILL.md`는 둘 다 `/deploy`를 만들고 동일하게 동작한다. 기존 `.claude/commands/` 파일은 계속 동작한다. 다만 skill과 command가 같은 이름이면 skill이 우선한다
- 해설: 문서는 custom commands가 skills로 병합됐지만 기존 `.claude/commands/` 파일이 계속 동작하며, skill은 supporting files·invocation control·자동 로드 같은 추가 기능을 더할 뿐이라고 한다. 이름이 겹치면 skill이 우선한다.
- 문서 근거: 도입 Note: "Custom commands have been merged into skills. A file at `.claude/commands/deploy.md` and a skill at `.claude/skills/deploy/SKILL.md` both create `/deploy` and work the same way. Your existing `.claude/commands/` files keep working." / Where skills live: "if a skill and a command share the same name, the skill takes precedence."

</details>

---

### Q28. [시나리오·intermediate] Live change detection

세션 도중 `~/.claude/skills/foo/SKILL.md`의 텍스트를 편집했다. 또 세션 시작 시점에는 존재하지 않던 새 top-level skills 디렉터리도 만들었다. 각각 변경 사항을 적용하려면 어떻게 해야 하는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: 기존 watched 디렉터리(`~/.claude/skills/`, project `.claude/skills/`, `--add-dir` 디렉터리의 `.claude/skills/`) 안에서 SKILL.md '텍스트'를 추가/편집/삭제하는 것은 재시작 없이 현재 세션 안에서 바로 반영된다. 반면 세션 시작 시 존재하지 않던 '새 top-level skills 디렉터리'를 만든 경우에는 그 디렉터리를 watch하려면 Claude Code를 재시작해야 한다.
- 해설: 문서는 watched 디렉터리 내 SKILL.md 텍스트 변경은 세션 내 즉시 반영되지만, 세션 시작 시 없던 top-level skills 디렉터리 생성은 재시작이 필요하다고 구분한다. 또 plugin인 skill 폴더의 hooks/.mcp.json/agents/output-styles 변경은 `/reload-plugins`가 필요하고, live change detection은 SKILL.md 텍스트만 커버한다.
- 문서 근거: Live change detection: "Adding, editing, or removing a skill under `~/.claude/skills/`, the project `.claude/skills/`, or a `.claude/skills/` inside an `--add-dir` directory takes effect within the current session without restarting. Creating a top-level skills directory that did not exist when the session started requires restarting Claude Code..."

</details>

---

### Q29. [함정·advanced] Troubleshooting (descriptions cut short) / skill listing budget

"skill이 많아져서 일부 description이 잘려도, skill의 '이름'도 같이 사라지므로 Claude는 그 skill의 존재 자체를 모르게 된다" — 이 진술의 무엇이 틀렸는가?

- (A) budget이 넘치면 가장 적게 쓰는 skill부터 이름과 description이 함께 listing에서 빠지므로, 자주 쓰지 않는 skill은 Claude가 존재를 모르게 된다
- (B) 모든 skill의 '이름'은 항상 포함된다. budget이 넘치면 description이 짧아지거나 drop될 뿐이고, 가장 적게 invoke하는 skill의 description부터 먼저 drop되어 자주 쓰는 skill은 full text를 유지한다
- (C) 이름은 항상 포함되지만 budget이 넘치면 description은 skill listing 전체에서 일괄적으로 같은 비율로 truncate되므로, 자주 쓰는 skill의 description도 똑같이 짧아진다
- (D) 이름과 description은 모두 유지되지만 budget이 넘치면 그 초과분만큼 가장 최근에 invoke한 skill의 description이 먼저 drop된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 모든 skill의 '이름'은 항상 포함된다. budget이 넘치면 description이 짧아지거나 drop될 뿐이고, 가장 적게 invoke하는 skill의 description부터 먼저 drop되어 자주 쓰는 skill은 full text를 유지한다
- 해설: 문서는 'All skill names are always included'라고 명시한다. budget(모델 context window의 1%)이 넘치면 description만 줄거나 drop되며, 적게 쓰는 것부터 drop된다. `/doctor`로 단축/drop 현황을 보고, `skillListingBudgetFraction`이나 `SLASH_COMMAND_TOOL_CHAR_BUDGET`으로 budget을 키울 수 있다.
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*
- 문서 근거: Skill descriptions are cut short: "All skill names are always included, but if you have many skills, descriptions are shortened to fit the character budget... When it overflows, descriptions for the skills you invoke least are dropped first, so the skills you actually use keep their full text."

</details>

---

### Q30. [개념·intermediate] Types of skill content (reference vs task) + body 간결성

skill content 유형과 body 작성에 대해 옳은 것은?

- (A) reference content는 항상 subagent에서만 실행되며 메인 대화에는 영향을 주지 않는다
- (B) reference content(컨벤션/스타일가이드/도메인 지식)는 inline으로 실행되어 대화 context와 함께 쓰이고, task content는 step-by-step 지시로 보통 `/skill-name`으로 직접 invoke한다. body는 일단 로드되면 turn마다 유지되는 토큰 비용이므로 간결하게 — '어떻게/왜'를 서술하기보다 '무엇을 하라'를 적는다
- (C) task content는 description이 없어도 Claude가 항상 자동으로 실행한다
- (D) body 길이는 context 비용과 무관하므로 가능한 한 길고 상세하게 쓰는 것이 좋다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) reference content(컨벤션/스타일가이드/도메인 지식)는 inline으로 실행되어 대화 context와 함께 쓰이고, task content는 step-by-step 지시로 보통 `/skill-name`으로 직접 invoke한다. body는 일단 로드되면 turn마다 유지되는 토큰 비용이므로 간결하게 — '어떻게/왜'를 서술하기보다 '무엇을 하라'를 적는다
- 해설: 문서는 reference content가 inline 실행되어 대화 context와 함께 쓰이고, task content는 직접 invoke하기 좋은 step-by-step 지시이며 disable-model-invocation으로 자동 트리거를 막을 수 있다고 한다. body는 로드 후 turn마다 유지되어 라인마다 토큰 비용이 들므로 간결히, '무엇을 하라'를 적으라고 한다.
- 문서 근거: Types of skill content: "Reference content ... This content runs inline so Claude can use it alongside your conversation context." / "Once a skill loads, its content stays in context across turns, so every line is a recurring token cost. State what to do rather than narrating how or why..."

</details>

---

### Q31. [개념·intermediate] Evaluate and iterate / skill-creator

문서가 권하는 skill 평가 방법으로 옳은 것은?

- (A) skill이 trigger되는 것만 확인하면 제대로 동작한다고 결론지을 수 있다
- (B) 두 가지를 따로 측정한다 — Claude가 trigger해야 할 prompt에서 invoke하는지, 그리고 invoke했을 때 출력이 기대와 맞는지. 둘 다의 check는 baseline comparison으로, fresh session에서 skill을 켠 경우와 disable한 경우를 비교한다. 작성 직후 세션의 leftover context가 written instructions의 gap을 가릴 수 있어 fresh session이 중요하다
- (C) skill을 평가하려면 반드시 production에 배포한 뒤 실사용 로그만 분석해야 한다
- (D) skill-creator plugin은 별도 설치 없이 모든 세션에 기본 내장되어 있다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 두 가지를 따로 측정한다 — Claude가 trigger해야 할 prompt에서 invoke하는지, 그리고 invoke했을 때 출력이 기대와 맞는지. 둘 다의 check는 baseline comparison으로, fresh session에서 skill을 켠 경우와 disable한 경우를 비교한다. 작성 직후 세션의 leftover context가 written instructions의 gap을 가릴 수 있어 fresh session이 중요하다
- 해설: 문서는 trigger되는 것은 'found'를 뜻할 뿐이며, invocation 정확성과 출력 품질을 따로 측정하라고 한다. 둘 다 baseline comparison(켜고/끄고 fresh session 비교)으로 확인하며, leftover context가 gap을 가리므로 fresh session이 중요하다. skill-creator plugin은 marketplace에서 설치해야 한다.
- 문서 근거: Evaluate and iterate on a skill: "Seeing a skill trigger tells you Claude found it, not that it did what you intended... measure two things separately... The check for both is a baseline comparison... A fresh session matters because leftover context from authoring the skill will mask gaps in the written instructions."

</details>

---

### Q32. [개념·advanced] Inject dynamic context (disableSkillShellExecution, 재스캔 없음)

dynamic context injection의 동작 세부에 대해 옳은 것은?

- (A) command 출력은 다시 스캔되어 그 안의 또 다른 `` !`...` `` placeholder도 재귀적으로 실행된다
- (B) Substitution은 원본 파일에 대해 한 번만 수행되며 command 출력은 plain text로 삽입되고 추가 placeholder를 위해 재스캔되지 않는다. `disableSkillShellExecution: true`로 비활성화하면 각 command가 실행되는 대신 `[shell command execution disabled by policy]`로 대체되지만 bundled/managed skill은 영향받지 않는다
- (C) `disableSkillShellExecution`은 bundled skill을 포함한 모든 skill의 shell 실행을 끈다
- (D) multi-line command는 inline `` !`...` `` form으로만 작성할 수 있다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) Substitution은 원본 파일에 대해 한 번만 수행되며 command 출력은 plain text로 삽입되고 추가 placeholder를 위해 재스캔되지 않는다. `disableSkillShellExecution: true`로 비활성화하면 각 command가 실행되는 대신 `[shell command execution disabled by policy]`로 대체되지만 bundled/managed skill은 영향받지 않는다
- 해설: 문서는 substitution이 원본에 대해 한 번만 돌고 출력은 plain text로 삽입되어 재스캔되지 않으므로 command가 다음 pass를 위한 placeholder를 emit할 수 없다고 한다. disableSkillShellExecution은 user/project/plugin/additional-directory source의 command를 placeholder 텍스트로 대체하지만 bundled/managed skill은 영향받지 않는다. multi-line은 ```! fenced block을 쓴다.
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*
- 문서 근거: Inject dynamic context: "Substitution runs once over the original file. Command output is inserted as plain text and is not re-scanned for further `!<command>` placeholders..." / "Each command is replaced with `[shell command execution disabled by policy]` instead of being run. Bundled and managed skills are not affected."

</details>

---

### Q33. [시나리오·intermediate] Troubleshooting (Skill not triggering)

당신이 만든 `summarize-changes` skill을 "내가 뭘 바꿨지?"라고 물어도 Claude가 자동으로 쓰지 않는다. 문서가 제시하는 점검/대응 순서는 무엇인가?

<details>
<summary>정답·해설 보기</summary>

- 정답: (1) description이 사용자가 자연스럽게 말할 keyword를 포함하는지 확인한다. (2) `What skills are available?`로 skill이 실제로 나타나는지 확인한다. (3) 요청을 description에 더 가깝게 rephrase해 본다. (4) skill이 user-invocable이면 `/skill-name`으로 직접 invoke한다.
- 해설: Troubleshooting의 'Skill not triggering' 4단계 그대로다. 자동 트리거는 description의 keyword 매칭에 의존하므로 keyword 보강·rephrase가 핵심이고, 안 되면 수동 `/skill-name` 호출로 우회한다.
- 문서 근거: Troubleshooting / Skill not triggering: "1. Check the description includes keywords users would naturally say 2. Verify the skill appears in `What skills are available?` 3. Try rephrasing your request to match the description more closely 4. Invoke it directly with `/skill-name` if the skill is user-invocable"

</details>

---

### Q34. [메커니즘·advanced] Control who invokes a skill (subagent preload) vs regular session 로딩

regular session과 'preloaded skills를 가진 subagent'는 skill content를 context에 로드하는 방식이 어떻게 다른가? 또 `disable-model-invocation: true`는 subagent preload에 어떤 영향을 주는가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: regular session에서는 skill description만 context에 로드되고 full skill content는 invoke될 때만 로드된다. 반면 preloaded skills를 가진 subagent는 다르게 동작해서 시작(startup) 시점에 full skill content가 주입된다. 그리고 `disable-model-invocation: true`는 자동 호출을 막을 뿐 아니라 그 skill이 subagent로 preload되는 것도 막는다.
- 해설: Note는 regular session과 subagent preload의 차이를 명시한다(전자는 description만, 후자는 startup에 full content). frontmatter 표는 disable-model-invocation이 subagent preload도 막는다고 한다.
> 🔁 *Q2와 거의 같은 개념 — 시간이 없으면 하나만 푼다.*
- 문서 근거: Control who invokes a skill / Note: "In a regular session, skill descriptions are loaded into context... full skill content only loads when invoked. Subagents with preloaded skills work differently: the full skill content is injected at startup." / frontmatter: "Also prevents the skill from being preloaded into subagents."

</details>

---

### Q35. [개념·basic] 첫 skill 만들기 / SKILL.md 구조

모든 skill에 필요한 `SKILL.md` 파일의 두 부분은 무엇이며 directory 이름과 description의 역할은?

- (A) `---` 사이의 YAML frontmatter와 markdown content. frontmatter의 `name`이 입력하는 command가 되고, directory 이름은 무시되며 description은 listing 표시용으로만 쓰인다
- (B) `---` 사이의 YAML frontmatter(언제 skill을 쓸지 알려줌)와 skill 실행 시 Claude가 따르는 instructions를 담은 markdown content. directory 이름은 입력하는 command가 되고, description은 Claude가 언제 자동 로드할지 결정하도록 돕는다
- (C) `---` 사이의 YAML frontmatter와 markdown content. directory 이름이 display label이 되고, description은 frontmatter가 아니라 markdown 본문 첫 줄에 적어야 인식된다
- (D) frontmatter와 body를 각각 frontmatter.yaml과 body.md 두 파일로 나눠 두며, 둘 중 하나라도 없으면 skill이 로드되지 않는다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) `---` 사이의 YAML frontmatter(언제 skill을 쓸지 알려줌)와 skill 실행 시 Claude가 따르는 instructions를 담은 markdown content. directory 이름은 입력하는 command가 되고, description은 Claude가 언제 자동 로드할지 결정하도록 돕는다
- 해설: Write SKILL.md 단계가 정확히 이 구조를 설명한다: `---` 사이 YAML frontmatter + markdown instructions, directory 이름이 command가 되고 description이 자동 로드 판단을 돕는다.
- 문서 근거: Getting started / Write SKILL.md: "Every skill needs a `SKILL.md` file with two parts: YAML frontmatter between `---` markers that tells Claude when to use the skill, and markdown content with the instructions Claude follows when the skill runs... The directory name becomes the command you type, and the `description` helps Claude decide when to load the skill automatically."

</details>

---

## 난이도/유형 분포

- 난이도: basic 6 · intermediate 17 · advanced 12
- 유형: 개념(MCQ) 13 · 메커니즘 9 · 시나리오 5 · 함정 8
