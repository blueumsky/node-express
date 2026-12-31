# 프로젝트 진행 현황 (PROGRESS.md)

새 대화 세션을 열 때 Devin이 이 파일을 읽어 이전 작업 맥락을 이어받을 수 있도록 유지하는 문서입니다.
작업이 끝나면 Devin에게 `"docs/PROGRESS.md 업데이트해 줘"`라고 요청해 최신화하세요.

## 현재 상태
- Express + Nunjucks 기본 템플릿 구조 세팅 완료 (`GET /` → `views/index.html`)
- 프로젝트 공통 에이전트 가이드(`AGENTS.md`) 및 진행 현황 문서(`docs/PROGRESS.md`) 구성 완료

## 완료된 작업
- [x] 초기 Express 프로젝트 템플릿 구성 (`app.js`, `bin/www`, `routes/index.js`, `views/index.html`)
- [x] 세션 간 프로젝트 맥락 공유를 위한 `AGENTS.md` 및 `docs/PROGRESS.md` 추가

## 진행 중 / 다음 할 일 (TODO)
- [ ] (여기에 다음 구현할 기능이나 수정 사항을 적어 두세요)

## 주요 결정 사항
- 뷰 엔진으로 Nunjucks 사용 (`app.js`에서 `views` 디렉토리 watch 활성화)
- 모든 새 세션이 프로젝트 규칙을 자동으로 불러오도록 루트 `AGENTS.md` 운영

## 메모 및 주의사항
- `app.js` 에러 핸들러가 `res.render('error')`를 호출하지만 현재 `views/error.njk`(또는 `error.html`) 파일이 아직 없으므로, 에러 페이지가 필요하면 추가해야 합니다.
- `app.js`의 `usersRouter`는 현재 주석 처리되어 있습니다.
