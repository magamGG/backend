# 🚀 MagamGG — Backend

> Spring Boot 3 기반 REST·WebSocket API — JWT·OAuth2, JPA/MySQL, Redis, 메일, Spring AI, 포트폴리오 추출·Notion 연동을 지원하는 엔터테인먼트 에이전시 협업 서버

## 📘 개요 (Overview)

본 디렉터리는 **MagamGG** 서비스의 **백엔드 애플리케이션**입니다.

- **Spring Boot 3.5.9**, **Java 17**, **Spring Data JPA**, **MySQL**, **Spring Security + JWT**, **OAuth2 Client(Google / Naver / Kakao)**, **Redis(Valkey 호환)** 로 구성됩니다.
- 도메인별로 **Controller → Service → Repository** 구조를 따르며, 패키지는 `com.kh.magamGG.domain.*` 아래 **agency, auth, attendance, calendar, chat, health, holiday, inquiry, manager, member, memo, notification, portfolio, project, ai** 등으로 나뉩니다.
- **WebSocket** 기반 실시간 채팅, **Java Mail**을 이용한 메일, **Spring AI(OpenAI)** 및 **Jsoup / Playwright**를 활용한 포트폴리오 분석·캡처 등 **외부 연동**이 포함됩니다.
- 기본 HTTP 포트는 **`application.yaml`의 `server.port`**이며, 기본값은 **8888**입니다 (`SERVER_PORT` 환경 변수로 변경 가능).

## 🧱 기술 스택 (Tech Stack)

| 구분 | 사용 기술 |
|------|------------|
| **Language** | Java 17 |
| **Framework** | Spring Boot 3.5.9 |
| **Web** | spring-boot-starter-web |
| **Security** | spring-boot-starter-security, JWT (jjwt 0.12.x), OAuth2 Client |
| **Persistence** | Spring Data JPA, Hibernate, MySQL Connector/J |
| **Cache / Token** | spring-boot-starter-data-redis (Lettuce) |
| **Realtime** | spring-boot-starter-websocket |
| **Mail** | spring-boot-starter-mail |
| **AI** | Spring AI (OpenAI, BOM `springAiVersion` 1.1.2) |
| **기타 라이브러리** | Lombok, Jsoup, Playwright |
| **Build** | Gradle (`build.gradle`) |
| **Tools** | IntelliJ IDEA / VS Code, Git |

## 🛠️ 설치 및 실행 (Installation & Run)

### 1. 프로젝트 클론

```bash
git clone <저장소-URL>
cd <프로젝트루트>/backend
```

### 2. 사전 요구 사항

| 항목 | 설명 |
|------|------|
| JDK | 17 (`build.gradle`의 Java toolchain) |
| MySQL | DB 생성 후 `spring.datasource.*`에 맞게 연결 |
| Redis | 기본 `localhost:6379` — Refresh Token 등 (`REDIS_HOST`, `REDIS_PORT`) |
| (선택) | 메일 SMTP, OAuth 클라이언트 ID/Secret, `OPENAI_API_KEY`, 공공데이터 API 키 등 |

### 3. 데이터베이스 설정

1. MySQL에서 스키마(데이터베이스) 생성  
2. 팀원용 초기 DDL은 `src/main/resources/schema.sql`을 참고합니다.  
3. JPA `ddl-auto`는 프로필에 따라 `update` 등으로 설정됩니다 — 운영에서는 `validate`/`none` 권장.

`application.yaml` 예시 (환경 변수로 덮어쓰기 가능):

```yaml
spring:
  datasource:
    url: ${DB_URL:jdbc:mysql://localhost:3306/magamgg?serverTimezone=Asia/Seoul&...}
    username: ${DB_USERNAME:root}
    password: ${DB_PASSWORD:}
```

### 4. 로컬 시크릿 설정

비밀번호·JWT 시크릿·API 키는 **`application-local.yaml`**(git 제외 권장) 또는 환경 변수로 설정합니다.

| 변수 | 설명 |
|------|------|
| `SPRING_PROFILES_ACTIVE` | 예: `local` |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | MySQL |
| `REDIS_HOST`, `REDIS_PORT` | Redis |
| `JWT_ACCESS_SECRET`, `JWT_REFRESH_SECRET` | JWT 서명 |
| `SERVER_PORT` | 기본 **8888** |
| `OPENAI_API_KEY` | Spring AI 사용 시 |
| `SPRING_MAIL_USERNAME`, `SPRING_MAIL_PASSWORD` | 메일 발송 시 |

### 5. 애플리케이션 실행

#### IntelliJ IDEA

