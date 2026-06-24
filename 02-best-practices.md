# 퀴즈 02 — Skill Best Practices

> - 출처: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
> - 유형: 개념 MCQ · 메커니즘 서술 · 시나리오 적용 · 오개념 함정
> - 문항 수: 30문항 (함정 10개, 메커니즘 6개)
> - 사용법: 정답·해설은 접혀 있으니, 먼저 풀고 펼쳐서 채점하세요.

## 이 문서에서 반드시 알아야 할 것 (커버리지 맵)

- Core principles — Concise is key (token cost, what is pre-loaded vs loaded on demand)
- Core principles — Set appropriate degrees of freedom (high/medium/low freedom, bridge vs field analogy)
- Core principles — Test with all models you plan to use (Haiku/Sonnet/Opus)
- Skill structure — YAML Frontmatter (name and description validation rules)
- Skill structure — Naming conventions (gerund form, avoid vague/reserved)
- Skill structure — Writing effective descriptions (third person, what + when, specificity)
- Progressive disclosure patterns (SKILL.md as table of contents, 500-line guidance, Patterns 1/2/3, visual overview)
- Avoid deeply nested references (keep references one level deep)
- Structure longer reference files with table of contents (>100 lines)
- Workflows and feedback loops (checklists, validator -> fix -> repeat)
- Content guidelines — Avoid time-sensitive information / old patterns section
- Content guidelines — Use consistent terminology
- Common patterns — Template, Examples, Conditional workflow
- Evaluation and iteration — Build evaluations first (evaluation-driven development, eval structure)
- Evaluation and iteration — Develop Skills iteratively with Claude (Claude A vs Claude B), observe navigation
- Anti-patterns to avoid (Windows paths, too many options)
- Advanced — Solve don't punt / voodoo constants
- Advanced — Provide utility scripts (benefits, execute vs read)
- Advanced — Visual analysis & verifiable intermediate outputs (plan-validate-execute)
- Advanced — Package dependencies (claude.ai vs Claude API)
- Runtime environment (metadata pre-loaded, files read on-demand, scripts executed, no context penalty)
- MCP tool references (fully qualified ServerName:tool_name)
- Technical notes / Token budgets (500-line body)
- Checklist for effective Skills

## 문항

### Q1. [함정·basic] Core principles — Concise is key (무엇이 언제 로드되는가)

한 동료가 "SKILL.md를 짧게 쓰는 건 의미 없다. 모든 Skill의 전체 SKILL.md 본문은 어차피 startup에 system prompt로 다 pre-load되니까, 길게 써도 트리거되기 전까지는 공짜다"라고 주장한다. 이 믿음에서 무엇이 틀렸는가?

- (A) 맞는 말이다. 모든 SKILL.md 본문이 startup에 pre-load되므로 길이는 트리거 전까지 무의미하다
- (B) startup에는 각 Skill의 metadata(name과 description)만 pre-load되고, SKILL.md 본문은 Skill이 relevant해질 때 비로소 Claude가 읽는다
- (C) startup에는 SKILL.md 본문이 pre-load되지만 metadata는 트리거 시점에만 로드된다
- (D) 어떤 것도 pre-load되지 않으며, 모든 파일은 사용자가 명시적으로 첨부할 때만 로드된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) startup에는 각 Skill의 metadata(name과 description)만 pre-load되고, SKILL.md 본문은 Skill이 relevant해질 때 비로소 Claude가 읽는다
- 해설: 문서는 startup에 모든 Skill의 metadata(name, description)만 pre-load되고, Claude는 Skill이 relevant해질 때 SKILL.md를 읽으며, 추가 파일은 필요할 때만 읽는다고 명시한다. 다만 본문이 로드되면 그 토큰이 conversation history 및 다른 context와 경쟁하므로 conciseness는 여전히 중요하다. 따라서 '길게 써도 공짜'라는 믿음은 틀렸다.
- 문서 근거: Concise is key: "At startup, only the metadata (name and description) from all Skills is pre-loaded. Claude reads SKILL.md only when the Skill becomes relevant, and reads additional files only as needed."

</details>

---

### Q2. [메커니즘·intermediate] Runtime environment (progressive disclosure 작동 메커니즘)

사용자가 revenue를 물었을 때, bigquery-skill에서 reference/finance.md, sales.md, product.md 중 무엇이 어떻게 context로 들어오는지 1~2문장으로 설명하라. (즉 progressive disclosure가 filesystem 모델 위에서 어떻게 동작하는지)

<details>
<summary>정답·해설 보기</summary>

- 정답: Claude는 SKILL.md를 읽고 거기서 reference/finance.md로의 참조를 본 뒤, bash를 사용해 finance.md '하나만' 읽어 들인다. sales.md와 product.md는 filesystem에 그대로 남아 실제로 읽히기 전까지 context 토큰을 0으로 소비한다. 이렇게 파일을 필요할 때만 선택적으로 읽는 filesystem 기반 모델이 곧 progressive disclosure를 가능하게 한다.
- 해설: Runtime environment 섹션의 예시가 이 메커니즘을 정확히 보여준다. 핵심은 (1) SKILL.md가 참조로 가리키고, (2) Claude가 bash Read로 해당 파일만 on-demand로 읽으며, (3) 읽히지 않은 파일은 zero context token이라는 점이다.
- 문서 근거: Runtime environment: "When the user asks about revenue, Claude reads SKILL.md, sees the reference to reference/finance.md, and invokes bash to read just that file. The sales.md and product.md files remain on the filesystem, consuming zero context tokens until needed. This filesystem-based model is what enables progressive disclosure."

</details>

---

### Q3. [개념·basic] Skill structure — YAML Frontmatter (name 검증 규칙)

SKILL.md frontmatter의 name 필드에 대한 규칙으로 문서와 일치하는 것은?

