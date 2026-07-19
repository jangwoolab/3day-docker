# Docker Compose — 8시간

> 지금까지는 컨테이너를 하나씩 `docker run`으로 다뤘습니다. 하지만 실제 서비스는 웹·DB·캐시 등 **여러 컨테이너가 함께** 동작합니다. 이번 시간에는 여러 컨테이너를 **YAML 파일 하나로 정의하고 한 명령으로 실행**하는 Docker Compose를 배우고, 지금까지 배운 이미지·네트워크·볼륨을 모두 결합한 멀티 컨테이너 애플리케이션을 완성합니다. 마지막으로 Kubernetes 학습으로 자연스럽게 이어갑니다.

---

## 실습 개요 (8시간 구성)

```
[여러 docker run 명령] → 번거롭고 실수 잦음
          │  한 파일로 정의
          ▼
[docker-compose.yml] ──(docker compose up)──▶ 웹 + DB + 네트워크 + 볼륨 한 번에 실행
          │
          └─▶ 멀티 컨테이너 앱 완성 → Kubernetes 로 확장
```

| 순서 | 내용 |
| --- | --- |
| 1 | 단일 컨테이너 운영의 한계와 Compose의 필요성 |
| 2 | docker-compose.yml 구조 (서비스·네트워크·볼륨) |
| 3 | 서비스 간 의존 관계(depends_on)·환경변수 |
| 4 | up/down 등 운영 명령어 |
| 5 | [실습] 앱 + DB 2-서비스 구성 |
| 6 | [종합 실습] 빌드+네트워크+볼륨+환경설정 결합 |
| 7 | 트러블슈팅 · Q&A |
| 8 | 마무리 및 Kubernetes 학습 연계 |

> 핵심: Compose는 **여러 컨테이너를 코드(YAML)로 정의**해 한 번에 실행·관리하는 도구입니다.

---

## 1. 단일 컨테이너 운영의 한계 · Compose의 필요성

### 여러 컨테이너를 손으로 관리하면
웹 + DB로 구성된 간단한 앱도 직접 실행하려면 이렇게 됩니다.
```bash
docker network create myapp-net
docker volume create dbdata

docker run -d --name db --network myapp-net \
  -e MYSQL_ROOT_PASSWORD=pass1234 \
  -v dbdata:/var/lib/mysql mysql:8

docker run -d --name web --network myapp-net \
  -e DB_HOST=db -p 8080:80 myapp:1.0
```

### 무엇이 문제인가
- **명령이 길고 복잡**하며, 옵션을 외우거나 매번 입력해야 합니다.
- 네트워크·볼륨을 **수동으로 먼저 생성**해야 합니다.
- 실행 **순서와 의존 관계**를 사람이 챙겨야 합니다.
- 팀원과 **동일한 환경을 재현**하기 어렵습니다.

### Compose의 해결책
이 모든 것을 **`docker-compose.yml` 파일 하나**에 적어두고, **한 명령**으로 실행합니다.
```bash
docker compose up -d      # 파일에 정의된 모든 것을 한 번에 실행
```
- 구성이 **코드로 문서화**되어 팀 전체가 동일 환경을 재현합니다. (Git으로 버전 관리)
- 네트워크·볼륨을 **자동 생성**하고, 서비스 간 통신도 자동 구성됩니다.

> Compose = "여러 컨테이너 구성을 코드로 선언하고, 한 명령으로 재현"

---

## 2. docker-compose.yml 구조

Compose는 **YAML** 형식의 설정 파일을 사용합니다. 크게 `services`, `networks`, `volumes` 세 최상위 항목으로 구성됩니다.

### 기본 골격
```yaml
services:          # 실행할 컨테이너(서비스)들
  web:
    image: nginx
    ports:
      - "8080:80"
  db:
    image: mysql:8
    volumes:
      - dbdata:/var/lib/mysql

networks:          # (선택) 사용자 정의 네트워크
  default:

volumes:           # 이름 있는 볼륨 선언
  dbdata:
```

