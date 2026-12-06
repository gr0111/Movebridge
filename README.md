MOVEBRIDGE (무브릿)
공공데이터 기반 체육정보 탐색·콘텐츠 연계 및 개인 운동 계획 서비스

서비스 바로가기 · GitHub

2026년도 한국체육산업개발(주) 공공데이터 활용 경진대회 출품 프로젝트입니다.
프로젝트 소개
무브릿은 분산된 스포츠센터 강좌와 온라인 강습 영상을 종목별로 연결하여 운동 탐색부터 영상 확인, 관심 강좌 저장, 개인 운동 계획까지 지원합니다. 공개 기록의 품질과 연계 공백도 시각화하여 공공체육 데이터의 활용 및 개선에 필요한 참고 근거를 제공합니다.
주요 기능
- 강좌 탐색: 관심 운동 분야, 경험, 세부 종목, 요일, 시간, 수강료 조건 검색
- 영상 탐색: 동일 종목과 관련 분야 구분, 기관 영상과 외부 참고 영상의 출처 표시
- 나의 운동 첫걸음: 종목 관련성과 운동 경험을 반영한 단계별 콘텐츠 탐색
- 개인 운동 계획: 이메일 인증, 북마크, 주간 시간표, 날짜별 운동 완료 기록
- 공공데이터 분석: 연도·종목·유형별 기록 분포, 영상 연계 범위 및 품질 이슈 시각화
활용 공공데이터
출처	규모	활용
한국체육산업개발주식회사_올림픽스포츠센터 강좌정보_20260601	2,137행	강좌 분류·검색 및 기록 분석
한국체육산업개발주식회사_온라인 강습 동영상	56건	기관 영상 탐색 및 연계
외부 YouTube 참고 영상	131건	기관 영상의 종목별 공백 보완


외부 영상은 기관 개방 공공데이터에 합산하지 않습니다. 원본 CSV와 영상 검증 보고서는 Frontend/data/original/에 있습니다.
데이터 분석 결과
2026년 11월 27일 프로젝트 분석 기준입니다.
지표	결과
전체 공개 강좌 기록	2,137건
2026년 이전 기록	1,737건
2026년 수강월 기록	400건
일반 검색 대상	399건
일반 검색 대상 중 분류 근거 확인	394건
동일 종목 영상 연계 (기관 영상만)	3/19종목 (15.8%)
동일 종목 영상 연계 (외부 영상 포함)	5/19종목 (26.3%)
동일 종목·동일 분야 영상 연계 공백	348/394건 (88.3%)


일시중지 표현 7건과 시간 불일치 3건을 확인하고 자동 일정 반영을 제한합니다. 기록 수는 실제 운영 강좌 수나 모집 가능 여부가 아닙니다.
기술 스택
영역	기술
Frontend	React 19, TypeScript, Vite, Tailwind CSS 4
Backend	Supabase Auth, PostgreSQL, Row Level Security (RLS)
Data	Python, CSV, JSON, 분류·연계 검증 스크립트
CI / Test	GitHub Actions, Node.js Test Runner, pgTAP, Maestro
Deployment	Vercel, Supabase


서비스 구조
```mermaid
flowchart LR
    A[공공데이터 CSV] --> B[Python 정제 및 검증]
    E[외부 참고 영상] --> B
    B --> C[CSV / JSON 산출물]
    C --> D[React 웹서비스]
    U[사용자] <--> D
    D <--> F[Supabase Auth]
    D <--> G[PostgreSQL / RLS]
```
공공데이터 처리 계층과 회원별 저장 계층을 구분합니다.
로컬 실행
Node.js 22 및 pnpm 10.34.3 환경을 기준으로 합니다.
cd Frontend
pnpm install --frozen-lockfile
pnpm dev
계정 기능에는 VITE_SUPABASE_URL과 VITE_SUPABASE_PUBLISHABLE_KEY 설정이 필요합니다. 서버 전용 비밀 키는 프론트엔드에 포함하지 않습니다.
테스트 및 빌드
Frontend/에서 실행합니다.
node --test src/data/*.test.mjs src/auth/*.test.mjs src/features/*/*.test.mjs
pnpm exec tsc --noEmit
pnpm build
[CI](.github/workflows/ci.yml)는 main 대상 PR, main 푸시 및 수동 실행에서 프론트엔드와 Supabase 검사를 실행합니다. [Maestro web smoke](.github/workflows/maestro-web.yml)는 수동 실행 워크플로입니다.

세부 개발 및 검증 방법은 프론트엔드·백엔드 README를 참고하세요.
서비스 한계 및 유지관리
- 종목 기반 연계는 공식 교육과정 연결을 의미하지 않습니다.
- 입문 표현과 영상 표본 평가는 탐색 순서에만 사용하며 운동 처방이나 안전성 판정이 아닙니다.
- 시간표는 개인 계획 도구이며 강좌 신청·예약·결제·실제 출석 확인 기능은 제공하지 않습니다.
- 실시간 모집 상태와 운동 참여 증가 효과는 검증되지 않았습니다.
- 원본 데이터 갱신, 링크 유효성, 분류 규칙, 의존성 및 RLS 정책을 지속적으로 점검하는 것을 목표로 합니다.
