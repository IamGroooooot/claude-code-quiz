# 퀴즈 03 — Sub-agents (서브에이전트)

> - 출처: https://code.claude.com/docs/en/sub-agents
> - 유형: 개념 MCQ · 메커니즘 서술 · 시나리오 적용 · 오개념 함정
> - 문항 수: 36문항 (함정 10개 · 메커니즘 8개)
> - 사용법: 정답·해설은 접혀 있으니 먼저 풀고 펼쳐서 채점하세요.

## 이 문서에서 반드시 알아야 할 것 (커버리지 맵)

- What are subagents (정의와 사용 시점)
- Context isolation (별도 context window, 최종 summary만 반환)
- Key benefits (Preserve context, Enforce constraints, Reuse, Specialize, Control costs)
- Built-in subagents: Explore / Plan / General-purpose / Other(statusline-setup, claude-code-guide)
- Built-in subagent 제어 (permissions.deny, Agent tool deny, CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS)
- Quickstart: /agents로 첫 subagent 만들기
- Subagent scope/위치 우선순위 (managed, --agents, project, user, plugin)
- Write subagent files (Markdown + YAML frontmatter, system prompt body, 로드 시점)
- Supported frontmatter fields (name, description, tools, disallowedTools, model, ...)
- Choose a model (alias, full ID, inherit, 해석 우선순위)
- Available tools 및 inherit, UI 의존 도구 제외
- tools vs disallowedTools (allowlist/denylist, 적용 순서, MCP 패턴)
- Restrict which subagents can be spawned (Agent(agent_type))
- Scope MCP servers to a subagent (mcpServers)
- Permission modes (default/acceptEdits/auto/dontAsk/bypassPermissions/plan, 부모 우선)
- Preload skills into subagents (skills 필드)
- Enable persistent memory (memory: user/project/local)
- Conditional rules with hooks (PreToolUse 검증)
- Disable specific subagents (permissions.deny Agent(name))
- Define hooks for subagents (frontmatter hooks, SubagentStart/SubagentStop)
- Automatic delegation (description 기반 위임, use proactively)
- Invoke subagents explicitly (natural language / @-mention / --agent)
- Foreground vs background subagents
- Common patterns: isolate high-volume, parallel research, chain subagents
- Choose between subagents and main conversation (+ /btw, Skills)
- Spawn nested subagents (depth 제한)
- Manage subagent context: What loads at startup
- Resume subagents (fresh instance, SendMessage)
- Auto-compaction
- Fork the current conversation (전체 대화 상속, prompt cache 공유)
- Example subagents (code-reviewer, debugger, data-scientist, db-reader)

## 문항

### Q1. [메커니즘·basic] Context isolation (별도 context window, 최종 summary만 반환)

Subagent가 작업할 때 main conversation의 context를 어떻게 보호하는지, '무엇이 어디에서 돌고 무엇만 돌아오는지'를 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: 각 subagent는 자기 자신의 별도 context window에서 독립적으로 작업하므로, 탐색·테스트·로그 같은 verbose한 중간 작업 내용은 subagent의 context에만 남는다. 작업이 끝나면 오직 관련 summary(최종 결과)만 main conversation으로 반환되어 main context가 깨끗하게 유지된다.
- 해설: 이 페이지의 핵심 메커니즘이다. subagent의 가치는 '중간 작업이 main을 채우지 않는다'는 데 있다. 별도 context window에서 일하고 summary만 반환하기 때문에, search 결과·log·file 내용처럼 다시 참조하지 않을 출력이 main 대화를 오염시키지 않는다.
- 문서 근거: intro: "the subagent does that work in its own context and returns only the summary" / "Each subagent runs in its own context window ... works independently and returns results"
> 🔁 *Q18과 거의 같은 개념 — 시간이 없으면 하나만 푼다.*

</details>

---

### Q2. [개념·basic] What are subagents (정의와 사용 시점)

문서에 따르면 custom subagent를 '정의(define)'하는 것이 권장되는 시점은 언제인가?

- (A) main conversation이 너무 길어져 compaction이 필요할 때
- (B) 같은 종류의 worker를 같은 지시로 반복해서 spawn하게 될 때
- (C) 하나의 빠르고 targeted한 변경만 하면 될 때
- (D) 여러 독립 세션을 한 곳에서 모니터링하고 싶을 때

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 같은 종류의 worker를 같은 지시로 반복해서 spawn하게 될 때
- 해설: 문서는 '곁가지 작업이 main 대화를 search 결과/log/file 내용으로 채울 때' subagent를 쓰라고 하고, 특히 '같은 종류의 worker를 같은 instruction으로 계속 spawn하게 되면' custom subagent를 정의하라고 명시한다. D는 background agents, 한 번의 작은 변경(C)은 오히려 main conversation 권장 사례다.
- 문서 근거: intro: "Define a custom subagent when you keep spawning the same kind of worker with the same instructions."

</details>

---

### Q3. [개념·basic] Key benefits (Preserve context, Enforce constraints, Reuse, Specialize, Control costs)

문서가 나열한 subagent의 이점 중, 'Control costs(비용 제어)'를 달성하는 방법으로 제시된 것은?

- (A) subagent가 쓸 수 있는 tool을 제한해서
- (B) Haiku 같은 더 빠르고 저렴한 model로 task를 라우팅해서
- (C) user-level subagent로 설정을 재사용해서
- (D) focused system prompt로 동작을 특화해서

<details>
<summary>정답·해설 보기</summary>

- 정답: B) Haiku 같은 더 빠르고 저렴한 model로 task를 라우팅해서
- 해설: 문서의 benefit 목록에서 'Control costs'는 'routing tasks to faster, cheaper models like Haiku'와 묶여 있다. A는 Enforce constraints, C는 Reuse configurations, D는 Specialize behavior에 해당한다. 각 이점과 수단을 정확히 짝지을 수 있어야 한다.
- 문서 근거: Subagents help you: "Control costs by routing tasks to faster, cheaper models like Haiku"

</details>

---

### Q4. [함정·intermediate] Built-in subagents: Explore / Plan / General-purpose / Other

한 엔지니어가 '모든 built-in subagent는 CLAUDE.md와 부모 세션의 git status를 로드한다'고 믿고 있다. 이 믿음의 무엇이 틀렸는가?