### 주요 서비스 설정 항목

| 항목 | 역할 |
| --- | --- |
| `image` | 사용할 이미지 지정 |
| `build` | Dockerfile로 직접 빌드 (경로 지정) |
| `ports` | 포트 매핑 (`"호스트:컨테이너"`) |
| `volumes` | 볼륨/바인드 마운트 연결 |
| `environment` | 환경 변수 설정 |
| `depends_on` | 서비스 시작 순서(의존 관계) |
| `networks` | 연결할 네트워크 지정 |
| `restart` | 재시작 정책 (`always` 등) |

### YAML 작성 시 주의
- **들여쓰기는 공백**으로 하며 (탭 금지), 계층을 정확히 맞춰야 합니다.
- 리스트는 `-` 로 표현합니다. (예: 포트 목록)
- 문자열에 콜론(`:`) 등이 있으면 따옴표로 감쌉니다. (예: `"8080:80"`)

> 참고: 예전에는 최상위에 `version: "3.8"` 을 적었지만, 최신 Compose(v2)에서는 **생략**해도 됩니다.

---

## 3. 서비스 간 의존 관계(depends_on) · 환경변수

### 서비스 이름으로 통신
Compose는 서비스들을 **자동으로 같은 네트워크**에 연결합니다. 따라서 컨테이너는 **서비스 이름**으로 서로를 찾을 수 있습니다.
```yaml
services:
  web:
    environment:
      - DB_HOST=db        # 'db' 라는 서비스 이름으로 접근
  db:
    image: mysql:8
```
> `web`은 DB 주소로 IP가 아니라 서비스 이름 `db`를 그대로 사용합니다. (내장 DNS)

### depends_on — 시작 순서
```yaml
services:
  web:
    build: .
    depends_on:
      - db          # db 가 먼저 시작된 뒤 web 시작
  db:
    image: mysql:8
```
> 주의: `depends_on`은 **시작 순서**만 보장하고, db가 "접속 가능한 상태"까지 기다려주지는 않습니다. DB 준비 완료를 확인하려면 애플리케이션에서 재시도 로직이나 헬스체크(`healthcheck`)를 사용합니다.

### 환경변수 지정 방법
```yaml
services:
  db:
    image: mysql:8
    environment:                      # 직접 나열
      MYSQL_ROOT_PASSWORD: pass1234
      MYSQL_DATABASE: appdb
  web:
    build: .
    env_file:                         # 파일로 관리 (권장)
      - .env
```
> 비밀번호 같은 민감 정보는 `.env` 파일로 분리하고, `.env`는 Git에 올리지 않도록 `.gitignore`에 추가합니다.

---

## 4. Compose 운영 명령어 (up / down 등)

> 최신 Docker에서는 `docker compose`(공백) 형식을 사용합니다. 예전 `docker-compose`(하이픈)는 v1입니다.

### 실행과 종료
```bash
# 정의된 모든 서비스 생성·실행 (백그라운드)
docker compose up -d

# 이미지 새로 빌드하며 실행
docker compose up -d --build

# 모든 서비스 중지 및 컨테이너·네트워크 삭제
docker compose down

# 볼륨까지 함께 삭제 (데이터 완전 제거 — 주의)
docker compose down -v
```

### 상태 확인과 디버깅
```bash
docker compose ps            # 서비스 상태 목록
docker compose logs -f       # 전체 로그 실시간 확인
docker compose logs -f web   # 특정 서비스 로그
docker compose exec web bash # 실행 중 컨테이너 접속
```

### 개별 제어
```bash
docker compose stop          # 중지(삭제하지 않음)
docker compose start         # 다시 시작
docker compose restart web   # 특정 서비스 재시작
docker compose build         # 이미지 빌드만
```

### 자주 쓰는 명령어 요약