- (A) 최대 1024자이며 대소문자·숫자·공백을 모두 허용하고, 이름 길이만 검증 대상이다
- (B) 최대 64자, 소문자/숫자/하이픈만 허용, XML 태그 불가, reserved word("anthropic", "claude") 불가
- (C) 최대 64자, 소문자/숫자/하이픈만 허용이지만 reserved word("anthropic", "claude")는 name이 아니라 description에서만 금지된다
- (D) 비어 있어도 되고, 가독성을 위해 공백·밑줄(_)·대문자를 포함할 수 있다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 최대 64자, 소문자/숫자/하이픈만 허용, XML 태그 불가, reserved word("anthropic", "claude") 불가
- 해설: Note 박스가 name 규칙을 명확히 나열한다: 최대 64자, lowercase letters/numbers/hyphens only, XML 태그 불가, reserved words(anthropic, claude) 불가. 1024자 한도와 non-empty는 name이 아니라 description의 규칙이다.
- 문서 근거: Skill structure (YAML Frontmatter Note): name: "Maximum 64 characters / Must contain only lowercase letters, numbers, and hyphens / Cannot contain XML tags / Cannot contain reserved words: 'anthropic', 'claude'"

</details>

---

### Q4. [개념·basic] Skill structure — YAML Frontmatter (description 검증 규칙)

description 필드의 검증 규칙으로 문서와 일치하는 것은?

- (A) 비어 있어도 되고 최대 64자다
- (B) non-empty이며 최대 1024자, XML 태그 불가
- (C) 최대 500자이며 1인칭으로 작성해야 한다
- (D) 하이픈만 허용되며 reserved word를 포함할 수 없다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) non-empty이며 최대 1024자, XML 태그 불가
- 해설: Note 및 Technical notes 모두 description은 non-empty, 최대 1024자, XML 태그 불가라고 명시한다. 또한 무엇을 하는지(what)와 언제 쓰는지(when)를 모두 담아야 한다.
- 문서 근거: Technical notes (YAML frontmatter requirements): "description: Maximum 1024 characters, non-empty, no XML tags"

</details>

---

### Q5. [함정·intermediate] Skill structure — Writing effective descriptions (3인칭 작성)

어떤 엔지니어가 description을 "I can help you process Excel files and generate reports"로 작성했다. 이 description의 무엇이 문제이며 문서는 그 이유를 어떻게 설명하는가?

- (A) 문제 없다. 1인칭은 친근해서 사용자가 Skill을 더 잘 찾도록 돕는다
- (B) description은 system prompt에 주입되므로 1인칭/2인칭 같은 일관되지 않은 시점(point-of-view)은 discovery 문제를 일으킬 수 있다. 항상 3인칭으로 써야 한다
- (C) description은 너무 짧은 게 문제이며 시점과는 무관하다
- (D) "Excel"이라는 구체적 키워드가 들어 있어 오히려 트리거 범위가 너무 좁아진다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) description은 system prompt에 주입되므로 1인칭/2인칭 같은 일관되지 않은 시점은 discovery 문제를 일으킬 수 있다. 항상 3인칭으로 써야 한다
- 해설: Warning 박스는 description을 항상 3인칭으로 쓰라고 명시한다. description은 system prompt에 주입되며 일관되지 않은 point-of-view가 discovery 문제를 유발할 수 있기 때문이다. "I can help you..."와 "You can use this to..."는 모두 피해야 할 예시로 제시된다.
- 문서 근거: Writing effective descriptions (Warning): "Always write in third person. The description is injected into the system prompt, and inconsistent point-of-view can cause discovery problems. ... Avoid: 'I can help you process Excel files'"

</details>

---

### Q6. [메커니즘·intermediate] Skill structure — Writing effective descriptions (트리거 잘 되는 description)

description 하나가 Skill 선택에서 어떤 역할을 하는지, 그리고 트리거가 잘 되게 하려면 무엇을 담아야 하는지 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: Claude는 잠재적으로 100개 이상의 Skill 중에서 올바른 것을 고를 때 각 Skill의 단 하나뿐인 description으로 판단하므로, description은 skill selection에 결정적이다. 따라서 description에는 Skill이 '무엇을 하는지(what)'와 '언제 쓰는지(when, 구체적 trigger/context와 key term)'를 모두 구체적으로 담아야 하며, 나머지 구현 디테일은 SKILL.md 본문이 담당한다.
- 해설: 문서는 각 Skill에 description이 정확히 하나이며 이것이 100개 이상의 Skill 중 선택에 critical하다고 한다. what + when을 모두 담고 specific하게, key term을 포함하라고 강조한다. PDF 예시처럼 'Use when working with PDF files or when the user mentions PDFs, forms...' 형태로 트리거 컨텍스트를 명시하는 것이 핵심이다.
- 문서 근거: Writing effective descriptions: "The description is critical for skill selection: Claude uses it to choose the right Skill from potentially 100+ available Skills. Your description must provide enough detail for Claude to know when to select this Skill, while the rest of SKILL.md provides the implementation details." / "Include both what the Skill does and specific triggers/contexts for when to use it."

</details>

---

### Q7. [개념·basic] Skill structure — Naming conventions

문서가 권장하는 Skill 이름 작성 컨벤션으로 가장 적절한 것은?

- (A) 가능한 한 일반적인 이름(`helper`, `utils`, `tools`)을 써서 재사용성을 높인다
- (B) gerund form(동사+-ing, 예: `processing-pdfs`, `analyzing-spreadsheets`)을 고려하되, name은 소문자/숫자/하이픈만 쓴다
- (C) reserved word를 포함하되 하이픈으로 구분(`claude-tools`)하면 허용된다
- (D) CamelCase와 밑줄을 섞어 가독성을 높인다(`Process_PDFs`)

<details>
<summary>정답·해설 보기</summary>

- 정답: B) gerund form(동사+-ing, 예: `processing-pdfs`, `analyzing-spreadsheets`)을 고려하되, name은 소문자/숫자/하이픈만 쓴다
- 해설: Naming conventions 섹션은 활동/능력을 명확히 드러내는 gerund form을 고려하라고 권한다. name은 소문자/숫자/하이픈만 허용된다. `helper`, `utils`, `tools` 같은 vague한 이름과 `claude-tools` 같은 reserved word 이름은 'Avoid' 목록에 있다.
- 문서 근거: Naming conventions: "Consider using gerund form (verb + -ing) for Skill names ... Good naming examples (gerund form): processing-pdfs, analyzing-spreadsheets ... Avoid: Vague names: helper, utils, tools ... Reserved words: anthropic-helper, claude-tools"

