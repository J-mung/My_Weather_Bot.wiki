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

1. [1. 요구사항](https://github.com/J-mung/My_Weather_Bot/wiki/1.-%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD)
2. [2. 사용자 시나리오](https://github.com/J-mung/My_Weather_Bot/wiki/2.-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4)
3. [3. 와이어 프레임 스케치](https://github.com/J-mung/My_Weather_Bot/wiki/3.-%EC%99%80%EC%9D%B4%EC%96%B4-%ED%94%84%EB%A0%88%EC%9E%84-%EC%8A%A4%EC%BC%80%EC%B9%98)
4. [4. 기능 정의](https://github.com/J-mung/My_Weather_Bot/wiki/4.-%EA%B8%B0%EB%8A%A5-%EC%A0%95%EC%9D%98)
5. [5. API 정의](https://github.com/J-mung/My_Weather_Bot/wiki/5.-API-%EC%A0%95%EC%9D%98)
6. [6. 검색 기능 개선](https://github.com/J-mung/My_Weather_Bot/wiki/6.-%EA%B2%80%EC%83%89-%EA%B8%B0%EB%8A%A5-%EA%B0%9C%EC%84%A0)
7. [7. Fuse 라이브러리 적용 시 이슈 개선](https://github.com/J-mung/My_Weather_Bot/wiki/7.-Fuse-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC-%EC%A0%81%EC%9A%A9-%EC%8B%9C-%EC%9D%B4%EC%8A%88-%EA%B0%9C%EC%84%A0)
8. [8. 웹 모바일 레이아웃 안정화 및 북마크 스타일 정리](https://github.com/J-mung/My_Weather_Bot/wiki/8.-%EC%9B%B9-%EB%AA%A8%EB%B0%94%EC%9D%BC-%EB%A0%88%EC%9D%B4%EC%95%84%EC%9B%83-%EC%95%88%EC%A0%95%ED%99%94-%EB%B0%8F-%EB%B6%81%EB%A7%88%ED%81%AC-%EC%8A%A4%ED%83%80%EC%9D%BC-%EC%A0%95%EB%A6%AC)
9. [9. 모바일 레이아웃 헤더 개선](https://github.com/J-mung/My_Weather_Bot/wiki/9.-%EB%AA%A8%EB%B0%94%EC%9D%BC-%EB%A0%88%EC%9D%B4%EC%95%84%EC%9B%83-%ED%97%A4%EB%8D%94-%EA%B0%9C%EC%84%A0)
10. [10. 북마크 화면 API 호출 개선안](https://github.com/J-mung/My_Weather_Bot/wiki/10.-%EB%B6%81%EB%A7%88%ED%81%AC-%ED%99%94%EB%A9%B4-API-%ED%98%B8%EC%B6%9C-%EA%B0%9C%EC%84%A0%EC%95%88)