# Docker Registry & Repository — 1시간

> 우리가 만든 이미지는 어디에 저장하고, 어떻게 공유할까요? 이번 시간에는 이미지의 저장소인 **Registry**와 **Repository** 개념을 이해하고, Docker Hub 계정·토큰 발급, 그리고 사내용 Private Registry인 **AWS ECR**의 개념까지 살펴봅니다.

---

## 실습 개요

```
[내 PC / 서버]  --push-->  [Registry (이미지 창고)]  --pull-->  [다른 서버 / 팀원]
                                  ├ Public : Docker Hub
                                  └ Private : AWS ECR, Harbor, GitLab ...
```

**핵심 3계층 — Registry · Repository · Image**

| 용어 | 의미 | 비유 |
| --- | --- | --- |
| Registry | 이미지들을 저장·배포하는 **서버(창고)** | 도서관 건물 |
| Repository | 같은 이름의 이미지 묶음(태그별 버전 모음) | 특정 책의 모든 판(version) |
| Tag | 리포지토리 안의 개별 버전 | 초판 / 개정판 |
| Image | 실제 컨테이너 실행용 파일 | 실제 책 한 권 |

> 한 문장 정리: **Registry** 안에 여러 **Repository**가 있고, 각 Repository 안에 **Tag**로 구분되는 여러 이미지가 있습니다.

---

## 1. Public Registry vs Private Registry

Registry는 접근 범위에 따라 크게 두 가지로 나뉩니다.

### Public Registry (공개 레지스트리)
누구나 접근하여 이미지를 내려받을 수 있는 공개 저장소입니다.
- 대표 서비스: **Docker Hub** (기본 레지스트리)
- `docker pull nginx` 처럼 별도 주소 없이 바로 사용 가능합니다.
- 오픈소스 공식 이미지(nginx, ubuntu, mysql 등)를 무료로 제공합니다.
- 단점: 공개 저장은 보안·기밀이 필요한 사내 이미지에는 부적합하며, 무료 계정은 Pull 횟수 제한이 있습니다.

### Private Registry (비공개 레지스트리)
인증된 사용자만 접근할 수 있는 조직 전용 저장소입니다.
- 대표 서비스: **AWS ECR**, **Harbor**, **GitLab Container Registry**, **Docker Hub Private Repository**
- 사내 애플리케이션 이미지를 안전하게 보관·배포할 수 있습니다.
- 접근 시 인증(로그인/토큰/IAM)이 필요합니다.

### 한눈에 비교

| 구분 | Public Registry | Private Registry |
| --- | --- | --- |
| 접근 | 누구나 (공개) | 인증된 사용자만 |
| 대표 서비스 | Docker Hub | AWS ECR, Harbor, GitLab |
| 용도 | 오픈소스·공식 이미지 | 사내·기밀 이미지 |
| 보안 | 낮음(공개) | 높음(인증 필요) |
| 비용 | 대체로 무료(제한 있음) | 저장·전송량 기반 과금 |

---

## 2. Docker Hub 회원 가입 및 토큰 발급

Docker Hub는 가장 널리 쓰이는 Public Registry이며, Private Repository도 함께 제공합니다.