</details>

---

### Q8. [개념·intermediate] Core principles — Set appropriate degrees of freedom

데이터베이스 마이그레이션처럼 fragile하고 정확한 순서가 중요한 작업에 대해 문서가 권장하는 degree of freedom과 그 표현 방식은?

- (A) High freedom — 일반적 방향만 주고 Claude가 최선의 경로를 찾게 한다
- (B) Medium freedom — 파라미터가 있는 pseudocode/script로 약간의 변형을 허용한다
- (C) Low freedom — 정확한 script를 주고 명령을 수정하거나 플래그를 추가하지 말라고 지시한다
- (D) freedom 개념은 코드 없는 Skill에만 적용되므로 해당 없음

<details>
<summary>정답·해설 보기</summary>

- 정답: C) Low freedom — 정확한 script를 주고 명령을 수정하거나 플래그를 추가하지 말라고 지시한다
- 해설: operations이 fragile/error-prone하고 consistency가 critical하며 특정 sequence를 따라야 할 때는 Low freedom을 쓴다. 문서의 예시는 정확한 `python scripts/migrate.py --verify --backup`을 주고 'Do not modify the command or add additional flags'라고 못 박는다. 이는 '양쪽이 절벽인 좁은 다리' 비유에 해당한다.
- 문서 근거: Set appropriate degrees of freedom (Low freedom): "Run exactly this script: python scripts/migrate.py --verify --backup / Do not modify the command or add additional flags." / Analogy: "Narrow bridge with cliffs on both sides ... Provide specific guardrails and exact instructions (low freedom)."

</details>

---

### Q9. [시나리오·intermediate] Core principles — degrees of freedom (high freedom)

당신이 만드는 Skill의 작업은 'code review'다. 정답이 여러 개이고 맥락에 따라 최선의 접근이 달라진다. 문서에 따르면 이 Skill의 지시를 어느 정도의 freedom으로, 어떤 형태로 작성해야 하는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: High freedom으로 작성한다. 여러 접근이 유효하고 결정이 context에 의존하며 heuristic이 접근을 안내하는 경우이므로, 정확한 script 대신 text 기반의 일반적 단계(코드 구조 분석 → 잠재 버그/엣지케이스 점검 → 가독성/유지보수 개선 제안 → 프로젝트 컨벤션 준수 확인) 같은 general direction을 주고 Claude가 최선의 경로를 찾도록 신뢰한다('hazard 없는 열린 들판' 비유).
- 해설: code review는 문서가 직접 High freedom 예시로 든 작업이다. multiple approaches가 valid하고 decisions가 context에 의존할 때 text 기반 instruction(높은 자유도)을 쓴다. 'open field' 비유처럼 general direction만 주고 Claude를 신뢰한다.
- 문서 근거: Set appropriate degrees of freedom (High freedom): "Use when: Multiple approaches are valid / Decisions depend on context / Heuristics guide the approach" 및 Analogy: "Open field with no hazards ... Give general direction and trust Claude to find the best route (high freedom). Example: code reviews where context determines the best approach."

</details>

---

### Q10. [함정·intermediate] Core principles — Test with all models

"우리는 Opus에서 완벽히 동작하도록 Skill을 다듬었으니, Haiku나 Sonnet에서도 당연히 똑같이 잘 동작할 것"이라는 가정의 문제는 무엇인가?

- (A) 문제 없다. 상위 모델에서 동작하면 하위 모델에서는 항상 더 잘 동작한다
- (B) Skill 효과는 기반 모델에 의존하므로, Opus에서 완벽한 것이 Haiku에서는 더 많은 디테일(guidance)을 필요로 할 수 있다. 사용할 모든 모델로 테스트해야 한다
- (C) Skill instruction은 모든 모델에 동일하게 해석되므로, 가장 빠른 한 모델로만 테스트해 통과하면 나머지 모델도 보장된다
- (D) 약한 모델일수록 더 자세한 guidance가 필요하니, Haiku를 기준으로 맞추면 상위 모델에서는 오히려 과하게 장황해져 성능이 떨어진다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) Skill 효과는 기반 모델에 의존하므로, Opus에서 완벽한 것이 Haiku에서는 더 많은 디테일을 필요로 할 수 있다. 사용할 모든 모델로 테스트해야 한다
- 해설: Skill은 모델에 대한 'additions'이므로 효과가 기반 모델에 따라 달라진다. 문서는 Opus에 완벽한 것이 Haiku에는 더 많은 디테일이 필요할 수 있다고 명시하며, 여러 모델을 쓸 계획이면 모두에서 잘 동작하는 instruction을 목표로 하라고 한다.
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*
- 문서 근거: Test with all models you plan to use: "What works perfectly for Opus might need more detail for Haiku. If you plan to use your Skill across multiple models, aim for instructions that work well with all of them."

</details>

---

### Q11. [메커니즘·advanced] Progressive disclosure (참조 vs 인라인의 토큰/컨텍스트 경제)

동일한 API reference 내용을 SKILL.md 본문에 인라인으로 넣는 것과 별도 reference.md로 분리해 링크하는 것은 context 토큰 측면에서 어떻게 다른가? 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: 본문에 인라인으로 넣으면 Skill이 트리거되어 SKILL.md가 로드되는 순간 그 모든 토큰이 곧바로 context를 차지한다. 반면 별도 파일로 분리하면 그 파일은 Claude가 실제로 그 기능이 필요해 bash로 읽기 전까지 context 토큰을 0으로 소비하므로(no context penalty until accessed), 방대한 reference도 토큰 비용 없이 bundle해 둘 수 있다.
- 해설: Progressive disclosure와 Runtime environment의 핵심 경제다. 인라인은 즉시 비용이 발생하고, 분리된 reference 파일은 '실제로 읽힐 때까지' 토큰을 소비하지 않는다('No context penalty for large files'). 그래서 comprehensive resources(전체 API 문서, 큰 데이터셋)도 분리해 두면 비용 없이 bundle 가능하다.
> 🔁 *Q1과 거의 같은 개념 — 시간이 없으면 하나만 푼다.*
- 문서 근거: Runtime environment: "No context penalty for large files: Reference files, data, or documentation don't consume context tokens until actually read" / "Bundle comprehensive resources: Include complete API docs, extensive examples, large datasets; no context penalty until accessed"

