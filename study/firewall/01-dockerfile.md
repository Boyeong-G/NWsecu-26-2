# Firewall 코드 공부 - Dockerfile

## 1. `FROM` : 도커 이미지 지정

```dockerfile
FROM debian:bookworm-slim
```

- `debian:bookworm-slim`: Debian 12 기반의 경량 이미지
- 해당 이미지를 기반으로 컨테이너 이미지를 구성하도록 지정한다.

---

## 2. `RUN` : 패키지 설치 및 환경 구성

```dockerfile
RUN apt-get -o Acquire::Retries=3 -o Acquire::http::Timeout=30 -o Acquire::ForceIPv4=true update \
    && apt-get -o Acquire::Retries=3 -o Acquire::http::Timeout=30 install -y --no-install-recommends \
    iptables iproute2 openssh-server python3 ca-certificates sshpass sudo \
    && rm -rf /var/lib/apt/lists/* \
    && rm -f /etc/ssh/ssh_host_*
```

### 1) 패키지 목록 업데이트

```sh
apt-get -o Acquire::Retries=3 -o Acquire::http::Timeout=30 -o Acquire::ForceIPv4=true update
```

- `apt-get update`: 패키지 설치에 필요한 패키지 목록을 최신 상태로 업데이트
- `Acquire::Retries=3`: 다운로드 실패 시 최대 3회 재시도
- `Acquire::http::Timeout=30`: HTTP 연결 시간 제한을 30초로 설정
- `Acquire::ForceIPv4=true`: IPv4를 사용하도록 설정

### 2) 필요한 패키지 설치

```sh
apt-get -o Acquire::Retries=3 -o Acquire::http::Timeout=30 install -y --no-install-recommends \
iptables iproute2 openssh-server python3 ca-certificates sshpass sudo
```

- `apt-get install`: 패키지 설치
- `-y`: 설치 과정에서 나오는 확인 요청에 자동으로 동의
- `--no-install-recommends`: 권장 패키지는 제외하고 필요한 패키지만 설치

**설치하는 패키지**

| 패키지 | 용도 |
|---|---|
| `iptables` | 방화벽 규칙 설정 및 관리 |
| `iproute2` | 네트워크 인터페이스 및 라우팅 관리 |
| `openssh-server` | SSH 서버 실행 |
| `python3` | Python 스크립트 실행 |
| `ca-certificates` | 인증서 검증을 위한 CA 인증서 제공 |
| `sshpass` | 비밀번호를 이용한 SSH 접속 지원 |
| `sudo` | 관리자 권한으로 명령어 실행 |

### 3) 패키지 목록 파일 삭제

```sh
rm -rf /var/lib/apt/lists/*
```

- `rm`: 파일 및 디렉터리 삭제
- `-r`: 디렉터리 내부까지 재귀적으로 삭제
- `-f`: 삭제 확인 없이 강제 실행
- `/var/lib/apt/lists/*`: 패키지 목록 파일

패키지 설치 후 더 이상 필요하지 않은 패키지 목록 파일을 삭제하여 이미지 크기를 줄인다.

### 4) 기존 SSH 호스트 키 삭제

```sh
rm -f /etc/ssh/ssh_host_*
```

- `/etc/ssh/ssh_host_*`: SSH 서버의 호스트 키 파일
- `rm -f`: 기존 호스트 키 파일을 삭제

기존 SSH 호스트 키를 삭제하여 컨테이너 실행 시 새로운 호스트 키를 생성할 수 있도록 한다. 실제 호스트 키 생성은 이후 `entrypoint.sh`에서 `ssh-keygen -A`를 실행할 때 이루어진다.

---

## 3. `COPY` : 파일 복사

```dockerfile
COPY . /opt/firewall/
```

- `.`: Docker 빌드 컨텍스트의 현재 디렉터리
- `/opt/firewall/`: 컨테이너 이미지 내부의 복사 대상 경로

Docker 빌드 컨텍스트에 있는 파일들을 이미지 내부의 `/opt/firewall/` 디렉터리로 복사한다.

---

## 4. `RUN` : 셸 스크립트 실행 권한 부여

```dockerfile
RUN chmod +x /opt/firewall/*.sh
```

- `RUN`: 이미지 빌드 과정에서 명령어 실행
- `chmod`: 파일 권한 변경
- `+x`: 실행 권한 추가
- `/opt/firewall/*.sh`: `/opt/firewall/` 디렉터리에서 `.sh` 확장자를 가진 모든 파일

`/opt/firewall/` 디렉터리에 있는 모든 셸 스크립트에 실행 권한을 부여한다.

---

## 5. `ENTRYPOINT` : 컨테이너 시작 명령어 지정

```dockerfile
ENTRYPOINT ["/opt/firewall/entrypoint.sh"]
```

- `ENTRYPOINT`: 컨테이너가 시작될 때 기본적으로 실행할 명령어를 지정
- `/opt/firewall/entrypoint.sh`: 실행할 스크립트 경로
- JSON 배열 형식으로 명령어를 지정하는 Exec 형식

컨테이너가 시작되면 `/opt/firewall/entrypoint.sh`를 실행하도록 설정한다. 해당 스크립트에서 환경변수 검증, 관리자 계정 준비, 방화벽 규칙 적용 및 SSH 서버 실행 등의 초기화 작업을 수행한다.