- (A) 맞다. 모든 built-in과 custom subagent는 일관성을 위해 CLAUDE.md와 git status를 항상 로드한다
- (B) Explore와 Plan은 research를 빠르고 저렴하게 유지하려고 CLAUDE.md와 git status를 건너뛴다
- (C) General-purpose만 CLAUDE.md와 git status를 로드하고 나머지 built-in은 둘 다 건너뛴다
- (D) built-in subagent는 토큰 절약을 위해 CLAUDE.md를 절대 로드하지 않고 custom subagent만 로드한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) Explore와 Plan은 research를 빠르고 저렴하게 유지하려고 CLAUDE.md와 git status를 건너뛴다
- 해설: 문서는 Explore와 Plan만 CLAUDE.md와 git status를 건너뛰고, '그 외 모든 built-in 및 custom subagent는 둘 다 로드한다'고 명시한다. 따라서 '모두 로드한다'(A)는 틀렸고, 예외는 정확히 Explore/Plan 둘뿐이다. 이를 바꿀 frontmatter 필드나 per-agent 설정도 없다.
- 문서 근거: Built-in subagents: "Explore and Plan skip your CLAUDE.md files and the parent session's git status to keep research fast and inexpensive. Every other built-in and custom subagent loads both."

</details>

---

### Q5. [개념·intermediate] Built-in subagents: Explore / Plan / General-purpose / Other

built-in subagent에 대한 다음 설명 중 문서와 일치하는 것은?

- (A) Explore는 Sonnet으로 돌며 Write/Edit를 포함한 모든 tool을 가진다
- (B) General-purpose는 Haiku로 돌며 read-only tool만 가진다
- (C) Plan은 main conversation의 model을 상속하고 read-only tool만 가진다
- (D) claude-code-guide는 Opus로 돌며 status line 설정에 쓰인다

<details>
<summary>정답·해설 보기</summary>

- 정답: C) Plan은 main conversation의 model을 상속하고 read-only tool만 가진다
- 해설: Plan은 Model이 'Inherits from main conversation'이고 Tools는 read-only(Write/Edit 거부)다. Explore는 Haiku + read-only(A 틀림), General-purpose는 inherit + All tools(B 틀림), claude-code-guide는 Haiku이고 Claude Code 기능 질문에 쓰이며 status line은 statusline-setup(Sonnet)이 담당한다(D 틀림).
- 문서 근거: Built-in subagents Plan tab: "Model: Inherits from main conversation / Tools: Read-only tools (denied access to Write and Edit tools)"; Other tab table: statusline-setup=Sonnet, claude-code-guide=Haiku
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*

</details>

---

### Q6. [함정·advanced] Built-in subagent 제어 (permissions.deny, Agent tool deny, env var)

어떤 엔지니어가 'non-interactive(headless) 모드에서 built-in subagent를 모두 없애려면 permissions.deny에 각 agent를 하나씩 추가하면 된다'고 한다. 문서 기준으로 더 정확한 방법은?

- (A) 맞다. permissions.deny에 모든 built-in agent를 나열하는 것이 유일한 방법이다
- (B) non-interactive 모드와 Agent SDK에서는 CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS=1을 설정해 모든 built-in type을 제거하고 자신의 것만 제공한다
- (C) built-in subagent는 interactive 세션에서만 등록되므로 headless에서는 자동으로 사라진다
- (D) CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1을 설정하면 모든 built-in이 비활성화된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) non-interactive 모드와 Agent SDK에서는 CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS=1을 설정해 모든 built-in type을 제거한다
- 해설: 특정 built-in 하나만 막으려면 permissions.deny에 Agent(type)를 추가하고, 어떤 subagent로도 위임하지 못하게 하려면 Agent tool 자체를 deny한다. 하지만 non-interactive/Agent SDK에서 모든 built-in type을 제거하려는 경우 전용 환경변수 CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS=1을 쓴다. D의 변수는 background task 비활성화용으로 무관하다.
- 문서 근거: Built-in subagents: "In non-interactive mode and the Agent SDK, set CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS=1 to remove all built-in types and supply only your own."
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*

</details>

---

### Q7. [메커니즘·intermediate] Write subagent files (frontmatter + body, 로드 시점)

subagent file은 어떤 형식으로 구성되며, frontmatter와 Markdown body가 각각 무엇이 되는지, 그리고 disk에서 직접 편집했을 때 언제 적용되는지 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: subagent는 YAML frontmatter + Markdown body로 된 Markdown 파일이다. frontmatter는 subagent의 metadata/configuration(name, description, tools, model 등)을 정의하고, body는 subagent의 동작을 안내하는 system prompt가 된다. subagent는 session 시작 시 로드되므로, disk에서 직접 파일을 추가/편집했다면 session을 재시작해야 반영된다. 다만 /agents 인터페이스로 만든 subagent는 재시작 없이 즉시 적용된다.
- 해설: 운영 메커니즘 핵심: frontmatter=config, body=system prompt. 그리고 '언제 로드되는가'가 중요하다. disk 편집은 session 재시작 필요, /agents UI 생성은 즉시 반영. 이 차이를 모르면 '파일을 고쳤는데 왜 안 바뀌지?' 같은 혼란이 생긴다.
- 문서 근거: Write subagent files: "Subagent files use YAML frontmatter ... followed by the system prompt in Markdown"; Note: "Subagents are loaded at session start. If you add or edit a subagent file directly on disk, restart your session ... Subagents created through the /agents interface take effect immediately without a restart."

</details>

---

### Q8. [함정·advanced] Write subagent files (system prompt 구성)

어떤 엔지니어가 'subagent는 자신의 frontmatter body system prompt에 더해, main의 전체 Claude Code system prompt도 함께 받는다'고 가정한다. 무엇이 틀렸나?

- (A) 맞다. subagent는 자신의 prompt와 전체 Claude Code system prompt를 모두 받는다
- (B) subagent는 자신의 system prompt(+working directory 같은 기본 환경 정보)만 받고, 전체 Claude Code system prompt는 받지 않는다
- (C) subagent는 전체 Claude Code system prompt만 받고 자신의 body는 무시된다
- (D) subagent는 자신의 body 대신, main이 쓰던 CLAUDE.md 내용을 system prompt로 받는다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) subagent는 자신의 system prompt(+기본 환경 정보)만 받고, 전체 Claude Code system prompt는 받지 않는다
- 해설: 문서는 'Subagents receive only this system prompt (plus basic environment details like working directory), not the full Claude Code system prompt'라고 명확히 한다. --agent로 main session으로 띄울 때도 subagent의 system prompt가 default Claude Code system prompt를 '완전히 대체'한다. 즉 전체 system prompt를 더해 받지 않는다.
- 문서 근거: Write subagent files: "Subagents receive only this system prompt (plus basic environment details like working directory), not the full Claude Code system prompt."

</details>

---

### Q9. [개념·basic] Supported frontmatter fields (필수 필드)

