# Docker Multi-Stage Build 정리

> 하나의 Dockerfile에서 빌드 환경과 실행 환경을 분리해, 작고 안전한 최종 이미지를 만드는 표준 기법

---

## 목차

1. [멀티스테이지 빌드란](#1-멀티스테이지-빌드란)
2. [왜 필요한가 — 단일 스테이지의 문제](#2-왜-필요한가--단일-스테이지의-문제)
3. [기본 문법](#3-기본-문법)
4. [동작 원리](#4-동작-원리)
5. [언어별 예시 (Java · Node.js · Go · Python)](#5-언어별-예시-java--nodejs--go--python)
6. [고급 활용 (--target · 외부 이미지 COPY · 병렬 빌드)](#6-고급-활용---target--외부-이미지-copy--병렬-빌드)
7. [캐시 전략과 함께 쓰기](#7-캐시-전략과-함께-쓰기)
8. [효과 비교 (이미지 크기 · 보안)](#8-효과-비교-이미지-크기--보안)
9. [베스트 프랙티스](#9-베스트-프랙티스)
10. [트러블슈팅](#10-트러블슈팅)

---

## 1. 멀티스테이지 빌드란

**멀티스테이지 빌드(Multi-Stage Build)**는 하나의 Dockerfile 안에 `FROM`을 여러 번 사용해
**여러 단계(stage)**를 정의하고, 이전 단계의 결과물(빌드 산출물)만 골라서
다음 단계로 복사하는 기법입니다.

```
[1단계: build]  JDK·컴파일러·소스코드  ──(산출물만 복사)──▶  [2단계: runtime]  JRE + JAR
                     (버려짐)                                        (최종 이미지)
```

- **최종 이미지에는 마지막 스테이지만 남습니다.** 빌드 도구·소스·중간 파일은 포함되지 않습니다.
- Docker 17.05+에서 지원되며, 현재는 컴파일 언어 컨테이너화의 사실상 표준입니다.

---

## 2. 왜 필요한가 — 단일 스테이지의 문제

빌드와 실행을 한 이미지에서 처리하면 다음 문제가 생깁니다.

| 문제 | 설명 |
|---|---|
| 이미지 비대화 | JDK·Maven·npm·gcc 등 빌드 도구와 소스, 의존성 캐시가 전부 포함 → 수백 MB~GB |
| 보안 면적 증가 | 컴파일러·패키지 매니저·쉘 도구가 실행 이미지에 남아 공격 표면 확대 |
| 소스 유출 위험 | 이미지 안에 소스 코드·빌드 스크립트가 그대로 존재 |
| 배포 속도 저하 | 이미지가 크면 push/pull·기동 시간이 모두 느려짐 |

멀티스테이지 이전에는 "빌드용 Dockerfile + 실행용 Dockerfile + 셸 스크립트"를 조합하는
**builder 패턴**을 썼지만, 파일이 분산되고 산출물 전달이 번거로웠습니다.
멀티스테이지는 이를 **Dockerfile 하나로 통합**한 해법입니다.

---

## 3. 기본 문법

### 3.1 스테이지 정의 — `FROM ... AS <이름>`

```dockerfile
FROM eclipse-temurin:17-jdk AS build     # 1단계, 이름: build
...
FROM eclipse-temurin:17-jre              # 2단계(마지막) = 최종 이미지
```

- `AS <이름>` 으로 스테이지에 이름을 붙입니다 (미지정 시 0, 1, 2... 번호로 참조).
- 이름을 쓰는 것이 순서 변경에 안전하므로 항상 권장됩니다.

### 3.2 산출물 복사 — `COPY --from=<스테이지>`

```dockerfile
COPY --from=build /app/target/app.jar /app/app.jar
```

- `--from` 에 **스테이지 이름**(또는 번호, 외부 이미지)을 지정해 그 파일시스템에서 복사합니다.
- 호스트가 아닌 **이전 스테이지의 컨테이너 파일시스템**이 복사 원본입니다.

### 3.3 스테이지 상속 — `FROM <스테이지>`

```dockerfile
FROM build AS test        # build 스테이지를 그대로 이어받아 테스트 단계 구성
RUN ./mvnw test
```

---

## 4. 동작 원리

1. Docker(BuildKit)는 Dockerfile의 스테이지 의존 관계를 그래프로 분석합니다.
2. **최종 스테이지에 필요한 스테이지만** 빌드합니다. (참조되지 않는 스테이지는 스킵)
3. 서로 의존하지 않는 스테이지는 **병렬로 빌드**됩니다. (BuildKit)
4. `docker image build` 결과로 태그가 붙는 것은 **마지막 스테이지의 레이어들**뿐입니다.
   - 이전 스테이지 레이어는 빌드 캐시로만 남고 최종 이미지 크기에 포함되지 않습니다.

---

## 5. 언어별 예시 (Java · Node.js · Go · Python)

### 5.1 Java / Spring Boot (Maven) — 실습에서 사용한 형태

```dockerfile
# ── 1단계: 빌드 ──────────────────────────────
FROM eclipse-temurin:17-jdk AS build
WORKDIR /app
COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
RUN ./mvnw -q dependency:go-offline     # 의존성 레이어 (캐시 대상)
COPY src ./src
RUN ./mvnw -q package -DskipTests

# ── 2단계: 실행 ──────────────────────────────
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### 5.2 Node.js (프론트엔드 → Nginx 정적 서빙)

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build                        # dist/ 생성

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
```

### 5.3 Go — 정적 바이너리 + 초소형 이미지

```dockerfile
FROM golang:1.24 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /out/server ./cmd/server

FROM gcr.io/distroless/static           # 쉘도 없는 초경량 이미지
COPY --from=build /out/server /server
ENTRYPOINT ["/server"]
```

> Go처럼 정적 바이너리가 나오는 언어는 `distroless`/`scratch` 기반으로
> **수 MB 수준**의 최종 이미지를 만들 수 있습니다.

### 5.4 Python (컴파일 의존성 분리)

```dockerfile
FROM python:3.12-slim AS build
WORKDIR /app
RUN pip install --no-cache-dir uv        # 또는 pip 그대로 사용
COPY requirements.txt .
# 빌드 도구가 필요한 패키지를 여기서 설치해 wheel/site-packages 준비
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.12-slim
WORKDIR /app
COPY --from=build /install /usr/local    # 설치 결과만 복사
COPY . .
CMD ["python", "app.py"]
```

---

## 6. 고급 활용 (--target · 외부 이미지 COPY · 병렬 빌드)

### 6.1 특정 스테이지까지만 빌드 — `--target`

```dockerfile
FROM eclipse-temurin:17-jdk AS build
...
FROM build AS test
RUN ./mvnw test

FROM eclipse-temurin:17-jre AS runtime
COPY --from=build /app/target/*.jar app.jar
```

```bash
docker image build --target test  -t myapp:test .    # 테스트 단계까지만
docker image build --target build -t myapp:build .   # 디버깅용 빌드 환경
docker image build -t myapp:1.0 .                    # 전체(마지막 스테이지)
```

- 하나의 Dockerfile로 **개발용·테스트용·운영용 이미지**를 분기할 수 있습니다.

### 6.2 외부 이미지에서 직접 복사

`--from` 에는 스테이지뿐 아니라 **임의의 이미지**도 지정할 수 있습니다.

```dockerfile
# 다른 공식 이미지의 바이너리를 그대로 가져오기
COPY --from=busybox:uclibc /bin/busybox /bin/busybox
COPY --from=ghcr.io/myorg/tools:latest /usr/bin/mytool /usr/local/bin/
```

### 6.3 공통 베이스 스테이지 + 병렬 빌드

```dockerfile
FROM node:22-alpine AS base
WORKDIR /app
COPY package*.json ./

FROM base AS deps-dev
RUN npm ci                     # 개발 의존성 포함

FROM base AS deps-prod
RUN npm ci --omit=dev          # 운영 의존성만

FROM deps-dev AS build
COPY . .
RUN npm run build

FROM node:22-alpine AS runtime
WORKDIR /app
COPY --from=deps-prod /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
CMD ["node", "dist/main.js"]
```

- `deps-dev` 와 `deps-prod` 는 서로 의존하지 않으므로 BuildKit이 **병렬 빌드**합니다.

---

## 7. 캐시 전략과 함께 쓰기

멀티스테이지는 레이어 캐시 전략과 결합할 때 효과가 극대화됩니다.

**원칙: 잘 안 바뀌는 것 → 먼저, 자주 바뀌는 것 → 나중에**

```dockerfile
COPY pom.xml ./                    # (1) 의존성 정의만 먼저
RUN ./mvnw dependency:go-offline   # (2) 의존성 설치 — 캐시됨
COPY src ./src                     # (3) 소스는 나중에
RUN ./mvnw package                 # (4) 소스 변경 시 여기부터만 재실행
```

- 소스만 수정하면 (1)(2)는 `CACHED` — 재빌드 시간이 수 분 → 수십 초로 단축됩니다.
- BuildKit 캐시 마운트로 패키지 매니저 캐시를 스테이지 간·빌드 간 재사용할 수도 있습니다.

```dockerfile
RUN --mount=type=cache,target=/root/.m2 ./mvnw -q package -DskipTests
```

---

## 8. 효과 비교 (이미지 크기 · 보안)

Spring PetClinic 기준 대략적인 비교:

| 구성 | 최종 이미지에 포함되는 것 | 크기(대략) |
|---|---|---|
| 단일 스테이지 (JDK + Maven + 소스) | JDK, Maven 캐시(~수백 MB), 소스, JAR | 약 800MB ~ 1GB+ |
| 멀티스테이지 (JRE + JAR) | JRE, JAR | 약 300 ~ 400MB |
| (참고) Go + distroless | 정적 바이너리 | 약 10 ~ 30MB |

**보안 관점 이점**

- 컴파일러·패키지 매니저·소스 코드가 최종 이미지에 없음 → 공격 표면과 유출 위험 감소
- 취약점 스캐너(Trivy 등) 검출 대상 패키지 수 자체가 줄어듦
- distroless/alpine 런타임과 결합하면 쉘조차 없는 이미지 구성 가능

---

## 9. 베스트 프랙티스

1. **스테이지에 항상 이름을 붙인다** — `FROM ... AS build` (번호 참조는 순서 변경에 취약)
2. **런타임 이미지는 최소로** — JDK 대신 JRE, 가능하면 alpine/distroless
3. **의존성 설치와 소스 복사를 분리**해 캐시 적중률을 높인다 (7장)
4. **베이스 이미지 태그를 고정**한다 — `17-jdk` 처럼 메이저 고정, 운영은 digest 고정도 고려
5. **테스트 스테이지를 분리**하고 CI에서 `--target test` 로 실행한다
6. `.dockerignore` 로 불필요한 파일(.git, target/, node_modules)이 빌드 컨텍스트에
   들어가지 않게 한다 — 캐시 무효화 방지 + 빌드 속도 개선
7. 최종 스테이지에서 **비루트 사용자**(`USER`)로 실행한다
8. 빌드 인자·시크릿은 빌드 스테이지에만 두고, 시크릿은 `--mount=type=secret` 사용
   (ENV로 넘기면 레이어에 남을 수 있음)

---

## 10. 트러블슈팅

| 증상 | 원인 / 해결 |
|---|---|
| `COPY --from=build` 에서 파일 없음 | 이전 스테이지의 산출물 경로 불일치 → `--target build` 로 빌드 후 `docker run -it ... sh` 로 경로 확인 |
| 최종 이미지가 여전히 큼 | 마지막 스테이지 베이스가 JDK/풀 이미지인지 확인, 불필요한 COPY(소스 전체 등) 제거 |
| 스테이지 캐시가 계속 깨짐 | COPY 순서 점검(소스를 너무 일찍 복사), `.dockerignore` 누락으로 빌드 컨텍스트가 매번 변경 |
| 이름으로 --from 참조 실패 | `AS` 오타/대소문자 확인 (스테이지 이름은 소문자 권장) |
| alpine 런타임에서 실행 오류 | glibc 의존 바이너리를 musl 기반 alpine에서 실행 → slim(데비안 계열) 또는 정적 빌드로 전환 |
| 테스트 스테이지가 항상 실행됨 | 마지막 스테이지가 test에 의존하는 구조인지 확인 — 필요 시 test를 독립 스테이지로 두고 CI에서만 `--target test` |

---

## 정리

- 멀티스테이지 = **빌드 환경과 실행 환경의 분리**. 최종 이미지에는 마지막 스테이지만 남는다.
- 핵심 문법 3가지: `FROM ... AS 이름` · `COPY --from=스테이지` · `--target`
- 캐시 전략(의존성 먼저, 소스 나중)과 결합하면 **작고, 빠르고, 안전한** 이미지가 완성된다.
- 실습 연계: Docker 실습 가이드 Lab 1의 PetClinic Dockerfile이 이 문서의 5.1 패턴입니다.

---

*Docker Essentials 과정 참고 자료 · 2026-07*
