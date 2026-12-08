# skiil — 내 Claude 스킬·플러그인 마켓플레이스

이 저장소는 Claude 플러그인 마켓플레이스입니다. 개인 계정과 회사 계정에서 같은 스킬을 함께 쓰려고 만들었습니다.

## 들어 있는 플러그인

| 플러그인 | 내용 | 출처 |
|---|---|---|
| `superpowers` | 브레인스토밍 → 설계 → 계획 → 서브에이전트 개발 → 코드 리뷰, TDD, 디버깅 스킬 15개 | [obra/superpowers](https://github.com/obra/superpowers) v7.0.2 (MIT 라이선스, © Jesse Vincent) |
| `example-skills` | internal-comms(사내 공지·보고 글쓰기), webapp-testing(웹앱 화면 자동 테스트) | [anthropics/skills](https://github.com/anthropics/skills) (Apache-2.0) |
| `ui-ux-pro-max` | UI/UX 디자인 지식 DB(스타일 80, 색상 팔레트 194, 폰트 조합 74, 차트 25) + design-system, ui-styling | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) v2.15.0 (MIT) |

### 정리하면서 뺀 것 (2026-12-08)
- Claude 앱 기본 스킬과 겹침: xlsx·docx·pptx·pdf(document-skills), skill-creator, frontend-design
- 업무와 무관: algorithmic-art, slack-gif-creator, canvas-design, theme-factory, brand-guidelines(Anthropic 브랜드용), mcp-builder, academy-guide
- 다른 기능과 겹침: doc-coauthoring·web-artifacts-builder(Claude 문서·아티팩트 기능), ui-ux-pro-max의 slides(Slides 기능)·brand·banner-design·design(외부 AI 로고 생성 API 필요), discernment-nudge(모든 답변에 질문을 덧붙임)
- claude-api: 스킬 이름의 예약어(claude) 때문에 claude.ai 경고

지운 파일은 git 기록에 남아 있어 언제든 되살릴 수 있습니다.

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