subagent frontmatter에서 '필수(required)'인 필드는 무엇인가?

- (A) name과 tools
- (B) name과 description
- (C) description과 model
- (D) name, description, tools, model 모두

<details>
<summary>정답·해설 보기</summary>

- 정답: B) name과 description
- 해설: frontmatter field 표 머리말은 'Only name and description are required'라고 명시한다. tools를 생략하면 모든 tool을 상속하고, model을 생략하면 inherit가 기본값이므로 두 필드는 선택이다.
- 문서 근거: Supported frontmatter fields: "Only name and description are required."

</details>

---

### Q10. [메커니즘·intermediate] Automatic delegation (description 기반 위임)

Claude가 어떤 task를 특정 custom subagent에게 자동으로 위임할지 결정할 때 무엇을 근거로 삼는가? 그리고 proactive 위임을 유도하려면 어떻게 작성해야 하는지 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: Claude는 (1) 사용자 요청에 담긴 task 설명, (2) subagent 설정의 description 필드, (3) 현재 context를 근거로 자동 위임 여부를 결정한다. 따라서 description은 'Claude가 언제 이 subagent를 써야 하는지'를 명확히 써야 한다. 더 적극적인 위임을 원하면 description에 'use proactively' 같은 문구를 넣는다.
- 해설: 자동 위임의 메커니즘은 description 매칭이다. description이 곧 라우팅 신호다. 'Write a clear description so Claude knows when to use it' + 'use proactively'가 핵심. 이를 모르면 description을 단순 소개문으로 적어 위임이 안 일어난다.
- 문서 근거: Understand automatic delegation: "Claude automatically delegates tasks based on the task description in your request, the description field in subagent configurations, and current context. To encourage proactive delegation, include phrases like 'use proactively' in your subagent's description field."

</details>

---

### Q11. [함정·intermediate] Invoke subagents explicitly (@-mention vs natural language)

한 사용자가 '프롬프트에서 자연어로 subagent 이름을 부르면 그 subagent가 반드시 실행되는 것이 보장된다'고 믿는다. 문서 기준으로 무엇이 틀렸나?

- (A) 맞다. 자연어로 이름을 정확히 부르면 그 subagent 실행이 항상 보장된다
- (B) 자연어로 부르면 Claude가 위임 여부를 '결정'할 뿐 보장되지 않는다. 특정 subagent 실행을 보장하려면 @-mention을 써야 한다
- (C) 자연어와 @-mention은 둘 다 위임을 '제안'할 뿐이고, 실행을 보장하는 것은 --agent뿐이다
- (D) 자연어로 부르면 description 매칭을 건너뛰고 무조건 general-purpose로 위임된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 자연어로 부르면 Claude가 위임 여부를 '결정'할 뿐 보장되지 않는다. @-mention이 한 task에 대해 그 subagent 실행을 보장한다
- 해설: 세 패턴은 강도가 다르다. natural language는 'Claude decides whether to delegate'(보통 위임하지만 보장 아님), @-mention은 'guarantees the subagent runs for one task', --agent/agent setting은 세션 전체에 적용. 보장이 필요하면 @-mention이다. 단, @-mention도 '어떤 subagent를 부를지'만 통제하고 task prompt는 여전히 Claude가 작성한다.
- 문서 근거: Invoke subagents explicitly: "Natural language: name the subagent in your prompt; Claude decides whether to delegate / @-mention: guarantees the subagent runs for one task"

</details>

---

### Q12. [메커니즘·advanced] Invoke subagents explicitly (--agent로 세션 전체 실행)

claude --agent <name>로 세션을 띄우면 main thread에 무슨 일이 일어나며, 이때 system prompt와 CLAUDE.md는 각각 어떻게 처리되는지 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: --agent <name>로 띄우면 main thread 자체가 그 subagent의 system prompt, tool 제한, model을 떠안는다. subagent의 system prompt는 default Claude Code system prompt를 (--system-prompt처럼) 완전히 대체한다. 반면 CLAUDE.md 파일과 project memory는 여전히 정상적인 message flow를 통해 로드된다. agent 이름은 시작 헤더에 @<name>으로 표시되고, 세션을 resume해도 선택이 유지된다.
- 해설: 이것이 explicit invocation의 가장 강한 형태(session-wide)다. 핵심은 'system prompt는 완전 대체, CLAUDE.md/memory는 그대로 로드'라는 분리. .claude/settings.json의 agent 설정으로 프로젝트 기본값을 줄 수 있고 CLI 플래그가 설정을 덮어쓴다.
- 문서 근거: Invoke subagents explicitly: "the main thread itself takes on that subagent's system prompt, tool restrictions, and model ... The subagent's system prompt replaces the default Claude Code system prompt entirely ... CLAUDE.md files and project memory still load through the normal message flow."

</details>

---

### Q13. [개념·intermediate] tools vs disallowedTools (allowlist/denylist, 적용 순서)

한 subagent 정의에 tools와 disallowedTools가 둘 다 설정되어 있고, 어떤 tool이 두 목록에 모두 들어 있다. 문서에 따르면 결과는?

- (A) tools가 우선이므로 그 tool은 허용된다
- (B) disallowedTools가 먼저 적용된 뒤 남은 pool에 tools가 적용되며, 둘 다 있는 tool은 제거된다
- (C) 오류가 발생해 subagent가 로드되지 않는다
- (D) 두 목록이 충돌하면 모든 tool이 거부된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) disallowedTools가 먼저 적용된 뒤 남은 pool에 tools가 적용되며, 둘 다 있는 tool은 제거된다
- 해설: 문서는 'If both are set, disallowedTools is applied first, then tools is resolved against the remaining pool. A tool listed in both is removed'라고 명시한다. 즉 denylist가 먼저 빼내고, 그 다음 allowlist가 남은 것 중에서 고른다.
- 문서 근거: Available tools: "If both are set, disallowedTools is applied first, then tools is resolved against the remaining pool. A tool listed in both is removed."

</details>

---

### Q14. [함정·intermediate] Available tools (tools 생략 시 inherit, UI 의존 tool 제외)

어떤 엔지니어가 'tools 필드에 AskUserQuestion을 넣으면 subagent가 사용자에게 질문할 수 있다'고 생각한다. 문서 기준으로 무엇이 틀렸나?

