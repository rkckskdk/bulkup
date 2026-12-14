# BULKUP (GitHub Pages)

마누스에서 쓰던 벌크업 트래커를 GitHub Pages로 옮긴 버전입니다. 서버 없이 브라우저에서 동작하고, 기록은 이 저장소의 `data/db.json`에 저장됩니다.

- 사이트: `docs/` (빌드된 화면). `docs/`가 바뀌면 `.github/workflows/pages.yml`이 다시 게시합니다.
- 기록: `data/db.json`. 화면에서 기록하면 이 파일이 GitHub API로 바로 저장되고, 다른 기기는 몇 초 안에 따라옵니다.
- 편집: 기기마다 처음 한 번 편집 비밀번호를 넣습니다. 비밀번호로 암호화한 GitHub 토큰이 `edit-key.json`에 있습니다.
- 지난 주간 AI 리포트: `data/archive-weekly-reports.json` (보관용)
- 소스: `bulkup-source.zip`. 마누스 원본 코드에서 남긴 기능만 두고, 서버 대신 브라우저용 데이터 계층(`client/src/local/`)을 붙였습니다.
  수정할 때: 압축을 풀고 `pnpm install` → `npx vite build` → `dist/public/`을 `docs/`에 덮어쓰기.
  테스트: `npx vitest run -c vitest.local.config.ts`
