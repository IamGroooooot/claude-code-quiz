# 퀴즈 04 — Permissions (권한)

> 출처: https://code.claude.com/docs/en/permissions
> 유형: 개념 MCQ · 메커니즘 서술 · 시나리오 적용 · 오개념 함정
> 문항 수: 34문항 (함정 12문항, 메커니즘 6문항)
> 사용법: 정답·해설은 접혀 있으니, 먼저 풀고 펼쳐서 채점하세요.

## 이 문서에서 반드시 알아야 할 것 (커버리지 맵)

- Permission system (tiered permission table: read-only / Bash / file modification)
- Manage permissions: allow/ask/deny rules and /permissions UI
- Rule precedence: deny → ask → allow, specificity does not change order; ask-vs-allow precedence
- Deny rule behavior: bare tool name removes tool from context vs scoped pattern
- Note: permissions enforced by Claude Code not the model
- Permission modes: default, acceptEdits, plan, auto, dontAsk, bypassPermissions
- bypassPermissions warnings, circuit breaker, disableBypassPermissionsMode / disableAutoMode
- Permission rule syntax: Tool and Tool(specifier)
- Match all uses of a tool (bare name, Bash(*) equivalence, removes from context as deny)
- Use specifiers for fine-grained control
- Match by input parameter Tool(param:value) and its rules
- Wildcard patterns and :* suffix, space-before-* word boundary
- Tool name wildcards (deny/ask globs, allow mcp__server__ anchoring, unanchored skipped)
- Canonical tool names vs transcript labels (TaskStop / Stop Task)
- Bash rules: wildcard positions, word boundaries
- Bash compound commands and separators, saved rules (up to 5)
- Bash process wrappers (timeout/time/nice/nohup/stdbuf/xargs) and environment runners
- Bash read-only commands set
- Bash argument-constraint fragility warning, URL filtering guidance
- PowerShell rules and alias canonicalization
- Read and Edit rules, scope to file tools and Bash file commands
- Read/Edit gitignore pattern types and anchors (//, ~/, /, relative)
- Symlink permission checking (allow both vs deny either)
- WebFetch domain rules and wildcard matching
- MCP permission rules
- Agent (subagents) rules
- Cd rules and /cd allowlist mode
- Extend permissions with hooks (PreToolUse, exit code 2)
- Working directories: --add-dir, /add-dir, additionalDirectories, /cd
- additionalDirectories grant file access not configuration (config loading exceptions)
- How permissions interact with sandboxing (autoAllowBashIfSandboxed)
- Managed settings and managed-only settings (allowManagedPermissionRulesOnly etc.)
- Settings precedence order (managed → CLI → local → project → user)

## 문항

### Q1. [개념·basic] Permission system (tiered permission table)

Permission system 표에 따르면, read-only 도구(File reads, Grep)에 대해 approval(승인)은 어떻게 처리되는가?

- (A) 매번 승인을 요구한다
- (B) approval이 필요 없다 (No)
- (C) 세션이 끝날 때까지 한 번만 승인하면 된다
- (D) 프로젝트 디렉토리별로 영구 승인된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) approval이 필요 없다 (No)
- 해설: Read-only 도구는 파일 읽기, Grep 등으로 표의 'Approval required' 열이 No로 되어 있다. Bash commands는 Yes('Yes, don't ask again' 시 per project directory and command 영구), file modification은 Yes(세션 종료 시까지)로 구분된다.
- 문서 근거: Permission system 표: 'Read-only | File reads, Grep | No | N/A'

</details>

---

### Q2. [개념·basic] Manage permissions: allow/ask/deny

Claude Code의 권한 규칙을 보고 관리하는 명령은 무엇이며, allow/ask/deny 세 종류 규칙의 역할로 옳은 것은?

- (A) /permissions 명령; allow는 도구를 context에서 숨기고, ask는 사용 차단, deny는 확인 프롬프트를 띄운다
- (B) /permissions 명령; allow는 수동 승인 없이 사용 허용, ask는 사용 시 확인 프롬프트, deny는 사용 차단
- (C) /settings 명령; allow는 사용 허용, ask는 확인 프롬프트, deny는 사용 차단
- (D) /permissions 명령; deny는 확인 프롬프트를 띄우고 ask는 완전 차단한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) /permissions 명령; allow는 수동 승인 없이 사용 허용, ask는 사용 시 확인 프롬프트, deny는 사용 차단
- 해설: /permissions UI는 모든 권한 규칙과 그것이 어느 settings.json에서 왔는지 보여준다. Allow는 manual approval 없이 도구 사용 허용, Ask는 도구 사용 시도 시 확인 프롬프트, Deny는 도구 사용을 막는다.
- 문서 근거: Manage permissions: 'You can view and manage Claude Code's tool permissions with /permissions ... Allow rules let Claude Code use the specified tool without manual approval ... Ask rules prompt for confirmation whenever Claude Code tries to use the specified tool ... Deny rules prevent Claude Code from using the specified tool.'

</details>

---

### Q3. [함정·intermediate] Rule precedence: deny → ask → allow, specificity

한 엔지니어가 'deny 규칙 Bash(aws *)이 있어도, 더 구체적인 allow 규칙 Bash(aws s3 ls)가 있으면 그 구체적인 명령은 허용된다. 더 구체적인(narrower) 규칙이 우선하기 때문이다'라고 믿는다. 이 믿음에서 무엇이 틀렸는가?

- (A) 맞는 설명이다. specificity가 높은 규칙이 항상 이긴다
- (B) 틀렸다. 규칙은 deny → ask → allow 순서로 평가되며 specificity는 순서를 바꾸지 않으므로, 넓은 deny가 더 구체적인 allow까지 모두 차단한다
- (C) 틀렸다. 실제로는 allow가 항상 deny보다 우선하므로 그 명령은 허용된다
- (D) 틀렸다. allow와 deny가 동시에 매치되면 항상 ask로 강등되어 프롬프트가 뜬다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀렸다. 규칙은 deny → ask → allow 순서로 평가되며 specificity는 순서를 바꾸지 않으므로, 넓은 deny가 더 구체적인 allow까지 모두 차단한다
- 해설: 규칙은 deny, 그다음 ask, 그다음 allow 순서로 평가되고 그 순서에서 첫 매치가 결과를 정한다. rule specificity는 순서를 바꾸지 않는다. 따라서 Bash(aws *) 같은 넓은 deny는 Bash(aws s3 ls) 같은 더 좁은 allow에 매치되는 호출까지 모두 차단한다. deny 규칙은 allowlist 예외를 담을 수 없다.
- 문서 근거: Manage permissions: 'Rules are evaluated in order: deny, then ask, then allow ... rule specificity does not change the order. A broad deny rule like Bash(aws *) blocks every matching call, including calls that also match a narrower allow rule like Bash(aws s3 ls), so a deny rule cannot carry allowlist exceptions.'

</details>

---

### Q4. [메커니즘·intermediate] Deny rule behavior: bare tool name vs scoped pattern

deny 규칙에서 bare tool name(예: Bash)과 scoped pattern(예: Bash(rm *))은 도구가 Claude에게 보이는 방식에서 어떻게 다르게 동작하는가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: bare tool name 형태의 deny(예: Bash)는 그 도구를 Claude의 context에서 완전히 제거하여 Claude가 그 도구를 아예 보지 못하게 한다. 반면 scoped 규칙(예: Bash(rm *))은 도구는 그대로 사용 가능한 상태로 두고, Claude가 매치되는 호출을 시도할 때만 그 호출을 차단한다.
- 해설: bare name deny는 'tool을 context에서 제거'(Claude가 존재 자체를 모름)이고, scoped deny는 'tool은 보이되 특정 패턴 호출만 차단'이다. (참고: Bash(*)도 deny 규칙으로 쓰면 bare Bash와 동일하게 도구를 context에서 제거한다.)
- 문서 근거: Manage permissions: 'A bare tool name like Bash removes the tool from Claude's context entirely, so Claude never sees it. A scoped rule like Bash(rm *) leaves the tool available and blocks matching calls when Claude attempts them.'