- (A) 맞다. tools 필드에 명시하기만 하면 AskUserQuestion을 포함해 어떤 tool이든 subagent가 쓸 수 있다
- (B) AskUserQuestion 등 일부 tool은 main conversation의 UI/세션 상태에 의존하므로, tools에 나열해도 subagent에서 사용할 수 없다
- (C) AskUserQuestion은 frontmatter의 permissionMode를 plan으로 설정해야만 subagent에서 쓸 수 있다
- (D) subagent는 internal tool을 inherit하지 않으므로 AskUserQuestion을 tools에 직접 나열해야 쓸 수 있다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) AskUserQuestion 등 일부 tool은 main conversation의 UI/세션 상태에 의존하므로, tools에 나열해도 subagent에서 사용할 수 없다
- 해설: AskUserQuestion, EnterPlanMode, ExitPlanMode(permissionMode가 plan이 아니면), ScheduleWakeup, WaitForMcpServers는 UI/세션 상태에 의존해 tools에 적어도 subagent에서 쓸 수 없다. 또 subagent는 기본적으로 main의 internal tool과 MCP tool을 inherit하므로 D도 틀리다.
- 문서 근거: Available tools: "The following tools depend on the main conversation's UI or session state and are not available to subagents, even when listed in the tools field: AskUserQuestion, EnterPlanMode, ExitPlanMode, unless ... plan; ScheduleWakeup; WaitForMcpServers"

</details>

---

### Q15. [시나리오·advanced] Permission modes (부모 모드 우선)

main conversation이 bypassPermissions 모드로 돌고 있다. 당신이 spawn한 subagent의 frontmatter에는 permissionMode: default가 적혀 있다. 이 subagent의 permission 동작은 어떻게 되는가? 그리고 부모가 auto mode였다면 무엇이 달라지는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: 부모가 bypassPermissions(또는 acceptEdits)이면 그 모드가 우선하며 subagent의 frontmatter permissionMode로 덮어쓸 수 없다. 따라서 default를 적었어도 subagent는 bypassPermissions로 동작한다. 만약 부모가 auto mode였다면, subagent는 auto mode를 상속하고 frontmatter의 permissionMode는 무시되며, classifier가 부모 세션과 동일한 block/allow 규칙으로 subagent의 tool call을 평가한다.
- 해설: permissionMode의 핵심 함정: subagent는 보통 부모의 permission context를 상속하고 모드를 override할 수 있지만, 부모가 bypassPermissions나 acceptEdits이면 그게 우선해서 override가 불가능하다. auto mode도 상속되며 frontmatter가 무시된다. 즉 '내 subagent에 default를 적었으니 안전하다'는 잘못된 가정이다.
- 문서 근거: Permission modes: "If the parent uses bypassPermissions or acceptEdits, this takes precedence and cannot be overridden. If the parent uses auto mode, the subagent inherits auto mode and any permissionMode in its frontmatter is ignored..."

</details>

---

### Q16. [메커니즘·intermediate] Preload skills into subagents (skills 필드)

frontmatter의 skills 필드는 무엇을 언제 subagent에 넣는가? 그리고 이 필드가 'subagent가 접근할 수 있는 skill 집합'을 제한하지 않는다는 점을 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: skills 필드에 나열한 각 skill의 '전체 내용(description만이 아님)'이 subagent의 context에 startup 시점에 주입(preload)된다. 이는 어떤 skill을 미리 로드할지를 정할 뿐, subagent가 접근할 수 있는 skill을 제한하지 않는다. skills에 없어도 subagent는 실행 중 Skill tool로 project/user/plugin skill을 발견·호출할 수 있다. skill 호출을 아예 막으려면 tools에서 Skill을 빼거나 disallowedTools에 넣어야 한다.
- 해설: preload의 메커니즘 핵심: '무엇이 언제 로드되는가' = startup에 전체 skill 내용 주입. 그리고 preload ≠ 접근 제한. 이 둘을 혼동하면 'skills에 안 넣었으니 못 쓰겠지'라고 오해한다. disable-model-invocation: true인 skill은 preload할 수 없다는 제약도 있다.
- 문서 근거: Preload skills into subagents: "The full content of each listed skill is injected into the subagent's context at startup. This field controls which skills are preloaded, not which skills the subagent can access: without it, the subagent can still discover and invoke project, user, and plugin skills through the Skill tool ..."

</details>

---

### Q17. [개념·intermediate] Enable persistent memory (memory: user/project/local)

subagent의 memory: project 스코프에 대해 문서와 일치하는 설명은?

- (A) ~/.claude/agent-memory/<name>/에 저장되며 모든 프로젝트에서 공유된다
- (B) .claude/agent-memory/<name>/에 저장되며 version control로 공유 가능하다
- (C) .claude/agent-memory-local/<name>/에 저장되며 version control에 체크인하면 안 된다
- (D) memory를 켜도 Read/Write/Edit tool은 자동으로 활성화되지 않는다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) .claude/agent-memory/<name>/에 저장되며 version control로 공유 가능하다
- 해설: project 스코프는 .claude/agent-memory/<name-of-agent>/이며 'project-specific but shareable via version control'이다. user는 ~/.claude/agent-memory/(A), local은 .claude/agent-memory-local/(C, 체크인 금지)이다. memory를 켜면 Read/Write/Edit tool이 자동 활성화되므로 D도 틀리다. 문서는 project를 권장 기본 스코프로 제시한다.
- 문서 근거: Enable persistent memory scope table: project = ".claude/agent-memory/<name-of-agent>/" ... "Read, Write, and Edit tools are automatically enabled so the subagent can manage its memory files."

</details>

---

### Q18. [시나리오·intermediate] Common patterns: isolate high-volume operations

테스트 스위트 실행이 수천 줄의 로그를 뱉어서 main 대화를 가득 채운다. 문서가 권장하는 대처와, 그렇게 했을 때 main으로 무엇이 돌아오는지 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: 테스트 실행 같은 high-volume 작업은 subagent에게 위임한다(예: '서브에이전트로 테스트 스위트를 돌리고 실패한 테스트와 에러 메시지만 보고해줘'). 그러면 verbose한 전체 출력은 subagent의 context에만 남고, main 대화에는 관련 summary(여기서는 실패 테스트와 그 에러 메시지)만 돌아온다.
- 해설: 이는 subagent의 가장 효과적인 용례로 문서가 직접 제시한다. 핵심 메커니즘은 q01과 동일: 'verbose output은 subagent context에, relevant summary만 main으로'. 무엇을 보고받을지(실패 테스트만)를 위임 프롬프트에 명시하는 것이 포인트다.
- 문서 근거: Isolate high-volume operations: "the verbose output stays in the subagent's context while only the relevant summary returns to your main conversation. ... 'Use a subagent to run the test suite and report only the failing tests with their error messages'"
> 🔁 *Q1과 거의 같은 개념 — 시간이 없으면 하나만 푼다.*

