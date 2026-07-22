# Docker 이미지 만들기 — 2시간

> 지금까지 남이 만든 이미지를 받아 썼다면, 이번에는 **직접 이미지를 만듭니다.** 두 가지 방법 — 실행 중인 컨테이너를 그대로 굳히는 `commit` 방식과, 설계도(`Dockerfile`)로 빌드하는 방식 — 을 익히고, 만든 이미지를 Registry에 `push`까지 해봅니다.

---

## 실습 개요

이미지를 만드는 방법은 크게 두 가지입니다.

```
① 컨테이너 → 이미지   : docker commit   (실행 중인 상태를 스냅샷)
② Dockerfile → 이미지 : docker build    (설계도로 빌드, 권장)
                              │
                              └ 공통 마무리 : tag → login → push
```

| 방식 | 명령 | 특징 |
| --- | --- | --- |
| 컨테이너 커밋 | `docker commit` | 빠르고 간단하지만 재현·추적이 어려움 |
| Dockerfile 빌드 | `docker build` | 코드로 관리되어 재현 가능·버전 관리 용이 (실무 표준) |

> 핵심: 급한 스냅샷은 `commit`, 반복·협업·배포는 `Dockerfile`. 실무에서는 **Dockerfile 방식**이 기본입니다.

---

## 1. 컨테이너를 이미지로 만들기 (`docker commit`)

실행 중이거나 변경 작업을 마친 컨테이너의 현재 상태를 그대로 이미지로 저장하는 방법입니다.

### 실습 흐름
```bash
# 1) 베이스 컨테이너 실행 (예: ubuntu에서 작업)
docker run -it --name mybox ubuntu bash

# 2) 컨테이너 안에서 원하는 작업 수행 (패키지 설치 등)
#    (컨테이너 내부)  apt update && apt install -y curl
#    작업 후 exit 로 빠져나옴

# 3) 컨테이너를 이미지로 저장 : docker commit [컨테이너] [이미지명:태그]
docker commit mybox myimage:1.0

# 4) 생성된 이미지 확인
docker images
```

**`commit` 옵션**

| 옵션 | 의미 |
| --- | --- |
| `-a` | 작성자(author) 정보 기록 |
| `-m` | 커밋 메시지(변경 내용) 기록 |
| `-p` | 커밋 중 컨테이너 일시 정지 |

```bash
docker commit -a "hohorang" -m "install curl" mybox myimage:1.0
```

### 장점과 한계
- **장점**: 빠르고 직관적이며, 이미 구성된 컨테이너를 즉시 이미지화할 수 있습니다.
- **한계**: 무엇을 어떻게 바꿨는지 **기록이 남지 않아 재현이 어렵고**, 이미지가 커지기 쉽습니다. 그래서 실무에서는 다음에 배울 **Dockerfile** 방식을 선호합니다.

---

## 2. 이미지 Tag · Login · Push

만든 이미지를 Registry(Docker Hub 등)에 올리려면 **태그 지정 → 로그인 → 업로드** 순서를 거칩니다.

### ① 태그 지정 (`docker tag`)
Registry에 올리려면 이미지 이름을 `사용자명/리포지토리:태그` 형식으로 맞춰야 합니다.
```bash
# 형식: docker tag [원본이미지] [사용자명/리포지토리:태그]
docker tag myimage:1.0 jangwoolab/myimage:1.0
```

### ② 로그인 (`docker login`)
```bash
# Docker Hub 로그인 (비밀번호 대신 액세스 토큰 권장)
docker login -u jangwoolab
```

### ③ 업로드 (`docker push`)
```bash
docker push jangwoolab/myimage:1.0

# 다른 환경에서 내려받아 확인
docker pull jangwoolab/myimage:1.0
```

> 정리: **tag(이름 맞추기) → login(인증) → push(업로드)** 는 어떤 방식으로 만든 이미지든 동일하게 적용되는 배포 3단계입니다.

---

## 3. Dockerfile 을 이용한 도커 이미지 생성하기

**Dockerfile**은 이미지를 만드는 과정을 코드로 적어둔 **설계도**입니다. 같은 Dockerfile이면 언제 어디서 빌드해도 동일한 이미지가 나옵니다(재현성).

### Dockerfile 주요 명령어

| 명령어 | 역할 |
| --- | --- |
| `FROM` | 베이스 이미지 지정 (필수, 맨 위) |
| `WORKDIR` | 작업 디렉터리 설정 |
| `COPY` / `ADD` | 호스트 파일을 이미지로 복사 |
| `RUN` | 빌드 시점에 명령 실행 (패키지 설치 등) |
| `ENV` | 환경 변수 설정 |
| `EXPOSE` | 사용할 포트 명시(문서화 목적) |
| `CMD` / `ENTRYPOINT` | 컨테이너 시작 시 실행할 기본 명령 |