</details>

---

### Q12. [개념·basic] Progressive disclosure / Token budgets (500 라인)

문서가 최적 성능을 위해 권장하는 SKILL.md 본문(body)의 길이 가이드는?

- (A) 500 lines 미만으로 유지하고, 이 한도에 근접하면 별도 파일로 분리한다
- (B) 정확히 1024 tokens 미만으로 유지하고, 이 한도를 넘으면 frontmatter 검증에서 거부된다
- (C) 100 lines 미만으로 유지하고, 한도에 근접하면 reference 파일로 분리한다
- (D) 본문 길이 제한은 없고, 관련 내용을 인라인으로 한곳에 모아 둘수록 Claude가 참조 파일을 덜 읽어도 되어 더 안정적이다

<details>
<summary>정답·해설 보기</summary>

- 정답: A) 500 lines 미만으로 유지하고, 이 한도에 근접하면 별도 파일로 분리한다
- 해설: Progressive disclosure patterns와 Token budgets 모두 SKILL.md body를 500 lines 미만으로 유지하고 한도에 근접하면 progressive disclosure 패턴으로 분리하라고 한다. 1024는 description의 문자 한도이지 본문 라인 한도가 아니다.
- 문서 근거: Token budgets: "Keep SKILL.md body under 500 lines for optimal performance. If your content exceeds this, split it into separate files using the progressive disclosure patterns described earlier."

</details>

---

### Q13. [함정·advanced] Avoid deeply nested references (참조 깊이)

한 Skill 작성자가 SKILL.md → advanced.md → details.md → 실제 정보 식으로 참조를 여러 단계로 체이닝했다. 문서에 따르면 이 구조의 무엇이 문제인가?

- (A) 문제 없다. 깊은 중첩은 context를 더 잘 절약하므로 권장된다
- (B) Claude는 다른 참조 파일에서 또 참조된 파일을 partial하게(예: head -100으로 preview) 읽을 수 있어 정보가 불완전해진다. 모든 참조는 SKILL.md에서 one level deep로 직접 링크해야 한다
- (C) 중첩이 깊으면 YAML frontmatter 검증을 통과하지 못한다
- (D) details.md가 자동으로 system prompt에 pre-load되어 토큰을 낭비한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) Claude는 다른 참조 파일에서 또 참조된 파일을 partial하게 읽을 수 있어 정보가 불완전해진다. 모든 참조는 SKILL.md에서 one level deep로 직접 링크해야 한다
- 해설: 문서는 참조된 파일에서 다시 참조된 파일을 만나면 Claude가 head -100 같은 명령으로 일부만 preview해 incomplete information이 될 수 있다고 경고한다. 따라서 모든 reference 파일은 SKILL.md에서 한 단계 깊이로 직접 링크해 필요 시 전체 파일을 읽도록 해야 한다.
- 문서 근거: Avoid deeply nested references: "Claude may partially read files when they're referenced from other referenced files. When encountering nested references, Claude might use commands like head -100 to preview content ... Keep references one level deep from SKILL.md."

</details>

---

### Q14. [개념·intermediate] Structure longer reference files with table of contents

100 라인이 넘는 reference 파일에 대해 문서가 권장하는 것과 그 이유는?

- (A) 파일을 100라인 단위로 잘라 여러 파일로 나눈다 — Claude가 한 번에 100라인만 읽기 때문
- (B) 파일 맨 위에 table of contents를 둔다 — partial read(preview)로도 Claude가 가용한 정보의 전체 범위를 볼 수 있기 때문
- (C) frontmatter에 line_count 필드를 추가한다 — 검증에 필요하기 때문
- (D) 모든 내용을 SKILL.md 본문으로 다시 옮긴다 — reference 파일은 100라인을 넘으면 안 되기 때문

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 파일 맨 위에 table of contents를 둔다 — partial read(preview)로도 Claude가 가용한 정보의 전체 범위를 볼 수 있기 때문
- 해설: 문서는 100라인이 넘는 reference 파일에는 맨 위에 table of contents를 두라고 권한다. Claude가 partial read로 preview할 때에도 available information의 full scope를 볼 수 있어 전체를 읽거나 특정 섹션으로 점프할 수 있다.
- 문서 근거: Structure longer reference files with table of contents: "For reference files longer than 100 lines, include a table of contents at the top. This ensures Claude can see the full scope of available information even when previewing with partial reads."

</details>

---

### Q15. [시나리오·intermediate] Common patterns — Conditional workflow / Tip (큰 워크플로 분리)

당신의 Skill에 단계가 매우 많고 복잡한 conditional workflow 여러 개가 SKILL.md 본문을 비대하게 만들고 있다. 문서의 Tip은 이런 경우 어떻게 하라고 조언하는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: workflow가 크거나 복잡해 단계가 많아지면 그것들을 별도 파일로 밀어 넣고(push into separate files), SKILL.md에서는 작업(task)에 따라 Claude가 해당 파일을 읽도록 지시하라고 조언한다. 즉 progressive disclosure 원칙대로 SKILL.md는 분기/네비게이션만 하고 상세 워크플로는 분리한다.
- 해설: Conditional workflow pattern 뒤의 Tip이 정확히 이 상황을 다룬다. 거대하고 복잡한 workflow는 별도 파일로 분리하고, Claude가 상황에 맞는 파일을 읽도록 지시하는 것이 progressive disclosure 설계와 일치한다.
- 문서 근거: Conditional workflow pattern (Tip): "If workflows become large or complicated with many steps, consider pushing them into separate files and tell Claude to read the appropriate file based on the task at hand."

</details>

---

### Q16. [함정·intermediate] Content guidelines — Avoid time-sensitive information

한 작성자가 "If you're doing this before August 2025, use the old API. After August 2025, use the new API."라고 SKILL.md에 적었다. 문서 기준으로 무엇이 문제이며 올바른 대안은?

