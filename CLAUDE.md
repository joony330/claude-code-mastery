# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 언어 및 커뮤니케이션 규칙
- **기본 응답 언어**: 한국어
- **코드 주석**: 한국어로 작성
- **커밋 메시지**: 한국어로 작성
- **변수명/함수명**: camelCase (영어)

## 프로젝트 개요
개발자 포트폴리오 웹사이트입니다. 순수 HTML, CSS, JavaScript 기반의 정적 사이트로, 빌드 도구 없이 직접 실행 가능합니다.

## 기술 스택
- **HTML5**: 시맨틱 마크업
- **CSS3 + TailwindCSS**: CDN 기반 (인라인 config)
- **JavaScript (ES6+)**: 브라우저 네이티브 API 사용
- **Google Fonts**: Inter 폰트
- **Font Awesome 6.4.0**: 아이콘

## 실제 프로젝트 구조
```
.
├── portfolio-resume/
│   ├── index.html        # 메인 페이지 (TailwindCSS 인라인 config 포함)
│   ├── css/
│   │   └── style.css     # 커스텀 CSS (추가 애니메이션 등)
│   └── js/
│       └── main.js       # 네비게이션, 타이핑 효과 등
├── tailwind.config.js    # 사용되지 않음 (CDN 사용)
└── README.md
```

## 외부 의존성
- **TailwindCSS CDN**: `https://cdn.tailwindcss.com`
- **Font Awesome CDN**: `cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css`
- **Google Fonts API**: Inter (300, 400, 500, 600, 700, 800, 900)

## 개발 서버 실행
빌드 과정이 없으므로 로컬 서버에서 직접 실행:
```bash
# Python
python -m http.server 8000

# 또는 VS Code Live Server 확장 사용
```

## 아키텍처 특성

### TailwindCSS 설정
- **위치**: `index.html`의 `<script>` 태그 내 인라인 config
- **커스텀 색상**:
  - `dark-bg`: `#0a0e27` (배경)
  - `dark-card`: `#1a1f3a` (카드)
  - `dark-border`: `#2a3050` (테두리)
  - `accent-orange`: `#FF6B6B` (메인 강조색)
  - `accent-coral`: `#FE5E5E` (보조 강조색)
- **커스텀 애니메이션**: `gradient`, `float`, `pulse-slow`

### JavaScript 패턴
- DOM 이벤트 기반 (이벤트 위임)
- 부드러운 스크롤 네비게이션
- 스크롤 위치에 따른 네비게이션 활성화
- 타이핑 효과 (`setTimeout` 기반)
- 모바일 메뉴 토글

## 코딩 규칙

### 모든 언어
- 들여쓰기: 2칸 스페이스
- 따옴표: 작은따옴표 사용

### HTML
- 시맨틱 태그 사용 (header, nav, section, footer)
- 모바일 우선 반응형 디자인
- TailwindCSS 유틸리티 클래스 우선

### JavaScript
- 간단한 JSDoc 주석 추가
- 네이티브 DOM API 사용 (jQuery 미사용)
- `document.addEventListener('DOMContentLoaded', ...)` 패턴

### CSS (style.css)
- Tailwind로 커버되지 않는 커스텀 스타일만 작성
- CSS 변수나 애니메이션 정의

## 성능 목표
- Lighthouse: 90+ (성능, SEO, 접근성)
- 첫 로딩: 3초 이내

## 테스트
- 크로스 브라우저 (Chrome, Firefox, Safari, Edge)
- 반응형 디자인 (모바일, 태블릿, 데스크톱)
- Lighthouse 성능 측정

## 배포
- GitHub Pages 또는 Netlify