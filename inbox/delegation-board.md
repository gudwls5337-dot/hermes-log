# Delegation Board

작성일: 2026-06-04 16:28 KST

이 파일은 Hermes에게 위임할 반복 업무의 인박스/칸반 보드다.
사용자는 Slack/CLI에서 “CEO, 주간 업무 정리 돌려줘”라고 말하면 이 보드를 기준으로 실행하면 된다.

---

## 기본 역할

- CEO: 전체 지휘, 작업 분배, 최종 승인 요청
- Recording Operations Manager: 녹음파일 수집, 전사, 개인/업무 분류, 주간 요약
- Marketing Intelligence Manager: 키워드, 검색성과, 시장/경쟁사 리포트
- Content Production Manager: AX 콘텐츠, LinkedIn, Instagram, Threads, 카드뉴스 초안

---

## 현재 보드

### 1. CEO

상태: 준비 완료

해야 할 일:
- [x] 운영 구조 정의
- [x] 매니저별 역할 정의
- [x] 기본 보고 형식 정의
- [ ] 주간 CEO 리포트 자동화 여부 사용자 승인 받기
- [ ] Slack에서 사용할 짧은 명령어 템플릿 확정

다음 실행:
- 사용자가 “CEO, 주간 업무 정리 돌려줘”라고 말하면 아래 3개 매니저 작업을 순서대로 실행한다.

---

### 2. Recording Operations Manager

상태: 대기 / 실행 가능

확인된 입력 위치:
- `C:\Users\user\Documents\카카오톡 받은 파일`

확인된 입력 유형:
- m4a 녹음파일 다수
- 통화 녹음
- 미팅 녹음
- 개인 음성/일기 가능 파일

해야 할 일:
- [ ] 최근 7일 신규 녹음파일 목록 만들기
- [ ] 파일명 기준 1차 개인/업무 분류
- [ ] 전사 가능 도구 확인
- [ ] 업무 녹음부터 전사 실행
- [ ] 주간 요약 생성

출력 예정:
- `reports/recording-weekly-summary.md`
- `inbox/recording-inbox.md`

사용자 승인 필요:
- 실제 녹음 내용을 전사/분석해도 되는지
- 개인 녹음까지 분류할지, 업무 녹음만 처리할지

---

### 3. Marketing Intelligence Manager

상태: 준비 / 데이터 연동 확인 필요

확인된 기존 자산:
- `agent-hq/app/agent-os/agents/market-research.md`
- `agent-hq/app/agent-os/agents/competitor-analysis.md`
- `agent-hq/app/agent-os/agents/seo.md`
- `ai-marketing-skills/seo-ops/content_attack_brief.py`
- `ai-marketing-claude/skills/market-seo/SKILL.md`
- `ai-marketing-claude/skills/market-competitors/SKILL.md`

해야 할 일:
- [ ] 핵심 사업/브랜드/도메인 확인
- [ ] 주요 경쟁사 3~5개 확인
- [ ] 키워드 후보 20개 생성
- [ ] 검색성과 데이터 소스 확인: GSC/GA4/Ahrefs/수동
- [ ] 주간 마케팅 인텔리전스 리포트 생성

출력 예정:
- `reports/marketing-intelligence-weekly.md`
- `reports/keyword-brief.md`
- `reports/competitor-brief.md`

사용자 승인 필요:
- 분석 대상 사업/브랜드
- 경쟁사 목록
- 외부 검색/웹 조사 허용 범위

---

### 4. Content Production Manager

상태: 준비 / 소재 입력 필요

확인된 기존 자산:
- `agent-hq/app/agent-os/agents/content-writer.md`
- `ai-marketing-claude/templates/content-calendar.md`
- `ai-marketing-claude/agents/market-content.md`
- `ai-marketing-skills/content-ops/scripts/content-transform.py`
- `ai-marketing-skills/content-ops/experts/linkedin.md`
- `ai-marketing-skills/content-ops/experts/instagram.md`

해야 할 일:
- [ ] AX 콘텐츠 핵심 주제 5개 선정
- [ ] LinkedIn 초안 2개 작성
- [ ] Instagram 카드뉴스 1개 구성
- [ ] Threads 초안 1개 작성
- [ ] CEO 승인용 게시 후보 목록 작성

출력 예정:
- `drafts/ax-content-ideas.md`
- `drafts/linkedin-drafts.md`
- `drafts/instagram-carousel-drafts.md`
- `drafts/threads-drafts.md`

사용자 승인 필요:
- AX 콘텐츠의 구체 타깃
- 말투: 전문가형 / 쉬운 설명형 / 영업형 / 대표자 개인 브랜딩형
- 게시 가능 여부

---

## CEO 실행 명령 템플릿

### 전체 주간 정리

```text
CEO, 주간 업무 정리 돌려줘.
녹음은 최근 7일,
마케팅은 AX/AI 자동화 중심,
콘텐츠는 LinkedIn 2개, Instagram 카드뉴스 1개, Threads 1개로 만들어줘.
최종 게시/공유 전에는 내 승인 받아.
```

### 녹음만 처리

```text
CEO, Recording Manager에게 최근 녹음파일 정리 시켜줘.
업무/개인 분류하고 업무 녹음만 요약해줘.
```

### 마케팅 리포트만 처리

```text
CEO, Marketing Intelligence Manager에게 AX/AI 자동화 키워드와 경쟁사 리포트 만들어달라고 해줘.
```

### 콘텐츠 초안만 처리

```text
CEO, Content Production Manager에게 AX 콘텐츠 초안 만들어달라고 해줘.
LinkedIn, Instagram 카드뉴스, Threads 형식으로 나눠줘.
```

---

## 다음 단계 후보

1. 실제 녹음 전사 파이프라인 구축
2. Marketing Intelligence용 데이터 소스 확인
3. AX 콘텐츠 브랜드 톤/주제 확정
4. 주간 CEO 리포트 cron job 생성
5. Slack 채널/DM 보고 위치 결정