</details>

---

### Q19. [함정·advanced] Common patterns: parallel research / chain (results return)

한 엔지니어가 '병렬로 많은 subagent를 돌려도 각자의 별도 context window를 쓰니 main context는 절대 늘어나지 않는다'고 단언한다. 문서 기준으로 무엇이 틀렸나?

- (A) 맞다. 별도 context window를 쓰므로 subagent가 몇 개든 main context는 전혀 늘지 않는다
- (B) subagent가 완료되면 그 results가 main 대화로 반환되므로, 각자 상세 결과를 반환하는 subagent를 많이 돌리면 상당한 context를 소비할 수 있다
- (C) 병렬 subagent의 결과는 main으로 반환되기 전에 자동으로 summary 한 줄로 압축되어 context를 거의 안 쓴다
- (D) subagent 결과는 main이 아니라 부모 세션의 transcript 파일에만 기록되어 main context에는 닿지 않는다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) subagent가 완료되면 results가 main으로 반환되므로, 각자 상세 결과를 반환하는 subagent를 많이 돌리면 상당한 context를 소비할 수 있다
- 해설: 중간 작업은 격리되지만, '완료 시 results는 main으로 돌아온다'. 따라서 상세 결과를 반환하는 subagent를 다수 돌리면 main context가 의미 있게 소모된다(문서의 Warning). 지속적 병렬성이나 context window 초과가 필요하면 agent teams로 각 worker에 독립 context를 준다.
- 문서 근거: Run parallel research Warning: "When subagents complete, their results return to your main conversation. Running many subagents that each return detailed results can consume significant context."

</details>

---

### Q20. [메커니즘·intermediate] Chain subagents

여러 subagent를 chain(순차 연결)으로 쓸 때, 각 단계 사이에 context가 어떻게 흐르는지 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: 각 subagent는 자기 task를 완료하고 결과를 Claude에게 반환한다. 그러면 Claude가 그 결과 중 관련 context를 다음 subagent에게 전달한다. 즉 subagent들끼리 직접 연결되는 게 아니라, Claude(main)가 중간에서 결과를 받아 다음 단계로 relevant context를 넘기는 방식이다.
- 해설: chaining의 메커니즘 포인트: 흐름이 'subagent → Claude → 다음 subagent'라는 것. subagent A가 B에게 직접 말하지 않는다. 예: code-reviewer로 성능 문제를 찾고, optimizer로 고친다 — 사이에 Claude가 결과를 받아 넘긴다.
- 문서 근거: Chain subagents: "Each subagent completes its task and returns results to Claude, which then passes relevant context to the next subagent."

</details>

---

### Q21. [개념·intermediate] Choose between subagents and main conversation (/btw, Skills)

문서에 따르면 다음 중 'main conversation'을 쓰는 것이 권장되는 상황은?

- (A) 필요 없는 verbose 출력을 만들어내는 작업일 때
- (B) 특정 tool 제한이나 permission을 강제하고 싶을 때
- (C) planning → implementation → testing처럼 여러 단계가 많은 context를 공유할 때
- (D) self-contained하고 summary만 반환하면 되는 작업일 때

<details>
<summary>정답·해설 보기</summary>

- 정답: C) planning → implementation → testing처럼 여러 단계가 많은 context를 공유할 때
- 해설: main conversation은 잦은 왕복/반복 정제가 필요하거나, 여러 phase가 큰 context를 공유하거나, 빠르고 targeted한 변경이거나, latency가 중요할 때 권장된다. A·B·D는 모두 subagent를 쓰는 상황이다. 참고로 이미 대화에 있는 것에 대한 단발 질문은 /btw, main context에서 도는 재사용 워크플로는 Skills를 고려한다.
- 문서 근거: Choose between subagents and main conversation: "Use the main conversation when: ... Multiple phases share significant context (planning → implementation → testing)"

</details>

---

### Q22. [개념·advanced] Spawn nested subagents (depth 제한)

nested subagent(중첩 서브에이전트)에 대해 문서와 일치하는 설명은?

- (A) subagent는 절대 다른 subagent를 spawn할 수 없다
- (B) depth는 main 아래 subagent 레벨 수로 세며, depth 5의 subagent는 Agent tool을 받지 못해 더 spawn할 수 없다
- (C) 중첩된 subagent들의 모든 중간 출력은 main 대화로 직접 반환된다
- (D) depth 제한은 설정 파일로 자유롭게 조정할 수 있다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) depth는 main 아래 subagent 레벨 수로 세며, depth 5의 subagent는 Agent tool을 받지 못해 더 spawn할 수 없다
- 해설: v2.1.172부터 subagent가 자기 subagent를 spawn할 수 있다(A 틀림). depth는 main 아래 레벨 수로 세고 foreground/background와 무관하며, depth 5에서는 Agent tool이 없어 더 못 spawn한다. 한계는 고정이라 조정 불가(D 틀림). 그리고 top-level subagent의 summary만 main으로 돌아오므로 중간 출력은 main에 닿지 않는다(C 틀림).
- 문서 근거: Spawn nested subagents: "A subagent at depth five does not receive the Agent tool and cannot spawn further. The limit is fixed and not configurable." / "Only the top-level subagent's summary returns to you."
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*

</details>

---

### Q23. [메커니즘·advanced] Manage subagent context: What loads at startup

non-fork subagent가 시작할 때 그 initial context에 포함되는 것들을 나열하고, 무엇이 포함되지 않는지(대화 history 등) 함께 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: non-fork subagent는 fresh·isolated context window에서 시작하므로 사용자의 대화 history, 이미 호출한 skill, Claude가 이미 읽은 파일을 보지 못한다. initial context에는 (1) System prompt(자기 prompt + Claude Code가 덧붙이는 환경 정보, 전체 Claude Code system prompt는 아님), (2) Task message(Claude가 작성한 위임 프롬프트), (3) CLAUDE.md와 memory(메모리 계층 전체; 단 Explore/Plan은 생략), (4) Git status(부모 세션 시작 시점 스냅샷; Git repo가 아니거나 includeGitInstructions가 false면 없음; Explore/Plan은 무조건 생략), (5) Preloaded skills(skills 필드에 나열된 skill의 전체 내용)가 들어간다.
- 해설: 이 섹션이 '무엇이 context를 채우는가'의 정답지다. 핵심은 fresh context라 history/이미 읽은 파일/이미 부른 skill을 못 본다는 점과, 5가지 구성요소. Explore/Plan만 CLAUDE.md와 git status를 건너뛴다는 예외도 함께 기억해야 한다. fork는 예외로 부모 대화를 상속한다.
- 문서 근거: What loads at startup: "It does not see your conversation history, the skills you've already invoked, or the files Claude has already read." + 목록: System prompt / Task message / CLAUDE.md and memory / Git status / Preloaded skills

