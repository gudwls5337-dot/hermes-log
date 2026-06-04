# Hermes 업무 위임 운영 체계

작성일: 2026-06-04 16:28 KST
저장 위치: hermes-log / reports/delegation-operating-system.md

## 0. 이번 정리의 기준

사용자 지침:
- 노션 등 기존 노션로그 내용은 이번 기준에서 제외한다.
- 과거 Hermes 대화 로그와 현재 PC에 남아 있는 실행 흔적을 기준으로 새롭게 정리한다.
- 목표는 사용자가 자주 하는 업무를 Hermes에게 위임할 수 있는 운영 체계를 만드는 것이다.

확인한 근거:
- Hermes session_search 결과
- 기존 Slack/GitHub 자동화 실행 흔적
- 로컬 녹음파일 목록
- agent-hq의 기존 에이전트 설계 문서
- ai-marketing-claude / ai-marketing-skills의 콘텐츠·마케팅 관련 도구 흔적
- 현재 cron job 목록

주의:
- 노션/Obsidian 로그 내용 자체는 이번 운영 기준에 반영하지 않았다.
- 실제 전사, 키워드 데이터 수집, 검색성과 API 연동은 별도 실행 단계가 필요하다.

---

## 1. 최상위 운영 구조

사용자는 CEO에게 지시한다.
CEO는 업무를 아래 매니저에게 나누고, 결과를 모아 사용자에게 최종 승인 요청을 한다.

| 에이전트 | 역할 |
|---|---|
| CEO | 전체 지휘, 작업 분배, 우선순위 결정, 최종 승인 요청 |
| Recording Operations Manager | 녹음파일 수집, 전사, 개인/업무 분류, 주간 요약 |
| Marketing Intelligence Manager | 키워드, 검색성과, 시장/경쟁사 리포트 |
| Content Production Manager | AX 콘텐츠, LinkedIn, Instagram, Threads, 카드뉴스 초안 |

운영 원칙:
1. 사용자는 CEO에게만 말한다.
2. CEO가 담당 매니저를 지정한다.
3. 각 매니저는 결과물을 초안/리포트/액션아이템 형태로 만든다.
4. CEO는 결과를 합쳐서 “승인 필요 항목”과 “다음 실행안”으로 보고한다.
5. 사용자가 승인한 것만 외부 게시/발송/공유한다.

---

## 2. CEO

### 책임

- 사용자 요청을 업무 단위로 분해한다.
- 어떤 매니저가 처리할지 라우팅한다.
- 중복 작업을 막고 우선순위를 정한다.
- 최종 산출물을 사용자에게 승인 요청 형식으로 보고한다.
- 기억할 내용은 memory, 반복 절차는 skill, 결과물은 GitHub/파일로 남긴다.

### CEO 라우팅 규칙

| 사용자 표현 | 담당 |
|---|---|
| 녹음, 통화, 음성, 회의, 전사, 요약 | Recording Operations Manager |
| 키워드, 검색, SEO, 시장, 경쟁사, 리포트 | Marketing Intelligence Manager |
| AX 콘텐츠, 링크드인, 인스타, 스레드, 카드뉴스, 초안 | Content Production Manager |
| 여러 업무가 섞인 요청 | CEO가 분해 후 병렬/순차 배정 |

### CEO 최종 보고 형식

```text
CEO 보고

1. 처리한 작업
- ...

2. 매니저별 결과
- Recording: ...
- Marketing: ...
- Content: ...

3. 승인 필요
- [ ] 게시/공유할 콘텐츠
- [ ] 저장/기억할 운영 규칙
- [ ] 다음 주 자동화 설정 여부

4. 다음 액션
- 1순위: ...
- 2순위: ...
```

---

## 3. Recording Operations Manager

### 목적

사용자의 녹음/음성 파일을 업무 자산으로 바꾼다.

확인된 로컬 녹음 위치:
- `C:\Users\user\Documents\카카오톡 받은 파일`

확인된 파일 예시:
- `음성 260506_160311.m4a`
- `통화 녹음 01087005050_260506_110609.m4a`
- `Lpm래트론미팅 260310_133958.m4a`
- `kdf보령2차미팅 260304_131457.m4a`
- `Kdf 미팅 260116_100325.m4a`
- 기타 m4a 파일 다수

### 처리 단계

1. 신규 녹음파일 수집
   - 기준 폴더에서 m4a/mp3/wav 파일 확인
   - 파일명, 수정일, 용량 기준으로 신규 여부 판단

2. 전사
   - STT 도구 또는 Hermes voice/STT 설정을 사용
   - 긴 파일은 청크 단위로 분할

3. 개인/업무 분류
   - 개인: 일기, 사적 메모, 감정 기록, 가족/지인 통화
   - 업무: 고객/거래처/내부 회의/영업/프로젝트 논의
   - 불명확: 사용자 확인 필요

4. 업무 요약
   - 회의 목적
   - 등장 인물/회사
   - 핵심 결정사항
   - 액션아이템
   - 후속 연락 필요 여부

5. 주간 요약
   - 이번 주 통화/회의 수
   - 중요한 업무 대화 Top 5
   - 미처리 액션아이템
   - 콘텐츠/마케팅 소재로 전환 가능한 인사이트

### 산출물

- `reports/recording-weekly-summary.md`
- `inbox/recording-inbox.md`
- 개별 전사 파일은 필요 시 `recordings/transcripts/`에 저장

### CEO에게 보고할 내용

```text
Recording 보고
- 신규 녹음: N개
- 업무 녹음: N개
- 개인 녹음: N개
- 확인 필요: N개
- 이번 주 핵심 액션: ...
- 콘텐츠로 전환 가능한 소재: ...
```

---

## 4. Marketing Intelligence Manager

