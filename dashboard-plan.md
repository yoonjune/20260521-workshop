# 멀티 에이전트 오케스트레이션 대시보드 - 구현 계획

> **스택**: HTML + CSS + JS 단일 파일 (`index.html`) — 외부 CDN·프레임워크 없음 (Google Fonts 제외)
> **대상 에이전트**: 8명 (orchestrator, dashboard-planner, state-data-designer, designer, coding-instructor, workshop-helper, test-engineer, code-reviewer)
> **단위**: 단계별 10~20분, 소형 모델이 단독 완수 가능한 범위

---

## 🎨 디자인 방향 (frontend-design SKILL 기반)

> **구현 전에 반드시 읽을 것. 코드보다 먼저 미적 방향을 확정한다.**

### Aesthetic Direction: "터미널 컨트롤 센터"

에이전트 오케스트레이션은 "복잡한 시스템을 사람이 이해하는 인터페이스"가 핵심이다.
군더더기 없이 정보를 압축하되, **깊은 밤 미션 컨트롤에서 작전을 지휘하는 분위기**를 만든다.

| 항목 | 결정 | 이유 |
|---|---|---|
| **톤** | Dark industrial / Tactical HUD | 에이전트 "지휘소" 느낌. 밝은 배경은 맥락과 어울리지 않는다 |
| **배경** | `#0a0e1a` (딥 네이비) + 미세한 grid dot 패턴 | 단색 금지. 격자 패턴이 "데이터 공간" 느낌을 준다 |
| **메인 폰트** | `Space Mono` (monospace) — 헤더·레이블·배지 | 터미널 감성, 에이전트 ID가 코드처럼 읽힌다 |
| **바디 폰트** | `IBM Plex Sans KR` — 한글 본문, 설명 텍스트 | Space Mono와 대비되는 가독성, 한글 지원 |
| **포인트 컬러** | `#00e5ff` (사이언 네온) | 어두운 배경에 날카로운 액센트. 상태 활성·강조에 사용 |
| **상태 색상** | 대기 `#4a5568` / 진행 `#00e5ff` / 검토 `#f6c90e` / 완료 `#38f075` / 막힘 `#ff4466` | 트래픽 라이트 + 사이버펑크 팔레트 |
| **카드 배경** | `rgba(255,255,255,0.04)` + `1px solid rgba(0,229,255,0.15)` | glassmorphism 극소량. 깊이감만 준다 |
| **모션** | 페이지 로드 시 카드 스태거 페이드업 (`animation-delay: 0.05s * i`) | 로드 1회만 화려하게, 이후 조용히 |
| **UNFORGETTABLE 한 가지** | 핸드오프 흐름도의 **맥동하는 엣지 애니메이션** — 활성 에이전트로 향하는 화살표가 살아 숨쉰다 | |

### 절대 하지 않을 것

- `Inter`, `Roboto`, `Arial`, system-ui 사용 금지
- 보라색 그라디언트 + 흰 배경 조합 금지
- 기본 `border: 1px solid #ccc` 카드 금지
- `box-shadow: 0 2px 4px rgba(0,0,0,0.1)` 같은 무난한 그림자 금지
- 배경 단색 금지 (반드시 텍스처 또는 패턴)

### 폰트 로드 (Google Fonts — 유일한 외부 리소스)

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Mono:wght@400;700&family=IBM+Plex+Sans+KR:wght@300;400;500&display=swap" rel="stylesheet">
```

### CSS 변수 기준값

```css
:root {
  --bg:         #0a0e1a;
  --bg-card:    rgba(255,255,255,0.04);
  --border:     rgba(0,229,255,0.15);
  --accent:     #00e5ff;
  --accent-dim: rgba(0,229,255,0.2);
  --text:       #c8d6e5;
  --text-dim:   #4a5568;
  --mono:       'Space Mono', monospace;
  --sans:       'IBM Plex Sans KR', sans-serif;

  /* 상태 색상 */
  --s-idle:     #4a5568;
  --s-running:  #00e5ff;
  --s-review:   #f6c90e;
  --s-done:     #38f075;
  --s-blocked:  #ff4466;
}
```

---

## 화면 구성 요약

```
┌─────────────────────────────────────────────────────────┐
│  헤더: [●] AGENT CONTROL  ·  상태 요약  ·  ☾ 테마 토글  │
│  (Space Mono, 사이언 accent 라인, grid dot 배경)         │
├────────────────────┬────────────────────────────────────┤
│  에이전트 카드 목록 │  작업 상태 목록                    │
│  (8개 카드 그리드)  │  (테이블 + 상태 배지 + 필터)       │
│  스태거 페이드업   │                                    │
├────────────────────┴────────────────────────────────────┤
│  핸드오프 흐름 시각화 (SVG — 맥동 엣지 애니메이션)        │
├──────────────────────┬──────────────────────────────────┤
│  로그/메모 패널       │  모델 전략 체크리스트             │
│  (터미널 폰트 로그 + │  (위원회형 / 리더형 / 전문가형)   │
│   로컬스토리지 메모) │                                   │
└──────────────────────┴──────────────────────────────────┘
```

---

## 데이터 모델

```js
const STATUS = { IDLE: '대기', RUNNING: '진행 중', REVIEW: '검토 중', DONE: '완료', BLOCKED: '막힘' };

