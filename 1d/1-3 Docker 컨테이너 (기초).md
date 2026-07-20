# Docker 컨테이너 (기초) — 1시간

> Docker Host가 준비되었으니, 이제 컨테이너를 직접 다뤄봅니다. 컨테이너의 생성부터 삭제까지의 생애주기(Lifecycle)를 익히고, Nginx 웹 서버를 컨테이너로 띄워 브라우저로 접속해 봅니다.

---

## 실습 개요

이번 시간에는 컨테이너와 이미지를 다루는 가장 기본적인 명령어를 실습합니다.

```
이미지 확인 → 컨테이너 생성/시작 → 목록 확인 → 중지 → 삭제 → 이미지 삭제
                                   └ Nginx 실습: pull → 포트 포워딩 → 접속
```

**컨테이너 생애주기 한눈에 보기**
```
[이미지] --run/create--> [Created] --start--> [Running] --stop--> [Stopped] --rm--> [삭제됨]
                                        ↑______________restart_____________|
```

| 상태 | 의미 |
| --- | --- |
| Created | 컨테이너가 생성되었으나 아직 실행되지 않음 |
| Running | 컨테이너가 실행 중 |
| Stopped(Exited) | 컨테이너가 중지됨 (삭제 전까지 남아 있음) |

> 핵심: **이미지**는 설계도(읽기 전용), **컨테이너**는 그 설계도로 실행한 인스턴스입니다.

---

## 1. 컨테이너 생성 · 시작 · 중지

### 컨테이너 실행 (`docker run`)
이미지로부터 컨테이너를 만들고 곧바로 실행하는 가장 기본 명령입니다.
```bash
# 형식: docker run [옵션] 이미지명 [명령어]
docker run hello-world

# 컨테이너에 이름을 지정해 실행
docker run --name my-nginx nginx

# 백그라운드(detached) 실행 : -d
docker run -d --name web nginx
```

**자주 쓰는 run 옵션**

| 옵션 | 의미 |
| --- | --- |
| `-d` | 백그라운드(detached)로 실행 |
| `--name` | 컨테이너 이름 지정 |
| `-p` | 포트 포워딩 (호스트:컨테이너) |
| `-it` | 터미널 상호작용 모드(`-i` + `-t`) |
| `--rm` | 종료 시 컨테이너 자동 삭제 |

### 생성과 실행 분리 (`create` / `start`)
`run`은 사실 `create`(생성) + `start`(시작)를 합친 명령입니다.
```bash
# 생성만 (아직 실행 안 됨 → Created 상태)
docker create --name web nginx

# 시작
docker start web
```

### 중지 · 재시작 (`stop` / `restart`)
```bash
# 정상 중지 (안전하게 종료 신호 전달)
docker stop web

# 강제 중지 (즉시 종료)
docker kill web

# 재시작
docker restart web
```

> `stop`은 컨테이너에 종료 신호를 보내 정상 종료할 시간을 주고, `kill`은 즉시 강제 종료합니다. 평소에는 `stop`을 사용합니다.

---

## 2. 컨테이너 목록 확인 및 삭제

### 목록 확인 (`docker ps`)
```bash
# 실행 중인 컨테이너만 표시
docker ps

# 중지된 것까지 모든 컨테이너 표시
docker ps -a

# 컨테이너 ID만 간단히 표시
docker ps -aq
```

**`docker ps` 주요 출력 항목**

| 항목 | 설명 |
| --- | --- |
| CONTAINER ID | 컨테이너 고유 ID (앞 일부만 사용 가능) |
| IMAGE | 사용된 이미지 |
| STATUS | 현재 상태 (Up / Exited) |
| PORTS | 포트 매핑 정보 |
| NAMES | 컨테이너 이름 |

### 삭제 (`docker rm`)
```bash
# 중지된 컨테이너 삭제 (이름 또는 ID로)
docker rm web

# 실행 중인 컨테이너 강제 삭제 : -f
docker rm -f web

# 중지된 컨테이너 일괄 정리
docker container prune
```

> 삭제 순서 원칙: 기본적으로 **중지(stop) 후 삭제(rm)** 합니다. 실행 중인 컨테이너를 바로 지우려면 `-f`(force) 옵션이 필요합니다.

---

## 3. 도커 이미지 확인 및 삭제

### 이미지 목록 확인 (`docker images`)
```bash
# 로컬에 저장된 이미지 목록
docker images

# 동일 명령 (권장 형식)
docker image ls
```