| 목적 | 명령어 |
| --- | --- |
| 실행(백그라운드) | `docker compose up -d` |
| 빌드하며 실행 | `docker compose up -d --build` |
| 종료 | `docker compose down` |
| 볼륨까지 종료 | `docker compose down -v` |
| 상태 확인 | `docker compose ps` |
| 로그 확인 | `docker compose logs -f` |
| 컨테이너 접속 | `docker compose exec 서비스 bash` |

---

## 5. [실습] 앱 + DB 2-서비스 Compose 구성

Nginx(웹)와 MySQL(DB) 두 서비스를 하나의 Compose 파일로 실행합니다.

### ① 프로젝트 폴더 준비
```bash
mkdir myapp && cd myapp
```

### ② docker-compose.yml 작성
```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
    depends_on:
      - db

  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: pass1234
      MYSQL_DATABASE: appdb
    volumes:
      - dbdata:/var/lib/mysql

volumes:
  dbdata:
```

### ③ 실행 및 확인
```bash
# 실행
docker compose up -d

# 서비스 상태 확인
docker compose ps

# 웹 접속 확인
curl http://localhost:8080

# DB 컨테이너 접속해 데이터베이스 확인
docker compose exec db mysql -uroot -ppass1234 -e "SHOW DATABASES;"
```

### ④ 종료
```bash
# 컨테이너·네트워크 삭제 (볼륨 dbdata 는 유지 → 데이터 보존)
docker compose down
```
> `down` 후 다시 `up` 해도 `dbdata` 볼륨 덕분에 DB 데이터가 유지됩니다. (볼륨까지 지우려면 `down -v`)

---

## 6. [종합 실습] 멀티 컨테이너 애플리케이션 구성·실행

지금까지 배운 **직접 빌드한 이미지 + 네트워크 + 볼륨 + 환경설정**을 모두 결합합니다.

### 프로젝트 구조
```
myapp/
├─ docker-compose.yml
├─ .env
└─ web/
   ├─ Dockerfile
   └─ (앱 소스)
```

### web/Dockerfile (직접 빌드할 이미지)
```dockerfile
FROM node:20
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

### .env (환경설정 분리)
```
MYSQL_ROOT_PASSWORD=pass1234
MYSQL_DATABASE=appdb
DB_HOST=db
```

### docker-compose.yml (모든 요소 결합)
```yaml
services:
  web:
    build: ./web            # 직접 빌드 (Dockerfile)
    ports:
      - "3000:3000"
    environment:
      - DB_HOST=${DB_HOST}  # .env 값 사용
    depends_on:
      - db
    networks:
      - app-net

  db:
    image: mysql:8
    env_file:
      - .env
    volumes:
      - dbdata:/var/lib/mysql   # 볼륨으로 데이터 영속화
    networks:
      - app-net

networks:
  app-net:                   # 사용자 정의 네트워크

volumes:
  dbdata:
```

### 실행 및 검증
```bash
# 이미지 빌드 + 전체 실행
docker compose up -d --build

# 상태 확인
docker compose ps

# 로그 확인 (문제 발생 시)
docker compose logs -f web

