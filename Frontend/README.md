# MOVEBRIDGE Frontend

> 공공체육 정보를 탐색하고, 나만의 운동 계획을 구성하는 웹 애플리케이션

![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

## Overview

MOVEBRIDGE Frontend는 React와 TypeScript를 기반으로 구현된 공공체육 정보 탐색 웹 애플리케이션입니다.

한국체육산업개발(주)이 개방한 스포츠센터 강좌정보와 온라인 강습 영상, 외부 참고 영상 데이터를 활용하여 운동 탐색, 운동 첫걸음 로드맵, 북마크, 개인 운동 시간표 및 공공데이터 분석 화면을 제공합니다.

## Live Demo

[MOVEBRIDGE 서비스 바로가기](https://movebridge.vercel.app)

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| UI Framework | React 19 |
| Language | TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS 4 |
| Backend Integration | Supabase |
| Runtime | Node.js 22 |
| Package Manager | pnpm 10.34.3 |
| Unit Testing | Node.js Test Runner |
| Web Testing | Maestro |
| CI | GitHub Actions |
| Deployment | Vercel |

## 주요 화면 및 기능

### 1. 홈페이지

- MOVEBRIDGE 서비스 소개
- 관심 운동 탐색 기능 연결
- 운동 첫걸음 로드맵 연결
- 주요 서비스 기능 접근

### 2. 관심 운동 탐색

사용자의 관심 운동 분야와 운동 경험을 기반으로 관련 강좌 및 영상 콘텐츠를 탐색합니다.

#### 검색 조건

- 관심 운동 분야
- 운동 경험
- 세부 운동 종목
- 요일
- 운동 시간
- 수강료

#### 검색 결과

- 스포츠센터 강좌정보
- 수강 대상 및 수강료
- 강좌 시간 및 요일
- 관련 온라인 강습 영상
- 데이터 출처 및 분류 근거
- 운영 상태 확인 필요 안내

### 3. 나의 운동 첫걸음

운동을 시작하거나 새로운 운동 종목을 탐색하는 이용자를 위한 단계별 콘텐츠 탐색 로드맵입니다.

기존 운동 종목 분류를 기반으로 강좌 및 영상을 연결하며, 사용자가 선택한 운동 경험에 따라 콘텐츠의 탐색 순서를 조정합니다.

#### 콘텐츠 연계 우선순위

1. 세부 종목 일치
2. 종목 추정 일치
3. 같은 관심 운동 분야

#### 운동 경험별 정렬

| 운동 경험 | 우선 표시 기준 |
| --- | --- |
| 처음 시작 | 제목의 입문 표현, 외부 영상의 입문·기초 표본 평가 |
| 운동 경험 있음 | 외부 영상의 중급·고급 표본 평가 |

각 연계 그룹 내에서 운동 경험별 우선순위를 적용하며, 그 외 콘텐츠는 기존 자료 순서를 유지합니다.

입문 관련 제목 표현과 외부 영상 표본 평가는 탐색 순서를 결정하기 위한 보조 기준으로만 사용합니다.

공식 난이도 평가, 전문 운동 처방 또는 개인별 운동 적합성을 보장하지 않습니다.

#### 로드맵 제외 기준

- 운동 외 콘텐츠
- 종목 확인이 필요한 자료
- 일시중지 표현이 확인된 강좌 등 기본 로드맵 제한 대상

로드맵의 검색 범위와 일반 검색 범위를 구분하며, 기존 데이터를 임의로 삭제하지 않습니다.

#### 데이터 보존

다음 데이터는 기존 데이터셋에서 유지합니다.

| 데이터 | 건수 |
| --- | ---: |
| 2026년 원본 강좌 기록 | 400 |
| 일반 검색 대상 강좌 기록 | 399 |
| 기관 영상 | 56 |
| 외부 참고 영상 | 131 |

로드맵의 선택 조건과 단계는 현재 앱 탭에서 유지합니다.

로그인한 사용자의 북마크와 일정은 기존 계정 저장 기능을 사용합니다.

### 4. 온라인 영상 탐색

- 기관 공개 영상 및 외부 참고 영상 구분
- 동일 종목 및 관련 분야 콘텐츠 탐색
- 영상 출처 및 원본 링크 제공
- 운동 경험에 따른 콘텐츠 우선 안내

외부 영상은 기관 공공데이터의 일부로 표시하지 않습니다.

### 5. 북마크

사용자가 관심 있는 강좌를 저장하고 관리할 수 있는 기능입니다.

- 관심 강좌 저장
- 저장된 강좌 조회
- 북마크 해제
- 로그인 계정과 연계된 데이터 관리
- 새로고침 이후 저장 상태 유지

### 6. 개인 운동 시간표

공개 강좌 기록을 참고하여 개인 운동 계획을 수립할 수 있도록 지원합니다.

- 주간 운동 시간표
- 관심 강좌 기반 운동 일정 구성
- 개인 일정 관리
- 날짜별 운동 완료 기록
- 사용자 계정 기반 데이터 저장

시간정보 불일치 또는 일시중지 기록의 자동 일정 반영은 제한됩니다.

개인 운동 시간표는 공식 강좌 신청, 예약 또는 실제 출석 확인 기능이 아닙니다.

### 7. 공공데이터 분석

공공데이터의 제공 현황과 품질 검증 결과를 시각화합니다.

#### 분석 항목

- 연도별 강좌 기록 분포
- 운동 분야별 강좌 기록 분포
- 세부 종목별 콘텐츠 현황
- 기관 영상 및 외부 참고 영상 분포
- 강좌·영상 연계 현황
- 콘텐츠 연계 공백
- 운동 종목 분류 근거
- 데이터 품질 검증 결과

분석 화면에는 데이터 출처, 분석 기준일 및 집계 기준을 구분하여 표시합니다.

공개 강좌 기록 수를 현재 운영 강좌 수 또는 실제 국민 수요로 해석하지 않습니다.

### 8. 회원 인증

Supabase Auth를 활용하여 사용자 인증을 처리합니다.

- 이메일 회원가입
- 로그인
- 로그아웃
- 인증 상태 관리
- 로그인 사용자별 북마크 및 일정 연계

## 프론트엔드 아키텍처

```mermaid
flowchart TD
    A[사용자] --> B[React Application]

    B --> C[홈페이지]
    B --> D[운동 검색]
    B --> E[운동 첫걸음]
    B --> F[공공데이터 분석]
    B --> G[개인 운동 시간표]

    H[CSV / JSON 데이터] --> D
    H --> E
    H --> F

    B <--> I[Supabase Auth]
    B <--> J[Supabase Database]

    J --> K[북마크]
    J --> L[개인 일정]
    J --> M[운동 완료 기록]
```

## 주요 디렉터리

| 경로 | 역할 |
| --- | --- |
| `src/data/` | 서비스 데이터 관련 로직 및 테스트 |
| `src/auth/` | 사용자 인증 관련 로직 및 테스트 |
| `src/features/` | 주요 서비스 기능 관련 로직 및 테스트 |
| `data/original/` | 원본 CSV 및 영상 검증 보고서 |
| `../.github/workflows/` | CI 및 웹 테스트 워크플로 |
| `../.maestro/web/` | Maestro 웹 테스트 |

## Getting Started

### 사전 요구사항

- Node.js 22
- pnpm 10.34.3

### 저장소 복제

```sh
git clone https://github.com/gr0111/Movebridge.git
cd Movebridge
```

### 의존성 설치

```sh
cd Frontend
pnpm install --frozen-lockfile
```

### 개발 서버 실행

```sh
pnpm dev
```

터미널에 표시되는 개발 서버 주소를 브라우저에서 열어 서비스를 확인합니다.

## Environment Variables

Supabase 인증 및 개인 데이터 저장 기능을 사용하려면 다음 환경변수를 설정합니다.

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_PUBLISHABLE_KEY=
```

관리자 권한 키 또는 서버 전용 비밀키를 프론트엔드 환경변수에 포함하지 않습니다.

## Testing

프론트엔드 디렉터리에서 Node.js Test Runner를 사용하여 데이터, 인증 및 기능별 테스트를 실행합니다.

```sh
node --test src/data/*.test.mjs src/auth/*.test.mjs src/features/*/*.test.mjs
```

### 주요 검증 영역

- 공공데이터 처리 및 검색 결과
- 운동 종목 분류
- 강좌 및 영상 연계
- 운동 경험별 정렬
- 운동 첫걸음 로드맵
- 사용자 인증
- 개인 데이터 관련 기능
- 데이터 품질 정책 반영

## Type Checking

TypeScript 타입 검사는 다음 명령어로 실행합니다.

```sh
pnpm exec tsc --noEmit
```

## Production Build

프로덕션 빌드는 다음 명령어로 생성합니다.

```sh
pnpm build
```

생성된 빌드를 확인하려면 다음 명령어를 실행합니다.

```sh
pnpm preview
```

## GitHub Actions

[CI Workflow](../.github/workflows/ci.yml)는 다음 조건에서 실행됩니다.

- `main` 브랜치 대상 Pull Request
- `main` 브랜치 Push
- 수동 Workflow 실행

프론트엔드 검사는 Node.js 22와 pnpm 10.34.3을 사용합니다.

### CI 검사 항목

- 의존성 설치
- 프론트엔드 테스트
- TypeScript 타입 검사
- 프로덕션 빌드
- Supabase 데이터베이스 검사

프론트엔드와 Supabase 검사는 두 개의 독립적인 작업으로 실행됩니다.

## Maestro Web Smoke Test

Maestro를 사용하여 실제 브라우저 환경에서 주요 사용자 흐름을 검증합니다.

### 테스트 환경

| 항목 | 버전 및 환경 |
| --- | --- |
| Java | 21 |
| Maestro CLI | 2.12.1 |
| Browser | Chromium 기반 공식 웹 모드 |
| Screen Size | 1440 × 1000 |
| Preview Port | 4175 |

### 테스트 시나리오

| 시나리오 | 검증 내용 |
| --- | --- |
| 홈페이지 및 관심 운동 검색 | 홈페이지 접근 및 운동 검색 흐름 |
| 공공데이터 현황 | 데이터 현황 및 분석 차트 표시 |
| 서비스 소개 | 서비스 소개 화면 접근 |
| 운동 첫걸음 | 로드맵 탐색 및 시간표 연결 |

### GitHub Actions 실행

[Maestro Web Smoke Workflow](../.github/workflows/maestro-web.yml)는 수동 실행 워크플로입니다.

워크플로가 기본 브랜치에 추가되어 있는 경우 다음 경로에서 실행할 수 있습니다.

```text
GitHub Repository
    → Actions
    → Maestro web smoke
    → Run workflow
```

### 테스트 결과

워크플로 실행 결과에는 다음 자료가 첨부됩니다.

- JUnit 테스트 보고서
- 테스트 실행 로그
- 테스트 실패 화면
- Vite preview 로그

### 로컬 Maestro 테스트

Java 21 및 공식 Maestro CLI 2.12.1을 준비합니다.

- [Maestro CLI 2.12.1](https://github.com/mobile-dev-inc/Maestro/releases/tag/cli-2.12.1)

저장소 루트에서 다음 명령어를 실행합니다.

```sh
pnpm --dir Frontend install --frozen-lockfile

VITE_SUPABASE_URL= VITE_SUPABASE_PUBLISHABLE_KEY= pnpm --dir Frontend build

pnpm --dir Frontend preview --host 127.0.0.1 --port 4175 --strictPort
```

같은 저장소 루트의 다른 터미널에서 다음 명령어를 실행합니다.

```sh
maestro test --headless --screen-size 1440x1000 .maestro/web
```

위 환경은 회원 인증에 의존하지 않는 공개 기능용 테스트 환경입니다.

공식 웹 모드는 Chromium을 기반으로 하며, 최초 실행 시 브라우저 드라이버 준비 시간이 추가될 수 있습니다.

### 참고 문서

- [Maestro Web Browser Documentation](https://docs.maestro.dev/get-started/supported-platform/web-browser)
- [GitHub Actions 수동 실행 안내](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow)

## Deployment

MOVEBRIDGE Frontend는 Vercel을 통해 배포합니다.

| 항목 | 설정 |
| --- | --- |
| Hosting Platform | Vercel |
| Framework | React / Vite |
| Backend | Supabase |
| Production URL | https://movebridge.vercel.app |

배포 전 프론트엔드 테스트, 타입 검사, 프로덕션 빌드 및 주요 기능 동작을 확인합니다.

## UI/UX 설계 원칙

- 운동 입문자 중심의 정보 탐색
- 일관된 운동 종목 분류
- 직관적인 검색 및 필터 구성
- 데이터 출처의 명확한 표시
- 기관 영상과 외부 참고 영상 구분
- 불확실한 정보에 대한 확인 필요 안내
- 검색에서 개인 운동 계획까지 자연스럽게 이어지는 사용자 흐름

## 데이터 출처

- [한국체육산업개발(주) 올림픽스포츠센터 강좌정보](https://www.data.go.kr/data/15110953/fileData.do)
- [한국체육산업개발(주) 온라인 강습 동영상](https://www.data.go.kr/data/15119388/fileData.do)
- 별도로 검토한 외부 YouTube 참고 영상

원본 CSV 및 영상 검증 보고서는 `data/original/`에서 관리합니다.

## References

- [React](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/)
- [Vite](https://vite.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [Supabase](https://supabase.com/docs)
- [Maestro](https://docs.maestro.dev/)
- [Vercel](https://vercel.com/docs)

---

**MOVEBRIDGE Frontend**

Discover Sports, Build Your Routine.