</details>

---

### Q5. [함정·intermediate] Note: permissions enforced by Claude Code not the model

한 개발자가 'CLAUDE.md에 "절대 git push 하지 마라"라고 적으면 그것이 권한 경계로 강제되어 push가 차단된다'고 생각한다. 무엇이 틀렸는가?

- (A) 맞다. CLAUDE.md의 "절대 하지 마라" 지시는 deny 규칙으로 컴파일되어 권한 경계로 강제되므로 push가 차단된다
- (B) 틀렸다. 권한은 Claude Code가 강제하며 모델이 강제하지 않는다. 프롬프트나 CLAUDE.md는 Claude가 무엇을 '시도'할지 형성할 뿐, 무엇이 '허용'되는지는 바꾸지 않는다
- (C) 틀렸다. 권한 강제는 모델이 직접 하므로 CLAUDE.md 지시는 모델의 self-check로 push를 안정적으로 막아준다
- (D) 틀렸다. CLAUDE.md의 금지 지시는 해당 도구에 대한 ask 규칙으로 자동 변환되어 push 시도마다 확인 프롬프트를 띄운다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀렸다. 권한은 Claude Code가 강제하며 모델이 강제하지 않는다. 프롬프트나 CLAUDE.md는 Claude가 무엇을 '시도'할지 형성할 뿐, 무엇이 '허용'되는지는 바꾸지 않는다
- 해설: 권한 규칙은 모델이 아니라 Claude Code(런타임)가 강제한다. CLAUDE.md/프롬프트는 Claude의 '시도'를 형성하지만 무엇이 허용되는지는 바꾸지 못한다. 실제로 접근을 부여/회수하려면 /permissions, 규칙, permission mode, 또는 PreToolUse hook을 써야 한다.
- 문서 근거: Note: 'Permission rules are enforced by Claude Code, not by the model. Instructions in your prompt or CLAUDE.md shape what Claude tries to do, but they don't change what Claude Code allows.'

</details>

---

### Q6. [개념·basic] Permission modes: acceptEdits

acceptEdits permission mode는 무엇을 자동으로 수락하는가?

- (A) 모든 Bash 명령과 네트워크 요청을 자동 수락한다
- (B) 파일 편집과 working directory 또는 additionalDirectories 경로에 대한 흔한 파일시스템 명령(mkdir, touch, mv, cp 등)을 자동 수락한다
- (C) explicit ask 규칙을 제외한 모든 프롬프트를 건너뛴다
- (D) 사전 승인되지 않은 도구를 자동으로 거부한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 파일 편집과 working directory 또는 additionalDirectories 경로에 대한 흔한 파일시스템 명령(mkdir, touch, mv, cp 등)을 자동 수락한다
- 해설: acceptEdits는 파일 편집 및 working directory/additionalDirectories 경로의 일반적인 filesystem 명령(mkdir, touch, mv, cp 등)을 자동 수락한다. 보기 C는 bypassPermissions, 보기 D는 dontAsk에 대한 설명이다.
- 문서 근거: Permission modes 표: 'acceptEdits | Automatically accepts file edits and common filesystem commands (mkdir, touch, mv, cp, etc.) for paths in the working directory or additionalDirectories'

</details>

---

### Q7. [개념·intermediate] Permission modes: plan

plan 모드(Plan Mode)에서 Claude가 할 수 있는 것은?

- (A) 소스 파일을 자유롭게 편집하면서 계획을 세운다
- (B) 파일을 읽고 read-only 셸 명령을 실행해 탐색하지만 소스 파일을 편집하지는 않는다
- (C) 모든 도구를 자동 승인하되 백그라운드 안전 검사를 수행한다
- (D) 사전 승인되지 않은 모든 도구를 자동 거부한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 파일을 읽고 read-only 셸 명령을 실행해 탐색하지만 소스 파일을 편집하지는 않는다
- 해설: plan 모드는 파일 읽기와 read-only 셸 명령으로 탐색만 하고 소스 파일은 편집하지 않는다. 보기 C는 auto, 보기 D는 dontAsk 모드 설명이다.
- 문서 근거: Permission modes 표: 'plan | Plan Mode: Claude reads files and runs read-only shell commands to explore but does not edit your source files'

</details>

---

### Q8. [함정·advanced] Permission modes: bypassPermissions circuit breaker

한 엔지니어가 'bypassPermissions 모드는 이름 그대로 모든 권한 프롬프트를 예외 없이 건너뛰므로, rm -rf / 같은 위험한 명령도 프롬프트 없이 바로 실행된다'고 주장한다. 무엇이 틀렸는가?

- (A) 맞다. bypassPermissions는 정말로 모든 프롬프트를 건너뛴다
- (B) 틀렸다. explicit ask 규칙은 여전히 프롬프트를 강제하고, 파일시스템 root나 home 디렉토리 삭제(rm -rf /, rm -rf ~)는 모델 오류에 대한 circuit breaker로 여전히 프롬프트를 띄운다
- (C) 틀렸다. bypassPermissions는 프롬프트만 건너뛸 뿐 deny 규칙은 무시하지 못하므로, deny 배열에 명시된 명령은 차단되지만 그 외 rm -rf / 같은 명령은 프롬프트 없이 실행된다
- (D) 틀렸다. rm -rf /, rm -rf ~ 같은 위험 명령은 bypassPermissions에서 프롬프트가 아니라 hard block으로 항상 거부되어 실행 자체가 불가능하다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀렸다. explicit ask 규칙은 여전히 프롬프트를 강제하고, 파일시스템 root나 home 디렉토리 삭제(rm -rf /, rm -rf ~)는 모델 오류에 대한 circuit breaker로 여전히 프롬프트를 띄운다
- 해설: bypassPermissions는 프롬프트를 건너뛰지만 예외가 있다. explicit ask 규칙은 여전히 프롬프트를 강제하고, root/home 삭제(rm -rf /, rm -rf ~)는 circuit breaker로 여전히 프롬프트가 뜬다. 또한 컨테이너/VM 같은 격리 환경에서만 써야 한다.
- 문서 근거: Permission modes 표 및 Warning: 'Skips permission prompts, except those forced by explicit ask rules. Root and home directory removals such as rm -rf / also still prompt as a circuit breaker' / 'removals targeting the filesystem root or home directory, such as rm -rf / and rm -rf ~, still prompt as a circuit breaker against model error.'

</details>

---

### Q9. [시나리오·advanced] bypassPermissions / disableBypassPermissionsMode

조직 관리자가 어떤 개발자도 bypassPermissions 모드를 사용하지 못하게 막고 싶다. 문서에 따르면 무엇을 어떤 값으로 설정해야 하며, disableBypassPermissionsMode는 어느 scope에서 동작하는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: permissions.disableBypassPermissionsMode를 "disable"로 설정한다. 조직 정책 강제를 위해 보통 managed settings에 두지만(거기서는 override 불가), 이 설정은 어느 scope에서도 동작하므로 사용자가 자기 settings에 직접 넣어 스스로를 bypass 모드에서 잠글 수도 있다. (auto 모드를 막으려면 permissions.disableAutoMode를 "disable"로 둔다.)
- 해설: disableBypassPermissionsMode를 "disable"로 설정하면 bypass 모드를 막는다. 보통 managed settings에 두어 override되지 않게 하지만, 실제로는 어느 scope에서도 동작한다(사용자가 자기 설정에 넣어 스스로 잠글 수 있음). auto 모드는 disableAutoMode로 막는다.
- 문서 근거: Warning: 'Administrators can prevent this mode by setting permissions.disableBypassPermissionsMode to "disable" in managed settings.' + Managed settings: 'disableBypassPermissionsMode is typically placed in managed settings to enforce organizational policy, but it works from any scope. A user can set it in their own settings to lock themselves out of bypass mode.'

</details>

---

### Q10. [메커니즘·intermediate] Match all uses of a tool / Bash(*) equivalence

