# ArcaneCasters Account Server

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-5B912D?style=flat-square&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white)

**ArcaneCasters**의 인증과 회원별 키-값 저장을 담당하는 계정 서버

[전체 프로젝트](https://github.com/Apptive-Game-Team/ArcaneCasters) · [게임 플레이](https://theevilent.itch.io/arcane-casters) · [아키텍처](#시스템-아키텍처) · [핵심 설계](#핵심-설계) · [시작하기](#시작하기) · [테스트](#테스트)

## 시스템 아키텍처

![인증과 회원별 키-값 저장을 담당하는 계정 서버와 연동 서비스](docs/architecture/account-system.svg)

- **[로그인](src/main/java/com/wordonline/account/controller/AuthenticationController.java)** — 게스트·회원 로그인, 토큰 발급과 갱신
- **[공개 키](src/main/java/com/wordonline/account/controller/JwksController.java)** — 연동 서버가 JWT를 검증할 수 있도록 `/.well-known/jwks` 제공
- **[키-값 저장](src/main/java/com/wordonline/account/controller/KeyValueController.java)** — ArcaneCasters와 GyeMong의 데이터를 시스템과 회원별로 구분해 저장

## 핵심 설계

- **DB 분리** — 계정 전용 PostgreSQL의 [스키마](src/main/resources/db/migration)를 공용 게임 DB와 별도로 관리
- **[마이그레이션](src/main/java/com/wordonline/account/config/database/AccountFlywayConfig.java)** — 기동 시 Flyway 실행, 실패하면 서버 기동 중단
- **[스키마 변경 절차](docs/account-migrations.md)** — 적용한 SQL은 그대로 두고 변경 사항을 새 버전으로 추가

## 시작하기

- **개발 환경** — JDK 21, 계정용·게임용 PostgreSQL, JWT 키 쌍
- **[서버 설정](src/main/resources/application.yml)** — 환경 변수

| 용도 | 환경 변수 |
| --- | --- |
| 계정 서버 | `PORT`, `PROTOCOL`, `DOMAIN`, `EXTERNAL_PORT` |
| 계정 DB | `ACCOUNT_DATABASE_URL` (R2DBC), `ACCOUNT_DATABASE_USERNAME`, `ACCOUNT_DATABASE_PASSWORD` |
| 게임 DB | `GAME_DATABASE_URL` (R2DBC), `GAME_DATABASE_USERNAME`, `GAME_DATABASE_PASSWORD` |
| 토큰 발급과 검증 | `JWT_PRIVATE_KEY`, `JWT_PUBLIC_KEY` |

```bash
./gradlew bootRun
```

## 테스트

```bash
./gradlew test
```

---

**ArcaneCasters** · [Overview](https://github.com/Apptive-Game-Team/ArcaneCasters) · [Client](https://github.com/Apptive-Game-Team/ArcaneCastersClient) · [Game](https://github.com/Apptive-Game-Team/ArcaneCastersGameRust) · [Lobby](https://github.com/Apptive-Game-Team/ArcaneCastersLobby) · **Account** · [Admin](https://github.com/Apptive-Game-Team/ArcaneCastersAdmin) · [Website](https://github.com/Apptive-Game-Team/theevilent) · [Database](https://github.com/Apptive-Game-Team/ArcaneCastersDatabase)