### 목적

사용자의 마케팅/영업 의사결정에 필요한 키워드, 검색성과, 시장/경쟁사 정보를 정리한다.

확인된 기존 자산:
- `agent-hq/app/agent-os/agents/market-research.md`
- `agent-hq/app/agent-os/agents/competitor-analysis.md`
- `agent-hq/app/agent-os/agents/seo.md`
- `ai-marketing-skills/seo-ops/content_attack_brief.py`
- `ai-marketing-claude/skills/market-seo/SKILL.md`
- `ai-marketing-claude/skills/market-competitors/SKILL.md`

### 처리 범위

1. 키워드 리서치
   - 핵심 키워드
   - 롱테일 키워드
   - 콘텐츠화 가능한 질문형 키워드
   - 경쟁 강도/검색 의도

2. 검색성과
   - GSC/GA4/Ahrefs 등 데이터가 있으면 사용
   - 현재 자동 연동 여부는 확인 필요
   - 데이터가 없으면 수동 입력 또는 공개 검색 기반으로 1차 분석

3. 시장 리포트
   - 시장 트렌드
   - 고객 pain point
   - 구매 기준
   - 진입 기회

4. 경쟁사 리포트
   - 경쟁사 포지셔닝
   - 콘텐츠/SEO 전략
   - 강점/약점
   - 우리가 차별화할 메시지

### 산출물

- `reports/marketing-intelligence-weekly.md`
- `reports/keyword-brief.md`
- `reports/competitor-brief.md`

### CEO에게 보고할 내용

```text
Marketing Intelligence 보고
- 이번 주 우선 키워드: ...
- 검색성과 변화: ...
- 경쟁사 움직임: ...
- 콘텐츠 기회: ...
- 영업/제안에 쓸 메시지: ...
```

---

## 5. Content Production Manager

### 목적

AX 관련 콘텐츠를 플랫폼별 초안으로 만든다.

확인된 기존 자산:
- `agent-hq/app/agent-os/agents/content-writer.md`
- `ai-marketing-claude/templates/content-calendar.md`
- `ai-marketing-claude/agents/market-content.md`
- `ai-marketing-skills/content-ops/scripts/content-transform.py`
- `ai-marketing-skills/content-ops/experts/linkedin.md`
- `ai-marketing-skills/content-ops/experts/instagram.md`
- `ai-marketing-skills/x-longform-post/SKILL.md`

### 처리 범위

1. AX 콘텐츠 기획
   - 주제 후보
   - 타깃 독자
   - 훅
   - 핵심 메시지
   - 사례/근거

2. LinkedIn 초안
   - 전문성 중심
   - 문제 제기 → 관점 → 실행 팁 → 질문 CTA

3. Instagram 초안
   - 짧고 강한 훅
   - 카드뉴스/릴스용 구조
   - 시각 요소 안내

4. Threads 초안
   - 짧은 연속 포스트
   - 한 문장 인사이트 중심
   - 대화 유도

5. 카드뉴스 초안
   - 5~8장 구성
   - 각 장 제목/본문/비주얼 방향

### 산출물

- `drafts/ax-content-ideas.md`
- `drafts/linkedin-drafts.md`
- `drafts/instagram-carousel-drafts.md`
- `drafts/threads-drafts.md`

### CEO에게 보고할 내용

```text
Content Production 보고
- 이번 주 콘텐츠 후보: ...
- 바로 게시 가능한 초안: ...
- 사용자 승인 필요 문구: ...
- 카드뉴스 제작 필요 항목: ...
```

---

## 6. 주간 운영 루틴 제안

월요일 오전:
- CEO가 지난주 녹음/마케팅/콘텐츠 상태를 점검
- 이번 주 우선순위 3개 선정

수요일:
- Marketing Intelligence가 키워드/경쟁사 변화를 점검
- Content Production이 초안 2~3개 생성

금요일:
- Recording Operations가 주간 녹음 요약 생성
- CEO가 다음 주 액션아이템 정리

---

## 7. 현재 확인된 미완료 작업

1. Recording Operations
   - 녹음파일 목록은 확인됨.
   - 전사 실행은 아직 하지 않음.
   - 개인/업무 분류 기준은 만들었지만 실제 분류 결과는 아직 없음.

2. Marketing Intelligence
   - 기존 마케팅/SEO/경쟁사 관련 도구와 문서는 확인됨.
   - 실제 키워드/GSC/Ahrefs 데이터 연동 상태는 아직 확인 필요.
   - 주간 리포트는 아직 생성하지 않음.

3. Content Production
   - 콘텐츠 제작용 기존 템플릿/스크립트는 확인됨.
   - AX 콘텐츠 주제, 타깃, 브랜드 톤은 사용자 확인 필요.
   - 플랫폼별 초안은 아직 생성하지 않음.

4. CEO 운영
   - Slack/GitHub 상태 리포트 cron은 이미 존재.
   - 이 업무 위임 체계 자체의 주간 cron은 아직 생성하지 않음.

---

## 8. 사용자에게 필요한 최소 입력

앞으로 사용자는 아래처럼 말하면 된다.

```text
CEO, 이번 주 업무 위임 시작해.
녹음은 최근 7일 기준으로 보고,
마케팅은 AX/AI 자동화 키워드 중심으로 보고,
콘텐츠는 LinkedIn 2개, Instagram 카드뉴스 1개, Threads 1개 초안 만들어줘.
최종 게시 전에는 내 승인 받아.
```

또는 아주 짧게:

```text
CEO, 주간 업무 정리 돌려줘.
```

CEO는 부족한 입력이 있으면 질문하지 않고 기본값으로 1차 보고서를 만든 뒤, 승인/보완 질문을 마지막에 모은다.
