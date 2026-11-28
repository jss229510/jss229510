
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:2563EB&height=220&text=SO%20JUSEONG&fontSize=65&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Full-Stack%20Developer&descSize=20&descAlignY=58" width="100%" />
</div>

## About Me

안녕하세요. 서비스의 전체적인 흐름을 이해하고 구현하는 풀스택 개발자를 목표로 하는 **소주성**입니다.

React와 Spring Boot를 기반으로 웹 서비스를 개발하며, REST API 구현, 데이터베이스 설계, 데이터 수집 및 결제 시스템 연동을 경험했습니다.

현재는 웹 개발 경험을 바탕으로 LLM과 RAG를 활용한 AI 서비스 개발 역량을 쌓고 있습니다.

<br>

## Projects

### 01. PartZone | PC 부품 통합 및 맞춤형 견적 추천 플랫폼

PC 부품 정보 조회부터 맞춤형 견적 추천, 부품 호환성 확인, 장바구니 및 결제까지 제공하는 웹 서비스입니다.

| 구분 | 내용 |
| :--- | :--- |
| 개발 기간 | 2026.08.03 ~ 2026.10.30 |
| 팀 구성 | 6인 팀 프로젝트 |
| 담당 분야 | 팀장 / 백엔드 개발 / 데이터 수집 / API 연동 |
| Frontend | React, JavaScript, Vite, Tailwind CSS |
| Backend | Java, Spring Boot, Spring Security, Spring Data JPA |
| Database | Oracle |
| Data | Python, Playwright, Pandas |
| API / Auth | REST API, KakaoPay API, JWT |

**담당 역할**

- 팀장으로서 개발 일정 및 기능 통합 관리
- Spring Boot 기반 REST API 구현 및 프론트엔드 연동
- Spring Security와 JWT 기반 로그인 및 인증 기능 구현
- Playwright·Pandas 기반 부품 데이터 수집 및 정제
- 사용자별 장바구니 및 카카오페이 테스트 결제 기능 구현
- 서버 기준 결제 금액 검증 및 중복 승인 방지 로직 구현

**Troubleshooting**

<details>
<summary>결제 금액 정합성 및 중복 승인 요청 처리</summary>

<br>

- **문제:** 클라이언트 요청 금액과 실제 상품 금액의 불일치 및 중복 승인 가능성
- **원인:** 클라이언트 입력값에 대한 검증 부족과 동시 결제 요청
- **해결:** 서버 기준 결제 금액 재계산, 비관적 락(PESSIMISTIC_WRITE) 및 결제 상태 검증 적용
- **결과:** 서버 기준 결제 금액 검증 및 동일 결제 건에 대한 중복 승인 방지 로직 구현

</details>

<br>

<a href="https://github.com/jss229510/soldesk">
  <img src="https://img.shields.io/badge/PartZone_Repository-0F172A?style=for-the-badge&logo=github&logoColor=white" />
</a>

---

### 02. Refresh | IoT 스마트 식물 관리 서비스

ESP32 기반 스마트 화분과 웹 애플리케이션을 연동하여 실시간 환경 모니터링, 자동 및 수동 급수, AI 기반 식물 상담 기능을 제공하는 서비스입니다.

| 구분 | 내용 |
| :--- | :--- |
| 개발 기간 | 2026.03.02 ~ 2026.05.15 |
| 팀 구성 | 5인 팀 프로젝트 |
| 담당 분야 | 프론트엔드 개발 / API 연동 |
| Frontend | React, JavaScript, Vite, CSS, Context API |
| Backend | Node.js, Express |
| Database | MySQL |
| IoT / Communication | ESP32, Web Bluetooth API |
| AI | Hugging Face |

**담당 역할**

- React 기반 프론트엔드 전체 페이지 개발
- REST API 연동 및 식물 정보·센서 데이터 처리
- 식물 관리 대시보드, 성장 리포트 및 커뮤니티 구현
- React Context API 기반 BLE 연결 상태 관리
- ESP32 연결 및 급수 제어 인터페이스 구현
- AI 식물 상담 채팅 UI 및 응답 처리 구현

**Troubleshooting**

<details>
<summary>BLE 연결 끊김에 따른 화면 접근 구조 개선</summary>