### Dockerfile 예시
```dockerfile
# 베이스 이미지
FROM node:20

# 작업 디렉터리
WORKDIR /app

# 의존성 파일 먼저 복사 (캐시 활용)
COPY package*.json ./
RUN npm install

# 나머지 소스 복사
COPY . .

# 컨테이너가 사용할 포트
EXPOSE 3000

# 시작 명령
CMD ["node", "server.js"]
```

### 이미지 빌드 (`docker build`)
```bash
# 형식: docker build -t [이미지명:태그] [Dockerfile 위치]
# 마지막의 . 은 현재 디렉터리(빌드 컨텍스트)를 의미
docker build -t myapp:1.0 .

# 빌드된 이미지 확인
docker images

# 컨테이너로 실행해 동작 확인
docker run -d -p 3000:3000 myapp:1.0
```

> `.`(점)은 **빌드 컨텍스트**로, Dockerfile과 복사 대상 파일들이 있는 위치입니다. 보통 Dockerfile이 있는 현재 폴더를 가리킵니다.

### commit 방식 vs Dockerfile 방식

| 구분 | docker commit | Dockerfile (docker build) |
| --- | --- | --- |
| 생성 방법 | 실행 중 컨테이너 스냅샷 | 설계도(코드)로 빌드 |
| 재현성 | 낮음 | 높음 (동일 결과 보장) |
| 변경 이력 | 남기 어려움 | Dockerfile로 추적 가능 |
| 협업/버전 관리 | 불리 | 유리 (Git으로 관리) |
| 실무 사용 | 예외적 | **표준** |

---

## 4. Dockerfile 이미지 Tag · Login · Push

Dockerfile로 만든 이미지도 앞서 배운 **tag → login → push** 3단계로 Registry에 올립니다.

```bash
# ① 태그 지정 (사용자명/리포지토리:태그)
docker tag myapp:1.0 jangwoolab/myapp:1.0

# ② 로그인
docker login -u jangwoolab

# ③ 업로드
docker push jangwoolab/myapp:1.0
```

### 빌드 시 바로 최종 이름으로 태그하기
`build` 단계에서 처음부터 Registry 이름으로 태그하면 별도 `tag` 단계를 줄일 수 있습니다.
```bash
# 빌드하면서 바로 push용 이름 지정
docker build -t jangwoolab/myapp:1.0 .
docker push jangwoolab/myapp:1.0
```

> AWS ECR에 올릴 때도 흐름은 같습니다. 태그를 `계정ID.dkr.ecr.리전.amazonaws.com/myapp:1.0` 형식으로 지정하고, ECR 로그인 후 `push` 하면 됩니다. (지난 시간 ECR 개념 참고)

---

## 전체 흐름 요약

```
[Dockerfile 작성]
      │  docker build -t 이미지명 .
      ▼
[로컬 이미지]  ── docker tag ──▶ [사용자명/리포지토리:태그]
      │                                   │ docker login
      │ docker run (동작 확인)             ▼
      ▼                              docker push
[컨테이너 실행]                    [Registry 에 배포]
```

| 목적 | 명령어 |
| --- | --- |
| 컨테이너 → 이미지 | `docker commit 컨테이너 이미지:태그` |
| Dockerfile → 이미지 | `docker build -t 이미지:태그 .` |
| 이름(태그) 지정 | `docker tag 원본 사용자명/리포:태그` |
| 로그인 | `docker login -u 사용자명` |
| 업로드 | `docker push 사용자명/리포:태그` |

---

## 정리 및 다음 시간 예고

- 이미지를 만드는 두 방법 — **컨테이너 커밋(`commit`)** 과 **Dockerfile 빌드(`build`)** — 를 실습했습니다.
- Dockerfile의 핵심 명령어(`FROM`, `WORKDIR`, `COPY`, `RUN`, `CMD` 등)로 재현 가능한 이미지를 만들었습니다.
- 만든 이미지를 **tag → login → push** 3단계로 Registry에 배포했습니다.
- 실무에서는 재현성과 버전 관리를 위해 **Dockerfile 방식**이 표준입니다.

**다음 시간**: 여러 컨테이너를 한 번에 관리하는 **Docker Compose**, 그리고 데이터 보존을 위한 **볼륨(Volume)** 실습