- (A) 문제 없다. 날짜를 명시하면 Claude가 시점을 정확히 판단할 수 있어 권장된다
- (B) time-sensitive 정보는 시간이 지나면 틀려지므로 피해야 한다. 대신 현재 방법을 본문에 두고, deprecated된 것은 'Old patterns' 섹션(details/summary)에 historical context로 분리한다
- (C) 날짜 대신 정확한 시간(timestamp)을 쓰면 해결된다
- (D) old API와 new API를 모두 인라인으로 길게 설명하면 해결된다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) time-sensitive 정보는 시간이 지나면 틀려지므로 피해야 한다. 대신 현재 방법을 본문에 두고, deprecated된 것은 'Old patterns' 섹션에 historical context로 분리한다
- 해설: Avoid time-sensitive information 섹션은 'before/after August 2025' 같은 날짜 분기를 'will become wrong' 예시로 든다. 권장안은 'Current method'를 본문에 두고, 더 이상 지원되지 않는 것은 details/summary로 접은 'Old patterns' 섹션에 두어 본문을 어지럽히지 않으면서 historical context를 제공하는 것이다.
- 문서 근거: Avoid time-sensitive information: "Bad example: Time-sensitive (will become wrong): If you're doing this before August 2025... / Good example (use 'old patterns' section) ... The old patterns section provides historical context without cluttering the main content."

</details>

---

### Q17. [개념·basic] Content guidelines — Use consistent terminology

문서가 consistent terminology에 대해 권장하는 것은?

- (A) 같은 개념에 대해 'extract', 'pull', 'get', 'retrieve'를 번갈아 써서 표현을 풍부하게 한다
- (B) 하나의 용어를 골라 Skill 전체에서 일관되게 사용한다(예: 항상 'API endpoint', 항상 'field', 항상 'extract')
- (C) 용어 일관성은 코드가 있는 Skill에만 적용된다
- (D) 용어는 매 섹션마다 동의어로 바꿔야 Claude가 더 잘 이해한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 하나의 용어를 골라 Skill 전체에서 일관되게 사용한다
- 해설: Use consistent terminology 섹션은 하나의 용어를 골라 끝까지 쓰라고 한다. 'API endpoint/URL/route/path'를 섞거나 'extract/pull/get/retrieve'를 섞는 것은 Bad 예시다. 일관성이 Claude의 이해와 instruction 준수를 돕는다.
- 문서 근거: Use consistent terminology: "Choose one term and use it throughout the Skill ... Bad - Inconsistent: Mix 'extract', 'pull', 'get', 'retrieve' ... Consistency helps Claude understand and follow instructions."

</details>

---

### Q18. [메커니즘·advanced] Evaluation and iteration — Build evaluations first (eval 기반 반복 개선)

문서의 evaluation-driven development에서 evaluation을 '언제' 만들며, 그것이 Skill 개발 흐름을 어떻게 이끄는지 핵심 단계를 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: 광범위한 문서를 작성하기 '전에' evaluation을 먼저 만든다. 흐름은 (1) Skill 없이 대표 작업을 돌려 실패/누락 context로 gap을 식별 → (2) 그 gap을 테스트하는 시나리오 3개로 eval 작성 → (3) Skill 없는 baseline 측정 → (4) gap을 메우고 eval을 통과시킬 최소한의 instruction 작성 → (5) eval을 실행해 baseline과 비교하며 iterate. 이렇게 하면 상상한 문제가 아니라 실제 문제를 푸는 Skill이 된다.
- 해설: Build evaluations first 섹션이 이 순서를 명시한다. 핵심은 '문서 작성 전에 eval 먼저', 그리고 identify gaps → create evaluations(3개) → establish baseline → write minimal instructions → iterate의 5단계다. eval은 Skill 효과 측정의 source of truth다.
- 문서 근거: Build evaluations first: "Create evaluations BEFORE writing extensive documentation. ... 1. Identify gaps ... 2. Create evaluations: Build three scenarios ... 3. Establish baseline ... 4. Write minimal instructions ... 5. Iterate."

</details>

---

### Q19. [메커니즘·intermediate] Evaluation and iteration — Claude A vs Claude B 반복 모델

문서의 'Claude A / Claude B' 반복 개발 모델에서 각 인스턴스의 역할과 한 사이클의 흐름을 1~2문장으로 설명하라.

<details>
<summary>정답·해설 보기</summary>

- 정답: Claude A는 Skill을 설계·정제하도록 함께 작업하는 'expert' 인스턴스이고, Claude B는 그 Skill을 로드한 fresh 인스턴스로 실제 작업에서 Skill을 사용해 테스트하는 'agent'다. 한 사이클은 Claude B에게 실제 작업을 시켜 행동을 observe하고(어디서 막히는지·놓치는지), 그 관찰을 Claude A로 가져와 Skill을 개선한 뒤 다시 Claude B로 테스트하는 observe-refine-test 루프다.
- 해설: Develop Skills iteratively with Claude 섹션이 이 hierarchical 패턴을 설명한다. Claude A=Skill을 만들고 정제, Claude B=Skill을 써서 실제 일을 수행, 사람은 도메인 전문성 제공. 핵심은 가정이 아니라 '관찰된 실제 agent 행동'을 근거로 반복 개선한다는 점이다.
- 문서 근거: Develop Skills iteratively with Claude: "Work with one instance of Claude ('Claude A') to create a Skill that is used by other instances ('Claude B'). Claude A helps you design and refine instructions, while Claude B tests them in real tasks."

</details>

---

### Q20. [함정·intermediate] Evaluation and iteration — Claude가 Skill을 만드는 법 (Tip)

한 팀이 "Claude가 제대로 된 SKILL.md를 만들게 하려면 특별한 system prompt나 별도의 'writing skills' skill을 먼저 갖춰야 한다"고 믿는다. 문서는 이에 대해 뭐라고 하는가?

