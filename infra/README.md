# THE FIT 로컬 개발 환경 구성

Docker Compose를 사용하여 팀원들의 MySQL 및 Redis 개발 환경을 통일합니다.

Spring Boot와 Vue는 로컬에서 실행하며, MySQL과 Redis는 Docker 컨테이너에서 실행합니다.

## 1. 개발 환경

| 구분 | 버전 | 기본 포트 |
| --- | --- | --- |
| MySQL | 8.4.11 | 3307 |
| Redis | 8.2 | 6379 |
| Docker | Docker Desktop | - |
| Docker Compose | V2 | - |

MySQL과 Redis는 로컬 환경에서만 접근할 수 있도록 설정되어 있습니다.

## 2. 사전 준비

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) 설치
- Windows 사용자의 경우 WSL 2 환경 구성
- Docker Desktop 실행

Docker 설치 및 실행 상태를 확인합니다.

```bash
docker --version
docker compose version
docker info
```

## 3. 디렉토리 구조

```text
FIT_ME/
├── backend/
├── frontend/
├── infra/
│   ├── compose.yaml
│   ├── .env.example
│   ├── .env
│   ├── .gitignore
│   └── README.md
└── .gitignore
```

| 파일 | 설명 |
| --- | --- |
| `compose.yaml` | MySQL 및 Redis 컨테이너 실행 설정 |
| `.env.example` | 환경변수 설정 템플릿 |
| `.env` | 로컬 환경에서 사용할 실제 환경변수 |
| `.gitignore` | 민감정보 및 로컬 설정 파일 Git 제외 |
| `README.md` | 로컬 개발 환경 실행 가이드 |

## 4. 환경변수 설정

프로젝트 루트에서 `infra` 디렉토리로 이동합니다.

```bash
cd infra
```

`.env.example` 파일을 복사하여 `.env` 파일을 생성합니다.

### Windows PowerShell

```powershell
Copy-Item .env.example .env
```

### Git Bash / macOS / Linux

```bash
cp .env.example .env
```

생성한 `.env` 파일의 환경변수를 확인하고 필요한 값을 수정합니다.

```dotenv
# DB
DB_HOST=127.0.0.1
DB_PORT=3307
DB_NAME=theFit
DB_USER=theFit
DB_PASSWORD=your_db_password
MYSQL_ROOT_PASSWORD=your_root_password

# Redis
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
```

| 환경변수 | 설명 |
| --- | --- |
| `DB_HOST` | MySQL 접속 호스트 |
| `DB_PORT` | MySQL 접속 포트 |
| `DB_NAME` | 최초 생성할 데이터베이스 이름 |
| `DB_USER` | 애플리케이션에서 사용할 DB 계정 |
| `DB_PASSWORD` | 애플리케이션 DB 계정 비밀번호 |
| `MYSQL_ROOT_PASSWORD` | MySQL 관리자 비밀번호 |
| `REDIS_HOST` | Redis 접속 호스트 |
| `REDIS_PORT` | Redis 접속 포트 |

`DB_PASSWORD`와 `MYSQL_ROOT_PASSWORD`에는 실제 사용할 비밀번호를 설정합니다.

**`.env` 파일은 GitHub에 업로드하지 않습니다.**

## 5. Docker 컨테이너 실행

Docker Desktop이 실행 중인지 확인합니다.

### 5.1 설정 파일 검증

```bash
docker compose config --quiet
```

오류 메시지가 출력되지 않으면 설정 파일 검증에 성공한 것입니다.

### 5.2 컨테이너 생성 및 실행

```bash
docker compose up -d
```

최초 실행 시 다음 작업이 수행됩니다.

- MySQL 및 Redis 이미지 다운로드
- Docker 네트워크 생성
- MySQL 데이터 저장용 볼륨 생성
- MySQL 데이터베이스 및 사용자 초기화
- MySQL 및 Redis 컨테이너 실행

최초 실행 시 이미지 다운로드 및 MySQL 초기화로 인해 시간이 소요될 수 있습니다.

### 5.3 컨테이너 상태 확인

```bash
docker compose ps
```

다음 컨테이너가 실행되었는지 확인합니다.

| 컨테이너 | 정상 상태 |
| --- | --- |
| `theFit-team-db-mysql-1` | healthy |
| `theFit-team-db-redis-1` | healthy |

두 컨테이너가 모두 `healthy` 상태가 된 후 백엔드를 실행합니다.

