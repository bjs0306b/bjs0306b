<div align="center">
  <h2>백엔드 · 인프라 엔지니어 방지섭입니다 💻</h2>
  <p><b>숫자로 증명하고, 실패를 숨기지 않는 개발자.</b><br/>
  부하 테스트로 병목을 찾아 <b>p95 1,310ms → 315ms</b>로 줄였고,<br/>
  에러 없이 조용히 잘못된 값을 반환하던 실패 6건을 찾아 <b>드러나게 만드는 구조</b>로 바꿨습니다.</p>
</div>
<br>

<div align="center">
  <a href="https://solved.ac/bjs0306b">
    <img src="http://mazassumnida.wtf/api/v2/generate_badge?boj=bjs0306b" alt="Solved.ac Profile" />
  </a>
</div>
<br>

### 🚀 Projects

#### 1. [F.A.S.T.](https://github.com/bjs0306b/fast-autonomous-forklift) — AI 무인 지게차 물류 자동화 🏆 SSAFY 공통 PJT 3등
> `Scrum Master` `AI · Vision · Control` · 6인 팀 · PyTorch / TensorRT / ROS 2 · Java(교통 제어 부분 참여) · 2026.07 ~ 2026.08

- **백엔드 교통 제어에 실물 검증 단계에서 참여**(Java · Spring) — 팀원이 이식한 주기 상태기계 748줄 중 **349줄** 작성. 일방통행 순환 규칙 복원 · 랙 만차 시 복귀 · 좌표가 아닌 실제 적재 여부로 판정
  - 설계 원칙을 코드에 명문화: *낡은 좌표로는 안전을 선언하지 않는다 · 사람이 세운 것을 기계가 풀지 않는다 · 명령은 상태가 바뀔 때만 발행한다*
- **스크럼 마스터** — 요구사항 명세 600줄을 `FR-101-1` 계층 번호로 쪼개 Jira 이슈와 1:1 대응. 팀원 5명에게 배정한 이슈 **100건+**, KPT 회고 3회 운영
- 실물 측정 KPI 전 항목 통과 — 치수 오차 **평균 0.66mm**(실물 박스 6.6mm의 1/10 환산, KPI 4mm), 온보드 추론 종단 **44.96ms**(KPI 100ms), 파렛트 구멍 검출 재현율 **99.5%**
- GitLab CI 자동 배포 — 빌드 단계 테스트 실패 시 배포 중단, 기동 후 헬스체크 실패 시 **직전 이미지로 롤백**
- 팀 572커밋 중 **334건(58%, develop 기준)**, 담당 Jira 이슈 62건 전량 완료

#### 2. [HaruRoute](https://github.com/HaruRoute/artifact) — RAG 챗봇 기반 AI 여행 플래너
> `Backend` `Infra` `AI` 전 영역 주도 · Spring Boot / FastAPI / k3s · 2026.05 ~ 2026.06

- k6 부하 테스트로 병목을 DB I/O로 특정 → 캐싱·커넥션 풀·HPA 적용해 **p95 1,310ms → 315ms (76% 개선)**
- 관광지 5만 건 복합 인덱스로 검색 **300ms → 1ms**, Bulk Upsert로 동기화 오버헤드 90%↓
- 로컬 → Docker Compose → k3s 3-tier로 인프라를 단계적으로 진화, 무중단 배포·Circuit Breaker·모니터링 구축

#### 3. HairFolio — 헤어살롱 예약 중개 플랫폼 (외주, 1인 풀스택)
> `Backend` `Web` `App` `Infra` 전 영역 1인 전담 · Spring Boot 3.5 / React / React Native / GCP · 2026.07, 집중 개발 21일
> ※ 외주 계약상 저장소·서비스 주소·기능 상세는 비공개입니다.

- 커밋 **465건**(21일 연속에 460건), PR **281건**, 도메인 엔티티 27개, 소스 파일 약 420개 — 웹·앱·서버 3개 채널 동시 개발
- 백엔드 테스트 **61파일 / 303케이스**, Cloud Run + Cloud SQL 배포에 Prometheus·Grafana 알림까지 연결
- **AI 협업 하네스를 직접 설계** — push 전 훅이 게이트 체크리스트를 재주입하고 턴 종료 시 타입체크를 강제(exit 2)하며, 편집 도구를 뺀 **읽기 전용 검토 에이전트 5종**으로 작성자와 검토자를 분리. AI 제안 **기각 32건**을 PR 템플릿에 이유와 함께 기록
- k6로 한계점 탐색(100 VU 실패율 0%·p95 240ms → 200 VU에서 p95 972ms 포화). 동일 부하에서 로컬 p95 34ms vs 배포 환경 25초를 근거로 **병목이 코드가 아닌 배포 용량**임을 특정

