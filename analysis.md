# 기간계 시스템과 Zendesk 연동 기능 개발 — 제안 분석 로그

> 생성일: 2026-05-15
> 공고 URL: https://www.wishket.com/project/155358/

## 1. 공고 파싱 결과

```yaml
job:
  title: "기간계 시스템과 Zendesk 연동 기능 개발"
  category: "개발 웹 기타(IT 서비스 구축) / SaaS·솔루션 / CRM 고객관리"
  budget_range: "20,000,000원"
  duration: "90일"
  applicant_count: 9
  deadline: "2026-05-28"
  start_date: "계약 체결 이후 즉시"
  progress_type: "운영 중인 서비스의 리뉴얼 또는 유지보수"
  planning_state: "필요한 내용을 간단히 정리한 상태"
  client_experience: "IT 프로젝트 관리 경험 있음"
  collaborator: "기획자 1명"
  priority:
    - "1순위: 금액"
    - "2순위: 산출물 완성도"
    - "3순위: 일정 준수"
  tech_stack:
    - Ajax
    - Java 8 이상
    - Spring Framework (Spring MVC)
    - Maven
    - Oracle / MariaDB
    - MyBatis
    - Node.js (관련 기술 표기)
    - Zendesk REST API
    - ERP API
    - SendSafely API
    - AMP
    - Logback
    - Basic Auth / API Token
  envs: [LOCAL, DEV, PROD]
  core_features:
    - "① 외부 시스템 티켓 양방향 연동 (포맷별 분기 처리)"
    - "② 라이선스 발급/관리 + 외부 라이선스 서버 통신"
    - "③ 감사로그 기록·조회·검색 (보안 요건 준수)"
    - "④ 외부 시스템 데이터 송수신 + 상태 변화 자동 업데이트"
    - "⑤ 사용자/조직 관리 + 외부 고객DB 동기화"
    - "⑥ 주기/수동 배치 (조직 생성, 티켓 자동삭제, 고객DB 동기화)"
    - "⑦ 기타 부가 기능"
  required_capabilities:
    - "Zendesk REST API 연동 (티켓·사용자·조직)"
    - "Basic Auth / Token 인증 구현"
    - "Oracle + MariaDB 이중 DB MyBatis Mapper"
    - "ERP 외부 API 연동 (비동기 상태 수신)"
    - "멀티파트 업로드 + SendSafely 보안 연동"
    - "배치 작업 설계"
    - "환경별 설정 분리 + Logback"
    - "API 명세서 기반 독립 개발"
  deliverables:
    - "시스템 아키텍처 설계서"
    - "API 명세서"
    - "DB ERD 및 테이블 정의서"
    - "소스 코드 원본 + 빌드/배포 가이드 문서"
  applicant_requirements:
    - "법인사업자 가능"
    - "업력 1년 이상 (사업자등록증 기준)"
    - "보증보험 발급 가능"
  followup: "월 단위 유지보수·고도화 의뢰 예정 (미팅 시 논의)"
  client_questions: []
  reference_urls: []
  images: []
  job_post_url: "https://www.wishket.com/project/155358/"
```

## 2. URL/이미지 분석

- 공고 본문에 첨부된 외부 URL·이미지·Figma 링크 없음
- 분석 대상 부재 → 2.5단계 스킵
- 제안서 내용은 공고 텍스트 기반으로만 구성

## 3. 실현 가능성 분석 (내부용 — 클라이언트 노출 금지)

### 3.1 프로젝트 유형
- **결제/인증/외부 API 연동** + 풀스택 백엔드 (Java/Spring)
- Feasibility: **조건부 가능** (+15% 버퍼)
- 보안 리뷰(Basic Auth/Token, 감사로그, SendSafely) 시간 추가 필요

### 3.2 기본 공수 (AI 보조 없이) — 약 85 M/D

| 구분 | M/D | 비고 |
|---|---|---|
| 기획·설계 (아키텍처, API, ERD) | 12 | 산출물 4종 작성 포함 |
| Figma 디자인 | 0 | 백엔드 게이트웨이, UI 없음 |
| FE 개발 | 0 | Zendesk SaaS 화면 재사용 |
| BE — Zendesk API 연동 (티켓/사용자/조직) | 8 |  |
| BE — 인증/인가 게이트웨이 | 4 | Basic Auth + Token |
| BE — 라우팅/로깅 미들웨어 | 4 |  |
| BE — 외부 시스템 티켓 연동 (양방향) | 10 | 케이스별 분기 |
| BE — 라이선스 처리 | 5 |  |
| BE — 감사로그 관리 | 5 |  |
| BE — ERP 외부 API (비동기) | 6 |  |
| BE — 사용자/조직 + 고객DB 동기화 | 6 |  |
| BE — 배치 작업 | 8 | 조직 생성/티켓 삭제/고객DB |
| BE — 멀티파트 + SendSafely | 4 |  |
| BE — 환경별 설정 + Logback | 3 |  |
| BE — API 명세서 (Swagger) | 4 |  |
| QA/배포 | 8 | LOCAL/DEV/PROD 3환경 |
| **합계** | **85** |  |