</details>

---

### Q24. [시나리오·advanced] What loads at startup (CLAUDE.md 규칙 전달)

당신의 CLAUDE.md에 'vendor/ 디렉터리는 무시하라'는 규칙이 있다. Explore subagent에게 코드베이스 탐색을 위임하려 한다. 이 규칙이 Explore에 적용되도록 하려면 어떻게 해야 하는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: Explore(및 Plan)는 CLAUDE.md를 로드하지 않으므로 그 규칙이 자동으로 Explore에 전달되지 않는다. 보통은 main conversation이 full CLAUDE.md context로 Explore의 결과를 읽기 때문에 대부분의 규칙이 subagent 자체에 닿을 필요는 없다. 하지만 'vendor/ 무시'처럼 규칙이 반드시 subagent에 닿아야 한다면, 위임할 때 Claude에게 주는 프롬프트에 그 규칙을 다시 명시(restate)해야 한다.
- 해설: 이 시나리오는 'Explore/Plan은 CLAUDE.md를 건너뛴다'는 메커니즘의 실무적 함의다. 규칙을 자동 상속한다고 가정하면 Explore가 vendor/를 뒤진다. 문서는 정확히 이 예('ignore the vendor/ directory')를 들어 위임 프롬프트에 restate하라고 안내한다.
- 문서 근거: What loads at startup: "The main conversation reads Explore and Plan results with full CLAUDE.md context, so most rules don't need to reach the subagent itself. If a rule must, such as 'ignore the vendor/ directory,' restate it in the prompt you give Claude when delegating."

</details>

---

### Q25. [함정·intermediate] Resume subagents (fresh instance vs resume)

어떤 사용자가 '같은 subagent를 다시 호출하면 이전 작업 history를 그대로 이어받는다'고 생각한다. 또 'Explore도 resume할 수 있다'고 믿는다. 무엇이 틀렸나?

- (A) 둘 다 맞다. 같은 subagent 재호출은 이전 history를 잇고 Explore도 resume된다
- (B) 각 subagent invocation은 fresh context의 새 instance를 만든다. 이어가려면 Claude에게 resume을 요청해야 하며, Explore/Plan은 one-shot이라 agent ID가 없어 resume할 수 없다
- (C) 같은 이름의 subagent는 이전 history를 자동으로 잇지만, Explore만 one-shot이라 resume할 수 없다
- (D) resume은 main 대화가 compaction되면 subagent transcript도 함께 지워져 이어갈 수 없게 된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 각 invocation은 fresh context의 새 instance다. 이어가려면 resume을 요청해야 하고, Explore/Plan은 one-shot이라 agent ID가 없어 resume 불가
- 해설: 기본적으로 매 호출은 fresh context의 새 instance다. 이전 작업을 이어가려면 명시적으로 resume을 요청해야 하고, resume된 subagent는 full history(이전 tool call·결과·추론)를 유지한다. 단 built-in Explore/Plan은 one-shot이라 agent ID를 반환하지 않아 resume 불가 — general-purpose나 custom을 써야 한다. 또 main 대화 compaction은 별도 파일에 저장된 subagent transcript에 영향을 주지 않는다(D 틀림).
- 문서 근거: Resume subagents: "Each subagent invocation creates a new instance with fresh context. ... The built-in Explore and Plan agents are one-shot and return no agent ID, so they can't be resumed; use general-purpose or a custom subagent when you need to continue the work."

</details>

---

### Q26. [메커니즘·advanced] Fork the current conversation (전체 대화 상속, prompt cache 공유)

fork는 일반 named subagent와 'input isolation' 측면에서 어떻게 다른가? fork가 무엇을 상속하고, 무엇은 여전히 main과 격리되며, 비용 측면에서 왜 더 저렴한지 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: fork는 fresh로 시작하지 않고 지금까지의 전체 대화(system prompt, tools, model, message history)를 상속하는 subagent다. 즉 subagent가 보통 제공하는 input isolation을 포기해서, 상황을 다시 설명하지 않고 곁가지 작업을 넘길 수 있다. 다만 fork 자신의 tool call은 여전히 main 대화 밖에 머물고 최종 결과만 돌아오므로 main context window는 깨끗하게 유지된다. 또 fork의 system prompt와 tool 정의가 부모와 동일해서 첫 요청이 부모의 prompt cache를 재사용하므로, fresh subagent를 새로 띄우는 것보다 저렴하다.
- 해설: fork의 핵심은 'input isolation은 버리지만 output isolation은 유지'한다는 비대칭이다. 전체 대화 상속 → 배경 설명 불필요, 그러나 중간 tool call은 격리, 최종 결과만 반환. 그리고 부모와 system prompt/tool이 동일해 prompt cache를 공유 → 비용 절감. fork는 또 다른 fork를 spawn할 수 없다는 제약도 있다.
- 문서 근거: Fork the current conversation: "A fork is a subagent that inherits the entire conversation so far instead of starting fresh. This drops the input isolation ... The fork's own tool calls still stay out of your conversation and only its final result comes back ..."; How forks differ: "its first request reuses the parent's prompt cache. This makes forking cheaper..."

</details>

---

### Q27. [개념·intermediate] Foreground vs background subagents

background subagent의 동작에 대해 문서와 일치하는 설명은?

- (A) background subagent는 permission 프롬프트를 사용자에게 그대로 전달한다
- (B) background subagent는 이미 세션에 부여된 권한으로 돌며, 프롬프트가 떠야 할 tool call은 auto-deny한다
- (C) background subagent는 main 대화를 완료될 때까지 block한다
- (D) background subagent가 권한 부족으로 실패하면 복구할 방법이 전혀 없다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) background subagent는 이미 세션에 부여된 권한으로 돌며, 프롬프트가 떠야 할 tool call은 auto-deny한다
- 해설: foreground subagent는 main을 block하고 permission 프롬프트를 사용자에게 전달한다(A·C는 foreground 설명). background subagent는 동시 실행되며 '이미 부여된 권한으로 돌고, 프롬프트가 떴을 tool call은 auto-deny'한다. 권한 부족으로 실패하면 같은 task로 foreground subagent를 새로 띄워 interactive 프롬프트로 재시도할 수 있으므로 D도 틀리다.
- 문서 근거: Run subagents in foreground or background: "Background subagents run concurrently ... They run with the permissions already granted in the session and auto-deny any tool call that would otherwise prompt."