### 회원 가입
1. [hub.docker.com](https://hub.docker.com) 에 접속합니다.
2. 이메일·사용자명(Docker ID)·비밀번호로 가입합니다.
3. 이메일 인증을 완료합니다.

> Docker ID는 이후 이미지 이름의 **네임스페이스**가 됩니다. (예: `jangwoolab/myapp:v1.0`)

### 액세스 토큰(Access Token) 발급
비밀번호를 직접 쓰는 대신, **액세스 토큰**으로 로그인하는 것이 안전합니다. (CI/CD, 서버 자동화에 특히 권장)
1. 로그인 후 우측 상단 프로필 → **Account Settings** 로 이동합니다.
2. **Security → Personal access tokens → Generate new token** 을 선택합니다.
3. 토큰 이름과 권한(Read / Write / Delete)을 지정하고 생성합니다.
4. 생성된 토큰은 **한 번만 표시되므로** 안전한 곳에 복사해 둡니다.

### 로그인 및 이미지 Push / Pull
```bash
# 로그인 (비밀번호 대신 발급받은 토큰 입력)
docker login -u <Docker ID>

# 이미지에 태그 지정 (형식: DockerID/리포지토리:태그)
docker tag myapp:latest jangwoolab/myapp:1.0

# Docker Hub로 업로드
docker push jangwoolab/myapp:1.0

# 다른 곳에서 내려받기
docker pull jangwoolab/myapp:1.0
```

> 보안 팁: 토큰은 비밀번호와 동일하게 취급하고, 노출되면 즉시 폐기(Revoke) 후 재발급합니다. 소스 코드나 이미지 안에 토큰을 넣지 마세요.

---

## 3. Private Registry — AWS ECR의 이해 (개념)

**AWS ECR (Elastic Container Registry)** 는 AWS가 제공하는 관리형 Private Registry입니다.

### 특징
- **완전 관리형**: 서버 구축·운영 없이 AWS가 레지스트리를 관리합니다.
- **IAM 기반 인증**: AWS 계정의 IAM 권한으로 접근을 제어합니다. (별도 아이디/비밀번호 대신)
- **AWS 서비스 연동**: ECS, EKS(Kubernetes) 등 AWS 컨테이너 서비스와 자연스럽게 연결됩니다.
- **리전(Region) 기반**: 이미지가 특정 AWS 리전에 저장됩니다.
- **보안**: 저장 시 암호화, 이미지 취약점 스캔 등을 지원합니다.

### ECR 이미지 주소(URI) 형식
```
<계정ID>.dkr.ecr.<리전>.amazonaws.com/<리포지토리>:<태그>

예) 123456789012.dkr.ecr.ap-northeast-2.amazonaws.com/myapp:v1
```

### 사용 흐름 (개념)
```bash
# 1) ECR 로그인 (IAM 인증 → docker login 자동 처리)
aws ecr get-login-password --region ap-northeast-2 \
  | docker login --username AWS --password-stdin <계정ID>.dkr.ecr.ap-northeast-2.amazonaws.com

# 2) 이미지에 ECR 주소로 태그 지정
docker tag myapp:latest <계정ID>.dkr.ecr.ap-northeast-2.amazonaws.com/myapp:v1

# 3) ECR로 업로드
docker push <계정ID>.dkr.ecr.ap-northeast-2.amazonaws.com/myapp:v1
```

> Docker Hub는 `docker login`에 토큰을 쓰지만, ECR은 **IAM 권한으로 임시 비밀번호를 발급**받아 로그인한다는 점이 다릅니다. 이 개념은 이후 CI/CD·Kubernetes 배포 실습에서 다시 활용됩니다.

### Docker Hub vs AWS ECR

| 구분 | Docker Hub | AWS ECR |
| --- | --- | --- |
| 유형 | Public + Private | Private (AWS 전용) |
| 인증 | Docker ID + 토큰 | AWS IAM (임시 토큰) |
| 연동 | 범용 | AWS(ECS·EKS)와 긴밀 |
| 주소 | docker.io/... | 계정ID.dkr.ecr.리전... |

---

## 4. Repository의 이해

### 이미지 이름의 전체 구조
우리가 무심코 쓰던 `nginx`는 사실 아래 전체 이름의 축약형입니다.
```
[레지스트리 주소]/[네임스페이스]/[리포지토리]:[태그]
```

| 구성 요소 | 설명 | 예시 |
| --- | --- | --- |
| 레지스트리 주소 | 이미지가 있는 Registry (생략 시 Docker Hub) | `docker.io` |
| 네임스페이스 | 사용자/조직 이름 (공식 이미지는 `library`) | `library`, `jangwoolab` |
| 리포지토리 | 이미지 이름(버전 묶음) | `nginx`, `myapp` |
| 태그 | 버전 (생략 시 `latest`) | `1.27`, `latest` |

**예시로 보는 축약**
```
nginx
= docker.io/library/nginx:latest   (완전한 형태)

jangwoolab/myapp:1.0
= docker.io/jangwoolab/myapp:1.0
```

### Repository와 Tag의 관계
하나의 Repository 안에는 여러 Tag(버전)의 이미지가 들어 있습니다.
```
Repository: jangwoolab/myapp
   ├─ :1.0
   ├─ :1.1
   ├─ :2.0
   └─ :latest   ← 보통 최신 버전을 가리킴
```

> `latest`는 "무조건 최신"을 자동 보장하는 것이 아니라, 관례적으로 최신 버전에 붙이는 **기본 태그**일 뿐입니다. 운영 환경에서는 `latest`보다 `1.0`, `v2.3` 처럼 **명시적 버전 태그**를 쓰는 것이 안전합니다.

---

## 정리 및 다음 시간 예고

- **Registry**(창고) 안에 **Repository**(버전 묶음)가 있고, 그 안에 **Tag**로 구분된 이미지가 있습니다.
- **Public**(Docker Hub)은 공개·오픈소스용, **Private**(AWS ECR 등)은 사내·기밀용입니다.
- Docker Hub는 **액세스 토큰**으로, AWS ECR은 **IAM 임시 토큰**으로 인증합니다.
- 이미지 전체 이름은 `레지스트리/네임스페이스/리포지토리:태그` 구조이며, 운영에서는 명시적 태그 사용을 권장합니다.

**다음 시간**: 직접 이미지를 빌드하고(`Dockerfile`), Docker Hub / ECR에 `push`하여 배포하는 실습