### 5.4 컨테이너 로그 확인

전체 로그 확인:

```bash
docker compose logs
```

MySQL 로그 확인:

```bash
docker compose logs -f mysql
```

Redis 로그 확인:

```bash
docker compose logs -f redis
```

실시간 로그 조회는 `Ctrl + C`로 종료할 수 있습니다. 컨테이너는 계속 실행됩니다.

## 6. MySQL 접속

DBeaver 또는 MySQL Workbench에서 다음 정보를 사용하여 접속합니다.

| 항목 | 설정값 |
| --- | --- |
| Host | 127.0.0.1 |
| Port | 3307 |
| Database | theFit |
| Username | theFit |
| Password | `.env`의 `DB_PASSWORD` |

포트 또는 계정 정보를 변경한 경우 `.env`에 설정된 값을 사용합니다.

터미널에서 직접 접속할 수도 있습니다.

```bash
docker compose exec mysql mysql -u theFit -p theFit
```

접속 후 데이터베이스를 확인합니다.

```sql
SHOW DATABASES;
SELECT DATABASE();
SELECT VERSION();
```

## 7. Redis 접속

Redis CLI를 사용하여 연결 상태를 확인합니다.

```bash
docker compose exec redis redis-cli ping
```

정상적으로 연결되면 다음 결과가 출력됩니다.

```text
PONG
```

Redis CLI에 직접 접속하려면 다음 명령어를 실행합니다.

```bash
docker compose exec redis redis-cli
```

Redis는 로컬 개발용 임시 데이터 저장소로 사용하며, 현재 영속성 설정은 비활성화되어 있습니다.

따라서 Redis 서버가 재시작되면 기존 데이터가 유실됩니다.

## 8. Spring Boot 연동

백엔드의 `application.properties`는 `infra/.env` 파일을 참조하도록 설정되어 있습니다.

```properties
spring.application.name=theFit

# Environment
spring.config.import=file:../infra/.env[.properties]

# MySQL
spring.datasource.url=jdbc:mysql://${DB_HOST:127.0.0.1}:${DB_PORT:3306}/${DB_NAME}
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# Redis
spring.data.redis.host=${REDIS_HOST:127.0.0.1}
spring.data.redis.port=${REDIS_PORT:6379}

# MyBatis
mybatis.mapper-locations=classpath:/mapper/**/*.xml
mybatis.configuration.map-underscore-to-camel-case=true
```

별도의 `backend/.env` 파일은 생성하지 않습니다.

IntelliJ에서 `backend` 디렉토리를 프로젝트로 열고 실행합니다.

### IntelliJ 실행 설정

`Run → Edit Configurations`에서 다음 항목을 확인합니다.

| 항목 | 설정값 |
| --- | --- |
| JDK | Java 21 |
| Working directory | FIT_ME/backend |
| Main class | com.theFit.theFitApplication |

환경변수 파일을 상대 경로로 참조하므로 Working directory는 반드시 `backend` 디렉토리로 설정합니다.

### 터미널 실행

`backend` 디렉토리에서 실행합니다.

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

Git Bash / macOS / Linux:

```bash
./mvnw spring-boot:run
```

## 9. Docker 컨테이너 관리

모든 명령어는 `infra` 디렉토리에서 실행합니다.

### 컨테이너 중지

```bash
docker compose stop
```

### 중지된 컨테이너 다시 실행

```bash
docker compose start
```

### 컨테이너 재시작

```bash
docker compose restart
```

### 컨테이너 및 네트워크 제거

```bash
docker compose down
```

MySQL 데이터는 Docker Named Volume에 저장되므로 `docker compose down`을 실행해도 유지됩니다.

### 설정 변경 후 재실행

`.env` 또는 `compose.yaml`을 변경한 경우 다음 명령어를 실행합니다.

```bash
docker compose up -d
```

### 데이터베이스 초기화

```bash
docker compose down -v
docker compose up -d
```

**주의: `docker compose down -v`를 실행하면 MySQL 볼륨이 삭제되어 기존 데이터베이스 및 데이터가 모두 제거됩니다.**

데이터베이스를 초기화해야 하는 경우에만 실행합니다.

## 10. 주요 명령어

