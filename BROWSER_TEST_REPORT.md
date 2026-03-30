# 브라우저 자동 테스트 보고서 — Boarddeck

**테스트 일시**: 2026-03-30  
**도구**: Playwright MCP (Chromium)  
**대상**: `output/index.html` via `http://127.0.0.1:8080`  
**뷰포트**: 1400×900

---

## 테스트 결과 요약

| # | 테스트 항목 | 결과 | 비고 |
|---|-----------|------|------|
| 1 | 페이지 로드 + 콘솔 에러 | **PASS** | JS 에러 0건. favicon.ico 404만 존재 (무해) |
| 2 | 슬라이드 추가 / 템플릿 선택 | **PASS** | "새 슬라이드" 클릭 → 템플릿 모달(빈/2단/이미지우측) 정상 표시. "제목+본문 2단" 선택 시 3번째 슬라이드 생성, 필름스트립·미니맵 반영 확인 |
| 3 | 텍스트 블록 추가 / 편집 | **PASS** | "텍스트" 버튼 클릭 → 활성 슬라이드에 텍스트 생성. 더블클릭 → contentEditable=true. "Hello Presentation!" 입력 성공. 역할/정렬/레이어 인스펙터 표시 |
| 4 | 이미지 추가 | **PASS** | "이미지" 버튼 → 파일 선택기 오픈. PNG 업로드 성공. 비율 고정 체크박스·뒤로/앞으로 레이어 옵션 표시. 슬라이드·필름스트립에 이미지 반영 |
| 5 | 캔버스 줌 / 팬 | **PASS** | `+` 키 5회 → 55%→97% 줌인. `-` 키 8회 → 97%→39% 줌아웃. 줌 레이블 실시간 업데이트 |
| 6 | 프레젠테이션 모드 | **PASS** | "발표" 클릭 → 전체화면 오버레이. 슬라이드 번호 HUD(3/3). "이전" 클릭 → 2/3 이동. ESC → 정상 종료(present-root.on=false) |
| 7 | AI 텍스트 생성 | **PASS** | 모달 오픈. 주제="제품 런칭 소개", 청중="경영진" 입력. 생성 → "[경영진 브리핑] 제품 런칭 • 왜 지금인가 • 핵심 가치 제안 • 다음 단계" 출력. 청중 필드 반영 확인 |
| 8 | AI 레이아웃 추천 | **PASS** | 모달 오픈. "이 슬라이드에 적용" → 요소 위치 차이 감지 → "배치 덮어쓰기 확인" 2차 모달 표시. "덮어쓰기 적용" → "레이아웃 적용됨" 토스트 |
| 9 | 내보내기 (JSON / HTML) | **PASS** | JSON 저장 → `boarddeck-deck.json` 다운로드 확인. 읽기전용 HTML → `boarddeck-readonly.html` 다운로드 확인 |
| 10 | 키보드 단축키 / Undo | **PASS** | "?" 클릭 → 단축키 패널(14개 항목). Ctrl+Z → Undo 실행(Redo 버튼 활성화). ESC로 패널 닫기 |

---

## 전체 판정: 10/10 PASS

모든 핵심 기능이 Playwright 브라우저 환경에서 정상 동작함을 확인했습니다.

---

## 스크린샷 목록

| 파일 | 설명 |
|------|------|
| `test-screenshots/01-initial-load.png` | 초기 로드 화면 |
| `test-screenshots/02-slide-template-added.png` | 템플릿으로 3번째 슬라이드 추가 |
| `test-screenshots/03-text-editing.png` | 텍스트 인라인 편집 모드 |
| `test-screenshots/04-zoom-out.png` | 39% 줌아웃 상태 |
| `test-screenshots/05-presentation-mode.png` | 프레젠테이션 모드 |
| `test-screenshots/06-ai-text-generation.png` | AI 텍스트 생성 모달 |
| `test-screenshots/07-shortcut-help.png` | 단축키 도움말 패널 |
| `test-screenshots/08-image-uploaded.png` | 이미지 업로드 완료 |

---

## 콘솔 에러

- JS 런타임 에러: **0건**
- 리소스 에러: favicon.ico 404 (1건, 무해)

---

## 참고

- 이미지 드래그&리사이즈는 Playwright 마우스 이벤트 제약으로 수동 검증 권장
- 인쇄/PDF는 `window.print()` 호출이므로 자동 테스트에서는 대화상자까지만 확인 가능
- 모바일/태블릿 반응형은 별도 뷰포트 리사이즈 테스트 필요