# web 이 서비스 이름 'db' 로 DB 에 연결되는지 확인
docker compose exec web ping db
```

> 이 한 파일에 **빌드(이미지) · 네트워크 · 볼륨 · 환경변수 · 의존관계**가 모두 담겨 있습니다. 팀원은 이 폴더만 받으면 `docker compose up` 한 줄로 동일한 애플리케이션을 실행할 수 있습니다.

---

## 7. 트러블슈팅 · Q&A

실습에서 자주 만나는 문제와 해결법입니다.

| 증상 | 원인 | 해결 |
| --- | --- | --- |
| `port is already allocated` | 호스트 포트 충돌 | 다른 포트로 변경 (`"8081:80"`) 또는 기존 컨테이너 종료 |
| 코드 수정이 반영 안 됨 | 이전 이미지 사용 | `docker compose up -d --build` 로 재빌드 |
| web 이 db 에 연결 실패 | db 아직 준비 안 됨 | 앱에 재시도 로직 / `healthcheck` 추가 |
| 데이터가 사라짐 | `down -v` 로 볼륨 삭제 | 볼륨 유지하려면 `down`(‑v 없이) 사용 |
| YAML 오류 | 들여쓰기·탭 문제 | 공백 들여쓰기 확인, 문법 점검 |

### 디버깅의 기본 3종
```bash
docker compose ps        # 어떤 서비스가 떠 있고 죽었는지
docker compose logs -f   # 왜 죽었는지 (에러 메시지)
docker compose exec web sh   # 컨테이너 안에 들어가 직접 확인
```

> 문제 해결의 순서: **① 상태 확인(ps) → ② 로그 확인(logs) → ③ 안에서 확인(exec)**. 대부분의 문제는 로그에 답이 있습니다.

---

## 8. 마무리 및 Kubernetes 학습 연계

### 지금까지의 Docker 여정
```
Docker 소개 → 설치 → 컨테이너 기초 → Registry → 이미지 빌드
  → Storage(볼륨) → Network → Compose(멀티 컨테이너)
```
컨테이너의 개념부터 이미지 제작, 데이터 보존, 네트워크, 그리고 여러 컨테이너를 코드로 오케스트레이션하는 것까지 익혔습니다.

### Compose의 한계
- Compose는 기본적으로 **단일 호스트(한 대의 서버)** 안에서 컨테이너를 관리합니다.
- 서버가 여러 대이거나, 트래픽에 따라 **자동 확장(오토스케일링)**, **장애 자동 복구**, **무중단 배포**가 필요하면 Compose만으로는 부족합니다.

### 그래서 Kubernetes
**Kubernetes(K8s)** 는 여러 서버(노드)에 걸친 컨테이너를 통합 관리하는 오케스트레이션 플랫폼입니다.

| 구분 | Docker Compose | Kubernetes |
| --- | --- | --- |
| 관리 범위 | 단일 호스트 | 다중 호스트(클러스터) |
| 확장 | 수동 | 자동(오토스케일링) |
| 장애 복구 | 제한적 | 자동(Self-healing) |
| 배포 | 기본 | 롤링 업데이트·롤백 |
| 대상 | 개발·소규모 | 운영·대규모 |

### 개념의 연결
Docker에서 배운 개념은 Kubernetes에서 그대로 확장됩니다.

| Docker에서 배운 것 | Kubernetes에서는 |
| --- | --- |
| 컨테이너 | Pod (컨테이너 묶음) |
| Compose 서비스 | Deployment / Service |
| 볼륨 | PersistentVolume |
| 네트워크·포트 매핑 | Service / Ingress |
| 환경변수·설정 | ConfigMap / Secret |

> Compose로 "여러 컨테이너를 코드로 정의"하는 사고방식을 익혔다면, Kubernetes는 그것을 **여러 서버 규모로, 자동으로** 확장한 것입니다. 다음 과정에서 이어집니다.

---

## 전체 정리

- **단일 컨테이너 운영의 한계**를 Compose가 해결합니다 — 여러 컨테이너를 YAML 하나로 정의·실행.
- `docker-compose.yml`은 **services · networks · volumes** 로 구성되며, `depends_on`·환경변수로 서비스 관계를 정의합니다.
- **`docker compose up -d` / `down`** 등 명령으로 전체 애플리케이션을 한 번에 관리합니다.
- 실습으로 **앱 + DB 2-서비스**, 나아가 **빌드+네트워크+볼륨+환경설정을 결합한 멀티 컨테이너 앱**을 완성했습니다.
- Compose의 한계(단일 호스트)를 넘어서기 위해 **Kubernetes**로 학습을 이어갑니다.

**다음 과정**: Kubernetes — Pod, Deployment, Service, 그리고 클러스터 오케스트레이션의 세계로.

수고하셨습니다! 🎉