</details>

---

### Q28. [개념·advanced] Subagent scope/위치 우선순위

같은 name을 가진 subagent가 여러 위치에 정의되어 있을 때, 문서의 우선순위(높음→낮음)에서 가장 높은 우선순위를 갖는 것은?

- (A) ~/.claude/agents/ (user)
- (B) .claude/agents/ (project)
- (C) Managed settings (organization-wide)
- (D) Plugin의 agents/ 디렉터리

<details>
<summary>정답·해설 보기</summary>

- 정답: C) Managed settings (organization-wide)
- 해설: 우선순위 표는 1(highest)=Managed settings, 2=--agents CLI flag, 3=.claude/agents/(project), 4=~/.claude/agents/(user), 5(lowest)=Plugin agents/이다. 같은 name이 충돌하면 더 높은 우선순위 위치가 이긴다. 따라서 managed가 가장 높다.
- 문서 근거: Choose the subagent scope table: "Managed settings | Organization-wide | 1 (highest)" ... "Plugin's agents/ directory | ... | 5 (lowest)"

</details>

---

### Q29. [함정·advanced] Scope MCP servers / plugin subagent 제약

한 팀이 plugin으로 배포하는 subagent에 hooks, mcpServers, permissionMode를 frontmatter에 넣었다. 사용자가 이 plugin을 설치하면 어떻게 되는가?

- (A) 세 필드 모두 정상 적용된다
- (B) 보안상 plugin subagent는 hooks, mcpServers, permissionMode 필드를 지원하지 않아 로드 시 무시된다. 필요하면 agent 파일을 .claude/agents/ 또는 ~/.claude/agents/로 복사해야 한다
- (C) plugin subagent는 frontmatter 자체가 무시되고 body만 로드된다
- (D) 이 세 필드는 plugin에서만 동작하고 일반 project/user subagent에서는 무시된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 보안상 plugin subagent는 hooks, mcpServers, permissionMode를 지원하지 않아 무시되며, 필요하면 파일을 .claude/agents/나 ~/.claude/agents/로 복사해야 한다
- 해설: 문서는 보안상의 이유로 plugin subagent가 hooks/mcpServers/permissionMode frontmatter 필드를 지원하지 않으며 plugin에서 로드될 때 무시된다고 명시한다. 이 필드들이 필요하면 agent 파일을 project나 user 스코프로 복사해야 한다. 일반 project/user subagent에서는 이 필드들이 정상 동작하므로 D는 정반대다.
- 문서 근거: Choose the subagent scope Note: "For security reasons, plugin subagents do not support the hooks, mcpServers, or permissionMode frontmatter fields. These fields are ignored when loading agents from a plugin. If you need them, copy the agent file into .claude/agents/ or ~/.claude/agents/."

</details>

---

### Q30. [개념·intermediate] Choose a model (해석 우선순위)

subagent의 model을 결정할 때 Claude Code가 적용하는 우선순위(가장 먼저 적용되는 것)는?

- (A) subagent 정의의 model frontmatter가 항상 최우선이다
- (B) CLAUDE_CODE_SUBAGENT_MODEL 환경변수가 설정되어 있으면 그것이 최우선이다
- (C) main conversation의 model이 항상 최우선이다
- (D) per-invocation model 파라미터가 환경변수보다 우선이다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) CLAUDE_CODE_SUBAGENT_MODEL 환경변수가 설정되어 있으면 그것이 최우선이다
- 해설: 해석 순서는 1) CLAUDE_CODE_SUBAGENT_MODEL 환경변수, 2) per-invocation model 파라미터, 3) subagent 정의의 model frontmatter, 4) main conversation의 model이다. 따라서 환경변수가 최우선이고, model을 생략하면 기본값은 inherit다.
- 문서 근거: Choose a model: "Claude Code resolves the subagent's model in this order: 1. The CLAUDE_CODE_SUBAGENT_MODEL environment variable, if set 2. The per-invocation model parameter 3. The subagent definition's model frontmatter 4. The main conversation's model"
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*

</details>

---

### Q31. [개념·advanced] Restrict which subagents can be spawned (Agent(agent_type))

claude --agent로 main thread로 도는 coordinator의 tools에 'Agent(worker, researcher)'가 있다. 이 표기의 의미로 옳은 것은?

- (A) worker와 researcher를 제외한 모든 subagent를 spawn할 수 있다 (denylist)
- (B) worker와 researcher만 spawn할 수 있는 allowlist이며, 다른 type을 spawn하려 하면 요청이 실패한다
- (C) worker가 researcher를 spawn하도록 강제한다
- (D) subagent 정의 안에서도 괄호 안 type 목록이 그대로 적용된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) worker와 researcher만 spawn할 수 있는 allowlist이며, 다른 type을 spawn하려 하면 실패한다
- 해설: Agent(agent_type)는 allowlist다. 여기서는 worker와 researcher만 spawn 가능하고, 다른 type을 시도하면 실패하며 agent는 허용된 type만 프롬프트에서 본다. 특정 agent만 막고 나머지는 허용하려면 permissions.deny를 쓴다. 그리고 이 괄호 allowlist 문법은 claude --agent main thread에만 적용되고, subagent 정의 안에서는 괄호 안 목록이 무시된다(D 틀림).
- 문서 근거: Restrict which subagents can be spawned: "This is an allowlist: only the worker and researcher subagents can be spawned. ... In a subagent definition, listing Agent in tools lets that subagent spawn nested subagents, but any type list inside the parentheses is ignored."

</details>

---

### Q32. [함정·intermediate] Define hooks for subagents (Stop → SubagentStop)

어떤 엔지니어가 'subagent frontmatter에 Stop hook을 정의하면 main 세션이 멈출 때 실행된다'고 생각한다. 무엇이 틀렸나?

- (A) 맞다. frontmatter의 Stop hook은 main 세션 종료 시 실행된다
- (B) agent가 subagent로 호출되면 frontmatter의 Stop hook은 runtime에 SubagentStop 이벤트로 변환되어, 그 subagent가 끝날 때 실행된다
- (C) frontmatter에는 Stop hook을 정의할 수 없다
- (D) Stop hook은 PreToolUse로 변환되어 tool 사용 전에 실행된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) agent가 subagent로 호출되면 frontmatter의 Stop hook은 runtime에 SubagentStop으로 변환되어 그 subagent가 끝날 때 실행된다
- 해설: frontmatter hook은 그 subagent가 active일 때만 돌고 끝나면 정리된다. 특히 agent가 subagent로 호출될 때 frontmatter의 Stop hook은 자동으로 SubagentStop 이벤트로 변환된다(main 세션 종료가 아니라 그 subagent 종료 시점). main 세션에서 subagent 시작/종료에 반응하려면 settings.json의 SubagentStart/SubagentStop을 쓴다.
- 문서 근거: Define hooks for subagents: "When the agent is invoked as a subagent, Stop hooks in frontmatter are automatically converted to SubagentStop events."

