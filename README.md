# My Personal AI Visual Office — 개인형 AI 비서 비주얼 오피스

내 AI 비서들(에이전트)과 진행 중인 업무를 2D 아이소메트릭 오피스 화면에서 한눈에 관리하는 **단일 파일 웹앱**입니다.
빌드 도구도, 서버도, 설치도 필요 없습니다. `index.html` 하나가 전부입니다.

- **데모(체험)**: https://mdky828.github.io/Testroom/
- **저장소**: https://github.com/mdky828/Testroom

## 이 앱이 하는 일

여러 AI 모델(Gemini, Claude, GPT 등)을 각각 "비서"로 등록해 두고, 각 비서가 어느 공간에서 무슨 일을 하는지, 업무 진행률은 얼마인지 한 화면에서 봅니다.
비서 목록은 브라우저에 저장되는 개인 대시보드이고, 원한다면 외부 JSON 주소를 연결해 다른 기기·자동화 도구에서 만든 데이터를 실시간으로 끌어옵니다.

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 🏢 2D 비주얼 오피스 | 오픈형 사무실 · 다용도 회의실 · 셀프카페 · 사랑방 · 놀이공간 5개 공간, 캐릭터(비서)가 실제로 이동 |
| 🤖 내 AI 비서 관리 | 이름 · 역할 · 모델/툴 · 색상 · 액세서리 · 소속 공간 · 진행률 등록/수정/삭제, 검색 |
| 📋 진행 업무 큐 | 업무를 담당 AI와 공간에 배정하고 진행중/대기중/완료로 필터, 상태 변경 시 캐릭터가 이동 |
| 🎥 카메라 제어 | 특정 비서 추적, 공간 원터치 이동, 확대/축소, 미니맵 |
| 🌤️ 창밖 시간대 테마 | 낮 · 노을 · 야간 3가지 스카이 테마로 오피스 분위기 전환 |
| 🌐 외부 JSON 폴링 | 개인 서버(n8n, FastAPI, GitHub Gist 등)의 JSON을 5~60초 간격으로 동기화 |
| ⚡ JS 브릿지 | `window.VisualOffice` 로 콘솔·다른 스크립트에서 비서/업무 추가·수정 |
| 💾 백업 · 복원 | 전체 상태를 JSON 파일로 내보내기 / 불러오기, 전체 초기화 |
| 📱 모바일 대응 | 휴대폰에서는 풀스크린, 데스크톱에서는 모바일 프레임으로 표시되는 반응형 UI |

## 실행 방법

### 1) 그냥 열기
저장소의 `index.html`을 내려받아 더블클릭하면 바로 실행됩니다. 별도 설치가 없습니다.

### 2) 로컬 서버로 열기 (권장)
외부 JSON 폴링을 쓸 때는 브라우저 보안 정책(CORS) 때문에 로컬 서버로 여는 편이 안전합니다.

```bash
python3 -m http.server 8080
# 브라우저에서 http://localhost:8080 접속
```

## 배포 방법 (GitHub Pages)

이 저장소는 `main` 브랜치 루트를 그대로 GitHub Pages로 서비스합니다.

1. `index.html`을 `main` 브랜치에 푸시
2. 저장소 **Settings → Pages** 에서 Source를 `Deploy from a branch` · `main` · `/ (root)` 로 지정
3. 1~2분 뒤 `https://<계정명>.github.io/<저장소명>/` 에서 접속

CLI로 한 번에 설정하려면:

```bash
gh api -X POST repos/<owner>/<repo>/pages \
  -f build_type=legacy \
  -f 'source[branch]=main' \
  -f 'source[path]=/'
```

## 데이터 연동 포맷

`연동·배포설정` 탭에서 JSON 주소를 넣거나, 배포 URL 뒤에 `?dataUrl=주소` 를 붙이면 자동으로 동기화합니다.

```json
{
  "agents": [
    {
      "id": "ai_1",
      "name": "메인 비서",
      "role": "기획·일정조율",
      "tool": "Gemini 3",
      "color": "#58B970",
      "accessory": "sprout",
      "roomId": 0,
      "actionText": "오늘 할 일 정리 중",
      "progress": 40
    }
  ],
  "tasks": [
    {
      "id": "task_1",
      "title": "주간 보고서 초안",
      "agentId": "ai_1",
      "roomId": 0,
      "status": "active",
      "progress": 60
    }
  ]
}
```

## 개인정보 · 저장 방식

- 모든 데이터는 **사용자 브라우저의 `localStorage`** 에만 저장됩니다. 서버로 전송되지 않습니다.
- 외부로 나가는 요청은 Google Fonts와 Tailwind CSS CDN 로딩, 그리고 **사용자가 직접 입력한 JSON 주소**에 대한 폴링뿐입니다.
- 계정, 로그인, 광고, 분석 도구가 없습니다.
- 이 저장소에는 실제 개인 데이터가 포함되어 있지 않습니다. 첫 실행은 **빈 오피스**로 시작하고, 화면의 `✨ 샘플 2명 채우기` 버튼을 누르면 예시 비서 2명이 생성되어 바로 사용법을 익힐 수 있습니다.

## 기술 스택

- HTML5 + Tailwind CSS (CDN) + Vanilla JavaScript
- 2D Canvas 기반 오피스 렌더링 · 미니맵
- 외부 라이브러리 빌드 없음 (단일 파일 109KB)

## 라이선스

개인용 프로젝트입니다. 자유롭게 참고하세요.
