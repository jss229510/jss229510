
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:2563EB&height=220&text=SO%20JUSEONG&fontSize=65&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Full-Stack%20Developer&descSize=20&descAlignY=58" width="100%" />
</div>

## 👋 About Me

안녕하세요. 서비스의 전체적인 흐름을 이해하고 구현하는 풀스택 개발자를 목표로 하는 **소주성**입니다.

React와 Spring Boot를 기반으로 웹 서비스를 개발하며, REST API 구현, 데이터베이스 설계, 데이터 수집 및 결제 시스템 연동을 경험했습니다.

현재는 웹 개발 경험을 바탕으로 LLM과 RAG를 활용한 AI 서비스 개발 역량을 쌓고 있습니다.

<br>

## 🚀 Projects

### 01. PartZone | PC 부품 통합 및 맞춤형 견적 추천 플랫폼

PC 부품 정보 조회부터 맞춤형 견적 추천, 부품 호환성 확인, 장바구니 및 결제까지 제공하는 웹 서비스입니다.

| 구분 | 내용 |
| :--- | :--- |
| 개발 기간 | 2026.08.03 ~ 2026.10.30 |
| 팀 구성 | 6인 팀 프로젝트 |
| 담당 분야 | 팀장 / 백엔드 개발 / 데이터 수집 / API 연동 |
| Frontend | React, JavaScript, Tailwind CSS |
| Backend | Java, Spring Boot, Spring Security, Spring Data JPA |
| Database | Oracle |
| Data | Python, Playwright, Pandas |
| API / Auth | REST API, KakaoPay API, JWT |

**담당 역할**

- 팀장으로서 개발 일정 및 기능 통합 관리
- Spring Boot 기반 REST API 구현 및 프론트엔드 연동
- Spring Security와 JWT 기반 로그인 및 인증 기능 구현
- 사용자별 장바구니 및 카카오페이 테스트 결제 기능 구현
- 서버 기준 결제 금액 검증 및 중복 승인 방지 로직 구현

**Troubleshooting**

<details>
<summary>결제 금액 정합성 및 중복 승인 요청 처리</summary>

<br>

- **문제:** 클라이언트 요청 금액과 실제 상품 금액의 불일치 및 중복 승인 가능성
- **원인:** 클라이언트 입력값에 대한 검증 부족과 동시 결제 요청
- **해결:** 서버 기준 결제 금액 재계산, 비관적 락(PESSIMISTIC_WRITE) 및 결제 상태 검증 적용
- **결과:** 서버 데이터를 기준으로 결제 금액을 검증하고, 동일 결제 건에 대한 중복 승인 요청을 방지하도록 구현

</details>

<br>

<a href="https://github.com/jss229510/soldesk">
  <img src="https://img.shields.io/badge/View_Repository-0F172A?style=for-the-badge&logo=github&logoColor=white" />
</a>

---

### 02. Refresh | 스마트 식물 관리 서비스

ESP32 기반 스마트 화분과 웹 애플리케이션을 연동하여 식물 상태 모니터링, 자동 및 수동 급수, AI 기반 식물 진단 기능을 제공하는 서비스입니다.

| 구분 | 내용 |
| :--- | :--- |
| 개발 기간 | [개발 기간] |
| 팀 구성 | 5인 팀 프로젝트 |
| 담당 분야 | 프론트엔드 개발 / API 연동 |
| Frontend | React, JavaScript, HTML, CSS |
| Backend | Node.js, Express |
| Database | MySQL |
| Hardware | ESP32, BLE |

**담당 역할**

- React 기반 프론트엔드 화면 및 사용자 기능 전반 구현
- 백엔드 REST API 연동 및 응답 데이터 처리
- 센서 데이터 대시보드 및 차트 구현
- 자동·수동 급수 제어 및 기록 관리 화면 구현
- 커뮤니티 게시글, 댓글 및 좋아요 기능 구현

<br>

<a href="https://github.com/jss229510/mobile-app">
  <img src="https://img.shields.io/badge/View_Repository-0F172A?style=for-the-badge&logo=github&logoColor=white" />
</a>

<br>

## 🛠️ Tech Stacks

<div align="center">

### Languages

<img src="https://skillicons.dev/icons?i=java,js,python&theme=dark" />

### Frontend

<img src="https://skillicons.dev/icons?i=html,css,react,vite,tailwind&theme=dark" />

### Backend

<img src="https://skillicons.dev/icons?i=spring,nodejs,express&theme=dark" />

### Database

<img src="https://skillicons.dev/icons?i=mysql,postgres&theme=dark" />
<img src="https://cdn.simpleicons.org/oracle/F80000" width="48" height="48" alt="Oracle" />

### Data Processing

<img src="https://cdn.simpleicons.org/pandas/64748B" width="48" height="48" alt="Pandas" />
<img src="https://cdn.simpleicons.org/playwright/2EAD33" width="48" height="48" alt="Playwright" />

### Tools & Collaboration

<img src="https://skillicons.dev/icons?i=git,github,figma&theme=dark" />

</div>

<br>

## 📚 Currently Learning

- LLM 및 OpenAI API 기반 AI 서비스 개발
- LangChain을 활용한 AI 애플리케이션 구현
- RAG 기반 문서 검색 및 답변 생성
- 임베딩 및 벡터 데이터베이스
- Ollama 기반 로컬 LLM 활용
- Python 기반 머신러닝 및 데이터 분석
- Spring Boot 기반 백엔드 개발 심화

<br>

## 🎓 Education

| 교육기관 | 전공 및 교육과정 | 기간 |
| :--- | :--- | :--- |
| 성결대학교 | 정보통신공학과 | 2027.02 졸업 예정 |
| 솔데스크 | LLM & RAG 기반 AI 에이전트 서비스 개발 | 2026.08 ~ 2027.02 |

<br>

## 📊 GitHub Contributions

<div align="center">
  <img src="./profile-3d-contrib/profile-night-rainbow.svg" width="100%" alt="3D GitHub Contributions" />
</div>

<br>

## 📫 Contact

<div align="center">

<a href="mailto:jss229510@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
</a>

<a href="https://github.com/jss229510">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

</div>

<br>

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:2563EB&height=100&section=footer" width="100%" />
</div>