<br>

- **문제:** 모바일 환경에서 설정 화면으로 이동할 때 ESP32 BLE 연결이 끊기는 현상 발생
- **원인:** 화면 이동 과정에서 연결이 끊기는 현상을 확인했으나 정확한 연결 해제 원인은 확인하지 못함
- **해결:** BLE 설정 기능을 메인 관리 페이지의 식물 상태 카드에서 접근하도록 화면 구조 변경
- **결과:** 변경된 화면 접근 구조에서 BLE 연결 기능이 정상적으로 동작하는 것을 확인

</details>

<details>
<summary>AI 상담 API 응답 처리 개선</summary>

<br>

- **문제:** AI 서버에서 답변이 생성되었으나 프론트엔드에 서버 연결 오류 표시
- **원인:** API 응답 수신 또는 데이터 처리 과정의 문제 가능성 확인
- **해결:** 요청 타임아웃을 35초로 설정하고 복수의 응답 구조를 처리하도록 수정
- **결과:** AI 응답 처리 방식을 개선하고 요청 실패 시 센서 데이터 기반 대체 안내 제공

</details>

<br>

<a href="https://github.com/jss229510/Refresh">
  <img src="https://img.shields.io/badge/Refresh_Repository-0F172A?style=for-the-badge&logo=github&logoColor=white" />
</a>

<br>

## Tech Stacks

<div align="center">

### Languages

<img src="https://skillicons.dev/icons?i=java,js,python&theme=dark" />

### Frontend

<img src="https://skillicons.dev/icons?i=html,css,react,vite,tailwind&theme=dark" />

### Backend

<img src="https://skillicons.dev/icons?i=spring,nodejs,express&theme=dark" />

### Database

<img src="https://go-skill-icons.vercel.app/api/icons?i=mysql,oracle&theme=dark" />

### Data Processing

<img src="https://go-skill-icons.vercel.app/api/icons?i=pandas,playwright&theme=dark" />

### Tools & Collaboration

<img src="https://skillicons.dev/icons?i=git,github,figma&theme=dark" />

</div>

<br>

## Currently Learning

- LLM 및 OpenAI API 기반 AI 서비스 개발
- LangChain을 활용한 AI 애플리케이션 구현
- RAG 기반 문서 검색 및 답변 생성
- 임베딩 및 벡터 데이터베이스
- Ollama 기반 로컬 LLM 활용
- Python 기반 머신러닝 및 데이터 분석
- PostgreSQL 기반 데이터베이스 설계 및 활용
- Spring Boot 기반 백엔드 개발 심화

<br>

## Education

| 교육기관 | 전공 및 교육과정 | 기간 |
| :--- | :--- | :--- |
| 성결대학교 | 정보통신공학과 | 2027.02 졸업 예정 |
| 솔데스크 | LLM & RAG 기반 AI 에이전트 서비스 개발 | 2026.08 ~ 2027.02 |

<br>


## GitHub Contributions

<div align="center">

  <img src="https://ghchart.rshah.org/39d353/jss229510" width="100%" alt="GitHub Contributions" />

  <br><br>

  <a href="https://github.com/jss229510?tab=overview&from=2026-01-01&to=2026-12-31">
    <img src="https://img.shields.io/badge/2026-2563EB?style=for-the-badge" />
  </a>
  <a href="https://github.com/jss229510?tab=overview&from=2025-01-01&to=2025-12-31">
    <img src="https://img.shields.io/badge/2025-0F172A?style=for-the-badge" />
  </a>
  <a href="https://github.com/jss229510?tab=overview&from=2024-01-01&to=2024-12-31">
    <img src="https://img.shields.io/badge/2024-0F172A?style=for-the-badge" />
  </a>
  <a href="https://github.com/jss229510?tab=overview&from=2023-01-01&to=2023-12-31">
    <img src="https://img.shields.io/badge/2023-0F172A?style=for-the-badge" />
  </a>
  <a href="https://github.com/jss229510?tab=overview&from=2022-01-01&to=2022-12-31">
    <img src="https://img.shields.io/badge/2022-0F172A?style=for-the-badge" />
  </a>

</div>

<br>

## Contact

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
