# CLAUDE.md

이 파일은 이 저장소에서 작업하는 Claude Code(claude.ai/code)에게 안내를 제공합니다.

## 프로젝트 개요

홍길순 개인 프로필/포트폴리오 사이트. 빌드 도구 없는 순수 정적 사이트로, 단일 파일(`index.html`)로 완결됩니다.

## 실행 방법

빌드 불필요 — `index.html`을 브라우저에서 직접 열면 됩니다.

```
# VS Code Live Server 확장을 쓰는 경우
index.html 우클릭 → Open with Live Server

# 또는 브라우저에서 직접
파일 탐색기에서 index.html 더블클릭
```

## 기술 스택

- **HTML5 / CSS3 / JavaScript** — 외부 프레임워크 없음
- **Tailwind CSS** — CDN Play 방식 (`https://cdn.tailwindcss.com`)
- **Google Fonts** — Inter 폰트 (CDN)

## 파일 구조

```
my-profile-site/
└── index.html   ← 모든 HTML · CSS · JS가 하나의 파일에 포함
```

## 페이지 구성 (섹션 순서)

| 섹션 | 내용 |
|------|------|
| Navbar | 이름 로고 + 앵커 링크, 스크롤 시 배경 전환 |
| Hero | 이름·직업·슬로건·CTA 버튼 |
| About | 자기소개 (항공우주 관심사 포함) + 이니셜 아바타 |
| Skills | HTML · CSS · JS · Tailwind · Git 카드 그리드 |
| Projects | 예시 프로젝트 카드 3개 (이모지 아이콘·태그·GitHub 링크) |
| Contact | 이메일 / GitHub 링크 버튼 |
| Footer | 저작권 한 줄 |

## 디자인 토큰

- **배경**: `slate-900 → slate-800` 다크 그라디언트
- **강조색**: `indigo-500 / violet-500` 계열
- **카드**: `.glass` 클래스 — `backdrop-blur` + `bg-white/5` 반투명 효과
- **애니메이션**: `@keyframes fadeInUp` + `.delay-*` 지연 클래스

## 수정 시 주의사항

- Tailwind는 CDN Play 방식이므로 `tailwind.config` 없이 임의 클래스 사용 가능
- 커스텀 CSS는 `<style>` 블록 내 `.glass`, `.gradient-text`, `.nav-link` 등에 집중
- JavaScript는 파일 하단 `<script>` 블록 — 스크롤 감지 및 모바일 메뉴 토글만 담당
