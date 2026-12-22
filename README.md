# 8조 · Pinpoint

> 상명대 청년취업사관학교 X2 「프롬프트엔지니어링」 조별 프로젝트 저장소
> 첫 수업 날 이 README의 빈칸부터 채우세요.

## 한 줄 소개
실험하는 사람의 결과가 서로 다른 이유를 찾기 어려운 문제를 조건 비교와 근거 있는 확인 순서로 푼다.

## 조원과 역할
| GitHub 아이디 | 역할 | 맡은 기능 |
|---|---|---|
| dltofk0123-prog | 기획, UI | 두 결과 비교 화면, 빠진 기록 표시 화면 |
| hkgtgt87-rgb | 로직 | 확인 순서 규칙과 근거, 계산 확인 |

> 실명·연락처는 적지 않습니다(GitHub 아이디만).

## 링크
- 첫 화면(Day1, AI 앱 빌더):
- 배포 URL:
- 공유 시트 조 탭:

## 문서 (날마다 여기에 올립니다)
| 단계 | 폴더 | 올릴 것 | 올리는 날 |
|---|---|---|---|
| 기획 | `docs/1-plan/` | 프로젝트 카드, 시장조사 비교표, 문제 정의서 | Day1 |
| 요구사항 | `docs/2-prd/` | PRD, 제품 컨텍스트 문서 | Day2 |
| UX (UI 담당) | `docs/3-ux/` | 사용자 흐름, 화면 목록, 와이어프레임 | Day2 |
| UI (UI 담당) | `docs/4-ui/` | 레퍼런스 보드, 디자인 원칙, 시안 이미지 | Day2 |
| 설계 | `docs/5-spec/` | 기술 선택 기록, spec, plan, tasks(기능별 담당) | Day3 |
| 발표 | `docs/6-present/` | 중간점검·최종점검 슬라이드 PDF | Day2 · Day5 |
| 실행 기록 | `logs/` | 에이전트 실행 기록, 실패→수정 사례 | Day4~ |

### 올리는 방법
- **웹에서(코딩 몰라도 됨):** 폴더 열기 → `Add file` → `Upload files` 또는 `Create new file` → 아래 `Commit changes`
- **터미널에서:** `git add docs/ && git commit -m "docs: 문제 정의서" && git push`
- Google Docs·Slides로 만든 문서는 PDF나 Markdown으로 내려받아 올립니다.

## 규칙
- API 키, 비밀번호는 절대 올리지 않습니다. `.env`에만 쓰고, `.env`는 `.gitignore`에 들어 있습니다.
- 기능 하나 = 브랜치 하나 = PR 하나. `main`에 바로 올리지 않고 PR로 합칩니다(Day4부터).