권한 규칙에서 bare 도구 이름(예: Bash)과 Bash(*)는 매칭과 context 관점에서 어떻게 동작하는가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: 괄호 없는 bare 도구 이름은 그 도구의 모든 사용을 매치하며, Bash(*)는 Bash와 동등하여 모든 Bash 명령을 매치한다. deny 규칙으로 쓰면 두 형태 모두 그 도구를 Claude의 context에서 제거한다.
- 해설: 괄호 없는 이름은 도구의 모든 사용을 매치하고, Bash(*)는 bare Bash와 같다. 둘 다 deny일 때 도구를 context에서 제거한다는 점이 핵심 메커니즘이다.
> 🔁 *Q4와 거의 같은 개념 — 시간이 없으면 하나만 푼다.*
- 문서 근거: Match all uses of a tool: 'To match all uses of a tool, use just the tool name without parentheses ... Bash(*) is equivalent to Bash and matches all Bash commands. As a deny rule, both forms remove the tool from Claude's context.'

</details>

---

### Q11. [함정·advanced] Match by input parameter Tool(param:value)

한 개발자가 'Bash 명령 내용을 막으려면 Bash(command:rm *)처럼 param:value 문법으로 command 파라미터를 매치하면 된다'고 생각한다. 무엇이 틀렸는가?

- (A) 맞다. command는 top-level scalar 파라미터이므로 Bash(command:rm *)는 param:value 문법으로 정상 매치되어 rm 명령을 차단한다
- (B) 틀렸다. Bash의 command, Read/Edit/Write의 file_path, WebFetch의 url 등 도구가 자체 canonicalizing 규칙으로 이미 매치하는 필드는 이 방식으로 매치할 수 없다. Bash(command:rm *)는 compound 명령으로 우회 가능하므로 무시되고 startup warning을 띄운다. 대신 Bash(rm *)를 써야 한다
- (C) 틀렸다. param:value 문법은 allow 규칙 전용이므로 Bash(command:rm *)는 deny에 못 쓰고, 대신 allow 배열에 넣어 rm 명령만 통과시켜야 한다
- (D) 틀렸다. param:value는 MCP 도구의 중첩 객체 필드에만 적용되므로 Bash의 최상위 command 필드에는 Bash.command 점 표기를 써야 한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀렸다. Bash의 command, Read/Edit/Write의 file_path, WebFetch의 url 등 도구가 자체 canonicalizing 규칙으로 이미 매치하는 필드는 이 방식으로 매치할 수 없다. Bash(command:rm *)는 compound 명령으로 우회 가능하므로 무시되고 startup warning을 띄운다. 대신 Bash(rm *)를 써야 한다
- 해설: param:value 문법은 top-level scalar 파라미터에 deny/ask용으로 동작하지만, 도구가 자체 canonicalization으로 이미 처리하는 필드(Bash/PowerShell의 command, Read/Edit/Write의 file_path, Grep/Glob의 path, NotebookEdit의 notebook_path, WebFetch의 url)는 매치 불가다. Bash(command:rm *)는 compound 명령으로 우회되므로 무시되고 경고를 띄운다. 올바른 방법은 Bash(rm *)다.
- 문서 근거: Match by input parameter: 'Fields that a tool already matches with its own canonicalizing rules are not matchable this way: command for Bash and PowerShell, file_path for Read, Edit, and Write, path for Grep and Glob, notebook_path for NotebookEdit, and url for WebFetch. A rule like Bash(command:rm *) would be bypassable by a compound command, so Claude Code ignores it and emits a startup warning. Use Bash(rm *), Read(./path), or WebFetch(domain:host) instead.'

</details>

---

### Q12. [개념·intermediate] Match by input parameter (deny/ask only, wildcard rules)

Tool(param:value) 파라미터 매칭에 대해 옳은 것은?

- (A) allow 규칙에 가장 적합하며 호출이 안전함을 보장한다
- (B) 이 문법은 deny와 ask 규칙용이며, 값에서 *는 와일드카드지만 모델이 생략한 파라미터는 매치되지 않아 Agent(model:*)는 model이 설정되지 않은 호출을 매치하지 않는다
- (C) 한 규칙에 여러 파라미터를 콤마로 묶어 동시에 게이트할 수 있다
- (D) 값 비교는 정규화(normalization) 이후에 이뤄지므로 alias가 아닌 full model ID만 매치한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 이 문법은 deny와 ask 규칙용이며, 값에서 *는 와일드카드지만 모델이 생략한 파라미터는 매치되지 않아 Agent(model:*)는 model이 설정되지 않은 호출을 매치하지 않는다
- 해설: param:value 문법은 deny/ask용이다(allow는 한 파라미터 값만으로 호출 전체가 안전하다고 볼 수 없어 각 도구 자체 specifier를 쓴다). 한 규칙은 한 파라미터만 지정하고(둘을 게이트하려면 규칙 둘), 모델이 생략한 파라미터는 매치되지 않으며, 값은 정규화 이전의 literal 입력과 비교되어 alias 'opus'를 매치하되 full model ID는 매치하지 않는다(그래서 보기 D는 거꾸로 서술된 오답).
- 문서 근거: Match by input parameter: 'This syntax is for deny and ask rules ... A parameter the model omits is never matched, so Agent(model:*) does not match a call that leaves model unset ... The value is compared against the literal input Claude sends, before any normalization. Agent(model:opus) matches the alias opus but not a full model ID.'

</details>

---

### Q13. [함정·intermediate] Wildcard patterns: space before * word boundary

한 개발자가 'Bash(ls *) 규칙은 ls로 시작하는 모든 명령을 매치하므로 lsof도 매치된다'고 생각한다. 무엇이 틀렸는가?

- (A) 맞다. *는 빈 문자열도 매치하므로 Bash(ls *)는 lsof를 포함해 ls로 시작하는 모든 명령을 매치한다
- (B) 틀렸다. * 앞의 공백이 word boundary를 강제하므로 Bash(ls *)는 ls -la는 매치하지만 lsof는 매치하지 않는다. 공백 없는 Bash(ls*)는 둘 다 매치한다
- (C) 틀렸다. *는 인자가 하나 이상 있어야 매치되므로 Bash(ls *)는 lsof는 물론 인자 없는 ls 단독 호출도 매치하지 못한다
- (D) 틀렸다. * 앞 공백은 무시되므로 Bash(ls *)와 Bash(ls*)는 동일하게 동작하여 둘 다 ls -la와 lsof를 매치한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀렸다. * 앞의 공백이 word boundary를 강제하므로 Bash(ls *)는 ls -la는 매치하지만 lsof는 매치하지 않는다. 공백 없는 Bash(ls*)는 둘 다 매치한다
- 해설: * 앞의 공백이 중요하다. Bash(ls *)는 word boundary를 요구하여 ls -la는 매치하지만 lsof는 매치하지 않고, Bash(ls*)는 boundary 제약이 없어 둘 다 매치한다. :* 접미사는 trailing 와일드카드의 동등 표기로 Bash(ls:*)는 Bash(ls *)와 같다.
- 문서 근거: Wildcard patterns: 'The space before * matters: Bash(ls *) matches ls -la but not lsof, while Bash(ls*) matches both. The :* suffix is an equivalent way to write a trailing wildcard, so Bash(ls:*) matches the same commands as Bash(ls *).'

</details>

---

### Q14. [개념·advanced] Tool name wildcards (allow glob anchoring)

tool-name 위치의 glob 패턴에 대해 옳은 것은?

