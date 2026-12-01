# 인수인계 문서 (HANDOVER)

> 이 저장소를 이어서 작업하는 사람(사람이든 AI든)을 위한 **단일 출발점**.
> 목적: 사용자가 그동안 준 피드백·선호를 지켜서 **같은 실수를 반복하지 않게** 하는 것.
> 함께 볼 것: [study/CONVENTIONS.md](study/CONVENTIONS.md)(형식 표준) · [CONTRIBUTING.md](CONTRIBUTING.md)(빌드 규칙)

---

## 0. 이 저장소가 뭔가
- **개발 학습 노트**(CS · ML · 그래픽스 · 언어 · 면접)를 마크다운으로 정리한 저장소.
- **Next.js(정적 내보내기) + Meta Astryx 디자인 시스템**으로 빌드해 **GitHub Actions → GitHub Pages**에 자동 배포. (2026-11에 VitePress에서 이전)
- 라이브: **https://mgj96.github.io/study-repo/**
- 소스: `github.com/mgj96/study-repo`
- 같은 md 하나가 **사이트 + NotebookLM 소스** 둘 다로 쓰인다.

---

## 1. ⭐ 사용자 선호 · 피드백 (가장 중요 — 반드시 지킬 것)

### 1-1. 콘텐츠 작성 스타일
- **쉽게 먼저(12살 눈높이) → 점점 깊게.** 어려운 용어는 비유·뜻풀이와 함께.
- **"장면 → 비유 → 도식 → 긴 서술"** 순으로 **기억에 남게** 쓴다. (뉴스처럼 스치는 요약 ❌)
  - 예: "그것이 피곤했다에서 그것은 누구?"로 궁금증을 던지고 풀어감.
- **중요도 판단**: 핵심 개념은 **상세히**(도식+긴 서술), 부수·단순 개념은 **짧게**. 모두를 똑같이 길게 쓰지 않는다.
- **개념 단위로**, 처음 보는 사용자 기준으로.
- **CS/암기성 답변은 3단 고정**: `① 결론·WHAT / ② 원리·HOW / ③ 확장·TRADE-OFF`.
- **딥다이브는 논문·검색 기반** — 발췌·인용 + 출처(저자·연도·arXiv/URL), **길이 제한 없음**(몇십 장 OK).
- **출처는 논문이 1차** — 원문을 직접 읽고(✔ 본문 / △ 초록만), 출처를 논문 / 공식 문서 / README·블로그(자체 보고)로 나눠 적는다. 자세한 규칙은 [study/CONVENTIONS.md](study/CONVENTIONS.md) «출처 원칙».

### 1-2. 도식(다이어그램)
- **Mermaid**로 원본 제작(외부 이미지는 저작권 이슈 → 안 씀). 코럴 테마 적용됨.
- **도식마다 바로 아래 "텍스트 설명" 한두 문장 필수** — Mermaid는 NotebookLM에서 그림이 안 보이므로 글로도 뜻이 통하게. (접근성 + NotebookLM 캡처)

### 1-3. NotebookLM
- **같은 md로 사이트+NotebookLM 둘 다 커버.** 상세 서술은 양쪽 다 이득.
- 각 페이지 위 **원문 링크 복사** 버튼(raw 주소)으로 넣는다. 부 합본은 `/bundle/<part1~5|appendix>.md` (빌드 때 자동 생성).

### 1-4. 정보 구조 (책 구조, 2026-11~)
- `study/book/` 아래 **서문 + 5부 17장 + 부록 A~E**. 장 하나 = 파일 하나, 길면 절(N.M)로 나눈다.
- 사이드바 = 책 목차 전체. 순서가 곧 이전/다음 순서. 자세한 규칙은 [study/CONVENTIONS.md](study/CONVENTIONS.md).
- 새 내용은 새 파일보다 **해당 장 안의 섹션**으로 넣는다.

### 1-5. 작업 방식
- **커밋/푸시는 사용자가 요청할 때.** "먼저 보여줘" 하면 파일만 만들고 내용을 채팅에 보여준 뒤 확인받는다. (단, 지금은 자동배포 흐름이라 대체로 커밋 진행 OK — 애매하면 물어볼 것)
- **큰 변경 후엔 빌드·배포를 확인**한다(아래 3장). 실패하면 로그 보고 고친다.

---