**출력 항목**: REPOSITORY(이미지명), TAG(버전), IMAGE ID, CREATED(생성일), SIZE(용량)

### 이미지 삭제 (`docker rmi`)
```bash
# 이미지 삭제 (이미지명:태그 또는 ID)
docker rmi nginx

docker image rm nginx:latest

# 사용하지 않는(dangling) 이미지 정리
docker image prune
```

> 주의: 해당 이미지를 **사용 중인 컨테이너가 있으면 이미지가 삭제되지 않습니다**. 먼저 관련 컨테이너를 삭제한 뒤 이미지를 지워야 합니다.

---

## 4. Nginx 도커 이미지 Pull 및 포트 포워딩

실제 웹 서버인 **Nginx**를 컨테이너로 띄우고, 호스트 브라우저에서 접속해 봅니다.

### 이미지 내려받기 (`docker pull`)
```bash
# Docker Hub에서 Nginx 이미지 다운로드
docker pull nginx

# 특정 버전(태그) 지정
docker pull nginx:1.27
```

### 포트 포워딩 개념
컨테이너는 격리되어 있어, 외부에서 접속하려면 **호스트의 포트를 컨테이너의 포트로 연결**해야 합니다.
```
브라우저 → 호스트:8080  ──(-p 8080:80)──▶  컨테이너:80 (Nginx)
```
`-p 호스트포트:컨테이너포트` 형식으로 지정합니다.

### Nginx 실행
```bash
# 호스트 8080 → 컨테이너 80 으로 연결, 백그라운드 실행
docker run -d --name web -p 8080:80 nginx

# 컨테이너 실행 및 포트 매핑 확인
docker ps
```

### 접속 확인
```bash
# 서버 내부에서 확인
curl http://localhost:8080
```
- **브라우저**에서 `http://호스트IP:8080` 으로 접속하면 Nginx 기본 환영 페이지가 나타납니다.
- (VM 환경일 경우) 방화벽에서 해당 포트를 열어야 외부 접속이 가능합니다.
```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

### 방화벽 비활성화 () : 실습 환경에서 
```bash
sudo systemctl stop firewalld
sudo systemctl disable firewalld
sudo systemctl status firewalld

```

### DB (MySQL, PostgreSQL)
```bash
# 1. Docker에 MySQL 띄우기
docker pull mysql

docker run --name mysql-container -e MYSQL_ROOT_PASSWORD=1234 -d -p 3306:3306 mysql:latest

# 2. postgres SQL
docker pull postgres:latest

docker run -p 5432:5432 --name test-postgres \
-e POSTGRES_PASSWORD=1234 \
-d postgres:latest

```

### 모든 컨테이너 강제 제거 
```bash
docker rm -f $(docker ps -aq)
```

### 모든 이미지 강제 제거 
```bash
docker rmi -f $(docker images -q)
```



### 실습 정리 (자원 회수)
```bash
# 컨테이너 중지 후 삭제
docker stop web
docker rm web

# (선택) 이미지 삭제
docker rmi nginx
```

---



## 자주 쓰는 명령어 요약

| 목적 | 명령어 |
| --- | --- |
| 컨테이너 실행 | `docker run [옵션] 이미지` |
| 백그라운드 실행 | `docker run -d 이미지` |
| 컨테이너 실행 목록 확인 | `docker ps` |
| 컨테이너 전체 목록 확인 | `docker ps -a` |
| 컨테이너 중지 | `docker stop 이름` |
| 컨테이너 삭제 | `docker rm 이름` |
| 이미지 목록 | `docker images` |
| 이미지 삭제 | `docker rmi 이미지` |
| 이미지 내려받기 | `docker pull 이미지` |
| 포트 포워딩 | `docker run -p 호스트포트:컨테이너포트 이미지` |

---

## 정리 및 다음 시간 예고

- 컨테이너의 생애주기(**생성 → 시작 → 중지 → 삭제**)와 각 단계의 명령어를 익혔습니다.
- `docker ps`, `docker images`로 컨테이너와 이미지를 조회하고 정리하는 방법을 실습했습니다.
- **Nginx**를 `pull`하여 **포트 포워딩(`-p`)** 으로 실행하고 브라우저로 접속을 확인했습니다.

**다음 시간**: 컨테이너 내부 접속(`exec`), 로그 확인(`logs`), 데이터 보존을 위한 볼륨(Volume) 실습