#### 4. [LearnBridge](https://github.com/2025SWDesign/Frontend) — RBAC 통합 학사 관리 플랫폼
> `Frontend` 전담 · React · 2025.03 ~ 2025.06

- 4개 권한(ADMIN/TEACHER/PARENT/STUDENT) RBAC 라우팅 설계
- Axios Interceptor 기반 Silent Refresh — 토큰 자동 재발급 + 실패 요청 큐잉

#### 5. [SeatSeeker](https://github.com/CAPSTONE-SEATSEEKER/Client) — 객체 탐지 기반 실시간 좌석 확인 서비스
> `Frontend` 전담 · React + TypeScript · 캡스톤 · 2024.09 ~ 2025.06

- 라이브러리 없이 터치 이벤트를 직접 제어한 커스텀 Bottom Sheet 구현
- Playwright E2E + GitHub Actions CI → Vercel CD 파이프라인 구축

<br>

### 🛠 Tech Stack

**Backend** — 주력
<div align="left">
  <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white">
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white">
  <img src="https://img.shields.io/badge/JPA/Hibernate-59666C?style=for-the-badge&logo=hibernate&logoColor=white">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
  <img src="https://img.shields.io/badge/Redis-FF4438?style=for-the-badge&logo=redis&logoColor=white">
</div>

**Infra / DevOps** — 주력
<div align="left">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
  <img src="https://img.shields.io/badge/Kubernetes_(k3s)-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white">
  <img src="https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white">
  <img src="https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white">
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white">
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white">
  <img src="https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white">
</div>

**Also worked with**
<div align="left">
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black">
  <img src="https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white">
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
  <img src="https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white">
  <img src="https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white">
  <img src="https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white">
</div>
<br>

**무엇을 어디서 썼는지**

| 스택 | 어디서 | 무엇을 남겼나 |
| --- | --- | --- |
| **Java · Spring Boot** | HaruRoute · HairFolio · F.A.S.T. | HaruRoute 백엔드 blame 90% · HairFolio 백엔드 테스트 303케이스 · F.A.S.T. 교통 제어 상태기계 349줄 참여 |
| **MySQL** | 3개 프로젝트 | 5만 건 복합 인덱스 검색 300ms → 1ms, Bulk Upsert로 동기화 오버헤드 90%↓ |
| **Docker · Kubernetes(k3s)** | HaruRoute | 3-tier 책임 분리, 무중단 배포 · HPA · Circuit Breaker · PDB |
| **k6 · Grafana · Prometheus** | HaruRoute · HairFolio | p95 1,310ms → 315ms(76%↓), 포화점 100 VU 특정 |
| **Python · FastAPI** | HaruRoute · F.A.S.T. | RAG 파이프라인(관광지 50,686건 자동 갱신), 비전·측정 파이프라인 약 17K줄 |
| **AWS · GCP** | HaruRoute · HairFolio | EC2 · RDS · ECR / Cloud Run · Cloud SQL · Secret Manager |
| **React · TypeScript** | SeatSeeker · LearnBridge · HairFolio | RBAC 라우팅, Silent Refresh, 라이브러리 없는 Bottom Sheet |
| **C++** | 알고리즘 | 백준 1,429제(Platinum III), 삼성 SW 역량테스트 B형 |

<br>

### 🏅 Awards & Certifications

| 구분 | 내용 |
| --- | --- |
| 수상 | SSAFY 2학기 공통 프로젝트 **3등** (2026) · SSAFY 1학기 **성적우수상** (2026) · 인천대 **최우등 졸업 학장상** (석차 2/70) · INU 코드페스티벌 **은상** (2024) |
| 자격증 | 정보처리기사 · SQLD · ADsP · **삼성 SW 역량테스트 B형** |
| 교육 | 삼성 청년 SW·AI 아카데미(SSAFY) 15기 |

<br>

### 📞 Contact & Channels
<div align="left">
  <a href="https://velog.io/@bjs0306b/posts">
    <img src="https://img.shields.io/badge/Velog-20CE9D?style=for-the-badge&logo=velog&logoColor=white">
  </a>
  <a href="https://solved.ac/profile/bjs0306b">
    <img src="https://img.shields.io/badge/Solved.ac-17CE3A?style=for-the-badge&logo=solved.ac&logoColor=white">
  </a>
  <a href="mailto:bjs0306b@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white">
  </a>
</div>
