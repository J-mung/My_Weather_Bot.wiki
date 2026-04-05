<h2>1. 기술 스택</h2>
<ul>
<li>package manager는 <code>npm</code> 사용</li>
<li>Cloudflare Pages로 배포</li>
</ul>

분류 | 선택 | 권장 버전 | 비고 | 설치 여부
-- | -- | -- | -- | --
런타임 | Node.js (LTS) | 22.12+ | Vite 7 요구사항 (Node 20.19+ 이상) | ⚠️ 확인 필요
빌드 툴 | Vite | 7.3.1 | 최신 버전 사용 중, 빠른 HMR | ✅
UI 프레임워크 | React | 19.2.0 | 최신 버전 (18 대비 Concurrent 기능 강화) | ✅
DOM 렌더링 | react-dom | 19.2.0 | React 19 대응 | ✅
라우팅 | react-router-dom | 7.13.1 | 최신 v7, data router 기반 확장성 | ✅
서버 상태 | @tanstack/react-query | 5.90.21 | 서버 상태 관리 표준, 캐싱/동기화 | ✅
개발 도구 | react-query-devtools | 5.96.2 | 쿼리 디버깅 | ✅
HTTP | Axios | 1.13.5 | 인터셉터 기반 공통 처리 | ✅
스타일 유틸 | clsx | 2.1.1 | 조건부 className 처리 | ✅
스타일 유틸 | tailwind-merge | 3.5.0 | Tailwind class 충돌 해결 | ✅
스타일 패턴 | class-variance-authority | 0.7.1 | 컴포넌트 variant 관리 | ✅
CSS 프레임워크 | Tailwind CSS | 4.2.1 | 최신 v4 (Vite plugin 사용) | ✅
Tailwind 빌드 | @tailwindcss/vite | 4.2.1 | Vite 통합 플러그인 | ✅
Tailwind CLI | @tailwindcss/cli | 4.2.1 | 별도 빌드/유틸 | ✅
검색 | fuse.js | 7.1.0 | 클라이언트 fuzzy search | ✅
유틸 | uuid | 13.0.0 | 고유 ID 생성 | ✅
린트 | ESLint | 9.39.1 | 최신 flat config 기반 | ✅
린트 확장 | typescript-eslint | 8.48.0 | TS lint 지원 | ✅
린트 확장 | eslint-plugin-react-hooks | 7.0.1 | Hook 규칙 검사 | ✅
린트 확장 | eslint-plugin-react-refresh | 0.4.24 | HMR 안정성 | ✅
포맷터 | Prettier | 3.8.1 | 코드 스타일 통일 | ✅
TS | TypeScript | 5.9.3 | 최신 안정 버전 | ✅
Vite React | @vitejs/plugin-react | 5.1.1 | Fast Refresh 지원 | ✅
타입 | @types/react | 19.2.7 | React 19 타입 | ✅
타입 | @types/react-dom | 19.2.3 | ReactDOM 타입 | ✅
타입 | @types/node | 24.10.1 | Node 환경 타입 | ✅

<h2>2. 설계 페이지</h2>