</details>

---

### Q33. [시나리오·intermediate] Conditional rules with hooks (PreToolUse 검증)

tools: Bash만 허용한 db-reader subagent가 있는데, Bash로 SELECT만 허용하고 INSERT/UPDATE/DELETE는 막고 싶다. tools 필드만으로는 안 되는 이 요구를 문서는 어떻게 해결하라고 하는가? 검증 스크립트가 차단할 때 무엇을 하는지도 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: tools 필드는 'Bash를 쓸 수 있나 없나'까지만 통제하므로 Bash 안의 SELECT vs 쓰기 작업을 구분하지 못한다. 문서는 PreToolUse hook으로 각 Bash 명령이 실행되기 전에 검증하라고 한다. hook은 matcher 'Bash'로 지정한 스크립트를 실행하고, 스크립트는 stdin으로 받은 JSON에서 tool_input.command를 꺼내 INSERT/UPDATE/DELETE 같은 쓰기 작업이 있는지 검사한다. 쓰기가 감지되면 exit code 2로 종료해 그 작업을 block하고, stderr의 에러 메시지를 Claude에게 돌려준다.
- 해설: 이 시나리오는 'tools 필드보다 더 세밀한 통제'가 필요할 때 PreToolUse hook을 쓰는 메커니즘을 검증한다. 핵심: hook은 tool 실행 '전에' 돌고, JSON을 stdin으로 받으며, exit code 2가 block을 의미하고 stderr로 Claude에 피드백한다.
- 문서 근거: Conditional rules with hooks: "use PreToolUse hooks to validate operations before they execute ... The validation script reads this JSON, extracts the Bash command, and exits with code 2 to block write operations"

</details>

---

### Q34. [개념·advanced] Scope MCP servers to a subagent (context 절약)

어떤 MCP server를 main conversation에는 절대 노출하지 않고 그 tool description이 main context를 소비하지 않게 하면서, 특정 subagent에게만 제공하려면 문서는 어떻게 하라고 하는가?

- (A) .mcp.json에 정의하고 모든 subagent가 상속하게 둔다
- (B) subagent frontmatter의 mcpServers에 inline으로 정의하면, subagent만 그 tool을 받고 부모 대화는 받지 않는다
- (C) main conversation에서 그 server를 disallowedTools로 막는다
- (D) MCP server는 항상 main에 먼저 연결되어야 하므로 불가능하다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) subagent frontmatter의 mcpServers에 inline으로 정의하면 subagent만 그 tool을 받고 부모 대화는 받지 않는다
- 해설: 문서는 'MCP server를 main 대화에서 빼고 그 tool description이 거기서 context를 먹지 않게 하려면 .mcp.json이 아니라 subagent frontmatter에 inline으로 정의하라'고 한다. inline server는 subagent 시작 시 연결되고 끝나면 끊긴다. 결과적으로 subagent만 tool을 얻고 부모는 얻지 않는다.
- 문서 근거: Scope MCP servers to a subagent: "To keep an MCP server out of the main conversation entirely and avoid its tool descriptions consuming context there, define it inline here rather than in .mcp.json. The subagent gets the tools; the parent conversation does not."

</details>

---

### Q35. [개념·intermediate] Example subagents (code-reviewer vs debugger의 tool 차이)

문서의 예시에서 code-reviewer와 debugger subagent의 tool 구성 차이를 가장 정확히 설명한 것은?

- (A) code-reviewer는 Edit를 포함하지만 debugger는 read-only다
- (B) code-reviewer는 read-only(Read, Grep, Glob, Bash)로 파일을 수정하지 않고, debugger는 버그를 고쳐야 하므로 Edit를 포함한다
- (C) 둘 다 동일하게 Write를 포함한다
- (D) debugger는 tool을 전혀 갖지 않고 분석만 한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) code-reviewer는 read-only(Read, Grep, Glob, Bash)로 수정하지 않고, debugger는 버그 수정을 위해 Edit를 포함한다
- 해설: code-reviewer 예시는 tools: Read, Grep, Glob, Bash로 Edit/Write 없이 코드를 수정하지 않고 리뷰만 한다. debugger 예시는 tools: Read, Edit, Bash, Grep, Glob으로, 버그 수정에는 코드 변경이 필요하므로 Edit를 포함한다. 이는 'limit tool access' 베스트 프랙티스의 구체적 예다.
- 문서 근거: Example subagents: code-reviewer "tools: Read, Grep, Glob, Bash" ("no Edit or Write"); debugger "this one includes Edit because fixing bugs requires modifying code" / "tools: Read, Edit, Bash, Grep, Glob"

</details>

---

### Q36. [함정·advanced] Auto-compaction / 정의의 model 기본값

어떤 사용자가 'subagent는 자동 compaction을 지원하지 않으며, model을 생략하면 항상 haiku로 돈다'고 말한다. 무엇이 틀렸나?

- (A) 둘 다 맞다
- (B) subagent는 main과 동일한 로직으로 자동 compaction을 지원하며, model을 생략하면 기본값은 inherit(main 대화와 같은 model)다
- (C) subagent는 compaction을 지원하지만 model 생략 시 항상 opus로 돈다
- (D) subagent는 compaction을 지원하지 않지만 model 생략 시 inherit가 맞다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) subagent는 main과 동일한 로직으로 자동 compaction을 지원하며, model 생략 시 기본값은 inherit다
- 해설: subagent는 main conversation과 같은 로직/조건으로 자동 compaction을 지원하고 CLAUDE_AUTOCOMPACT_PCT_OVERRIDE도 적용된다(compaction 미지원이라는 주장은 틀림). 또 model을 생략하면 기본값은 inherit로 main과 같은 model을 쓴다(haiku/opus 고정 아님).
- 문서 근거: Auto-compaction: "Subagents support automatic compaction using the same logic as the main conversation."; Supported frontmatter fields model: "or inherit. Defaults to inherit"
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*

</details>

---

## 난이도/유형 분포

난이도: basic 4개 · intermediate 18개 · advanced 14개 / 유형: 개념(concept-mcq) 14개 · 메커니즘(mechanism) 8개 · 시나리오(scenario) 4개 · 함정(trap) 10개
