# MOVEBRIDGE (무브릿)

> 운동을 탐색하는 순간부터 일상 속 실천까지, 공공체육 데이터를 연결하다.

공공데이터 기반 체육정보 탐색·콘텐츠 연계 및 개인 운동 계획 서비스

![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## 서비스 바로가기

- [MOVEBRIDGE 웹서비스](https://movebridge.vercel.app)
- [GitHub Repository](https://github.com/gr0111/Movebridge)

## 프로젝트 소개

MOVEBRIDGE(무브릿)는 한국체육산업개발(주)이 개방한 스포츠센터 강좌정보와 온라인 강습 동영상 데이터를 정제·분류·연계하여, 이용자의 운동 탐색부터 개인 운동 계획 수립까지 지원하는 웹서비스입니다.

기존에 분산되어 제공되던 공공체육 정보를 관심 운동 분야와 운동 경험을 중심으로 재구성하고, 관련 온라인 영상과 오프라인 강좌를 함께 탐색할 수 있도록 설계하였습니다.

또한 공공데이터의 제공 현황과 품질 문제, 콘텐츠 연계 공백을 시각화하여 공공체육 데이터의 활용 가치를 확대하고자 합니다.

본 프로젝트는 **2026년도 한국체육산업개발(주) 공공데이터 활용 경진대회** 출품을 목적으로 개발되었습니다.

## 개발 배경

운동을 처음 시작하는 이용자는 다음과 같은 어려움을 경험할 수 있습니다.

- 자신에게 적합한 운동 종목 탐색의 어려움
- 스포츠센터 강좌와 온라인 강습 영상의 분산
- 공개 강좌정보의 운영 시점 및 상태 확인의 어려움
- 운동 정보 탐색 이후 개인 운동 계획 수립의 어려움

MOVEBRIDGE는 이러한 문제를 해결하기 위해 공공데이터를 기반으로 운동 탐색, 영상 확인, 강좌 저장, 개인 운동 계획을 하나의 서비스로 연결합니다.

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 관심 운동 탐색 | 관심 분야, 운동 경험, 세부 종목에 따른 콘텐츠 검색 |
| 강좌 상세 검색 | 요일, 시간, 수강료 등 조건별 강좌 검색 |
| 온라인 영상 연계 | 동일 종목 및 관련 운동 분야 영상 제공 |
| 나의 운동 첫걸음 | 관심 운동과 경험 수준을 기반으로 단계별 콘텐츠 탐색 |
| 북마크 | 관심 강좌 저장 및 관리 |
| 개인 운동 시간표 | 주간 운동 일정 구성 및 관리 |
| 운동 완료 기록 | 날짜별 개인 운동 완료 여부 관리 |
| 공공데이터 분석 | 강좌 분포, 영상 연계 현황, 데이터 품질 시각화 |
| 회원 관리 | 이메일 회원가입, 로그인 및 사용자별 데이터 저장 |

## 서비스 이용 흐름

```mermaid
flowchart LR
    A[관심 운동 선택] --> B[운동 경험 선택]
    B --> C[관련 강좌 및 영상 탐색]
    C --> D[관심 강좌 북마크]
    D --> E[개인 운동 시간표 구성]
    E --> F[운동 완료 기록 관리]
```

## 활용 공공데이터

### 기관 개방 공공데이터

| 데이터명 | 제공기관 | 원본 규모 |
| --- | --- | ---: |
| 올림픽스포츠센터 강좌정보 | 한국체육산업개발(주) | 2,137건 |
| 온라인 강습 동영상 | 한국체육산업개발(주) | 56건 |

- [올림픽스포츠센터 강좌정보](https://www.data.go.kr/data/15110953/fileData.do)
- [온라인 강습 동영상](https://www.data.go.kr/data/15119388/fileData.do)

### 외부 참고 콘텐츠

기관 영상의 콘텐츠 연계 공백을 보완하기 위해 별도로 검토한 YouTube 참고 영상 131건을 활용합니다.

외부 참고 영상은 기관이 개방한 공공데이터에 포함하지 않으며, 서비스에서 출처를 구분하여 제공합니다.

### 데이터 구성

| 구분 | 건수 |
| --- | ---: |
| 전체 공개 강좌 기록 | 2,137 |
| 2026년 이전 강좌 기록 | 1,737 |
| 2026년 수강월 기록 | 400 |
| 일반 검색 대상 강좌 기록 | 399 |
| 기관 온라인 강습 영상 | 56 |
| 외부 참고 영상 | 131 |

분석 기준일: 2026년 11월 27일

※ 공개 강좌 기록 수는 실제 운영 중인 강좌 수 또는 현재 모집 가능한 강좌 수를 의미하지 않습니다.

## 공공데이터 분석 결과

### 강좌 분류 근거

전체 공개 강좌 기록을 표준 운동 종목과 상위 운동 분야로 분류하고, 분류 근거에 따른 상태를 별도로 관리합니다.

| 분류 상태 | 전체 강좌 기록 | 일반 검색 대상 |
| --- | ---: | ---: |
| 근거 확인 | 2,052 | 394 |
| 약어 추정 | 4 | 2 |
| 확인 필요 | 24 | 3 |
| 과거 전용 종목 검토 | 57 | - |
| 합계 | 2,137 | 399 |

### 강좌·영상 연계 현황

근거가 확인된 일반 검색 강좌의 세부 종목 19개를 기준으로 분석하였습니다.

| 분석 항목 | 결과 |
| --- | --- |
| 기관 영상만 활용한 동일 종목 연계 | 3/19종목 (15.8%) |
| 외부 영상 추가 후 동일 종목 연계 | 5/19종목 (26.3%) |
| 추가 연계 종목 | 요가, 줌바댄스 |
| 동일 종목·동일 분야 영상 연계 공백 | 348/394건 (88.3%) |

연계가 가능한 콘텐츠뿐 아니라 연계가 부족한 분야도 함께 공개하여 향후 공공데이터 개선에 활용할 수 있도록 구성하였습니다.

### 데이터 품질 관리

| 품질 이슈 | 건수 | 서비스 대응 |
| --- | ---: | --- |
| 일시중지 표현 | 7 | 기본 로드맵 및 자동 일정 반영 제한 |
| 강좌명과 수강시간 불일치 | 3 | 자동 일정 반영 보류 |
| 2026년 특수 종료일 | 380 | 실제 운영 상태와 구분 |
| 일반 종료일 경과 | 20 | 기록상 종료 및 모집 미확인 안내 |

공공데이터에 포함된 불확실한 정보를 임의로 확정하지 않으며, 데이터 품질 검증 결과를 실제 서비스 기능에 반영합니다.

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Frontend | React 19, TypeScript, Vite |
| Styling | Tailwind CSS 4 |
| Backend | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth |
| Security | Row Level Security (RLS) |
| Data Processing | Python, CSV, JSON |
| Testing | Node.js Test Runner, pgTAP, Maestro |
| CI | GitHub Actions |
| Deployment | Vercel, Supabase |
| Package Manager | pnpm |
| Version Control | Git, GitHub |

## 시스템 아키텍처

```mermaid
flowchart TD
    A[공공데이터포털] --> C[Python 데이터 처리]
    B[외부 참고 영상] --> C

    C --> D[데이터 정제 및 표준화]
    D --> E[종목 분류 및 콘텐츠 연계]
    E --> F[CSV / JSON 데이터]

    F --> G[React 웹 애플리케이션]

    H[사용자] --> G

    G --> I[강좌 및 영상 검색]
    G --> J[운동 첫걸음 로드맵]
    G --> K[공공데이터 분석]
    G --> L[북마크 및 개인 시간표]

    G <-->|인증| M[Supabase Auth]
    G <-->|사용자 데이터 저장| N[PostgreSQL]
    N --> O[Row Level Security]

    P[Vercel] --- G
```

## Getting Started

### 개발 환경

- Node.js 22
- pnpm 10.34.3
- Supabase 프로젝트: 회원 인증 및 개인 데이터 저장 기능 사용 시 필요

### 저장소 복제

```sh
git clone https://github.com/gr0111/Movebridge.git
cd Movebridge
```

### 프론트엔드 실행

```sh
cd Frontend
pnpm install --frozen-lockfile
pnpm dev
```

### 환경변수

Supabase 연동을 위해 다음 환경변수를 설정합니다.

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_PUBLISHABLE_KEY=
```

실제 환경변수 및 민감한 인증 정보는 Git 저장소에 포함하지 않습니다.

### 테스트

```sh
node --test src/data/*.test.mjs src/auth/*.test.mjs src/features/*/*.test.mjs
```

### 타입 검사

```sh
pnpm exec tsc --noEmit
```

### 프로덕션 빌드

```sh
pnpm build
```

## CI 및 테스트 자동화

GitHub Actions를 활용하여 프론트엔드와 Supabase 검사를 수행합니다.

- 프론트엔드 단위 테스트
- TypeScript 타입 검사
- 프로덕션 빌드 검사
- Supabase 마이그레이션 검사
- PostgreSQL pgTAP 테스트
- RLS 정책 검증
- Maestro 웹 스모크 테스트

관련 워크플로:

- [CI Workflow](.github/workflows/ci.yml)
- [Maestro Web Smoke](.github/workflows/maestro-web.yml)

## 프로젝트 차별성

- 기관 공공데이터를 핵심 정보원으로 활용
- 온라인 영상과 오프라인 강좌의 종목 기반 연계
- 과거 강좌 기록과 일반 검색 대상 데이터 분리
- 데이터 분류의 추정 및 확인 필요 상태 관리
- 기관 영상과 외부 참고 영상의 명확한 출처 구분
- 콘텐츠 연계 공백의 정량적 분석
- 데이터 품질 문제를 개인 운동 일정 기능에 반영
- 운동 탐색부터 개인 계획 수립까지 연결

## 기대효과

### 이용자

- 공공체육 정보 접근성 향상
- 운동 입문자의 정보 탐색 부담 완화
- 온라인 콘텐츠와 오프라인 강좌의 연결
- 개인 운동 계획 수립 지원

### 공공기관

- 종목별 공공체육 콘텐츠 제공 현황 파악
- 영상 콘텐츠 연계 공백 확인
- 데이터 표준화 및 품질 개선 참고자료 확보
- 공공데이터 활용 가능성 확대

## 서비스 한계

- 공개 강좌 기록은 현재 운영 또는 모집 가능 여부를 보장하지 않습니다.
- 종목 기반 콘텐츠 연계는 공식 교육과정 간의 연결을 의미하지 않습니다.
- 운동 경험별 정렬은 전문적인 운동 처방이나 공식 난이도 평가가 아닙니다.
- 개인 운동 시간표는 강좌 예약, 신청, 결제 또는 출석 확인 기능을 제공하지 않습니다.
- 실제 운동 참여율 증가 등 장기적인 이용자 효과는 아직 검증되지 않았습니다.

## 향후 발전 방향

- 공공데이터 갱신 및 정제 프로세스 개선
- 운동 종목 표준 분류체계 고도화
- 강좌와 영상의 콘텐츠 연계 범위 확대
- 운동 첫걸음 로드맵 개선
- 데이터 품질 및 보안 검증 강화
- 사용자 경험 및 웹 접근성 개선

## 출처 및 저작권

본 서비스는 한국체육산업개발(주)이 공공데이터포털을 통해 개방한 데이터를 활용합니다.

외부 참고 영상의 저작권은 각 원저작권자에게 있으며, 서비스에서는 출처 및 원본 링크를 제공합니다.

MOVEBRIDGE는 한국체육산업개발(주)의 공식 운영 서비스가 아닌 독립적으로 개발된 공공데이터 활용 프로젝트입니다.

---

**MOVEBRIDGE — 운동 탐색에서 실천까지**

2026 공공데이터 활용 경진대회 출품 프로젝트
