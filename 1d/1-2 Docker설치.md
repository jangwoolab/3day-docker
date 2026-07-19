# Docker 설치 (3시간)

> On-Premises(사내 물리 환경)에 가상 머신을 만들고, Rocky Linux 위에 Docker Host를 직접 구성합니다. 이어서 SSH 원격 접속과 Windows용 Docker Desktop(WSL)까지 실습합니다.

---

## 실습 개요

이번 시간에는 두 가지 방식으로 Docker 실행 환경을 구축합니다.

```
① On-Premises 방식 : VMware → Rocky Linux VM → Docker CE (서버형 Docker Host)
② 개발자 PC 방식   : Windows → WSL2 → Docker Desktop (로컬 개발용)
```

| 구성 | 용도 | 특징 |
| --- | --- | --- |
| Rocky Linux + Docker CE | 서버/운영 환경 실습 | 실제 리눅스 서버와 동일, CLI 중심 |
| Docker Desktop (WSL) | 개발자 로컬 환경 | GUI 제공, 윈도우와 통합 편리 |

> 권장 실습 사양: 호스트 PC RAM 16GB 이상, 여유 디스크 60GB 이상 (VM 구동을 위해).

---

## 1. On-Premises 환경에 Docker 설치

### 1-1. VMware Workstation 17.6 설치

VMware Workstation은 물리 PC 위에서 여러 가상 머신을 실행하는 **하이퍼바이저(Type 2)** 입니다.

**설치 절차**
1. VMware 공식 사이트(Broadcom)에서 Workstation 17.6 설치 파일을 내려받습니다.
2. 설치 마법사를 실행하고 기본 옵션으로 진행합니다.
3. 설치 완료 후 재부팅합니다.

**설치 전 확인 사항**
- BIOS/UEFI에서 **가상화 기능(Intel VT-x / AMD-V)** 이 활성화되어 있어야 합니다.
- Windows에서 Hyper-V, WSL2와 충돌할 수 있으므로, 필요 시 가상화 플랫폼 설정을 확인합니다.

> 참고: VMware Workstation 17.x는 개인 사용(Personal Use) 라이선스가 무료로 제공됩니다.

### 1-2. 가상 머신 생성

Rocky Linux를 설치할 빈 가상 머신을 만듭니다.

**권장 사양**

| 항목 | 권장 값 |
| --- | --- |
| CPU | 2 vCPU 이상 |
| 메모리 | 4GB 이상 |
| 디스크 | 50GB 이상 |
| 네트워크 | **NAT (기본)** 또는 Bridged |

**VM 정보**

| 호스트명 | IP Address | Subnet Mask | Gateway | DNS |
| --- | --- | --- | --- | --- |
| docker-host | 10.10.10.200 | 255.255.255.0 | 10.10.10.2 | 10.10.10.2 |


**생성 절차**
1. `File → New Virtual Machine` 선택 후 **Custom(고급)** 또는 **Typical** 모드로 진행합니다.
2. 설치 미디어로 **Rocky-10.2-x86_64-minimal.iso** 파일을 지정합니다.
3. Guest OS 종류는 `Linux → Rocky Linux 64-bit`로 선택합니다.
4. CPU·메모리·디스크를 위 권장 사양으로 설정합니다.
5. 네트워크 어댑터는 **NAT**를 기본으로 사용합니다. (호스트와 통신하며 인터넷도 가능)

> NAT vs Bridged
> - **NAT**: VM이 호스트를 통해 외부에 접속. 별도 IP 대역, 설정이 간단.
> - **Bridged**: VM이 공유기로부터 직접 IP를 받아 물리 서버처럼 동작.

### 1-3. Rocky Linux 10 LTS 설치

Rocky Linux는 RHEL(Red Hat Enterprise Linux)과 100% 호환되는 무료 서버용 배포판입니다.

**설치 절차**
1. VM을 부팅하면 나타나는 설치 화면에서 `Install Rocky Linux 10`을 선택합니다.
2. 언어를 선택합니다. (실습은 English 또는 **한국어**)
3. 주요 설정 항목을 지정합니다.
   - **Installation Destination**: 디스크 자동 파티션
   - **Software Selection**: `Server`(GUI가 필요하면 `Server with GUI`)
   - **Network & Host Name**: 네트워크 활성화(ON), 호스트명 지정 (예: `docker-host`)
   - **고정IP Setting**: 10.10.10.200 255.255.255.0 10.10.10.2 10.10.10.2
   - **Root Password** 설정 및 **일반 사용자 계정( Rocky )** 생성
4. `Begin Installation`을 눌러 설치를 진행하고, 완료 후 재부팅합니다.

**설치 후 기본 확인**
```bash
# OS 버전 확인
cat /etc/os-release

# 네트워크 IP 확인 (SSH 접속에 필요)
ip addr

# 시스템 최신화
sudo dnf -y update
```

### 1-3-1 고정(Static) IP Setting




### 1-4. Docker CE 설치 (Docker Host 구성)

Rocky Linux에 Docker CE(Community Edition)를 설치하여 이 VM을 **Docker Host**로 만듭니다.

**1) 참고 : 이전 버전 제거 (있는 경우)**
```bash
sudo dnf remove -y docker docker-client docker-common docker-engine podman runc
```

**2) 저장소(repository) 추가**
```bash
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```