- (A) 맞다. 전용 'writing skills' skill 없이는 Claude가 frontmatter를 생성할 수 없다
- (B) 틀리다. Claude 모델은 Skill format과 structure를 natively 이해하므로, 특별한 system prompt나 'writing skills' skill 없이도 그냥 Skill을 만들어 달라고 하면 적절한 frontmatter와 본문을 갖춘 SKILL.md를 생성한다
- (C) 맞다. 다만 Opus에서만 가능하고 Haiku는 불가능하다
- (D) 맞다. Claude가 본문은 작성해 주지만 YAML frontmatter는 전용 'writing skills' skill 없이는 생성하지 못해 사람이 직접 채워야 한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 틀리다. Claude 모델은 Skill format과 structure를 natively 이해하므로, 특별한 system prompt나 'writing skills' skill 없이도 그냥 Skill을 만들어 달라고 하면 적절한 frontmatter와 본문을 갖춘 SKILL.md를 생성한다
- 해설: Tip 박스는 Claude가 Skill format/structure를 natively 이해하므로 특별한 system prompt나 'writing skills' skill이 필요 없다고 명시한다. 그냥 Skill을 만들어 달라고 하면 적절한 frontmatter와 body를 갖춘 SKILL.md를 생성한다.
- 문서 근거: Develop Skills iteratively (Tip): "Claude models understand the Skill format and structure natively. You don't need special system prompts or a 'writing skills' skill to get Claude to help create Skills."

</details>

---

### Q21. [시나리오·advanced] Evaluation and iteration — Observe how Claude navigates Skills

Skill을 관찰하니, Claude가 bundle해 둔 어떤 reference 파일에는 전혀 접근하지 않고, 반대로 다른 한 파일은 매번 반복해서 읽는다. 문서에 따르면 각 신호는 무엇을 시사하며 어떻게 대응해야 하는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: 전혀 접근하지 않는 파일(ignored content)은 불필요하거나 main instruction에서 제대로 신호되지 않은(poorly signaled) 것일 수 있으니, 제거하거나 참조를 더 명확/눈에 띄게 한다. 매번 반복해서 읽는 파일(overreliance)은 그 내용이 사실 main SKILL.md에 들어가야 함을 시사하므로 본문으로 옮기는 것을 고려한다. 핵심은 가정이 아니라 이런 관찰을 근거로 iterate하는 것이다.
- 해설: Observe how Claude navigates Skills 섹션이 정확히 이 두 신호를 다룬다. ignored content는 불필요하거나 신호 부족, overreliance는 해당 내용을 main SKILL.md로 올릴 신호다. 또한 missed connections(참조를 안 따라감)는 링크를 더 explicit/prominent하게 만들라는 신호다.
- 문서 근거: Observe how Claude navigates Skills: "Overreliance on certain sections: If Claude repeatedly reads the same file, consider whether that content should be in the main SKILL.md instead / Ignored content: If Claude never accesses a bundled file, it might be unnecessary or poorly signaled in the main instructions"

</details>

---

### Q22. [개념·basic] Anti-patterns — Windows-style paths

Skill 파일 경로 작성에 대해 문서가 명시한 anti-pattern과 권장은?

- (A) Windows에서는 backslash(`scripts\helper.py`)를 써야 한다
- (B) 항상 forward slash(`scripts/helper.py`)를 쓴다. Unix-style 경로는 모든 플랫폼에서 동작하지만 Windows-style은 Unix에서 에러를 낸다
- (C) 경로는 반드시 절대경로여야 하며 상대경로는 금지된다
- (D) 경로 구분자는 OS가 자동 변환하므로 무엇을 쓰든 무관하다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 항상 forward slash(`scripts/helper.py`)를 쓴다. Unix-style 경로는 모든 플랫폼에서 동작하지만 Windows-style은 Unix에서 에러를 낸다
- 해설: Avoid Windows-style paths 및 Runtime environment 모두 항상 forward slash를 쓰라고 한다. Unix-style 경로는 모든 플랫폼에서 동작하지만 backslash 경로는 Unix 시스템에서 에러를 유발한다.
- 문서 근거: Avoid Windows-style paths: "Always use forward slashes in file paths, even on Windows ... Unix-style paths work across all platforms, while Windows-style paths cause errors on Unix systems."

</details>

---

### Q23. [함정·basic] Anti-patterns — Avoid offering too many options

PDF 텍스트 추출 Skill에서 "pypdf, pdfplumber, PyMuPDF, pdf2image 중 아무거나 골라 쓰면 된다"처럼 여러 라이브러리를 나열하는 방식의 문제와 문서의 권장 대안은?

- (A) 문제 없다. 선택지를 많이 주면 Claude가 상황에 맞게 가장 좋은 걸 고른다
- (B) 선택지를 너무 많이 주면 혼란스럽다. 기본값 하나(pdfplumber)를 제시하고, 필요한 특수 상황(예: 스캔 PDF는 OCR로 pdf2image+pytesseract)에 대해서만 escape hatch를 둔다
- (C) 구체적 라이브러리는 언급하지 말고, 라이브러리 선택은 Claude의 판단에 맡겨 모델이 최신 생태계 지식으로 고르게 둔다
- (D) 네 가지를 모두 제시하되 각각의 장단점(속도, 정확도, 레이아웃 보존 등)을 표로 정리해 Claude가 상황에 맞춰 비교·선택하게 한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 선택지를 너무 많이 주면 혼란스럽다. 기본값 하나(pdfplumber)를 제시하고, 필요한 특수 상황에 대해서만 escape hatch를 둔다
- 해설: Avoid offering too many options 섹션은 여러 접근을 불필요하게 나열하지 말라고 한다. 권장은 default 하나를 주고(pdfplumber), OCR이 필요한 scanned PDF 같은 경우에만 대안(pdf2image+pytesseract)을 escape hatch로 제시하는 것이다.
- 문서 근거: Avoid offering too many options: "Bad example: Too many choices (confusing): 'You can use pypdf, or pdfplumber, or PyMuPDF, or pdf2image, or...' / Good example: Provide a default (with escape hatch): 'Use pdfplumber for text extraction ... For scanned PDFs requiring OCR, use pdf2image with pytesseract instead.'"

</details>

---

### Q24. [개념·intermediate] Advanced — body vs 별도 파일 vs script에 무엇을 넣을지 (utility scripts)