const AGENTS = [
  { id: 'orchestrator',        name: '오케스트레이터',     role: '조율/판단',        status: STATUS.IDLE, temperature: 0.2, canTask: true },
  { id: 'dashboard-planner',   name: '대시보드 기획자',    role: '화면 기획',        status: STATUS.IDLE, temperature: 0.3 },
  { id: 'state-data-designer', name: '상태/데이터 설계자', role: '상태/데이터 설계', status: STATUS.IDLE, temperature: 0.3 },
  { id: 'designer',            name: '기깔나는 디자이너',  role: '시각 설계',        status: STATUS.IDLE, temperature: 0.7 },
  { id: 'coding-instructor',   name: 'AI 코딩 강사',      role: '단계별 강의',      status: STATUS.IDLE, temperature: 0.4 },
  { id: 'workshop-helper',     name: '실습 진행 도우미',   role: '실습 도우미',      status: STATUS.IDLE, temperature: 0.3, canBash: true },
  { id: 'test-engineer',       name: '테스트 엔지니어',    role: '테스트 검증',      status: STATUS.IDLE, temperature: 0.2, canBash: true },
  { id: 'code-reviewer',       name: '코드 리뷰어',        role: '코드 리뷰',        status: STATUS.IDLE, temperature: 0.2 },
];
```

---

## 구현 단계

### Step 1 — HTML 뼈대 + 디자인 토대
**소요 시간**: 15분

**구현 내용**:
- `index.html` 생성, Google Fonts `<link>` 추가 (Space Mono + IBM Plex Sans KR)
- `:root` CSS 변수 전체 선언 (위 기준값 그대로)
- `body` 배경: `var(--bg)` + grid dot 패턴
- `[data-theme="dark"]` / `[data-theme="light"]` 변수 분기 준비
- 4개 섹션 빈 컨테이너 + 헤더 구조

**완료 확인**: 브라우저에서 딥 네이비 배경에 미세한 격자 점이 보이고, 폰트가 Space Mono로 표시된다.

**코드 힌트**:
```css
body {
  background-color: var(--bg);
  background-image: radial-gradient(rgba(0,229,255,0.07) 1px, transparent 1px);
  background-size: 24px 24px;
  font-family: var(--sans);
  color: var(--text);
}
#header h1 { font-family: var(--mono); letter-spacing: 0.15em; color: var(--accent); }
```

---

### Step 2 — 에이전트 카드 정적 렌더링
**소요 시간**: 15분

**구현 내용**:
- `AGENTS` 배열 선언
- 카드 HTML 생성 함수 `renderAgentCard(agent)`
- 카드: `var(--bg-card)`, `1px solid var(--border)`, 좌측 상단 코너에 `var(--accent)` 2px accent bar
- 상태 배지: `font-family: var(--mono)`, 소문자, 둥근 pill 형태
- `animation-delay: calc(var(--i) * 0.05s)` 스태거 페이드업
- `temperature` 값은 우측 하단 dim 텍스트로 표시

**완료 확인**: 8개 카드가 차례로 아래에서 위로 페이드업하며 나타나고, 사이언 테두리가 보인다.

**코드 힌트**:
```js
function renderAgentCard(agent, i) {
  return `<div class="agent-card" data-id="${agent.id}" style="--i:${i}">
    <div class="accent-bar"></div>
    <span class="badge s-${agent.id.replace('-','_')}">${agent.status}</span>
    <h3>${agent.name}</h3>
    <p class="role">${agent.role}</p>
    <small class="temp">t=${agent.temperature}</small>
  </div>`;
}
```
```css
.agent-card {
  animation: fadeUp 0.4s ease both;
  animation-delay: calc(var(--i) * 0.05s);
}
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(12px); }
  to   { opacity: 1; transform: translateY(0); }
}
.accent-bar { width: 2px; height: 100%; background: var(--accent); position: absolute; left: 0; top: 0; }
```

---

### Step 3 — 작업 상태 목록 (테이블 + 필터)
**소요 시간**: 15분

**구현 내용**:
- `TASKS` 샘플 배열 선언
- 테이블: `font-family: var(--mono)` 헤더, `var(--sans)` 본문
- 테이블 행 hover: `background: var(--accent-dim)` 미세 하이라이트
- 필터 버튼: 활성 시 `border-bottom: 2px solid var(--accent)` (밑줄 액센트만)

**완료 확인**: 테이블이 어두운 배경에 녹아들고, hover 시 사이언 반투명 하이라이트가 뜬다.

**코드 힌트**:
```css
.filter-btn.active { border-bottom: 2px solid var(--accent); color: var(--accent); }
tr:hover           { background: var(--accent-dim); }
```

---

### Step 4 — 핸드오프 흐름 시각화 (SVG + 맥동 애니메이션)
**소요 시간**: 20분

**구현 내용**:
- 에이전트 노드: SVG `<rect>` (fill: var(--bg-card), stroke: var(--border))
- 활성 노드: stroke → `var(--accent)`, `filter: drop-shadow(0 0 6px #00e5ff)`
- 화살표 엣지: `<path>` + `<marker>` arrowhead
- 활성 엣지: `stroke-dasharray` + `stroke-dashoffset` 애니메이션 (맥동 흐름)

**완료 확인**: 흐름도 화살표가 활성 에이전트 방향으로 대시가 흐르듯 움직인다.

**코드 힌트**:
```css
.edge-active {
  stroke: var(--accent);
  stroke-dasharray: 6 4;
  animation: dash 1.2s linear infinite;
}
@keyframes dash {
  to { stroke-dashoffset: -20; }
}
```

---

### Step 5 — 로그 패널 (터미널 스타일 로그)
**소요 시간**: 15분

**구현 내용**:
- 패널 배경: `var(--bg)`, 얇은 `var(--border)` 테두리
- 로그 텍스트: `font-family: var(--mono)`, `font-size: 0.75rem`
- 타입별 색상: info→`var(--text-dim)`, warn→`var(--s-review)`, error→`var(--s-blocked)`
- 타임스탬프: `color: var(--accent)`, 에이전트 ID: `color: var(--s-done)`
- 새 항목 추가 시 최상단에 슬라이드인 (`translateY(-4px)` → `translateY(0)`)

**완료 확인**: 로그가 터미널 출력처럼 보이고, 에러 줄은 빨간색으로 튄다.

**코드 힌트**:
```js
function formatLog(entry) {
  return `<div class="log-entry log-${entry.type}">
    <span class="log-ts">${entry.timestamp}</span>
    <span class="log-agent">[${entry.agentId}]</span>
    <span class="log-msg">${entry.message}</span>
  </div>`;
}
```

---

### Step 6 — 메모 입력 (로컬스토리지)
**소요 시간**: 10분

**구현 내용**:
- `<textarea>`: `font-family: var(--mono)`, `background: transparent`, `border: 1px solid var(--border)`, `color: var(--text)`
- 저장 버튼: `border: 1px solid var(--accent)`, `color: var(--accent)`, hover 시 background fill
- 로컬스토리지 저장/복원

**완료 확인**: textarea가 배경에 녹아드는 터미널 느낌이고, 저장 버튼이 사이언 아웃라인으로 보인다.

**코드 힌트**:
```css
textarea {
  background: transparent;
  border: 1px solid var(--border);
  color: var(--text);
  font-family: var(--mono);
  resize: vertical;
}
.btn-save:hover { background: var(--accent); color: var(--bg); }
```

---

### Step 7 — 모델 전략 체크리스트
**소요 시간**: 15분

**구현 내용**:
- 3가지 전략 카드: 위원회형·리더형·전문가형
- 비선택: dim border, 선택: `border: 1px solid var(--accent)` + `box-shadow: 0 0 12px var(--accent-dim)`
- 전략명: `font-family: var(--mono)`, 대문자
- 장단점: pros → `var(--s-done)` 색, cons → `var(--s-blocked)` 색

**완료 확인**: 선택된 전략 카드가 사이언 글로우로 강조된다.

**코드 힌트**:
```css
.strategy-card.selected {
  border-color: var(--accent);
  box-shadow: 0 0 12px var(--accent-dim);
}
.pros { color: var(--s-done); }
.cons { color: var(--s-blocked); }
```

---

### Step 8 — 에이전트 상태 인터랙션
**소요 시간**: 15분

**구현 내용**:
- 카드 클릭 → 상태 순환 (대기→진행 중→검토 중→완료→막힘→대기)
- 상태 변경 시 `addLog()` 호출
- 진행 중 상태 카드: `border-color: var(--accent)` + 미세 glow
- SVG 노드 색상 연동 업데이트

**완료 확인**: 카드 클릭 시 배지와 테두리 색이 동시에 바뀌고, 로그에 이벤트가 기록된다.

**코드 힌트**:
```js
const STATUS_COLOR = { '진행 중': 'var(--s-running)', '완료': 'var(--s-done)', '막힘': 'var(--s-blocked)' };
card.style.setProperty('--border', STATUS_COLOR[agent.status] ?? 'var(--border)');
```

---

### Step 9 — 라이트모드 토글
**소요 시간**: 10분

**구현 내용**:
- 라이트모드 CSS 변수: `--bg: #f0f4f8`, `--text: #1a202c`, 사이언 → `#0077cc`
- 헤더 토글 버튼: `☾` / `☀` 이모지 사용
- 전환 시 `body { transition: background-color 0.3s, color 0.3s }` 부드러운 전환
- 선택 값 로컬스토리지에 저장

**완료 확인**: 토글 클릭 시 전체 테마가 부드럽게 전환되고, 새로고침 후 유지된다.

---

### Step 10 — 전체 레이아웃 마무리
**소요 시간**: 20분

**구현 내용**:
- CSS Grid 전체 레이아웃 최종 조정
- 헤더: 좌측 로고 텍스트 + 중앙 상태 요약 pill + 우측 토글
- 빈 상태 메시지: dim 텍스트 + 점선 테두리
- `<title>`: "AGENT CONTROL v1.0", favicon: 🤖 emoji

**완료 확인**: 전체 화면이 미션 컨트롤 느낌으로 완성된다. 빈 상태도 어색하지 않다.

**코드 힌트**:
```html
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg'><text y='32' font-size='32'>🤖</text></svg>">
```

---

## 보강 항목 반영 여부

| 항목 | 반영 | 단계 |
|---|---|---|
| 에이전트 흐름 화살표 시각화 | ✅ | Step 4 |
| 맥동 엣지 애니메이션 (UNFORGETTABLE) | ✅ | Step 4 |
| 실시간 타임스탬프 로그 | ✅ | Step 5 |
| 상태별 필터링 | ✅ | Step 3 |
| 라이트/다크 테마 토글 | ✅ | Step 9 |
| 로컬스토리지 기반 메모 저장 | ✅ | Step 6 |
| 스태거 페이드업 애니메이션 | ✅ | Step 2 |

---

## 파일 구조

```
20260521-workshop/
├── index.html          ← 단일 파일 (HTML + <style> + <script>)
├── dashboard-plan.md   ← 이 문서
├── agent-team.md
├── AGENTS.md
├── role-card.md
└── .opencode/
    └── agents/
        ├── orchestrator.md
        ├── dashboard-planner.md
        ├── state-data-designer.md
        ├── designer.md
        ├── coding-instructor.md
        ├── workshop-helper.md
        ├── test-engineer.md
        └── code-reviewer.md
```

---

## 수용 테스트 체크리스트

- [ ] 배경이 딥 네이비 + grid dot 패턴이다 (단색 아님)
- [ ] 폰트가 Space Mono (헤더/배지) + IBM Plex Sans KR (본문)이다
- [ ] 8개 카드가 스태거 페이드업으로 나타난다
- [ ] 핸드오프 흐름도 화살표가 활성 구간에서 맥동한다
- [ ] 상태 배지 5종이 정의된 색상 팔레트를 사용한다
- [ ] 작업 목록 필터 버튼이 동작한다
- [ ] 로그 패널이 터미널 폰트로 표시된다
- [ ] 메모 저장 후 새로고침해도 유지된다
- [ ] 모델 전략 카드 선택 시 사이언 글로우가 표시된다
- [ ] 카드 클릭 시 상태가 변경되고 로그에 기록된다
- [ ] 라이트/다크 테마 전환이 부드럽게 동작한다
- [ ] Inter / Roboto / 보라 그라디언트가 없다