- (A) allow 규칙은 "*"나 "mcp__*" 같은 unanchored glob으로 모든 도구를 자동 승인할 수 있다
- (B) deny/ask 규칙은 tool-name glob을 받으며 "mcp__*"는 모든 서버의 MCP 도구를 매치한다. 반면 allow 규칙은 literal mcp__<server>__ 접두 뒤에서만 glob을 받고, unanchored allow glob("*", "B*", "mcp__*")은 경고와 함께 건너뛰어진다
- (C) deny 규칙은 tool-name glob을 받을 수 없고 정확한 이름만 받는다
- (D) allow 규칙에서 server 세그먼트에 glob을 넣은 mcp__*__get_*도 정상 동작한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) deny/ask 규칙은 tool-name glob을 받으며 "mcp__*"는 모든 서버의 MCP 도구를 매치한다. 반면 allow 규칙은 literal mcp__<server>__ 접두 뒤에서만 glob을 받고, unanchored allow glob("*", "B*", "mcp__*")은 경고와 함께 건너뛰어진다
- 해설: deny/ask는 tool-name glob 허용('*'는 모든 도구, 'mcp__*'는 모든 MCP 도구). allow는 literal mcp__<server>__ 접두 뒤에서만 glob을 허용하고 server 세그먼트는 glob-free여야 한다(보기 D는 server 세그먼트에 glob을 넣어 오답). unanchored allow glob은 경고와 함께 skip되어 아무것도 자동 승인하지 않는다.
- 문서 근거: Tool name wildcards: 'Allow rules accept tool-name globs only after a literal mcp__<server>__ prefix. The server segment must be glob-free ... An unanchored allow glob such as "*", "B*", or "mcp__*" is skipped with a warning and does not auto-approve anything.'

</details>

---

### Q15. [함정·advanced] Canonical tool names vs transcript labels

한 개발자가 transcript에서 'Stop Task'로 보이는 도구를 막으려고 deny 규칙에 "Stop Task"라고 적었다. 무엇이 잘못되었는가?

- (A) 아무 문제 없다. transcript 라벨 그대로 적으면 매치된다
- (B) 권한 규칙과 hook matcher는 canonical 이름만 매치한다. transcript의 'Stop Task'는 canonical 이름이 TaskStop이므로 "Stop Task" 규칙은 매치되지 않는다. canonical 이름을 써야 하며, deny/ask 규칙이면 startup warning이 불일치를 잡아준다
- (C) Stop Task는 read-only 도구라 어차피 막을 수 없다
- (D) 도구 이름에 공백이 있으면 규칙으로 절대 막을 수 없다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 권한 규칙과 hook matcher는 canonical 이름만 매치한다. transcript의 'Stop Task'는 canonical 이름이 TaskStop이므로 "Stop Task" 규칙은 매치되지 않는다. canonical 이름을 써야 하며, deny/ask 규칙이면 startup warning이 불일치를 잡아준다
- 해설: transcript/permission dialog에 보이는 라벨과 canonical 이름이 다를 수 있다. 'Stop Task' 라벨의 canonical 이름은 TaskStop이다. 권한 규칙과 hook matcher는 canonical 이름만 매치하므로 'Stop Task'로 쓴 규칙은 매치되지 않고, deny/ask 규칙의 경우 startup warning이 이를 잡아준다. tools reference의 canonical 이름을 써야 한다.
- 문서 근거: Tool name wildcards: 'the tool labeled Stop Task in the transcript has the canonical name TaskStop. Permission rules and hook matchers match the canonical name only, so a rule written as Stop Task does not match. For deny and ask rules, the startup warning above catches the mismatch.'

</details>

---

### Q16. [메커니즘·advanced] Bash compound commands and separators

Bash compound 명령(예: safe-cmd && other-cmd)에 대해 권한 규칙이 어떻게 평가되며, 'Yes, don't ask again'으로 승인하면 어떤 규칙이 저장되는가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: Claude Code는 shell operator를 인식하므로 Bash(safe-cmd *) 규칙은 safe-cmd && other-cmd 전체를 허용하지 않는다. 인식되는 구분자(&&, ||, ;, |, |&, &, 줄바꿈)로 나뉜 각 subcommand를 규칙이 독립적으로 매치해야 한다. 'Yes, don't ask again'으로 compound 명령을 승인하면 전체 문자열 하나가 아니라 승인이 필요한 각 subcommand마다 별도 규칙을 저장한다(한 compound 명령당 최대 5개).
- 해설: compound 명령은 구분자로 분해되어 각 subcommand가 독립적으로 규칙과 매치되어야 한다. 승인 저장 시에도 subcommand별로 규칙이 저장된다(예: git status && npm test 승인 시 npm test 규칙 저장). 한 compound 명령당 최대 5개 규칙이 저장될 수 있다.
- 문서 근거: Compound commands: 'a rule like Bash(safe-cmd *) won't give it permission to run the command safe-cmd && other-cmd. The recognized command separators are &&, ||, ;, |, |&, &, and newlines. A rule must match each subcommand independently ... Claude Code saves a separate rule for each subcommand that requires approval ... Up to 5 rules may be saved for a single compound command.'

</details>

---

### Q17. [함정·advanced] Bash process wrappers / environment runners

한 엔지니어가 'devbox run 같은 환경 러너도 timeout처럼 자동으로 벗겨지므로 Bash(devbox run *) 규칙이면 안전하다'고 생각한다. 무엇이 틀렸는가?

- (A) 맞다. devbox run은 timeout, nice, nohup과 함께 인식되는 wrapper 목록에 들어 있어 벗겨지므로 inner 명령만 규칙과 매치된다
- (B) 틀렸다. 벗겨지는 wrapper는 timeout, time, nice, nohup, stdbuf와 (플래그 없는) xargs뿐이다. devbox run 같은 환경 러너는 목록에 없고 인자를 명령으로 실행하므로 Bash(devbox run *)는 run 뒤의 무엇이든(예: devbox run rm -rf .) 매치한다. 러너와 inner 명령을 함께 명시한 규칙(예: Bash(devbox run npm test))을 inner 명령마다 하나씩 써야 한다
- (C) 틀렸다. 환경 러너는 wrapper처럼 자동으로 벗겨지지는 않지만, Claude Code가 inner 명령을 별도 subcommand로 분해해 검사하므로 Bash(rm *) deny 규칙만 있으면 devbox run rm -rf .도 차단된다
- (D) 틀렸다. devbox run은 자체 격리 셸을 띄우므로 그 안에서 실행되는 명령은 호스트 권한 규칙의 적용을 받지 않아 Bash(devbox run *)면 충분히 안전하다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀렸다. 벗겨지는 wrapper는 timeout, time, nice, nohup, stdbuf와 (플래그 없는) xargs뿐이다. devbox run 같은 환경 러너는 목록에 없고 인자를 명령으로 실행하므로 Bash(devbox run *)는 run 뒤의 무엇이든(예: devbox run rm -rf .) 매치한다. 러너와 inner 명령을 함께 명시한 규칙(예: Bash(devbox run npm test))을 inner 명령마다 하나씩 써야 한다
- 해설: 벗겨지는 process wrapper는 timeout, time, nice, nohup, stdbuf와 플래그 없는 xargs로 한정된다. direnv exec, devbox run, mise exec, npx, docker exec 같은 환경 러너는 목록에 없다. 이들은 인자를 명령으로 실행하므로 Bash(devbox run *)는 run 뒤 임의 명령(devbox run rm -rf . 포함)까지 매치해 위험하다. 따라서 러너+inner 명령을 명시한 구체 규칙을 inner 명령마다 추가해야 한다.
- 문서 근거: Process wrappers: 'The recognized wrappers are timeout, time, nice, nohup, and stdbuf. Bare xargs is also stripped ... Development environment runners such as direnv exec, devbox run, mise exec, npx, and docker exec are not in the list ... a rule like Bash(devbox run *) matches whatever comes after run, including devbox run rm -rf . ... write a specific rule that includes both the runner and the inner command, such as Bash(devbox run npm test).'

</details>

---

### Q18. [시나리오·intermediate] Bash read-only commands