### 3.3 AI 보조 반영 공수
- BE 절감률 50~60% 적용 → 약 38 M/D
- 조건부 가능 버퍼 +15% → 약 44 M/D
- 클라이언트 커뮤니케이션 오버헤드 +6 M/D
- **최종 조정 공수: 약 50 M/D**

### 3.4 달력 환산
- 50 M/D × (7/5) ≈ **70일** (1인 기준, 주말 보정)

### 3.5 판정
- 클라이언트 예상 기간 90일 vs 산정 70일 → **산정 ≤ 클라이언트 기간**
- 1순위가 "금액", 2순위가 "산출물 완성도"이므로 **무리한 단축 불필요**
- 클라이언트 기간 90일 그대로 사용 + 단계별 마일스톤으로 분할 납품

## 4. 포트폴리오 매칭

매칭 점수(기술 40% / 도메인 30% / 기능 20% / 규모 10%):

| 프로젝트 | 점수 | 매칭 근거 |
|---|---|---|
| **Series-B** | ★★★★★ | 200~300 API 엔드포인트, 22 도메인 모듈, NICE KYC/ChatGPT 등 외부 API 다수 연동, 5계층 보안+DLP, 결재 워크플로우 — 대규모 BE + 외부 시스템 통합 게이트웨이 구조에 가장 가까움 |
| **P2P Funding** | ★★★★★ | 80+ 엔티티, 330+ API 패턴, 15+ 외부 API 연동(NICE/Seyfert/PayGate), 3 크론잡 운영 자동화 — 외부 API + 배치 + 인증 영역에서 직접 매칭 |
| **EZ-Approve** | ★★★★☆ | 120~150 API 엔드포인트, 6계층 보안, 7 사용자 역할 RBAC, 외부 셀프서비스 포탈, 다국어 — B2B 엔터프라이즈 + 인증/감사로그 측면에서 매칭 |
| Connectin | ★★★☆☆ | 12 마이크로서비스, 63 API 엔드포인트, OCR 외부 API — 마이크로서비스 게이트웨이 측면 일부 매칭 |
| Harmony Link | ★★★☆☆ | 140+ API 엔드포인트, 멀티테넌트, AWS CDK — 멀티환경 배포 측면 일부 매칭 |

**최종 추천 3종**: Series-B, P2P Funding, EZ-Approve

## 5. 최종 제안 요약

- **지원 금액**: 17,000,000원 (VAT 별도) — 클라이언트 예상가 20,000,000원의 85%
  - 사용자 지시에 따라 90% 기본 규칙에서 85%로 하향 조정 (1순위 "금액" 가중치 반영)
- **지원 기간**: 90일 (클라이언트 예상 기간 그대로)
- **핵심 제안 포인트**:
  1. **단일 게이트웨이 구조 설계 일원화**: 인증·라우팅·로깅을 게이트웨이 레이어에 통합, 사내 시스템·Zendesk·ERP·SendSafely·라이선스 서버를 일관된 인터페이스로 연동
  2. **이중 DB(Oracle + MariaDB) MyBatis 분리 설계**: 환경별 DataSource 라우팅, Mapper XML 분리, 트랜잭션 경계 명확화
  3. **3환경(LOCAL/DEV/PROD) 분리 + Logback 환경별 설정**: 운영 안정성과 향후 유지보수 용이성 확보
  4. **배치 작업 표준화**: 조직 생성·티켓 자동 삭제·고객DB 동기화를 스케줄러 + 멱등성 처리 + 실패 재처리 로그로 일원화
  5. **유사 프로젝트 수행 경험 기반 효율적 개발**: 외부 API 다수 연동 / 배치 / 감사로그 / 인증 영역의 다수 대규모 백엔드 수행 경험 보유

## 6. 최종 산출물 (8단계 출력 전문)

> 이 섹션은 8단계 완료 후 추가됩니다.
