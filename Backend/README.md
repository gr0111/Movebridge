# MOVEBRIDGE Backend

> 사용자 데이터의 안전한 관리와 신뢰할 수 있는 공공데이터 활용을 위한 백엔드 시스템

![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## Overview

MOVEBRIDGE의 백엔드는 Supabase를 기반으로 사용자 인증, 개인 데이터 저장, 접근 권한 관리 및 데이터 무결성 검증을 담당합니다.

공공데이터의 정제·표준화·분류 과정과 사용자 데이터를 저장하는 백엔드 영역을 구분하여 관리합니다.

별도의 전통적인 애플리케이션 서버 대신 Supabase의 관리형 백엔드 서비스를 활용하며, 공개 체육정보와 개인 사용자 데이터를 분리하여 처리합니다.

## 주요 역할

| 영역 | 역할 |
| --- | --- |
| Authentication | 이메일 회원가입 및 로그인 |
| Database | 사용자별 북마크 및 개인 운동 일정 저장 |
| Authorization | RLS 기반 데이터 접근 제어 |
| Data Persistence | 새로고침 이후 사용자 데이터 유지 |
| Data Processing | 공공데이터 정제 및 표준화 |
| Data Validation | 분류 근거, 콘텐츠 연계 및 품질 검증 |
| Migration | 데이터베이스 구조 및 정책 변경 관리 |
| Testing | pgTAP 및 데이터 접근 정책 검증 |

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Backend Platform | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth |
| Authorization | Row Level Security |
| Data Processing | Python |
| Data Format | CSV, JSON |
| Database Testing | pgTAP |
| Supabase CLI | 3.4.0 (CI 기준) |
| CI | GitHub Actions |

## 시스템 아키텍처

```mermaid
flowchart TD
    A[React Frontend] --> B[Supabase]

    B --> C[Supabase Auth]
    B --> D[PostgreSQL]

    C --> E[사용자 인증]
    D --> F[RLS 정책]

    F --> G[사용자별 북마크]
    F --> H[사용자별 운동 일정]
    F --> I[운동 완료 기록]

    J[기관 공공데이터] --> K[Python 데이터 처리]
    L[외부 참고 영상] --> K
    K --> M[정제 및 표준화]
    M --> N[CSV / JSON]
    N --> A
```

## 사용자 인증

Supabase Auth를 이용하여 이메일 기반 사용자 인증을 처리합니다.

### 주요 인증 기능

- 이메일 회원가입
- 이메일 로그인
- 로그아웃
- 사용자 인증 세션 관리
- 로그인 상태에 따른 개인 기능 접근 제어

공개 강좌 및 영상 탐색 기능은 회원가입 없이 접근할 수 있으며, 개인 데이터 저장 기능은 사용자 인증을 기반으로 동작합니다.

## 데이터베이스

PostgreSQL을 이용하여 사용자별 개인 데이터를 저장합니다.

### 주요 관리 데이터

| 데이터 영역 | 설명 |
| --- | --- |
| 사용자 인증 정보 | Supabase Auth를 통한 사용자 식별 |
| 북마크 | 사용자가 저장한 관심 강좌 |
| 운동 일정 | 사용자가 구성한 개인 운동 시간표 |
| 운동 완료 기록 | 날짜별 개인 운동 완료 여부 |

사용자별 데이터는 계정과 연결하여 관리하며, 새로고침 이후에도 저장된 정보를 유지할 수 있도록 구성합니다.

## Row Level Security (RLS)

개인 데이터의 접근 권한을 제어하기 위해 PostgreSQL의 Row Level Security를 적용합니다.

### 접근 제어 원칙

- 인증된 사용자는 자신의 개인 데이터에 접근합니다.
- 다른 사용자의 북마크 및 운동 일정에 접근할 수 없도록 제한합니다.
- 개인 데이터 생성, 조회, 수정, 삭제에 사용자 식별 기반 정책을 적용합니다.
- 비인증 사용자의 개인 데이터 접근을 제한합니다.
- 프론트엔드에 관리자 권한이나 서버 전용 비밀키를 노출하지 않습니다.

```mermaid
flowchart TD
    A[사용자 요청] --> B{인증 여부}
    B -->|인증 실패| C[개인 데이터 접근 제한]
    B -->|인증 성공| D{데이터 소유권 확인}
    D -->|본인 데이터| E[정책에 따른 접근 허용]
    D -->|다른 사용자 데이터| F[접근 거부]
```

## 공공데이터 처리

MOVEBRIDGE는 공공데이터를 사용자 계정 데이터와 구분하여 관리합니다.

공공데이터의 원본 보존, 정제, 분류 및 검증에는 Python과 CSV/JSON 기반의 데이터 처리 구조를 활용합니다.

### 활용 데이터

| 데이터 | 규모 |
| --- | ---: |
| 전체 공개 강좌 기록 | 2,137건 |
| 2026년 수강월 기록 | 400건 |
| 일반 검색 대상 강좌 기록 | 399건 |
| 기관 온라인 강습 영상 | 56건 |
| 외부 참고 영상 | 131건 |

### 데이터 처리 파이프라인

```mermaid
flowchart TD
    A[원본 데이터 확보] --> B[원본 데이터 구조 확인]
    B --> C[결측값 및 중복 기록 검토]
    C --> D[운동 종목 표준화]
    D --> E[분류 근거 상태 부여]
    E --> F[강좌 및 영상 연계]
    F --> G[데이터 품질 검증]
    G --> H[분석용 데이터 구성]
    G --> I[서비스 검색용 데이터 구성]
    H --> J[CSV / JSON 산출물]
    I --> J
```

### 원본 데이터 관리

원본 CSV와 영상 검증 보고서는 다음 경로에서 관리합니다.

```text
Frontend/data/original/
```

원본 데이터와 가공된 데이터의 역할을 구분하여 분석 결과의 추적 가능성을 확보합니다.

## 운동 종목 분류

공공데이터에 포함된 원본 종목명을 표준 세부 종목과 상위 운동 분야로 분류합니다.

```text
원본 종목명
    ↓
표준 세부 종목
    ↓
상위 운동 분야
```

### 분류 근거 상태

| 상태 | 설명 |
| --- | --- |
| 근거 확인 | 원본 정보에서 종목을 확인할 수 있는 데이터 |
| 약어 추정 | 약어 또는 표현을 기반으로 종목을 추정한 데이터 |
| 확인 필요 | 종목 분류 근거가 충분하지 않은 데이터 |
| 과거 전용 종목 검토 | 과거 기록에 포함된 별도 검토 대상 |

분류 근거가 부족한 데이터를 임의로 확정하지 않습니다.

## 콘텐츠 연계 정책

강좌와 영상은 표준화된 운동 종목 및 운동 분야를 기준으로 연결합니다.

| 연계 유형 | 판단 기준 |
| --- | --- |
| 동일 종목 | 표준 세부 운동 종목이 일치 |
| 종목 추정 일치 | 추정된 세부 종목이 일치 |
| 관련 분야 | 상위 운동 분야가 일치 |
| 연계 불가 | 종목 및 분야의 연계 근거 부족 |

기관 영상과 외부 참고 영상은 서로 다른 출처 유형으로 관리합니다.

종목 기반 연계는 기관의 공식적인 교육과정 또는 강좌와 영상 사이의 직접적인 연결을 의미하지 않습니다.

## 데이터 품질 관리

### 품질 검증 결과

| 검증 항목 | 확인 건수 | 처리 방식 |
| --- | ---: | --- |
| 일시중지 표현 | 7 | 기본 로드맵 및 자동 일정 반영 제한 |
| 강좌명·수강시간 불일치 | 3 | 자동 일정 반영 보류 |
| 특수 종료일 | 380 | 실제 운영 여부와 구분 |
| 일반 종료일 경과 | 20 | 기록상 종료 상태 안내 |

분석 기준일: 2026년 11월 27일

### 데이터 처리 원칙

- 과거 기록을 현재 운영 강좌로 해석하지 않습니다.
- 특수 종료일을 현재 모집 가능 상태로 해석하지 않습니다.
- 확인되지 않은 운동 종목을 확정하지 않습니다.
- 일시중지 및 시간정보 불일치 기록의 자동 일정 반영을 제한합니다.
- 데이터 개선 과정에서도 기존 사용자 북마크 및 개인 기록의 보존을 고려합니다.
- 임직원 전용 프로그램은 일반 이용자 추천 대상에서 제한합니다.

## 환경변수

프론트엔드의 Supabase 연동에는 다음 환경변수를 사용합니다.

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_PUBLISHABLE_KEY=
```

### 보안 주의사항

- 관리자 권한 키를 프론트엔드에 포함하지 않습니다.
- 실제 인증 정보 및 비밀키를 Git에 커밋하지 않습니다.
- 환경별 설정값은 별도로 관리합니다.
- 공개 가능한 클라이언트 키를 사용하더라도 데이터 접근 권한은 RLS 정책으로 제한합니다.

## 데이터베이스 마이그레이션

데이터베이스 구조 및 접근 정책 변경 사항은 Supabase 마이그레이션을 통해 관리합니다.

### 변경 관리 원칙

1. 데이터베이스 구조 변경 사항을 마이그레이션으로 관리합니다.
2. 기존 사용자 데이터에 미치는 영향을 검토합니다.
3. RLS 정책 및 접근 권한을 확인합니다.
4. 로컬 테스트 환경에서 마이그레이션을 검증합니다.
5. pgTAP 테스트를 통해 데이터베이스 동작을 검사합니다.
6. 검증 결과를 바탕으로 운영 환경 반영 여부를 결정합니다.

## Testing

백엔드 검증에는 PostgreSQL pgTAP 테스트와 Supabase 검사 환경을 활용합니다.

### 주요 테스트 영역

| 테스트 영역 | 검증 내용 |
| --- | --- |
| Migration | 마이그레이션 정상 적용 여부 |
| Authentication | 사용자 인증 및 접근 조건 |
| RLS | 사용자별 데이터 접근 제한 |
| Authorization | 다른 사용자 데이터 접근 차단 |
| Data Persistence | 개인 데이터 저장 및 유지 |
| Data Integrity | 데이터베이스 구조 및 제약조건 |

## GitHub Actions

CI에서는 프론트엔드와 Supabase 검사를 독립적인 작업으로 실행합니다.

### 실행 조건

- `main` 브랜치를 대상으로 하는 Pull Request
- `main` 브랜치 Push
- 수동 Workflow 실행

Supabase CLI 3.4.0을 사용하며, CI 러너의 로컬 PostgreSQL 환경에서 마이그레이션과 pgTAP 테스트를 실행합니다.

- [CI Workflow](https://github.com/gr0111/Movebridge/blob/main/.github/workflows/ci.yml)

## 운영 및 유지보수

### 데이터 관리

- 공공데이터 갱신 여부 확인
- 원본 데이터 구조 변경 검토
- 종목 분류 및 콘텐츠 연계 기준 관리
- 영상 링크 및 출처 검증

### 데이터베이스 및 보안

- Supabase 인증 설정 점검
- RLS 정책 검증
- 마이그레이션 변경 이력 관리
- 사용자 데이터 접근 통제
- 백업 및 복구 절차 관리

### 테스트

- 데이터베이스 회귀 테스트
- 개인 데이터 격리 검증
- 프론트엔드와 백엔드 연동 검증

## 서비스 제한사항

백엔드는 공공 강좌의 실시간 예약, 신청, 결제 및 실제 출석 처리를 제공하지 않습니다.

사용자 운동 일정과 완료 기록은 개인 운동 계획을 관리하기 위한 데이터이며, 스포츠센터의 공식 수강 기록과 구분됩니다.

## References

- [Supabase Documentation](https://supabase.com/docs)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [pgTAP](https://pgtap.org/)
- [공공데이터포털](https://www.data.go.kr/)
- [MOVEBRIDGE Repository](https://github.com/gr0111/Movebridge)

---

**MOVEBRIDGE Backend**

Reliable Data, Secure Access, Better Experience.