어떤 권한 규칙도 명시적으로 추가하지 않은 상태에서, Claude가 default 모드로 cat, grep, ls 같은 명령을 실행하려 한다. 무엇이 일어나며, 만약 이들 중 하나에 대해 매번 프롬프트가 뜨게 하려면 어떻게 해야 하는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: Claude Code는 ls, cat, echo, pwd, head, tail, grep, find, wc, which, diff, stat, du, cd, 그리고 read-only 형태의 git 등을 built-in read-only 명령으로 인식하여 모든 모드에서 프롬프트 없이 실행한다. 이 집합은 설정 불가다. 이들 중 하나에 대해 프롬프트를 요구하려면 그 명령에 ask 또는 deny 규칙을 추가해야 한다.
- 해설: built-in read-only 명령 집합은 어떤 모드에서도 프롬프트 없이 실행되며 configurable하지 않다. 특정 read-only 명령에 프롬프트를 강제하려면 그 명령에 대해 ask 또는 deny 규칙을 추가해야 한다.
- 문서 근거: Read-only commands: 'Claude Code recognizes a built-in set of Bash commands as read-only and runs them without a permission prompt in every mode. These include ls, cat, echo, pwd, head, tail, grep, find, wc, which, diff, stat, du, cd, and read-only forms of git. The set is not configurable; to require a prompt for one of these commands, add an ask or deny rule for it.'

</details>

---

### Q19. [개념·intermediate] PowerShell rules and alias canonicalization

PowerShell 권한 규칙에 대해 옳은 것은?

- (A) Bash와 전혀 다른 문법을 쓰며 와일드카드를 지원하지 않는다
- (B) Bash 규칙과 같은 형태를 쓰고, 흔한 alias가 canonicalize되어 PowerShell(Get-ChildItem *)는 gci, ls, dir도 매치하며 매칭은 대소문자 무시다
- (C) alias는 절대 매치되지 않으므로 cmdlet 정식 이름으로만 써야 한다
- (D) compound 명령은 분해되지 않고 전체 문자열로만 매치된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) Bash 규칙과 같은 형태를 쓰고, 흔한 alias가 canonicalize되어 PowerShell(Get-ChildItem *)는 gci, ls, dir도 매치하며 매칭은 대소문자 무시다
- 해설: PowerShell 규칙은 Bash와 같은 shape(임의 위치 *, :* 접미사, bare PowerShell/PowerShell(*))를 쓴다. 흔한 alias는 매칭 전에 canonicalize되어 cmdlet 이름 규칙이 alias도 매치하고(PowerShell(Get-ChildItem *) → gci, ls, dir), 매칭은 case-insensitive다. AST를 파싱해 compound 명령의 각 subcommand를 독립 검사한다.
- 문서 근거: PowerShell: 'PowerShell permission rules use the same shape as Bash rules ... A rule written for the cmdlet name also matches its aliases, so PowerShell(Get-ChildItem *) matches gci, ls, and dir as well. Matching is case-insensitive.'

</details>

---

### Q20. [함정·advanced] Read/Edit gitignore pattern anchors (// vs /)