- `MagamGGApplication`(또는 `@SpringBootApplication`이 선언된 메인 클래스) 실행  
- **Run** ▶ 또는 `Shift+F10`

#### Gradle CLI

```bash
# Windows
.\gradlew.bat bootRun

# macOS / Linux
./gradlew bootRun
```

#### JAR 빌드 후 실행

```bash
.\gradlew.bat clean bootJar
java -jar build\libs\*.jar
```

### 6. 접속

```
http://localhost:8888
```

프론트엔드 개발 서버는 동일 API를 `VITE_API_BASE_URL` 또는 Vite 프록시로 연결합니다.

### 7. Playwright (포트폴리오 전체 페이지 캡처 등)

Chromium 설치:

```bash
.\gradlew.bat playwrightInstall
```

## 📂 프로젝트 구조 (Directory Structure)

```text
backend/
├── src/main/java/com/kh/magamGG/
│   ├── domain/
│   │   ├── agency/             # 에이전시
│   │   ├── auth/               # 로그인, OAuth, 이메일 인증, Refresh
│   │   ├── attendance/         # 근태·휴가 요청
│   │   ├── calendar/
│   │   ├── chat/               # 채팅방·메시지
│   │   ├── health/             # 건강 설문·일일 체크
│   │   ├── holiday/
│   │   ├── inquiry/
│   │   ├── manager/
│   │   ├── member/
│   │   ├── memo/
│   │   ├── notification/
│   │   ├── portfolio/          # 포트폴리오 CRUD, 추출, Notion 연동
│   │   ├── project/            # 프로젝트, 칸반, 댓글, Notion 동기화 등
│   │   └── ai/                 # AI 챗 등
│   └── global/                 # Security, JWT 필터, CORS, 예외 처리 등
├── src/main/resources/
│   ├── application.yaml
│   ├── application-local.yaml   # 로컬 전용 (선택, git 제외 권장)
│   ├── schema.sql               # 참고용 DDL (팀원용)
│   ├── *.sql                    # 시드·마이그레이션 스크립트 등
│   └── static/ 또는 uploads 설정과 연동되는 업로드 경로
├── build.gradle
├── gradlew, gradlew.bat
└── README.md
```

## 🌟 주요 기능 (Key Features)

### 인증·회원

- ✅ **회원 가입·로그인·비밀번호 변경**, **이메일 인증** (`auth`, `EmailVerificationController`)
- ✅ **JWT Access / Refresh**, Refresh 토큰 **Redis** 저장·로테이션 (`RefreshTokenService` 등)
- ✅ **Google / Naver / Kakao** OAuth2 로그인 (`AuthController`, 각 OAuth 서비스)
- ✅ **멤버·프로필** (`MemberController`)

### 에이전시·조직

- ✅ **에이전시**, **매니저**, **작가 배정** (`AgencyController`, `ManagerController` 등)
- ✅ **신규 소속 요청(NEW_REQUEST)** 승인 흐름

### 프로젝트·협업

- ✅ **프로젝트**, **프로젝트 멤버**, **칸반 보드·카드**, **댓글** (`ProjectController` 등)
- ✅ **Notion** 연동 관련 서비스 (`NotionSyncService`, `NotionPortfolioSyncService` 등)

### 근태·캘린더·휴가

- ✅ **출결**, **휴가·워케이션 등 요청**, **공휴일** (`AttendanceController`, `AttendanceRequestController`, `HolidayController`)
- ✅ **캘린더·메모** (`CalendarController`, `MemoController`)

### 커뮤니케이션

- ✅ **WebSocket** 기반 **채팅** (`ChatController`)
- ✅ **알림** (`NotificationController`)

### 건강·기타

- ✅ **건강 설문·일일 체크** (`HealthSurveyController`)
- ✅ **문의** (`InquiryController`)
- ✅ **포트폴리오** CRUD, URL 분석, **Spring AI**, **Jsoup**, **Playwright** (`PortfolioController`, `PortfolioExtractServiceImpl` 등)
- ✅ **AI** 엔드포인트 (`AiController`, `MagamjigiAiService`)

## 📸 문서·API 미리보기 (Preview)

백엔드 전용 UI는 없습니다. 아래는 예시 경로입니다.

| 항목 | 설명 | 이미지 |
|------|------|--------|
| 예시 JSON 응답 | Postman 등 캡처 | ![API](./assets/api-sample.png) |

`backend/assets/` 폴더를 만들고 스크린샷을 넣어 링크를 수정하면 됩니다.

## 💡 학습 포인트 (Learning Points)

