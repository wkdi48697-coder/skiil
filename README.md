# skiil — 내 Claude 스킬·플러그인 마켓플레이스

이 저장소는 Claude 플러그인 마켓플레이스입니다. 개인 계정과 회사 계정에서 같은 스킬을 함께 쓰려고 만들었습니다.

## 들어 있는 플러그인

| 플러그인 | 내용 | 출처 |
|---|---|---|
| `superpowers` | 브레인스토밍 → 설계 → 계획 → 서브에이전트 개발 → 코드 리뷰, TDD, 디버깅 스킬 15개 | [obra/superpowers](https://github.com/obra/superpowers) v7.0.2 (MIT 라이선스, © Jesse Vincent) |
| `document-skills` | Excel·Word·PowerPoint·PDF 만들기/편집 (xlsx, docx, pptx, pdf) | [anthropics/skills](https://github.com/anthropics/skills) (Apache-2.0) |
| `example-skills` | 스킬 만들기, 프론트엔드 디자인, 웹앱 테스트, MCP 서버 만들기, 사내 공지 글쓰기, 문서 공동작성, 테마·브랜드, 알고리즘 아트 등 12개 | 〃 |
| `academy-guide` | Claude 사용법 강좌·튜토리얼 추천 | 〃 |
| `discernment-nudge` | 답변 끝에 사실 확인용 후속 질문 2~3개 붙이기 | 〃 |
| `ui-ux-pro-max` | UI/UX 디자인 지식 DB(스타일 80, 색상 팔레트 194, 폰트 조합 74, 차트 25) + 디자인 시스템·브랜드·배너·슬라이드·UI 스타일링 스킬 7개 | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) v2.15.0 (MIT) |
| `caveman` | 군더더기 없이 짧게 답하는 모드(코드·명령어·오류문은 그대로) + 커밋·리뷰·압축 스킬 22개 | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) v5.1.0 (Apache-2.0, 공식 배포판 아님) |
| `taste-skill` | 기업 웹사이트를 고급스럽게 만드는 스킬(실제 브라우저 점검 포함, 이미지 자산 40MB) | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) v2.5.1 (MIT) |
| `humanize-korean` | AI가 쓴 한국어 글을 사람이 쓴 글처럼 윤문(번역투·AI 티 86개 패턴 점검) 스킬 4개 + 서브에이전트 | [epoko77-ai/im-not-ai](https://github.com/epoko77-ai/im-not-ai) v2.4.8 (MIT) |
| `k-skill` | 한국 생활·업무 스킬 135개(철도·버스 예매, 날씨, 법령·특허·공시 검색, 맞춤법, HWP 등) | [NomaDamas/k-skill](https://github.com/NomaDamas/k-skill) (MIT) |
| `web-design-guidelines` | 버셀 웹 인터페이스 가이드라인으로 UI 코드 점검(접근성·UX, 파일:줄 단위로 지적) | [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) (저장소에 라이선스 파일 없음) |
| `emil-design-eng` | Emil Kowalski의 디자인 엔지니어링 스킬 21개(애니메이션 곡선·시간·연출, 제스처, 모션 검토) | [emilkowalski/skills](https://github.com/emilkowalski/skills) (MIT) |
| `motion-library` | UI 모션 45가지 번호 사전(M01–M45). 번호로 부르면 사양대로 넣고, UI 작업 때 알맞은 모션을 골라 적용 | 직접 작성 |
| `store-cost-report` | 직영점 매출 대비 동원 배송(원가 비중) 분석과 상급자 보고 절차(계산 기준, 시점 효과 구분, 예상 질문) | 직접 작성 |

`document-skills`·`example-skills`·`academy-guide`·`discernment-nudge` 는 anthropics/skills 원본 스킬을 플러그인별 폴더로 나눠 담았습니다(각 스킬의 LICENSE.txt·THIRD_PARTY_NOTICES.md 포함). `claude-api` 는 이름에 예약어(claude)가 들어가 claude.ai에서 경고가 나서 뺐습니다. Claude 앱에는 xlsx·docx·pptx·pdf 스킬이 이미 기본으로 들어 있으니, `document-skills`는 Claude Code 등 기본 스킬이 없는 곳에서만 설치하세요.

## Claude에서 쓰는 방법

**claude.ai / Claude 데스크톱**
1. **Customize > Plugins**로 이동
2. 마켓플레이스 추가 → `wkdi48697-coder/skiil` 입력
3. `superpowers` 설치

**Claude Code (터미널)**
```
/plugin marketplace add wkdi48697-coder/skiil
/plugin install superpowers@wkdi-skills
```

## 구조

```
.claude-plugin/marketplace.json   ← 마켓플레이스 목록
plugins/
  superpowers/                    ← obra/superpowers 원본 그대로 (LICENSE 포함)
    .claude-plugin/plugin.json
    skills/
    hooks/
```

## 새 스킬 추가하기

`plugins/` 아래에 플러그인 폴더를 만들고(`.claude-plugin/plugin.json` + `skills/<이름>/SKILL.md`), `.claude-plugin/marketplace.json`의 `plugins` 목록에 한 줄 추가하면 됩니다.