| 명령어 | 설명 |
| --- | --- |
| `docker compose up -d` | 컨테이너 생성 및 실행 |
| `docker compose ps` | 컨테이너 상태 확인 |
| `docker compose logs -f` | 실시간 로그 확인 |
| `docker compose stop` | 컨테이너 중지 |
| `docker compose start` | 중지된 컨테이너 실행 |
| `docker compose restart` | 컨테이너 재시작 |
| `docker compose down` | 컨테이너 및 네트워크 제거 |
| `docker compose down -v` | 컨테이너, 네트워크 및 볼륨 제거 |
| `docker compose config --quiet` | Compose 설정 검증 |

## 11. 트러블슈팅

### 11.1 Docker Engine 연결 오류

```text
failed to connect to the docker API
dockerDesktopLinuxEngine
```

Docker Desktop이 실행되지 않았거나 Docker Engine에 연결할 수 없는 상태입니다.

Docker Desktop을 실행한 후 다음 명령어로 상태를 확인합니다.

```bash
docker version
```

Client와 Server 정보가 모두 출력되면 컨테이너를 다시 실행합니다.

### 11.2 포트 충돌

```text
ports are not available
bind: An attempt was made to access a socket
```

기존 프로그램이 해당 포트를 사용 중이거나 Windows에서 포트 사용을 제한하고 있을 수 있습니다.

Windows PowerShell에서 포트 사용 여부를 확인합니다.

```powershell
netstat -ano | findstr :3307
netstat -ano | findstr :6379
```

Windows 예약 포트를 확인합니다.

```powershell
netsh interface ipv4 show excludedportrange protocol=tcp
```

포트 충돌이 발생하면 `.env`에서 사용 가능한 포트로 변경합니다.

```dotenv
DB_PORT=3308
REDIS_PORT=6380
```

변경 후 다시 실행합니다.

```bash
docker compose up -d
```

### 11.3 Spring Boot DataSource 설정 오류

```text
Failed to configure a DataSource
```

다음 항목을 확인합니다.

- `infra/.env` 파일 존재 여부
- MySQL 컨테이너 실행 여부
- `application.properties`의 환경변수 참조 설정
- IntelliJ Working directory 설정
- DB 접속 정보 및 포트 일치 여부

### 11.4 MySQL 계정 인증 오류

```text
Access denied for user
```

`.env`에 설정된 계정과 비밀번호가 실제 MySQL 계정 정보와 일치하는지 확인합니다.

MySQL 계정 및 데이터베이스 초기화는 데이터 볼륨이 비어 있는 최초 실행 시 수행됩니다.

이미 생성된 볼륨이 있다면 `.env`의 비밀번호를 변경하더라도 기존 MySQL 계정의 비밀번호는 자동으로 변경되지 않습니다.

기존 데이터를 유지해야 하는 경우 MySQL에서 계정 비밀번호를 직접 변경해야 합니다.

### 11.5 컨테이너 상태가 unhealthy인 경우

해당 컨테이너의 로그를 확인합니다.

```bash
docker compose logs mysql
docker compose logs redis
```

MySQL은 최초 초기화 과정에서 시간이 소요될 수 있으므로 잠시 기다린 후 상태를 다시 확인합니다.

```bash
docker compose ps
```

## 12. 데이터 및 보안 관리 정책

- MySQL 데이터는 Docker Named Volume을 사용하여 유지합니다.
- MySQL 서버의 문자셋은 `utf8mb4`를 사용합니다.
- MySQL 서버의 시간대는 UTC로 통일합니다.
- Redis는 영속성을 비활성화하여 임시 데이터 저장 용도로 사용합니다.
- MySQL과 Redis는 `127.0.0.1`에 바인딩하여 외부 접근을 제한합니다.
- 컨테이너 로그는 파일당 최대 10MB, 최대 3개로 제한합니다.
- 실제 환경변수가 포함된 `.env` 파일은 GitHub에 업로드하지 않습니다.
- 로컬 개발용 계정 및 비밀번호를 운영 환경에서 재사용하지 않습니다.

## 13. 최초 실행 체크리스트

- [ ] Docker Desktop 설치 및 실행
- [ ] 프로젝트 Clone
- [ ] `infra` 디렉토리 이동
- [ ] `.env.example` 복사 및 `.env` 생성
- [ ] 환경변수 설정
- [ ] `docker compose up -d` 실행
- [ ] MySQL 및 Redis healthy 상태 확인
- [ ] MySQL 접속 확인
- [ ] Redis PING 테스트
- [ ] Spring Boot 실행 및 DB 연결 확인