**3) Docker CE 설치**
```bash
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

**4) Docker 서비스 시작 및 부팅 시 자동 실행 등록**
```bash
sudo systemctl enable --now docker
sudo systemctl status docker
```

**5) 설치 확인**
```bash
# 버전 확인
docker --version

# 테스트 컨테이너 실행
sudo docker run hello-world
```

**6) sudo 없이 docker 명령 사용 (선택)**
```bash
sudo usermod -aG docker $USER
# 적용을 위해 로그아웃 후 다시 로그인 (또는 newgrp docker)
```

> `hello-world` 컨테이너가 정상 실행되어 환영 메시지가 출력되면 Docker Host 구성이 완료된 것입니다.

---

## 2. SSH를 사용한 Docker Host 접속

실무에서는 서버에 직접 앉아 작업하지 않고, 원격에서 **SSH(Secure Shell)** 로 접속합니다.

### 서버(Rocky Linux) 측 준비
Rocky Linux는 기본적으로 OpenSSH 서버가 설치되어 있습니다.
```bash
# SSH 서비스 상태 확인 및 시작
sudo systemctl enable --now sshd
sudo systemctl status sshd

# 방화벽에서 SSH(22번 포트) 허용
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload

# 서버 IP 확인
ip addr
```

### 클라이언트(내 PC) 측 접속
```bash
# 형식: ssh 사용자명@서버IP
ssh rocky@192.168.x.x
```
- **Windows**: PowerShell 또는 명령 프롬프트에서 위 명령을 그대로 사용하거나, **MobaXterm / PuTTY** 같은 도구를 활용합니다.
- **macOS / Linux**: 터미널에서 바로 `ssh` 명령을 사용합니다.

### SSH 키 기반 접속 (선택, 권장)
비밀번호 대신 키로 접속하면 더 안전하고 편리합니다.
```bash
# 클라이언트에서 키 생성
ssh-keygen -t rsa -b 4096

# 공개키를 서버에 복사
ssh-copy-id rocky@192.168.x.x

# 이후 비밀번호 없이 접속
ssh rocky@192.168.x.x
```

> 접속이 안 될 때 점검 순서: ① 서버 IP가 맞는가 → ② sshd가 실행 중인가 → ③ 방화벽에서 22번이 열렸는가 → ④ VM 네트워크(NAT/Bridged) 설정.

---

## 3. Docker Desktop 설치 (WSL) 및 이해

**Docker Desktop**은 Windows/macOS에서 Docker를 GUI와 함께 손쉽게 사용하도록 해주는 개발자용 패키지입니다. Windows에서는 **WSL2(Windows Subsystem for Linux 2)** 를 백엔드로 사용합니다.

### WSL2란?
Windows 안에서 실제 리눅스 커널을 실행하는 기능입니다. Docker Desktop은 이 WSL2의 리눅스 환경에서 Docker 엔진을 구동합니다.
```
Windows ── WSL2(리눅스 커널) ── Docker Engine ── 컨테이너
```

### 설치 절차

**1) WSL2 설치** (관리자 권한 PowerShell)
```powershell
wsl --install
```
- 설치 후 재부팅하면 기본 배포판(Ubuntu)이 설치됩니다.
- 이미 설치된 경우 `wsl --update`로 최신화하고 `wsl --set-default-version 2`로 버전 2를 기본값으로 설정합니다.

**2) Docker Desktop 설치**
1. Docker 공식 사이트에서 Docker Desktop for Windows 설치 파일을 내려받습니다.
2. 설치 시 **"Use WSL 2 instead of Hyper-V"** 옵션을 활성화합니다.
3. 설치 완료 후 Docker Desktop을 실행합니다.

**3) WSL 통합 설정**
- `Settings → Resources → WSL Integration`에서 사용할 WSL 배포판을 활성화합니다.
- 이렇게 하면 WSL 터미널에서도 `docker` 명령을 바로 사용할 수 있습니다.

**4) 설치 확인**
```bash
docker --version
docker run hello-world
```

### Docker Host 방식과 Docker Desktop 방식 비교

| 구분 | Rocky Linux + Docker CE | Docker Desktop (WSL) |
| --- | --- | --- |
| 대상 | 서버/운영 환경 | 개발자 로컬 PC |
| 인터페이스 | CLI 중심 | GUI + CLI |
| 설치 난이도 | 중간(수동 구성) | 쉬움(설치 마법사) |
| 실무 활용 | 실제 배포 서버와 동일 | 로컬 개발·테스트 |

> 두 방식 모두 최종적으로 동일한 Docker 명령어를 사용합니다. 서버 감각을 익히려면 Rocky Linux 실습을, 빠른 로컬 개발에는 Docker Desktop을 사용하면 됩니다.

---

## 정리 및 다음 시간 예고

- **VMware Workstation**으로 가상 머신을 만들고 **Rocky Linux 10**을 설치했습니다.
- Rocky Linux에 **Docker CE**를 설치하여 **Docker Host**를 구성하고 `hello-world`로 동작을 확인했습니다.
- **SSH**로 Docker Host에 원격 접속하는 방법과, 키 기반 접속을 익혔습니다.
- Windows 개발 환경을 위한 **Docker Desktop(WSL2)** 설치와 원리를 이해했습니다.

**다음 시간**: Docker 기본 명령어와 컨테이너 라이프사이클 실습 (`run`, `ps`, `stop`, `rm`, `images` 등)
