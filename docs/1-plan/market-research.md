# 시장조사 비교표

조사일: 2026-12-22 (초안)

- `[추정]`은 출처에 직접 적혀 있지 않고 우리가 짐작한 것입니다.
- "확인" 칸은 조원이 출처를 직접 열어 보고 `맞음`, `틀림`, `확인 불가` 중 하나로 채웁니다.

| # | 서비스명 | 유형 | 핵심 기능 | 가격 | 쓸 사람 | 강점 | 약점 | 출처 URL | 확인 | 담당 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Antibiogo | 휴대폰 앱 | 배지 사진으로 억제대 지름을 재고 결과를 해석 | 무료 | 병원 검사실의 검사 담당자 | 인터넷 없이 사용, 유럽 의료기기 인증(CE) | 진단용이라 두 실험의 조건 비교는 소개에 없음. 연구용으로는 맞지 않을 수 있음 `[추정]` | https://www.antibiogo.org/ | 맞음 | dltofk0123-prog, hkgtgt87-rgb |
| 2 | AntibiogramJ | 컴퓨터 프로그램 (공개 소스) | 사진에서 억제대를 찾아 재고 분류 | 무료 (GPLv3) | 항생제 시험 사진을 재는 연구자 `[추정]` | Windows, Mac, Linux에서 사용 | 마지막 업데이트가 2019년 2월. 두 실험의 조건 비교는 소개에 없음 | https://sourceforge.net/projects/antibiogramj/ | 맞음 | dltofk0123-prog, hkgtgt87-rgb |
| 3 | Benchling AI | 연구노트에 포함된 AI | 과거 실험 찾기, 데이터 분석, 노트에서 빠진 내용과 실수 찾기(Notebook Check) | 학계 무료, 회사는 문의 | 바이오·제약 회사 연구원 | 연구노트에 쌓인 기록을 바로 활용 | Notebook Check는 노트를 한 번에 하나씩만 검사하고, 같은 노트도 결과가 달라질 수 있음 | https://www.benchling.com/ai <br> https://www.benchling.com/pricing <br> https://help.benchling.com/hc/en-us/articles/27659453707405-Notebook-Check | 맞음 | dltofk0123-prog, hkgtgt87-rgb |
| 4 | Sapio ELaiN | AI 연구노트 | 말로 요청해 과거 데이터 찾기, 시험 결과 분석, 실험 양식 만들기 | 문의 | 제약·바이오 연구실 `[추정]` | 연구노트와 분석을 한곳에서 처리 | 가격이 공개되어 있지 않음. 두 결과가 왜 다른지 찾는 기능은 소개에 없음 | https://www.sapiosciences.com/products/electronic-lab-notebook/ <br> https://www.sapiosciences.com/sapio-pricing/ | 맞음 | dltofk0123-prog, hkgtgt87-rgb |
| 5 | GraphPad Prism | 통계·그래프 프로그램 | 통계 분석, 그래프, 튀는 값 찾기 | 개인용 1년: 회사 $595, 학계 $265, 학생 $142 (Standard) | 실험 데이터를 분석하는 연구자 `[추정]` | 튀는 값을 정해진 통계 방법(Grubbs, ROUT)으로 찾음 | 숫자를 분석하는 도구라 빠진 실험 조건은 알려 주지 않음 `[추정]` | https://www.graphpad.com/how-to-buy <br> https://www.graphpad.com/guides/prism/latest/statistics/stat_identifying_outliers.htm | 맞음 | dltofk0123-prog, hkgtgt87-rgb |

## 우리의 차이

- 1, 2번은 "지름이 얼마인가"를 알려 줍니다. 우리는 "두 결과가 왜 다를 수 있고, 무엇부터 확인할지"를 알려 줍니다.
- 3번에도 빠진 기록을 찾는 기능이 있습니다. 그래서 "빠진 기록 찾기"만으로는 차이가 되지 않습니다. 우리는 **두 결과를 나란히 놓고** 달라졌거나 빠진 조건을 찾고, 항생제 시험에 맞춘 확인 순서를 근거와 함께 보여 줍니다.
- 3, 4번은 연구노트 프로그램 안에서 씁니다. 우리는 가입 없이 웹에서 바로 씁니다.
