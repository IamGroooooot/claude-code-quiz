# Skill & Subagent 이해도 퀴즈 — 진행 가이드

> 목적: 동료들이 **skill의 동작 원리(메커니즘)를 이해한 채** 스킬을 만들게 하는 것.
> 모든 문항은 5개 공식 문서의 **실제 원문**에서만 출제했고, 각 문항에 정답·해설·**문서 근거(원문 인용)** 가 접이식으로 달려 있다.

---

## 진행 순서 (6단계)

실습 프로그램은 **"빈틈을 먼저 느끼게 → 채우게"** 순서로 간다. 사람이 자기가 모른다는 걸 깨달아야 문서가 꽂힌다.

1. **정답지(=이 퀴즈)를 먼저 확보** — "이해했다"의 정의를 못 박는 단계.
2. **진단** — 가르치기 전에 각자 즉석 스킬 하나 만들고 진단 퀴즈를 먼저 풀게 한다. "script 출력이 context에 쌓이지?"를 자신 있게 틀린다 → felt need 발생.
3. **문서별 게이트** — 의존 순서대로 가르치고 **그 문서 퀴즈만** 즉석 체크: `01 skills` → `02 best-practices` → `03 sub-agents` → `04 permissions`.
4. **자기 분야 스킬 제작** — 멘탈모델이 선 상태에서, "왜 이 파일을 body가 아니라 참조로 두는지"를 *설명하면서* 만든다.
5. **eval 도입** — `05 evaluating-skills`를 "읽는 문서"가 아니라 *자기 스킬 eval을 직접 쓰는 도구*로 사용.
6. **리믹스** — 서로 스킬을 바꿔 상대 eval을 돌리고, 거기서 드러난 오해를 퀴즈로 되짚는다.

> 퀴즈는 **기말고사가 아니라 게이트**다. 2단계(진단)와 3단계(문서별 체크)에서 같은 파일을 두 번 쓴다 — 처음엔 빈틈 노출용, 두 번째는 통과 확인용.

---

## 파일 목록

| 순서 | 파일 | 문항 | 함정 | 메커니즘 | 핵심 주제 |
|---|---|---|---|---|---|
| 01 | [01-skills.md](01-skills.md) | 35 | 8 | 9 | 무엇이 언제 context에 로드되는가, script `executed-not-loaded`, dynamic injection |
| 02 | [02-best-practices.md](02-best-practices.md) | 30 | 10 | 6 | progressive disclosure, description 작성, body/참조/script 분배 |
| 03 | [03-sub-agents.md](03-sub-agents.md) | 36 | 10 | 8 | context 격리, 정의(frontmatter), 자동 위임, preload, resume |
| 04 | [04-permissions.md](04-permissions.md) | 34 | 12 | 6 | allow/ask/deny 우선순위, permission mode, 규칙 표기, settings 우선순위 |
| 05 | [05-evaluating-skills.md](05-evaluating-skills.md) | 26 | 5 | 6 | eval의 정의·필요성, 실패에서 세트 만들기, eval→개선→재eval 루프 |

**합계: 161문항 (함정 45 · 메커니즘 35)** · 본문 한국어 + 기술 용어 영어 · 정답은 `<details>`로 접힘(먼저 풀고 펼쳐 채점).

---

## 진행자용 "반드시 통과해야 할" 멘탈 모델 척추

동료가 이 몇 개를 *틀린 채로 자신 있으면* 게이트 미통과. (모두 문서 원문 기반)

- **context 로딩 계층**: skill **description은 항상** context에 있고(무엇이 available한지 알려주려고), **SKILL.md body는 invoke될 때만**, 대용량 **참조 파일은 필요할 때만** 별도 로드. → progressive disclosure의 핵심.
- **script는 `executed, not loaded`**: 번들 스크립트의 *소스*는 context를 차지하지 않는다. Claude는 실행만 하고 orchestration만 한다. (큰 스크립트라 토큰을 먹는다 ❌)
- **dynamic injection(`` !`cmd` ``)은 전처리**: Claude가 보기 *전에* 실행되어 **출력이** placeholder를 대체. Claude는 명령이 아니라 *데이터*만 본다. (인식 규칙: `!`는 줄 시작/공백 직후만 — `KEY=!`cmd``는 literal로 남음)
- **subagent는 별도 context window**: 중간 작업은 메인 context를 채우지 않고 **최종 결과만** 반환. 자동 위임은 **description**으로 결정. preloaded skill은 startup에 *full content* 주입(일반 세션과 다름).
- **permission은 deny 우선**: `deny` > `ask` > `allow`. mode(default/acceptEdits/plan/bypassPermissions)와 규칙 표기(`Bash(npm run test:*)`, 경로 패턴), settings 우선순위(local > project > user 류)를 구분.
- **eval은 description/body를 데이터로 고치는 루프**: 스킬이 *트리거되는가* + *옳은 결과를 내는가*를 측정해 반복 개선.

---

## 사용 팁

- **출제 분할**: 한 문서가 30~36문항이라 한 번에 다 풀면 지친다. 각 문서를 **basic(워밍업) → intermediate(게이트) → advanced(심화)** 로 잘라 세 라운드로.
- **함정문항 우선**: 시간이 없으면 `[함정·*]`만 먼저 풀려도 오개념의 절반은 잡힌다.
- **메커니즘 서술형은 말로**: `[메커니즘·*]`은 객관식이 아니다 — 구두로 "어떻게 동작하는지" 설명하게 하면 cargo-cult가 바로 드러난다.
- **재퀴즈**: 같은 문서를 진단(2단계)과 통과(3단계)에 두 번 쓰되, advanced 문항은 통과 단계에서만.
