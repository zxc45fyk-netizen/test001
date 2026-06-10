# 안녕! 아리스 — AI 교실 체험 앱

아이들이 인공지능의 개념을 재미있게 배울 수 있는 인터랙티브 웹 앱입니다.

## 주요 기능

- **1단계 — 배우는 AI**: 장난감과 쓰레기를 분류하며 머신러닝 학습 개념 체험
- **2단계 — 상상하는 AI**: 카드를 조합해 AI 이미지 생성 프롬프트 만들기
- **3단계 — 말하는 AI**: 아리스 로봇과 자유 대화 체험
- **AI 상상 설문지**: 학생 답변을 Google 스프레드시트로 실시간 수집

## 사용 방법

별도 설치 없이 `index.html` 파일을 브라우저에서 열면 바로 실행됩니다.

## 선생님 설정

설문지 하단의 **선생님 전용 설정** 패널에서 Google Apps Script 웹 앱 URL을 입력하면 학생 응답이 스프레드시트에 자동 저장됩니다. 패널 안의 가이드를 참고하세요.

## 기술 스택

- HTML / CSS / JavaScript (순수 프론트엔드, 별도 서버 불필요)
- [Tailwind CSS](https://tailwindcss.com) — 스타일링
- [Font Awesome](https://fontawesome.com) — 아이콘
- Google Gemini API — AI 대화 및 이미지 생성
- Web Speech API — TTS(읽어주기) 및 STT(음성 입력)
