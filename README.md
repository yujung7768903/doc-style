# doc-style

Jira·Confluence·README·보고서를 쓸 때 독자·목적·유형을 먼저 정하고, 구성안을 확인받은 뒤 개조식으로 쓰게 하는 Claude 스킬.

<table><tr><td><img src="images/doc-style.png" alt="doc-style 로 쓴 분석검토 문서의 앞부분. 첫 줄에 요청과 답, 비용·요청 변화 표, 원인 목록" /></td></tr></table>

## 설치

### 터미널 (Claude Code)

```text
/plugin marketplace add yujung7768903/doc-style
/plugin install doc-style@doc-style
```

### 데스크톱 앱

1. Customize 메뉴 → Plugins 탭
2. 추가(Add) → 마켓플레이스 추가(Add marketplace) 창 → URL 칸에 `yujung7768903/doc-style` 입력
3. 목록에서 `doc-style` 선택 → 추가(Add)

- 공개 저장소라 GitHub 연결·조직 승인 없이 추가됨

## 쓰는 법

- 문서를 쓰고 싶다고 말하면 자동으로 호출됨. 직접 부를 때는 `/doc-style:doc-style`
- 독자·목적·유형을 알려 주면 묻는 단계를 건너뜀. 안 알려 주면 먼저 물음
- 페이지·섹션 구성안을 제시하면 확인하거나 고쳐 달라고 답함
- 확인 뒤 본문을 개조식으로 씀

| 부르는 말 | 결과 |
| --- | --- |
| 이 분석 결과 Confluence 페이지로 정리해줘 | 독자·목적·유형 질문 → 구성안 → 본문 |
| 기획서 초안 써줘 | 같은 순서 |
| README 갱신해줘 | 기존 문서에서 독자·유형을 읽어 구성안 제시 |
| 장애보고 써줘, 개조식으로 바꿔줘 | 유형 프리셋의 필수 구성대로 작성 |

## 하는 일

- 독자(개발자·비개발자·의사결정자)·목적·유형을 먼저 물음. 정해지지 않으면 쓰기 시작하지 않음
- 페이지 구성과 섹션 헤딩을 먼저 제시하고 확인받은 뒤 본문 작성
- 문체는 항상 개조식(명사형 제목, `~함`·`~임` 종결, 리스트·표 우선)
- 유형 5개(도입검토보고·레퍼런스·장애보고·분석검토·주간보고)에 맞춰 필수 구성·순서를 정함
- 규칙 표에는 이유, 한계 표에는 조치 컬럼을 붙이고 다이어그램은 Mermaid 로 씀

## 구성

```text
doc-style/
│
├── .claude-plugin/
│   └── marketplace.json       # 마켓플레이스 정의
│
├── plugins/
│   └── doc-style/
│       ├── .claude-plugin/
│       │   └── plugin.json    # 플러그인 정의
│       └── skills/
│           └── doc-style/
│               └── SKILL.md   # 스킬 본문
│
└── images/
    └── doc-style.png          # README 예시 (시연용 수치)
```