Claude가 직접 코드를 짤 수 있는데도 pre-made utility script를 bundle하면 좋은 이유로 문서가 드는 것은?

- (A) script는 system prompt에 항상 pre-load되어 항상 사용 가능하기 때문
- (B) 생성 코드보다 reliable하고, 코드를 context에 넣을 필요가 없어 토큰을 절약하며, 코드 생성 시간을 줄이고, 사용 간 consistency를 보장하기 때문
- (C) script는 description 없이도 자동으로 트리거되기 때문
- (D) script를 쓰면 SKILL.md 본문 500라인 제한이 사라지기 때문

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 생성 코드보다 reliable하고, 코드를 context에 넣을 필요가 없어 토큰을 절약하며, 코드 생성 시간을 줄이고, 사용 간 consistency를 보장하기 때문
- 해설: Provide utility scripts 섹션은 pre-made script의 이점을 (1) generated code보다 reliable, (2) token 절약(코드를 context에 안 넣음), (3) 시간 절약(코드 생성 불필요), (4) consistency 보장으로 나열한다. deterministic operation에는 Claude에게 코드 생성을 시키기보다 script를 선호하라고도 한다.
- 문서 근거: Provide utility scripts: "Benefits of utility scripts: More reliable than generated code / Save tokens (no need to include code in context) / Save time (no code generation required) / Ensure consistency across uses"

</details>

---

### Q25. [함정·intermediate] Advanced — Solve, don't punt / voodoo constants

한 Skill의 script가 `TIMEOUT = 47`, `RETRIES = 5`처럼 설명 없는 상수를 쓰고, 파일이 없으면 그냥 예외를 던져 "Claude가 알아서 처리하게" 둔다. 문서 기준으로 무엇이 잘못되었는가?

- (A) 문제 없다. Claude는 매우 똑똑해서 magic number와 실패를 모두 알아서 해결한다
- (B) 두 가지가 잘못됐다: (1) script는 punt하지 말고 에러 조건(FileNotFound 등)을 명시적으로 처리해야 하고, (2) 정당화·문서화되지 않은 'voodoo constant'(magic number)를 피하고 값의 근거를 self-document해야 한다
- (C) 상수에 주석만 달면 되고, 에러는 그대로 던져 Claude가 메시지를 읽고 처리하게 두는 punt가 오히려 권장되는 graceful degradation 방식이다
- (D) magic number 문제만 맞다: 상수는 모두 env var로 빼 설정 가능하게 만들어야 하지만, 에러 조건을 Claude에게 떠넘기는 것은 유연성을 주므로 문제가 아니다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 두 가지가 잘못됐다: (1) script는 punt하지 말고 에러 조건을 명시적으로 처리해야 하고, (2) 정당화·문서화되지 않은 'voodoo constant'를 피하고 값의 근거를 self-document해야 한다
- 해설: Solve, don't punt 섹션은 script가 에러 조건(FileNotFoundError, PermissionError 등)을 Claude에게 떠넘기지(punt) 말고 명시적으로 처리하라고 한다. 또한 설명 없는 magic number는 'voodoo constants'(Ousterhout's law)로, 값의 근거를 주석으로 self-document하라고 한다. '올바른 값을 모른다면 Claude는 어떻게 알겠는가'.
- 문서 근거: Solve, don't punt: "handle error conditions rather than punting to Claude ... Configuration parameters should also be justified and documented to avoid 'voodoo constants' (Ousterhout's law). If you don't know the right value, how will Claude determine it?" / Bad: "TIMEOUT = 47 # Why 47?"

</details>

---

### Q26. [시나리오·advanced] Advanced — Create verifiable intermediate outputs (plan-validate-execute)

스프레드시트를 근거로 PDF의 50개 form field를 갱신하라는 작업을 Claude에게 시킨다. 존재하지 않는 필드 참조, 충돌하는 값, 누락 같은 실수가 우려된다. 문서의 어떤 패턴을 어떻게 적용해야 하며 왜 효과적인가?

<details>
<summary>정답·해설 보기</summary>

- 정답: 'plan-validate-execute' 패턴을 적용한다. 즉 form filling workflow에 중간 changes.json(plan file)을 추가해 흐름을 analyze → create plan file → validate plan → execute → verify로 만들고, 변경을 적용하기 전에 script로 plan을 검증한다. 이는 변경 전에 문제를 잡고(catches errors early), machine-verifiable하며, 원본을 건드리지 않고 plan을 반복할 수 있고(reversible planning), 에러 메시지가 구체적 문제를 가리켜 debugging이 명확하기 때문에 효과적이다. (batch/destructive/high-stakes 작업에 적합)
- 해설: Create verifiable intermediate outputs 섹션이 정확히 이 시나리오(50개 필드 갱신)를 예로 든다. Claude가 먼저 structured plan을 만들고 script로 validate한 뒤 execute하는 plan-validate-execute로 에러를 조기에 잡는다. 효과 이유 4가지(early catch, machine-verifiable, reversible planning, clear debugging)와 사용 시점(batch, destructive, high-stakes)이 명시된다.
- 문서 근거: Create verifiable intermediate outputs: "The 'plan-validate-execute' pattern catches errors early ... add an intermediate changes.json file that gets validated before applying changes. The workflow becomes: analyze → create plan file → validate plan → execute → verify. ... When to use: Batch operations, destructive changes, complex validation rules, high-stakes operations."

</details>

---

### Q27. [함정·advanced] Advanced — Package dependencies (claude.ai vs Claude API)

한 Skill이 runtime에 npm/PyPI에서 패키지를 설치하고 GitHub repo를 pull하는 것에 의존한다. 이 Skill을 Claude API에서 쓰려 한다. 무슨 일이 일어나며 무엇을 가정한 것이 틀렸는가?

