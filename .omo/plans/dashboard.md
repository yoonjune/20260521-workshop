# 멀티 에이전트 오케스트레이션 대시보드 구현

Source: dashboard-plan.md
Stack: HTML + CSS + JS (index.html 단일 파일, Google Fonts 허용)
Design: "터미널 컨트롤 센터" — Space Mono + IBM Plex Sans KR, #0a0e1a 딥 네이비, #00e5ff 사이언 액센트

## TODOs

- [x] Step 1: index.html 뼈대 + CSS 변수 + grid dot 배경 + 섹션 컨테이너
- [x] Step 2: 에이전트 카드 그리드 (AGENTS 배열, renderAgentCard, 스태거 페이드업, accent-bar)
- [x] Step 3: 작업 상태 목록 (TASKS 배열, 테이블 렌더링, 상태 배지, 필터 버튼)
- [x] Step 4: 핸드오프 흐름 SVG (노드 rect+text, HANDOFF_EDGES, 맥동 dash 애니메이션)
- [x] Step 5: 로그 패널 (LOG_ENTRIES, addLog 함수, 터미널 폰트, 타입별 색상)
- [x] Step 6: 메모 textarea + 로컬스토리지 저장/복원
- [x] Step 7: 모델 전략 체크리스트 (위원회형/리더형/전문가형, 사이언 글로우 선택)
- [x] Step 8: 에이전트 카드 클릭 상태 순환 + addLog 연동 + SVG 노드 색 업데이트
- [x] Step 9: 라이트/다크 테마 토글 (☾/☀, localStorage, 부드러운 transition)
- [x] Step 10: 전체 CSS Grid 레이아웃 마무리 + 헤더 완성 + 빈 상태 메시지 + favicon

## Final Verification Wave

- [x] F1: 배경 grid dot 패턴 + 폰트 Space Mono/IBM Plex Sans KR 확인
- [x] F2: 8개 카드 스태거 페이드업 + 맥동 SVG 엣지 동작 확인
- [x] F3: 필터/로그/메모/전략 선택 인터랙션 전체 동작 확인
- [x] F4: Inter/Roboto/보라 그라디언트 없음 확인