- **Spring Boot 3** 계층 구조와 **도메인 패키지** 분리
- **Spring Security**에서 **JWT 필터**와 **OAuth2**를 함께 쓰는 패턴
- **JPA** 엔티티·연관 관계·트랜잭션 경계 설계
- **Redis**로 **Refresh Token** 저장 시 보안·만료·재사용 방지 고려
- **WebSocket/STOMP** 서버 설정 및 채팅방·메시지 도메인 모델링
- **Spring AI**로 외부 LLM 연동 시 설정·프롬프트·에러 처리
- **Playwright**를 서버에서 호출할 때 리소스·타임아웃·배포 환경 제약

## 🔮 개선사항 및 향후 계획 (Improvements & Future Plans)

### 1. OpenAPI(Swagger) 문서

**계획**: `springdoc-openapi` 등으로 Controller별 요청/응답 스펙 자동 노출.

### 2. 통합 테스트 강화

**계획**: `@SpringBootTest` + Testcontainers(MySQL/Redis)로 API·시큐리티 회귀 테스트.

### 3. 관측(Observability)

**계획**: Micrometer + Prometheus, 구조화 로깅(JSON).

### 4. 배포 파이프라인

**계획**: Docker 이미지, 환경별 프로필 분리(`prod`에서 `ddl-auto: none`).

## 🔐 사용자 역할 (User Roles) — 백엔드 도메인 관점

| 구분 | 설명 |
|------|------|
| `MEMBER_ROLE` | `MEMBER` 테이블 — 웹툰/웹소설 작가, 어시스트, 담당자, 에이전시 관리자 등 문자열로 구분 |
| `AGENCY_NO` | 소속 에이전시 — 없으면 소속 요청·제한 로직과 연동 |
| 권한 | Spring Security 설정 및 메서드 단위 검증 패턴은 `global/security` 참고 |

## 📝 데이터베이스 구조

### 주요 테이블 (`schema.sql` 기준)

| 테이블 | 용도 |
|--------|------|
| `AGENCY` | 에이전시 |
| `MEMBER` | 회원(역할·소속 포함) |
| `PROJECT`, `PROJECT_MEMBER` | 프로젝트·참여 |
| `KANBAN_BOARD`, `KANBAN_CARD`, `COMMENT` | 칸반·댓글 |
| `MEMO` | 메모·캘린더 메모 |
| `PORTFOLIO` | 포트폴리오 |
| `ATTENDANCE`, `ATTENDANCE_REQUEST` | 출결·휴가 등 요청 |
| `LEAVE_BALANCE`, `LEAVE_HISTORY` | 연차 잔액·이력 |
| `HEALTH_SURVEY`, `HEALTH_SURVEY_QUESTION`, `HEALTH_SURVEY_RESPONSE_ITEM`, `DAILY_HEALTH_CHECK` | 건강 설문·일일 체크 |
| `NEW_REQUEST` | 에이전시 소속 요청 |
| `MANAGER`, `ARTIST_ASSIGNMENT` | 담당자·작가 배정 |
| `PROJECT_LEAVE_REQUEST` | 프로젝트 연동 휴가 요청 |
| `CHAT_ROOM`, `CHAT_MESSAGE`, `CHAT_ROOM_MEMBER` | 채팅 |
| `NOTIFICATION` | 알림 |
| `REFRESH_TOKEN` | Refresh 토큰 메타데이터 |
| `INQUIRY` | 문의 |

자세한 컬럼·제약은 **`src/main/resources/schema.sql`** 및 JPA 엔티티를 참고하세요.

### ERD (Entity Relationship Diagram)

```markdown
![MagamGG ERD](./a<img width="5130" height="2922" alt="마감지기 (1)" src="https://github.com/user-attachments/assets/b9c30ba6-4068-4bfc-8971-f6ac67b85e4a" />
```

## 🚧 개발 환경 요구사항

| 항목 | 버전·비고 |
|------|------------|
| JDK | 17 |
| IDE | IntelliJ IDEA 권장 |
| DB | MySQL 8.x |
| Redis | Valkey 호환 또는 Redis |
| Build | Gradle Wrapper 포함 |

## 🤝 기여하기 (Contributing)

1. Fork 후 기능 브랜치 생성 (`feature/도메인-기능명`)
2. `docs/COLLABORATION_GUIDE_BACKEND.md` — Controller/Service **끝에 메서드 추가** 등 규칙 준수
3. Commit 후 Push, Pull Request

## 📄 라이선스 (License)

프로젝트 정책에 따릅니다.

---

**마지막 업데이트**: 2026-03-25  
**프로젝트**: MagamGG Backend  
**버전**: `0.0.1-SNAPSHOT` (`build.gradle`의 `version`)