한 개발자가 deny 규칙으로 Read(/Users/alice/secrets/**)를 적고 '이건 절대 경로라서 /Users/alice/secrets 아래 파일을 막는다'고 믿는다. 무엇이 틀렸는가?

- (A) 맞다. 단일 슬래시로 시작하는 패턴은 filesystem root 기준 절대 경로이므로 /Users/alice/secrets 아래 파일을 막는다
- (B) 틀렸다. /로 시작하는 패턴은 절대 경로가 아니라 project root 기준 상대 경로다. 절대 경로는 //로 시작해야 하므로 Read(//Users/alice/secrets/**)라고 써야 한다
- (C) 틀렸다. /로 시작하는 패턴은 home 디렉토리 기준으로 해석되므로 /Users/alice가 중복되며, ~/secrets/** 처럼 ~/로 써야 한다
- (D) 틀렸다. /로 시작하는 패턴은 현재 작업 디렉토리 기준 상대 경로이므로, 절대 경로로 막으려면 앞 슬래시를 빼고 Read(Users/alice/secrets/**)로 써야 한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀렸다. /로 시작하는 패턴은 절대 경로가 아니라 project root 기준 상대 경로다. 절대 경로는 //로 시작해야 하므로 Read(//Users/alice/secrets/**)라고 써야 한다
- 해설: Read/Edit 패턴은 gitignore 사양을 따른다. 단일 / 로 시작하면 project root 기준 상대 경로이고, 절대 경로(filesystem root 기준)는 // 로 시작해야 한다. ~/ 는 home 기준, 그냥 path나 ./path 는 current directory 기준이다. 따라서 절대 경로 의도라면 //Users/alice/secrets/** 로 써야 한다.
- 문서 근거: Read and Edit 표/Warning: '/path | Path relative to project root' / '//path | Absolute path from filesystem root' / 'A pattern like /Users/alice/file is NOT an absolute path. It's relative to the project root. Use //Users/alice/file for absolute paths.'

</details>

---

### Q21. [함정·advanced] Read/Edit deny rules do not apply to arbitrary subprocesses

한 엔지니어가 'Read(./secrets/**) deny 규칙을 걸면 Claude가 만든 Python 스크립트가 그 파일을 여는 것까지 모두 막힌다'고 생각한다. 무엇이 틀렸는가?

- (A) 맞다. Claude Code는 자식 프로세스의 파일 시스템 호출을 가로채므로 Read deny 규칙은 Python 스크립트가 여는 파일까지 모두 막는다
- (B) 틀렸다. Read/Edit deny 규칙은 Claude의 built-in 파일 도구와 Claude Code가 인식하는 cat/head/tail/sed 같은 Bash 파일 명령에만 적용되고, 파일을 직접 여는 Python/Node 스크립트 같은 임의 subprocess에는 적용되지 않는다. 모든 프로세스를 막으려면 sandbox를 켜야 한다
- (C) 틀렸다. Read deny 규칙은 Python 스크립트가 여는 파일은 막지만, cat/head/tail/sed 같은 Bash 파일 명령은 Bash 권한으로 따로 처리되어 Read 규칙의 적용을 받지 않는다
- (D) 틀렸다. Read deny 규칙은 built-in 도구의 읽기만 막고 편집은 Edit 규칙이 따로 관할하므로, python 스크립트의 읽기와 쓰기는 모두 Read deny로 차단된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀렸다. Read/Edit deny 규칙은 Claude의 built-in 파일 도구와 Claude Code가 인식하는 cat/head/tail/sed 같은 Bash 파일 명령에만 적용되고, 파일을 직접 여는 Python/Node 스크립트 같은 임의 subprocess에는 적용되지 않는다. 모든 프로세스를 막으려면 sandbox를 켜야 한다
- 해설: Read/Edit deny 규칙은 Claude의 built-in 파일 도구와 Claude Code가 인식하는 Bash 파일 명령(cat, head, tail, sed)에 적용되지만, 파일을 스스로 여는 Python/Node 스크립트 같은 임의 subprocess에는 적용되지 않는다. 모든 프로세스의 경로 접근을 OS 레벨에서 막으려면 sandbox를 활성화해야 한다.
- 문서 근거: Read and Edit Warning: 'Read and Edit deny rules apply to Claude's built-in file tools and to file commands Claude Code recognizes in Bash, such as cat, head, tail, and sed. They do not apply to arbitrary subprocesses that read or write files indirectly, like a Python or Node script that opens files itself. For OS-level enforcement that blocks all processes from accessing a path, enable the sandbox.'

</details>

---

### Q22. [메커니즘·advanced] Symlink permission checking (allow vs deny)

Claude가 symlink에 접근할 때 권한 규칙은 어떤 경로들을 검사하며, allow 규칙과 deny 규칙은 이 쌍을 어떻게 다르게 처리하는가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: 권한 규칙은 두 경로, 즉 symlink 자신과 그것이 resolve되는 대상 파일을 모두 검사한다. allow 규칙은 symlink 경로와 대상이 모두 매치될 때만 적용되며(둘 중 하나만 매치되면 프롬프트로 fallback), deny 규칙은 symlink 경로 또는 대상 중 하나라도 매치되면 차단한다.
- 해설: symlink 접근 시 symlink 자체 경로와 resolve된 target 경로 둘 다 검사한다. allow는 'both'(둘 다 매치해야 허용, 아니면 프롬프트), deny는 'either'(하나라도 매치하면 차단). 예: Read(./project/**) allow + Read(~/.ssh/**) deny 상황에서 ./project/key → ~/.ssh/id_rsa symlink는 target이 allow에 실패하고 deny에 매치되어 차단된다.
- 문서 근거: Read and Edit: 'When Claude accesses a symlink, permission rules check two paths: the symlink itself and the file it resolves to ... Allow rules: apply only when both the symlink path and its target match ... Deny rules: apply when either the symlink path or its target matches.'

</details>

---

### Q23. [개념·intermediate] WebFetch domain rules and wildcard matching

WebFetch 도메인 규칙에 대해 옳은 것은?

- (A) WebFetch(domain:*.example.com)은 example.com 자체도 매치한다
- (B) WebFetch(domain:*.example.com)은 api.example.com이나 a.b.example.com 같은 임의 깊이의 서브도메인을 매치하지만 example.com 자체는 매치하지 않으며, WebFetch(domain:*)는 bare WebFetch와 동등하다
- (C) 도메인 매칭은 대소문자를 구분한다
- (D) WebFetch(domain:example.*)는 example.evil.com도 매치한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) WebFetch(domain:*.example.com)은 api.example.com이나 a.b.example.com 같은 임의 깊이의 서브도메인을 매치하지만 example.com 자체는 매치하지 않으며, WebFetch(domain:*)는 bare WebFetch와 동등하다
- 해설: WebFetch 규칙은 domain: 접두로 hostname을 매치한다. *.example.com은 임의 깊이 서브도메인을 매치하되 example.com 자체는 매치하지 않는다. 매칭은 case-insensitive다. leading *. 나 bare * 외의 위치에서 *는 두 점 사이의 텍스트만 매치하므로 example.*는 example.org는 매치하지만 example.evil.com은 매치하지 않는다(공격자가 등록 가능한 도메인 매칭 방지) — 그래서 보기 C, D는 오답.
- 문서 근거: WebFetch: 'WebFetch(domain:*.example.com) matches any subdomain at any depth, such as api.example.com or a.b.example.com, but not example.com itself ... WebFetch(domain:*) matches every domain and is equivalent to a bare WebFetch rule.'

</details>

---

### Q24. [개념·intermediate] Agent (subagents) rules

Claude가 사용할 수 있는 subagent를 제어하려면 어떤 규칙을 쓰며, Explore subagent를 비활성화하려면 어떻게 하는가?

- (A) Subagent(Explore) 규칙을 deny 배열에 추가하거나 --disallowedTools 플래그를 쓴다
- (B) Agent(AgentName) 규칙을 쓰며, Explore를 비활성화하려면 Agent(Explore)를 deny 배열에 추가하거나 --disallowedTools CLI 플래그를 쓴다
- (C) Task(Explore) 규칙을 deny 배열에 추가한다. subagent는 Task 도구로 호출되므로 Task specifier로 막는다
- (D) Tool(subagent:Explore) param 문법을 deny에 써서 Explore subagent를 막는다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) Agent(AgentName) 규칙을 쓰며, Explore를 비활성화하려면 Agent(Explore)를 deny 배열에 추가하거나 --disallowedTools CLI 플래그를 쓴다
- 해설: Agent(AgentName) 규칙으로 어떤 subagent를 쓸 수 있는지 제어한다. Agent(Explore)는 Explore subagent를, Agent(my-custom-agent)는 커스텀 subagent를 매치한다. 특정 agent를 끄려면 deny 배열에 추가하거나 --disallowedTools CLI 플래그를 쓴다.
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*
- 문서 근거: Agent (subagents): 'Use Agent(AgentName) rules to control which subagents Claude can use ... Add these rules to the deny array in your settings or use the --disallowedTools CLI flag to disable specific agents.'

</details>

---

### Q25. [메커니즘·advanced] Extend permissions with hooks (PreToolUse, exit code 2)

PreToolUse hook은 권한 평가에서 언제 실행되며, hook 결정과 deny/ask 규칙 및 allow 규칙의 우선순위 관계는 어떻게 되는가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: PreToolUse hook은 도구 호출 시 permission 프롬프트보다 먼저 실행되어 호출을 deny하거나, 프롬프트를 강제하거나, 프롬프트를 건너뛰어 진행시킬 수 있다. 다만 hook 결정은 권한 규칙을 우회하지 못한다: deny/ask 규칙은 hook 반환값과 무관하게 평가되어(매치되는 deny는 차단, 매치되는 ask는 hook이 'allow'/'ask'를 반환해도 프롬프트) deny-first 우선순위가 유지되고, exit code 2로 종료하는 blocking hook은 권한 규칙 평가 이전에 호출을 멈추므로 allow 규칙보다도 우선한다.
- 해설: PreToolUse hook은 프롬프트보다 먼저 실행되지만 deny/ask 규칙을 우회하지 못한다(deny-first 유지, managed settings의 deny 포함). 반면 exit code 2 blocking hook은 권한 규칙 평가 전에 호출을 막아 allow 규칙보다 우선한다. 그래서 'Bash 전체 allow + 특정 명령만 거부하는 PreToolUse hook' 패턴이 가능하다.
- 문서 근거: Extend permissions with hooks: 'PreToolUse hooks run before the permission prompt ... Deny and ask rules are evaluated regardless of what a PreToolUse hook returns ... A hook that exits with code 2 stops the tool call before permission rules are evaluated, so the block applies even when an allow rule would otherwise let the call proceed.'

</details>

---

### Q26. [함정·advanced] additionalDirectories grant file access not configuration

한 엔지니어가 'settings 파일의 permissions.additionalDirectories에 디렉토리를 추가하면 그 디렉토리의 .claude/skills/ 스킬과 .claude/agents/ subagent가 로드된다'고 믿는다. 무엇이 틀렸는가?

- (A) 맞다. settings 파일의 additionalDirectories에 추가한 디렉토리는 그 .claude/ 하위를 완전한 configuration root로 취급하여 skills와 subagents를 모두 로드한다
- (B) 틀렸다. settings 파일의 permissions.additionalDirectories에 나열된 디렉토리는 파일 접근만 부여하고 어떤 configuration도 로드하지 않는다. Skills/Subagents 같은 configuration 로드 예외는 오직 --add-dir 플래그나 /add-dir 명령으로 추가한 디렉토리에만 적용된다
- (C) 틀렸다. additionalDirectories는 skills와 subagents는 로드하지만 그 디렉토리에 대한 파일 읽기/편집 접근은 별도 allow 규칙을 추가해야 부여된다
- (D) 틀렸다. additionalDirectories는 .claude/skills/의 skills만 로드하고 .claude/agents/의 subagents는 --add-dir로 추가했을 때만 로드된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀렸다. settings 파일의 permissions.additionalDirectories에 나열된 디렉토리는 파일 접근만 부여하고 어떤 configuration도 로드하지 않는다. Skills/Subagents 같은 configuration 로드 예외는 오직 --add-dir 플래그나 /add-dir 명령으로 추가한 디렉토리에만 적용된다
- 해설: additional directory를 더하는 것은 읽기/편집 가능 범위만 확장하며 그 디렉토리를 full configuration root로 만들지 않는다. .claude/skills/ 스킬, .claude/agents/ subagent 같은 configuration 로드 예외는 오직 --add-dir 플래그나 /add-dir 명령으로 추가한 디렉토리에만 적용된다. settings 파일의 permissions.additionalDirectories에 나열된 디렉토리는 파일 접근만 부여하고 아무 configuration도 로드하지 않는다.
- 문서 근거: Additional directories grant file access, not configuration: 'These exceptions apply only to directories added with the --add-dir flag or the /add-dir command. Directories listed in permissions.additionalDirectories in a settings file grant file access only and do not load any of the configuration below.'

</details>

---

### Q27. [시나리오·intermediate] Working directories: --add-dir vs additionalDirectories vs /cd

Claude가 시작된 디렉토리 밖의 다른 디렉토리 파일들을 읽고 편집하게 하고 싶다. 세 가지 방법(startup, session 중, persistent)은 각각 무엇이며, additional directory의 파일들은 어떤 권한 규칙을 따르는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: Startup에는 --add-dir <path> CLI 인자, session 중에는 /add-dir 명령, persistent 설정에는 settings 파일의 additionalDirectories에 추가한다. additional directory의 파일들은 원래 working directory와 동일한 권한 규칙을 따른다: 프롬프트 없이 읽을 수 있게 되고, 파일 편집 권한은 현재 permission mode를 따른다. (별도로, 세션의 primary working directory 자체를 바꾸려면 /cd를 쓴다 — 이는 새 디렉토리의 CLAUDE.md를 로드하고 --resume이 거기서 세션을 찾는다.)
- 해설: 세 경로: --add-dir(startup), /add-dir(session), additionalDirectories(persistent). additional directory 파일은 원 working directory와 같은 권한 규칙을 따라 프롬프트 없이 읽기 가능하고 편집은 현재 permission mode를 따른다. /cd는 디렉토리를 '추가'가 아니라 primary working directory를 '이전(relocate)'시키며 새 CLAUDE.md를 로드한다.
- 문서 근거: Working directories: 'During startup: use --add-dir <path> CLI argument ... During session: use /add-dir command ... Persistent configuration: add to additionalDirectories ... Files in additional directories follow the same permission rules as the original working directory: they become readable without prompts, and file editing permissions follow the current permission mode.'

</details>

---

### Q28. [함정·advanced] How permissions interact with sandboxing (autoAllowBashIfSandboxed)

sandboxing이 켜져 있고 autoAllowBashIfSandboxed가 기본값(true)일 때, 한 개발자가 'bare Bash ask 규칙이 있으면 sandboxed Bash 명령도 매번 프롬프트가 뜬다'고 생각한다. 무엇이 틀렸는가?

- (A) 맞다. ask 규칙은 sandbox 여부와 무관하게 항상 프롬프트를 띄운다
- (B) 틀렸다. sandbox 경계가 그 whole-tool 프롬프트를 대체하므로 bare Bash ask 규칙(또는 동등한 Bash(*))이 있어도 sandboxed Bash 명령은 프롬프트 없이 실행된다. 단 Bash(git push *) 같은 content-scoped ask 규칙은 여전히 프롬프트를 강제하고, explicit deny 규칙도 여전히 적용되며, /나 home 등 critical 경로 대상 rm/rmdir도 여전히 프롬프트를 띄운다
- (C) 틀렸다. sandbox가 켜지면 모든 Bash 명령이 완전히 차단된다
- (D) 틀렸다. autoAllowBashIfSandboxed는 기본값이 false라 아무것도 자동 허용하지 않는다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀렸다. sandbox 경계가 그 whole-tool 프롬프트를 대체하므로 bare Bash ask 규칙(또는 동등한 Bash(*))이 있어도 sandboxed Bash 명령은 프롬프트 없이 실행된다. 단 Bash(git push *) 같은 content-scoped ask 규칙은 여전히 프롬프트를 강제하고, explicit deny 규칙도 여전히 적용되며, /나 home 등 critical 경로 대상 rm/rmdir도 여전히 프롬프트를 띄운다
- 해설: autoAllowBashIfSandboxed: true(기본값)일 때 sandbox 경계가 bare Bash ask 규칙(또는 Bash(*)) 같은 whole-tool 프롬프트를 대체하여 sandboxed Bash 명령이 프롬프트 없이 실행된다. 그러나 content-scoped ask 규칙(Bash(git push *))은 여전히 프롬프트를 강제하고, explicit deny 규칙도 여전히 적용되며, /·home·critical 경로 대상 rm/rmdir도 여전히 프롬프트를 띄운다. sandbox에서 안 돌아가는(excluded) 명령은 bare Bash ask 규칙을 평소대로 따른다.
- 문서 근거: How permissions interact with sandboxing: 'When sandboxing is enabled with autoAllowBashIfSandboxed: true, which is the default, sandboxed Bash commands run without prompting even if your permissions include a bare Bash ask rule, or the equivalent Bash(*) form: the sandbox boundary substitutes for that whole-tool prompt. Content-scoped ask rules like Bash(git push *) still force a prompt, explicit deny rules still apply, and rm or rmdir commands that target /, your home directory, or other critical system paths still trigger a prompt.'

</details>

---

### Q29. [개념·advanced] Managed settings: allowManagedPermissionRulesOnly

managed setting allowManagedPermissionRulesOnly를 true로 설정하면 어떤 효과가 있는가?

- (A) 모든 MCP 서버를 managed settings의 것만 허용하도록 제한한다
- (B) user와 project settings가 allow, ask, deny 권한 규칙을 정의하지 못하게 막아 managed settings의 규칙만 적용된다. 단 MCP 서버 allowlist에는 영향을 주지 않는다
- (C) user가 bypassPermissions 모드를 쓰지 못하게 막는다
- (D) managed hooks만 로드되게 하고 다른 hook을 모두 차단한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) user와 project settings가 allow, ask, deny 권한 규칙을 정의하지 못하게 막아 managed settings의 규칙만 적용된다. 단 MCP 서버 allowlist에는 영향을 주지 않는다
- 해설: allowManagedPermissionRulesOnly가 true면 user/project settings가 allow/ask/deny 권한 규칙을 정의하지 못하고 managed settings의 규칙만 적용된다. MCP 서버 allowlist에는 영향이 없으며 그것은 allowManagedMcpServersOnly로 제어한다. 보기 D는 allowManagedHooksOnly 설명이다. 이런 managed-only 설정은 user/project settings에 두면 효과가 없다.
- 문서 근거: Managed-only settings 표: 'allowManagedPermissionRulesOnly | When true, prevents user and project settings from defining allow, ask, or deny permission rules. Only rules in managed settings apply. Does not affect the MCP server allowlist; for that, set allowManagedMcpServersOnly'

</details>

---

### Q30. [함정·intermediate] Settings precedence (managed → CLI → local → project → user)

한 개발자가 'project settings(.claude/settings.json)에서 어떤 도구를 deny했더라도, 내 user settings(~/.claude/settings.json)에서 그걸 allow하면 우선순위가 더 높은 user settings가 이겨서 허용된다'고 믿는다. 무엇이 틀렸는가?

- (A) 맞다. 우선순위는 user → project → local → CLI → managed 순이라 사용자에게 가장 가까운 user settings가 가장 높아 user allow가 project deny를 이긴다
- (B) 틀렸다. 우선순위는 managed → CLI 인자 → local project → shared project → user settings 순이라 user settings가 가장 낮다. 게다가 어느 레벨에서든 도구가 deny되면 다른 어떤 레벨도 allow할 수 없으므로, 어느 scope의 deny든 allow보다 먼저 평가되어 차단된다
- (C) 틀렸다. user settings는 project보다 우선순위가 낮지만, 같은 도구에 더 구체적인(narrower) 규칙이 있으면 그 규칙이 이기므로 구체적인 user allow가 넓은 project deny를 덮어쓴다
- (D) 틀렸다. user settings가 project보다 낮더라도 project deny와 user allow가 충돌하면 두 규칙이 상쇄되어 매번 확인 프롬프트를 띄우는 ask로 강등된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀렸다. 우선순위는 managed → CLI 인자 → local project → shared project → user settings 순이라 user settings가 가장 낮다. 게다가 어느 레벨에서든 도구가 deny되면 다른 어떤 레벨도 allow할 수 없으므로, 어느 scope의 deny든 allow보다 먼저 평가되어 차단된다
- 해설: settings 우선순위는 1)Managed 2)CLI 인자 3)Local project(.claude/settings.local.json) 4)Shared project(.claude/settings.json) 5)User(~/.claude/settings.json) 순이다. 더 중요한 것은, 어느 레벨에서든 deny되면 다른 어떤 레벨도 allow할 수 없다는 점이다. deny 규칙은 어느 scope에서든 allow보다 먼저 평가되므로 user deny가 project allow를 막고, 반대로 user allow는 project deny를 이기지 못한다.
- 문서 근거: Settings precedence: '1. Managed settings ... 5. User settings (~/.claude/settings.json) ... If a tool is denied at any level, no other level can allow it ... a user-level deny blocks a project-level allow, because deny rules from any scope are evaluated before allow rules.'

</details>

---

### Q31. [개념·intermediate] Cd rules and /cd allowlist mode

Cd 규칙과 /cd 명령에 대해 옳은 것은?

- (A) Cd는 모델이 호출할 수 있는 도구이므로 Claude가 임의로 디렉토리를 옮길 수 있다
- (B) Cd는 모델이 호출할 수 없으며 /cd를 사용자가 직접 실행할 때만 규칙이 적용된다. 어떤 Cd allow 규칙이라도 추가하면 /cd가 allowlist 모드로 전환되어 resolved 대상 디렉토리가 allow 규칙 중 하나와 매치되어야 한다
- (C) Cd 규칙은 deny만 지원하고 allow는 지원하지 않는다
- (D) Cd 규칙이 하나도 없으면 /cd는 완전히 비활성화된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) Cd는 모델이 호출할 수 없으며 /cd를 사용자가 직접 실행할 때만 규칙이 적용된다. 어떤 Cd allow 규칙이라도 추가하면 /cd가 allowlist 모드로 전환되어 resolved 대상 디렉토리가 allow 규칙 중 하나와 매치되어야 한다
- 해설: Cd는 model-invocable 도구가 아니라 사용자가 /cd를 직접 실행할 때만 규칙이 적용된다. bare Cd deny는 /cd를 완전히 비활성화하고, Cd(<path>) deny는 매치 대상을 막는다. Cd allow 규칙을 하나라도 추가하면 /cd가 allowlist 모드로 전환된다. Cd 규칙이 전혀 없으면 /cd는 기본 동작으로 낯선 디렉토리 신뢰 여부를 프롬프트한다(따라서 보기 D는 오답).
- 문서 근거: Cd: 'Cd is not a model-invocable tool: Claude cannot call it, and the rules apply only when you run /cd yourself ... Adding any Cd allow rule switches /cd to allowlist mode: the resolved target directory must match one of your allow rules, or /cd refuses. With no Cd rules configured, /cd keeps its default behavior and prompts you to trust an unfamiliar directory.'

</details>

---

### Q32. [개념·intermediate] MCP permission rules

MCP 권한 규칙 표기에 대해 옳은 것은?

- (A) mcp__puppeteer는 puppeteer 서버의 puppeteer_navigate 도구 하나만 매치한다
- (B) mcp__puppeteer는 puppeteer 서버가 제공하는 모든 도구를 매치하고, mcp__puppeteer__*도 그 서버의 모든 도구를 매치하며, mcp__puppeteer__puppeteer_navigate는 그 서버의 puppeteer_navigate 도구만 매치한다
- (C) MCP 규칙은 서버 이름 없이 도구 이름만으로 작성해야 한다
- (D) mcp__puppeteer__*는 allow 규칙으로 쓸 수 없다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) mcp__puppeteer는 puppeteer 서버가 제공하는 모든 도구를 매치하고, mcp__puppeteer__*도 그 서버의 모든 도구를 매치하며, mcp__puppeteer__puppeteer_navigate는 그 서버의 puppeteer_navigate 도구만 매치한다
- 해설: mcp__puppeteer는 puppeteer 서버의 모든 도구를 매치하고, mcp__puppeteer__*는 와일드카드로 같은 효과이며, mcp__puppeteer__puppeteer_navigate는 그 서버의 특정 도구 하나를 매치한다. 서버 이름은 Claude Code에서 설정한 이름이다.
- 문서 근거: MCP: 'mcp__puppeteer matches any tool provided by the puppeteer server ... mcp__puppeteer__* wildcard syntax that also matches all tools from the puppeteer server ... mcp__puppeteer__puppeteer_navigate matches the puppeteer_navigate tool provided by the puppeteer server.'

</details>

---

### Q33. [시나리오·advanced] Bash argument-constraint fragility / URL filtering guidance

한 팀이 Claude의 curl을 GitHub URL로만 제한하려고 Bash(curl http://github.com/ *) allow 규칙을 만들었다. 문서에 따르면 이 접근이 왜 취약하며, 더 신뢰할 만한 URL 필터링 방법으로 무엇이 권장되는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: 이런 argument 제약 패턴은 fragile하다. curl -X GET http://github.com/...(옵션이 URL 앞에 옴), https://github.com/...(다른 프로토콜), curl -L http://bit.ly/xyz(github로 redirect), URL=http://github.com && curl $URL(변수), 여분 공백 등 변형을 매치하지 못한다. 더 신뢰할 만한 방법: (1) deny 규칙으로 curl/wget 등 Bash 네트워크 도구를 차단하고 허용 도메인에 대해 WebFetch(domain:github.com)를 사용, (2) PreToolUse hook으로 Bash 명령의 URL을 검증해 비허용 도메인 차단, (3) CLAUDE.md에 허용 패턴을 적되 강제력이 없으므로 앞의 방법과 병행. 단, WebFetch만 쓴다고 네트워크 접근이 막히는 것은 아니며 Bash가 허용되면 curl/wget으로 임의 URL에 도달할 수 있다.
- 해설: Bash 인자 제약 패턴은 옵션 위치, 프로토콜, redirect, 변수, 공백 변형 때문에 신뢰할 수 없다. 권장 대안은 (1) curl/wget deny + WebFetch(domain:...) allow, (2) PreToolUse hook으로 URL 검증, (3) CLAUDE.md 가이드(강제력 없으니 병행)다. WebFetch 사용만으로 네트워크가 막히지 않으며 Bash가 허용되면 curl 등으로 임의 URL 접근이 가능하다는 점도 중요하다.
- 문서 근거: Bash Warning: 'Bash permission patterns that try to constrain command arguments are fragile ... Restrict Bash network tools: use deny rules to block curl, wget, and similar commands, then use the WebFetch tool with WebFetch(domain:github.com) permission for allowed domains ... Use PreToolUse hooks ... Add CLAUDE.md guidance ... using WebFetch alone does not prevent network access. If Bash is allowed, Claude can still use curl, wget, or other tools to reach any URL.'

</details>

---

### Q34. [메커니즘·advanced] additionalDirectories config loading: skills/agents and CLAUDE.md exceptions

--add-dir 플래그로 추가한 디렉토리에서 어떤 .claude/ configuration이 로드되며, CLAUDE.md 같은 메모리 파일은 어떤 조건에서 로드되는가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: --add-dir 디렉토리에서는 .claude/skills/의 Skills(live reload 포함), .claude/agents/의 Subagents, 그리고 .claude/settings.json의 플러그인 설정 중 enabledPlugins와 extraKnownMarketplaces만 로드된다. CLAUDE.md 파일, .claude/rules/, CLAUDE.local.md는 오직 CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1이 설정된 경우에만 로드되며, CLAUDE.local.md는 추가로 (기본 활성화된) local 설정 소스를 요구한다.
- 해설: --add-dir 디렉토리는 full config root가 아니라 일부 예외만 로드한다. Skills(live reload), Subagents, plugin 설정의 enabledPlugins/extraKnownMarketplaces만 로드되고, CLAUDE.md/.claude/rules/CLAUDE.local.md는 환경변수 CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1이 있어야 로드된다(CLAUDE.local.md는 추가로 local 소스 필요). 이 예외들은 settings의 additionalDirectories에는 적용되지 않는다.
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*
- 문서 근거: Additional directories ... 표: 'Skills in .claude/skills/ | Yes, with live reload ... Subagents in .claude/agents/ | Yes ... Plugin settings in .claude/settings.json | enabledPlugins and extraKnownMarketplaces only ... CLAUDE.md files, .claude/rules/, and CLAUDE.local.md | Only when CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1 is set. CLAUDE.local.md additionally requires the local setting source, which is enabled by default'

</details>

---

## 난이도/유형 분포

난이도: basic 3문항 / intermediate 15문항 / advanced 16문항. 유형: 개념(concept-mcq) 12문항 / 메커니즘(mechanism) 6문항 / 시나리오(scenario) 4문항 / 함정(trap) 12문항.
