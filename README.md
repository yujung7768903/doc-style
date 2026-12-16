# doc-style

Jira·Confluence·README·보고서를 쓸 때 독자·목적·유형을 먼저 정하고, 구성안을 확인받은 뒤 개조식으로 쓰게 하는 Claude 스킬.

## 스킬 비교

같은 주제(사내 AI 에이전트의 보안 구조)를 문서 작성 스킬 4개로 각각 쓴 결과의 앞부분.

- 입력 자료(코드 조사 결과)는 넷 모두 같음
- 원문은 사내 문서라 서비스 이름·경로를 일반화함

<table>
<tr>
<td width="50%" valign="middle">

### confluence-skill

Confluence 업로드·다운로드·형식 변환 도구

- 문체·구성 규칙 없음
- 서술형 문장, 번호 헤딩
- 파일 경로·코드 표기가 본문에 그대로 남음

</td>
<td width="50%">
  <a href="images/compare/confluence-skill.png"><img src="images/compare/confluence-skill.png" alt="confluence-skill 로 쓴 문서의 앞부분. 서술형 도입 문단과 경로 위주의 계층 표" width="100%" /></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### doc-coauthoring

맥락 수집 → 구조 다듬기 → 독자 테스트 순으로 함께 쓰는 공개 스킬(Anthropic)

- 독자 테스트에서 걸린 용어를 본문 안에 풀어 씀
- 서술형 문장, 절 번호로 서로 참조
- 구현 위치·개입 시점 중심의 요약 표

</td>
<td width="50%">
  <a href="images/compare/doc-coauthoring.png"><img src="images/compare/doc-coauthoring.png" alt="doc-coauthoring 으로 쓴 문서의 앞부분. 서술형 도입 문단과 계층 구성 요약 표" width="100%" /></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### doc-standards

작성 기준 점검을 통과해야 끝나는 스킬

- 개요·계층·한계를 표로 정리
- 용어 표에 채택·배제 표현을 둠
- 구현 위치 중심의 레퍼런스, 개발자 독자 전제

</td>
<td width="50%">
  <a href="images/compare/doc-standards.png"><img src="images/compare/doc-standards.png" alt="doc-standards 로 쓴 문서의 앞부분. 검증 개요 목록과 계층 개관 표" width="100%" /></a>
</td>
</tr>
<tr>
<td width="50%" valign="middle">

### doc-style

이 저장소의 스킬

- 독자·목적·유형을 먼저 정하고 구성안 확인 뒤 작성
- 머리말(한 줄 설명·요약·용어 표) 없이 첫 섹션 본문부터, 개조식
- 독자가 판단할 표(허용·차단)를 앞에 두고 구현 위치는 레퍼런스로 넘김
- 낯선 용어는 용어 표 대신 처음 나오는 문장에서 풀어 씀

</td>
<td width="50%">
  <a href="images/compare/doc-style.png"><img src="images/compare/doc-style.png" alt="doc-style 로 쓴 문서의 앞부분. 첫 줄 결론, 허용·차단 표, 용어 표" width="100%" /></a>
</td>
</tr>
</table>

## 설치

### 터미널 (Claude Code)

명령은 하나씩 복사해 실행. 마켓플레이스 추가:

```text
/plugin marketplace add yujung7768903/doc-style
```

플러그인 설치:

```text
/plugin install doc-style@doc-style
```

### 데스크톱 앱

1. Customize 메뉴 → Plugins 탭
2. 추가(Add) → 마켓플레이스 추가(Add marketplace) 창 → URL 칸에 `yujung7768903/doc-style` 입력
3. 목록에서 `Doc style` 선택 → 이 컴퓨터에 추가

- 공개 저장소라 GitHub 연결·조직 승인 없이 추가됨

## 쓰는 법

- 문서를 쓰고 싶다고 말하면 자동으로 호출됨. 직접 부를 때는 `/doc-style:doc-style`
- 독자·목적·유형을 알려 주면 묻는 단계를 건너뜀. 안 알려 주면 먼저 물음
- 페이지·섹션 구성안을 제시하면 확인하거나 고쳐 달라고 답함
- 확인 뒤 본문을 개조식으로 씀

직접 호출 (요청 내용을 뒤에 붙임). 예시 1:

```text
/doc-style:doc-style 이번 장애 분석 결과를 Confluence 페이지로 정리해줘. 독자는 비개발자
```

예시 2:

```text
/doc-style:doc-style README 갱신해줘
```

자동 호출 (스킬 이름 없이 말만 해도 호출됨):

```text
기획서 초안 써줘. 독자는 디자인팀, 목적은 일정 공유
```

## 하는 일

- 독자(개발자·비개발자·의사결정자)·목적·유형을 먼저 물음. 정해지지 않으면 쓰기 시작하지 않음
- 페이지 구성과 섹션 헤딩을 먼저 제시하고 확인받은 뒤 본문 작성
- 문체는 항상 개조식(명사형 제목, `~함`·`~임` 종결, 리스트·표 우선)
- 명령어·입력 예시는 명령 하나당 코드 블록 하나로 나눠 하나씩 복사하게 씀
- 유형 5개(도입검토보고·레퍼런스·장애보고·분석검토·주간보고)에 맞춰 필수 구성·순서를 정함
- 규칙 표에는 이유, 한계 표에는 조치 컬럼을 붙이고 플로우 차트·아키텍처는 Mermaid 대신 이미지(draw.io 등)로 그려 넣음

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
    └── compare/               # README 「스킬 비교」 캡처 (스킬별 1장)
```
