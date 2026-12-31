# 프로젝트 가이드 (AGENTS.md)

이 파일은 Devin(Devin Desktop 로컬 세션 및 Cloud 세션)이 이 프로젝트에서 새 세션을 시작할 때마다 자동으로 읽는 프로젝트 공통 규칙과 컨텍스트입니다.

## 프로젝트 개요
- **스택**: Node.js + Express (`~4.16.1`), Nunjucks 템플릿 엔진 (`views/`), CommonJS (`require`/`module.exports`)
- **배포 환경**: Cloudtype (지원 Node 버전: 8, 10, 12, 14, 16, 18 — `README.md` 참고)
- **환경변수**: `PORT` (기본값 `3000`), `NODE_ENV` (기본값 `production`)

## 디렉토리 구조
- `bin/www`: HTTP 서버 진입점 (`PORT` 설정 및 리스닝)
- `app.js`: Express 앱 설정, 미들웨어, Nunjucks 뷰 엔진, 라우터 마운트, 404/에러 핸들러
- `routes/`: Express 라우터 (`routes/index.js` 등)
- `views/`: Nunjucks 템플릿 (`index.html` 등)
- `public/`: 정적 자산 (`stylesheets/`, `images/`)
- `docs/PROGRESS.md`: 작업 진행 현황, 완료 내역, 다음 할 일(TODO), 주요 결정 사항

## 실행 명령어
```bash
npm ci      # 의존성 설치
npm start   # 서버 실행 (node ./bin/www, 기본 포트 3000)
```

## 세션 간 맥락 유지 규칙
1. **세션 시작 시**: `docs/PROGRESS.md`를 먼저 읽어 현재 진행 상황, 최근 결정 사항, 다음 할 일을 파악합니다.
2. **작업 완료 시**: 중요한 변경이나 결정이 있었다면 `docs/PROGRESS.md`의 완료 내역·다음 할 일·결정 사항을 최신 상태로 업데이트합니다.
3. **개인 규칙**: 저장소에 커밋하지 않을 개인 작업 습관이나 선호는 프로젝트 루트의 `AGENTS.local.md`에 작성합니다 (`.gitignore`에 등록됨).

## 코딩 컨벤션
- 기존 코드 스타일(CommonJS `require`/`module.exports`, Express 라우터 분리 패턴)을 따릅니다.
- 새 라우터를 추가할 때는 `routes/`에 파일을 만들고 `app.js`에 마운트합니다.
- 의존성을 변경할 때는 `package.json`과 락파일(`package-lock.json` 또는 `yarn.lock`)의 일관성을 유지합니다.