## 2. 🚫 반복하면 안 되는 실수 (이번 세션에서 실제로 겪음)
1. **마크다운 본문의 꺾쇠 `<`·HTML 태그** — Astryx Markdown은 HTML을 그리지 않는다(`<details>` 접기만 변환해서 지원). 제네릭·부등호는 항상 백틱: `` `List<Integer>` ``. (VitePress 시절엔 이게 빌드 실패 원인이었다.)
2. **수식** — `$...$`/`$$...$$`(LaTeX, MathJax). 가격 등 **단독 `$`는 `\$`로 이스케이프**.
3. **GitHub Pages 최초 활성화** — 워크플로 토큰으론 못 켠다. Settings→Pages→Source=**GitHub Actions**로 사람이 1회 수동 설정(이미 완료). `enablement:true`도 권한 없어 실패했었음.
4. **새 장/절 추가 시** `site/sidebar.mjs`의 `sidebar`(목차)와 `parts`(부 합본) 둘 다에 등록한다.
5. **파일 이동(`git mv`) 시** 참조 상대경로(`../`, `[x](x.md)`)도 함께 수정.
6. **헤드리스 브라우저 검증 한계** — 프로그램적 `scrollTo`는 scroll 이벤트를 안 쏘고, `requestAnimationFrame`은 멈춤. 시간 기반 기능은 `setInterval`로, 검증은 이벤트 수동 dispatch로. (labs의 초기 렌더도 rAF에 걸지 말 것 — 백그라운드 탭에서 "–"로 멈춘 실사례 있음)
7. **`study/` 밖 파일로의 상대 링크** — 사이트에는 `study/`만 올라간다. `../HANDOVER.md`처럼 밖을 가리키면 빌드 때 **GitHub 원문 링크로 자동 변환**된다. (VitePress 시절엔 dead link로 빌드 실패했었다.)
8. **개인정보 금지** — 이 저장소는 공개 배포된다. 이름·연락처·회사명·발주처를 노트에 넣지 않는다(이력 기반 문서는 기술 상황으로만 번역). 이력서 기반 비공개 자료는 저장소 밖 `~/Documents/interview-prep-private.md`.
9. **PowerShell 커밋 메시지** — here-string 안의 큰따옴표가 네이티브 인자 전달에서 깨질 수 있다. 커밋 메시지에 `"` 넣지 말 것.

---

## 3. 빌드·배포 파이프라인 (자동)
```
main에 push → GitHub Actions(.github/workflows/deploy.yml)
  → npm install (next, react, @astryxdesign/core, theme-neutral, katex, mermaid)
  → npm run docs:build (= study 정적 파일 복사 + next build site → site/out)
  → Pages 배포 → https://mgj96.github.io/study-repo/
```
- 상태: 저장소 **Actions 탭**. 빌드 실패 시 사이트는 이전 버전 유지.
- 로컬 미리보기(선택, Node 필요): `npm install` → `npm run docs:dev`. 큰 수정 후 `npm run docs:build`로 사전 검증 권장.
- 검증 팁: 배포 후 페이지에서 `document.querySelectorAll('.mermaid svg').length`, `mjx-container` 개수, 문법오류 등을 확인.

---

## 4. 저장소 구조
```
study/
├─ index.md                     홈(hero)
├─ README.md                    책 목차
├─ CONVENTIONS.md · writing-guide.md   형식·작성 표준
├─ book/
│  ├─ preface/                  서문
│  ├─ part1/ ~ part5/           본문 17장 (chNN-…, 절은 chNN-M-…)
│  └─ appendix/                 부록 a1~e4 (+ cs-qna.html)
└─ public/labs/                 자체완결 인터랙티브 실험 (cs-playground · iou-vs-boundary)
CONTRIBUTING.md                 빌드 규칙(편집 전 필독)
package.json / .github/workflows/deploy.yml
```

### 사이트 (site/ 폴더)
```
site/
├─ sidebar.mjs              책 목차(sidebar) + 부 합본 목록(parts)
├─ app/                     Next.js 페이지 (홈, 문서 [...slug])
├─ components/Shell.tsx     Astryx AppShell·TopNav·SideNav·검색(CommandPalette)·테마 전환
├─ components/DocView.tsx   Astryx Markdown 본문 + Outline 목차 + Mermaid·KaTeX·접기 + 원문 링크 복사
├─ lib/content.ts           study/ md 읽기, 링크 변환, details→접기, 검색 색인
└─ scripts/copy-static.mjs  study/public·*.html 복사 + 부 합본(/bundle/*.md) 생성
```
- 디자인: **Meta Astryx**(React 디자인 시스템, `theme-neutral`). 다크모드(시스템/라이트/다크 순환), Ctrl/⌘+K 검색(문서 제목·소제목), 오른쪽 목차, 이전/다음.
- 2026-11 책 구조 재편으로 URL이 `/book/...`로 바뀌었다(옛 링크는 의도적으로 정리하지 않음).
- VitePress 시절 기능(읽기 진행바·자동읽기·북마크 FAB)은 이전 때 **유지하지 않기로 결정**(사용자 확인). 음성 낭독(TTS)도 다시 넣지 말 것.

---

## 5. 다음 할 일 (남은 TODO)
research-log의 미처리 항목:
- ML: `RLHF/파인튜닝`, `파이썬 미니 신경망 구현(코드)`
- 그래픽스: `GLSL 실습`, `섀도우 매핑`, `전역조명(GI/AO)`, `BVH`, `AI 디노이징·DLSS`
- 각 개념 노트의 나머지 단원 상세화(중요도 판단하여) — 도식엔 항상 텍스트 설명.

---

## 6. 요약 (한 줄)
> **쉽게→깊게, 장면·비유·도식(+텍스트 설명), CS는 3단, 책 구조(들어가며→본문→정리 Q&A→다음으로).** 빌드는 `<`·`$`만 조심. 커밋 후 Actions 확인.

_최종 갱신: 2026-11-16 (책 구조 재편) · 이 문서를 최신으로 유지할 것(새 규칙·실수·기능은 여기 추가)._
