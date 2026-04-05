# CLAUDE.md

이 파일은 Claude Code (claude.ai/code)가 이 저장소의 코드를 다룰 때 참고하는 가이드입니다.

## 프로젝트 개요

김영인 AI Engineer의 개인 포트폴리오 웹사이트. GitHub Pages(`angus5552.github.io`)에서 호스팅되는 정적 사이트. [congchu/web-porfolio](https://github.com/congchu/web-porfolio) 템플릿 기반.

## GitHub 연동 정보

- **저장소**: [angus5552/angus5552.github.io](https://github.com/angus5552/angus5552.github.io) (Public)
- **GitHub Pages URL**: https://angus5552.github.io/
- **Pages 설정**: `main` 브랜치의 `/` (루트) 경로에서 빌드 (`build_type: legacy`). HTTPS 강제 적용됨.
- **배포 상태**: `built` (정상 배포 중)
- **커스텀 도메인**: 없음 (기본 `angus5552.github.io` 사용)
- **GitHub Actions 워크플로우**:
  - `.github/workflows/main.yml` — 플레이스홀더 (echo만 실행)
  - `.github/workflows/static.yml` — 정적 콘텐츠 Pages 배포
  - `pages-build-deployment` — GitHub Pages 자동 빌드/배포 (GitHub 내장)
- **브랜치 전략**: `main`이 기본 브랜치이자 배포 브랜치. 포지션별 브랜치(`hyundai_mlops`, `ai_platform_engineer`, `nlp_engineer`, `shinhan_bank` 등)로 포트폴리오 콘텐츠를 분리 관리.
- **배포 흐름**: `main` 브랜치에 push → GitHub Pages 자동 빌드 → https://angus5552.github.io/ 에 반영.

## 아키텍처

- **단일 페이지 앱**: `index.html`이 사이트 전체 — 모든 섹션(Home, About, Stack, Projects, Experience, Education)이 이 하나의 파일 안에서 앵커 링크로 연결된 div로 구성됨.
- **스타일링**: `scss/`의 SCSS 소스가 `css/style.css`로 컴파일됨. Bootstrap 4가 기본 프레임워크(`scss/bootstrap/`). 커스텀 스타일은 `scss/style.scss`에 있으며 기본 색상은 `#3e64ff`.
- **JS 스택**: jQuery 3.2.1, Bootstrap 4, AOS(스크롤 애니메이션), Owl Carousel, Magnific Popup, Waypoints, Stellar.js(패럴랙스). 커스텀 로직은 `js/main.js`에서 스크롤 동작, 텍스트 회전 애니메이션(`TxtRotate`), 프로그레스 바 렌더링, 스크롤스파이를 처리.
- **빌드 단계 없음**: 번들러, 패키지 매니저, 빌드 파이프라인이 없음. HTML/CSS/JS 파일을 직접 편집. SCSS를 변경할 경우 수동 컴파일 필요(자동 빌드 미설정).
- **배포**: `main` 브랜치에서 GitHub Pages 자동 배포. GitHub Actions 워크플로우(`.github/workflows/main.yml`)는 `echo` 명령만 실행하는 플레이스홀더.

## 개발

로컬에서 미리보기하려면 `index.html`을 브라우저에서 열거나 정적 파일 서버를 사용:

```bash
python3 -m http.server 8000
```

## 콘텐츠는 한국어

모든 포트폴리오 콘텐츠(프로젝트 설명, 경력 사항, 학력)는 한국어로 작성됨. 콘텐츠 섹션 편집 시 한국어를 유지할 것.
