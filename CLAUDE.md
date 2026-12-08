# CLAUDE.md

이 파일은 이 저장소에서 작업할 때 Claude Code가 따라야 할 가이드입니다.

## 작업 원칙 (최우선)

- **지시한 것만 작업한다.** 요청받지 않은 파일 생성, 기능 추가, 리팩터링, 삭제는 하지 않는다.
- **지시가 없는 경우 반드시 사용자에게 확인받는다.** 판단이 필요하거나 범위가 불분명하면 임의로 진행하지 말고 먼저 묻는다.

## 프로젝트 개요

HTML, JavaScript(바닐라), Tailwind CSS, Lucide 아이콘으로 만드는 간단한 쇼핑몰입니다. 빌드 도구 없이 브라우저에서 바로 열어 동작하는 정적 사이트를 목표로 합니다.

## 기술 스택

- **HTML5**: 시맨틱 태그 사용 (`header`, `main`, `section`, `footer` 등)
- **JavaScript**: ES6+ 바닐라 JS (프레임워크/번들러 없음)
- **Tailwind CSS**: CDN 방식 (`<script src="https://cdn.tailwindcss.com"></script>`)
- **Lucide**: CDN 방식 (`https://unpkg.com/lucide@latest`), `<i data-lucide="아이콘이름"></i>` 후 `lucide.createIcons()` 호출

## 실행 방법

- 빌드/설치 과정 없음. `index.html`을 브라우저에서 직접 열거나 간단한 로컬 서버를 사용합니다.
  - `npx serve .` 또는 `python -m http.server 8000`

## 코딩 컨벤션

- 들여쓰기 2칸, 세미콜론 사용, 문자열은 작은따옴표 우선
- 변수/함수는 `camelCase`, 상수는 `UPPER_SNAKE_CASE`
- 주석과 UI 텍스트는 한국어, 코드 식별자는 영어
- 스타일은 Tailwind 유틸리티 클래스를 우선 사용하고, 반응형은 모바일 우선으로 작성
- 동적으로 아이콘을 추가한 뒤에는 `lucide.createIcons()`를 다시 호출
- 새 라이브러리나 빌드 도구는 확인 없이 추가하지 않는다 (CDN 기반 유지)