- (A) 문제 없다. claude.ai와 Claude API는 동일하게 네트워크 접근과 runtime 패키지 설치를 지원한다
- (B) Claude API는 network access가 없고 runtime 패키지 설치도 없으므로 실패한다. claude.ai는 npm/PyPI 설치와 GitHub pull이 가능하지만 API는 다르다는 점을 가정에서 놓쳤다
- (C) Claude API에서는 패키지가 무제한 설치되지만 claude.ai에서는 불가능하다
- (D) Claude API에는 network access가 없지만, SKILL.md에 의존성을 나열해 두면 runtime에 자동으로 pre-install되므로 그대로 동작한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) Claude API는 network access가 없고 runtime 패키지 설치도 없으므로 실패한다. claude.ai는 npm/PyPI 설치와 GitHub pull이 가능하지만 API는 다르다는 점을 가정에서 놓쳤다
- 해설: Package dependencies 섹션은 platform별 제약을 명시한다. claude.ai는 npm/PyPI 설치와 GitHub pull이 가능하지만, Claude API는 no network access, no runtime package installation이다. 따라서 필요한 패키지를 SKILL.md에 나열하고 code execution tool 문서에서 가용성을 확인해야 한다.
- 문서 근거: Package dependencies: "claude.ai: Can install packages from npm and PyPI and pull from GitHub repositories / Claude API: Has no network access and no runtime package installation"

</details>

---

### Q28. [함정·intermediate] Advanced — MCP tool references (정규화된 이름)

Skill에서 MCP 도구를 그냥 `bigquery_schema`, `create_issue`처럼 prefix 없이 부르면 어떤 문제가 생기며 올바른 방식은?

- (A) 문제 없다. MCP 도구는 prefix 없이 이름만으로 항상 식별된다
- (B) server prefix가 없으면, 특히 여러 MCP server가 있을 때 Claude가 도구를 찾지 못해 'tool not found' 에러가 날 수 있다. 항상 `ServerName:tool_name`(예: `BigQuery:bigquery_schema`) 형식의 fully qualified name을 써야 한다
- (C) prefix는 description에만 붙이고 본문에서는 짧은 이름을 써야 한다
- (D) MCP 도구는 SKILL.md에서 참조할 수 없고 script로만 호출해야 한다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) server prefix가 없으면, 특히 여러 MCP server가 있을 때 Claude가 도구를 찾지 못해 'tool not found' 에러가 날 수 있다. 항상 `ServerName:tool_name` 형식의 fully qualified name을 써야 한다
- 해설: MCP tool references 섹션은 항상 fully qualified name(`ServerName:tool_name`)을 쓰라고 한다. server prefix가 없으면 특히 여러 MCP server가 있을 때 Claude가 도구를 못 찾을 수 있다. 예: `BigQuery:bigquery_schema`, `GitHub:create_issue`.
- 문서 근거: MCP tool references: "always use fully qualified tool names to avoid 'tool not found' errors. Format: ServerName:tool_name ... Without the server prefix, Claude may fail to locate the tool, especially when multiple MCP servers are available."

</details>

---

### Q29. [메커니즘·intermediate] Advanced — utility scripts: execute vs read as reference (실행 모델)

utility script에 대해 Claude가 '실행(execute)'하는 경우와 '참조로 읽기(read as reference)'하는 경우는 토큰/context 관점에서 어떻게 다르며, 작성자는 이 의도를 어떻게 명확히 해야 하는가?

<details>
<summary>정답·해설 보기</summary>

- 정답: script를 execute하면 전체 내용을 context에 로드하지 않고 bash로 실행되며 오직 script의 output만 토큰을 소비한다. 반면 read as reference로 읽으면 그 파일 내용 자체가 context로 들어온다. 작성자는 의도를 명시해야 하는데, 대부분의 utility script는 더 reliable·efficient하므로 "Run analyze_form.py to extract fields"(execute)처럼, 복잡한 로직을 보여줄 때만 "See analyze_form.py for the extraction algorithm"(read)처럼 표현한다.
- 해설: Provide utility scripts와 Runtime environment가 이 구분을 다룬다. 실행은 full content를 로드하지 않고 output만 토큰을 쓰며('Scripts executed efficiently / Only the script's output consumes tokens'), 작성자는 execute인지 read인지 instruction에서 명확히 해야 한다. 대부분은 execution이 선호된다.
> 🔁 *Q24와 거의 같은 개념 — 시간이 없으면 하나만 푼다.*
- 문서 근거: Provide utility scripts: "Make clear in your instructions whether Claude should: Execute the script (most common): 'Run analyze_form.py to extract fields' / Read it as reference (for complex logic): 'See analyze_form.py for the field extraction algorithm'" / Runtime environment: "Utility scripts can be executed via bash without loading their full contents into context. Only the script's output consumes tokens"

</details>

---

### Q30. [개념·basic] Checklist for effective Skills (Testing)

문서의 'Checklist for effective Skills' 중 Testing 항목에 포함된 것은?

- (A) 최소 1개의 evaluation을 만들고 Opus로만 테스트한다
- (B) 최소 3개의 evaluation을 만들고 Haiku/Sonnet/Opus로 테스트하며 실제 사용 시나리오로 테스트한다
- (C) evaluation은 만들지 않아도 되며 production에서만 검증한다
- (D) Sonnet 한 모델로만 테스트하고 description은 1인칭으로 쓴다

<details>
<summary>정답·해설 보기</summary>

- 정답: B) 최소 3개의 evaluation을 만들고 Haiku/Sonnet/Opus로 테스트하며 실제 사용 시나리오로 테스트한다
- 해설: Checklist의 Testing 섹션은 (1) 최소 3개 evaluation 생성, (2) Haiku/Sonnet/Opus로 테스트, (3) 실제 사용 시나리오로 테스트, (4) 팀 피드백 반영(해당 시)을 요구한다.
> ⚠️ *버전 의존 정보 — 현재 Claude Code 문서 기준으로 재확인할 것.*
- 문서 근거: Checklist for effective Skills (Testing): "At least three evaluations created / Tested with Haiku, Sonnet, and Opus / Tested with real usage scenarios / Team feedback incorporated (if applicable)"

</details>

---

## 난이도/유형 분포

난이도: basic 9 · intermediate 15 · advanced 6 / 유형: 개념(concept-mcq) 10 · 메커니즘(mechanism) 6 · 시나리오(scenario) 4 · 함정(trap) 10 (총 30문항)
