# Firewall 코드 공부 - entrypoint.sh

## 1. 환경변수 검사 및 관리자 계정 준비

### 1) 스크립트 실행 환경 설정

```sh
#!/bin/sh
set -eu
```

- `#!/bin/sh`: `/bin/sh` 셸을 사용하여 스크립트를 실행
- `set -e`: 명령어 실행 중 오류가 발생하면 스크립트를 종료
- `set -u`: 선언되지 않은 변수를 사용하면 오류로 처리

### 2) 환경변수 검증

```sh
python3 /opt/firewall/validate.py
```

- `python3`: Python 스크립트 실행
- `/opt/firewall/validate.py`: 환경변수 검증을 담당하는 파일

`validate.py`를 실행하여 관리자 계정 생성에 필요한 환경변수(`ADMIN_USER`, `ADMIN_PASSWORD`, `ADMIN_CIDRS`)가 올바르게 설정되어 있는지 검사한다.

검증에 실패하면 스크립트가 종료된다.

### 3) 디렉터리 생성

```sh
mkdir -p /run/sshd /var/log/firewall
```

- `mkdir`: 디렉터리 생성
- `-p`: 상위 디렉터리가 없으면 함께 생성하고, 이미 존재해도 오류를 발생시키지 않음

생성하는 디렉터리:

| 경로 | 용도 |
|---|---|
| `/run/sshd` | SSH 서버 실행에 필요한 런타임 디렉터리 |
| `/var/log/firewall` | 방화벽 로그 및 규칙 저장 |

### 4) 관리자 계정 생성

```sh
id "$ADMIN_USER" >/dev/null 2>&1 || useradd --create-home --shell /bin/bash "$ADMIN_USER"
```

- `id "$ADMIN_USER"`: 해당 사용자가 시스템에 존재하는지 확인
- `>/dev/null`: 표준 출력을 버림
- `2>&1`: 표준 에러를 표준 출력으로 합침
- `useradd`: 사용자 계정 생성
- `--create-home`: 사용자 홈 디렉터리 생성
- `--shell /bin/bash`: 기본 셸을 Bash로 설정

즉, 관리자 계정이 이미 존재하면 그대로 사용하고, 존재하지 않으면 새로 생성한다.

### 5) 관리자 비밀번호 설정

```sh
printf '%s:%s\n' "$ADMIN_USER" "$ADMIN_PASSWORD" | chpasswd
```

- `printf`: 지정한 형식에 맞춰 문자열 출력
- `%s:%s\n`: 사용자 이름과 비밀번호를 콜론(`:`)으로 구분하여 출력
- `chpasswd`: 전달받은 사용자 이름과 비밀번호를 이용해 계정 비밀번호 설정

### 6) 관리자 권한 설정

```sh
printf '%s ALL=(root) /usr/sbin/iptables, /usr/sbin/iptables-save\n' "$ADMIN_USER" > /etc/sudoers.d/firewall-admin
chmod 440 /etc/sudoers.d/firewall-admin
visudo -cf /etc/sudoers.d/firewall-admin
```

#### 첫 번째 명령어

관리자 계정이 `sudo`를 통해 실행할 수 있는 명령어를 지정한다.

- `ALL`: 모든 호스트에서 적용
- `(root)`: root 사용자 권한으로 실행 가능
- `/usr/sbin/iptables`: iptables 실행 허용
- `/usr/sbin/iptables-save`: iptables 규칙 저장 명령어 실행 허용
- `>`: 결과를 지정한 파일에 저장

설정 결과를 `/etc/sudoers.d/firewall-admin`에 저장한다.

#### 두 번째 명령어

- `chmod 440`: 파일 소유자와 그룹에 읽기 권한만 부여
- 쓰기 권한을 제거하여 sudoers 설정 파일의 무단 수정을 방지

#### 세 번째 명령어

- `visudo`: sudoers 설정 파일을 안전하게 검사하고 편집하는 도구
- `-c`: 설정 파일의 문법 검사
- `-f`: 검사할 파일 지정

생성한 sudoers 파일에 문법 오류가 없는지 확인한다.

### 7) SSH 호스트 키 생성

```sh
ssh-keygen -A
```

SSH 서버에서 사용할 호스트 키가 없는 경우 필요한 키를 생성한다.

호스트 키는 SSH 서버의 신원을 확인하는 데 사용된다.

### 8) SSH 서버 설정 파일 작성

```sh
cat > /etc/ssh/sshd_config <<EOF
Port 22
ListenAddress 0.0.0.0
PasswordAuthentication yes
KbdInteractiveAuthentication no
PermitRootLogin no
AllowUsers $ADMIN_USER
UsePAM yes
AllowTcpForwarding no
AllowAgentForwarding no
X11Forwarding no
PermitTunnel no
PidFile /run/sshd.pid
Subsystem sftp internal-sftp
EOF
```

- `cat`: 텍스트 출력
- `>`: 지정한 파일에 내용을 작성하며 기존 내용은 덮어씀
- `<<EOF`: `EOF`가 나올 때까지의 내용을 명령어 입력으로 전달하는 Here Document 문법

SSH 서버 설정 파일인 `/etc/ssh/sshd_config`를 작성한다.

| 설정 | 의미 |
|---|---|
| `Port 22` | SSH 접속 포트 지정 |
| `ListenAddress 0.0.0.0` | 모든 네트워크 인터페이스에서 접속 대기 |
| `PasswordAuthentication yes` | 비밀번호 인증 허용 |
| `KbdInteractiveAuthentication no` | 키보드 대화형 인증 비활성화 |
| `PermitRootLogin no` | root 계정의 SSH 직접 로그인 금지 |
| `AllowUsers $ADMIN_USER` | 지정한 관리자 계정만 SSH 접속 허용 |
| `UsePAM yes` | PAM 인증 사용 |
| `AllowTcpForwarding no` | TCP 포트 포워딩 비활성화 |
| `AllowAgentForwarding no` | SSH 에이전트 포워딩 비활성화 |
| `X11Forwarding no` | X11 포워딩 비활성화 |
| `PermitTunnel no` | 터널링 비활성화 |
| `PidFile /run/sshd.pid` | SSH 서버 프로세스 ID 저장 경로 지정 |
| `Subsystem sftp internal-sftp` | 내부 SFTP 서버 사용 |

### 9) 준비 상태 파일 삭제

```sh
rm -f /run/firewall.ready /run/nflog.ready
```

- `rm`: 파일 삭제
- `-f`: 파일이 존재하지 않아도 오류를 발생시키지 않고, 이전에 남아 있을 수 있는 준비 상태 파일을 삭제

이후 로그 수집기와 방화벽 초기화가 정상적으로 진행되었는지 새롭게 확인하기 위한 작업이다.

### 10) 기본 방화벽 정책 설정

```sh
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT
```

- `iptables`: 리눅스 방화벽 규칙을 관리하는 명령어
- `-P`: 체인(Chain)의 기본 정책(Policy) 설정
- `INPUT`: 외부에서 들어오는 패킷 처리
- `FORWARD`: 다른 네트워크로 전달되는 패킷 처리
- `OUTPUT`: 외부로 나가는 패킷 처리
- `DROP`: 패킷을 차단하고 별도의 응답을 보내지 않음
- `ACCEPT`: 패킷 허용

| 체인 | 기본 정책 | 의미 |
|---|---|---|
| `INPUT` | `DROP` | 외부에서 들어오는 패킷 차단 |
| `FORWARD` | `DROP` | 다른 네트워크로 전달되는 패킷 차단 |
| `OUTPUT` | `ACCEPT` | 외부로 나가는 패킷 허용 |

서비스를 시작하기 전에 기본 정책을 차단으로 설정하여 방화벽 규칙이 적용되기 전 불필요한 외부 접근이 허용되는 것을 방지한다.

### 11) 로그 수집기 실행 및 PID 저장

```sh
python3 -u /opt/firewall/logger.py &
LOGGER_PID=$!
echo "$LOGGER_PID" > /run/logger.pid
```

- `python3`: Python 스크립트 실행
- `-u`: 표준 출력과 표준 에러의 버퍼링 비활성화
- `&`: 명령어를 백그라운드에서 실행
- `$!`: 가장 최근에 백그라운드로 실행한 프로세스의 PID 반환
- `LOGGER_PID`: 로그 수집기 프로세스 ID 저장
- `echo`: 지정한 문자열 출력

로그 수집기를 백그라운드에서 실행하고 프로세스 ID를 `/run/logger.pid`에 저장한다.

### 12) 종료 처리 설정

```sh
trap 'kill "$LOGGER_PID" "${SSH_PID:-}" 2>/dev/null || true' EXIT INT TERM
```

- `trap`: 특정 종료 신호나 이벤트가 발생했을 때 실행할 명령어 지정
- `kill`: 지정한 프로세스에 종료 신호 전달
- `${SSH_PID:-}`: SSH 프로세스 ID가 설정되지 않은 경우 빈 문자열 사용
- `2>/dev/null`: 표준 에러 메시지 무시
- `|| true`: 종료 명령이 실패하더라도 오류로 처리하지 않음
- `EXIT`: 스크립트 종료 시 실행
- `INT`: 인터럽트 신호 발생 시 실행
- `TERM`: 종료 신호 발생 시 실행

스크립트가 종료되거나 종료 신호를 받으면 로그 수집기와 SSH 프로세스를 종료하도록 설정한다.

### 13) 로그 수집기 준비 상태 확인

```sh
attempts=0
while [ ! -f /run/nflog.ready ]; do
    kill -0 "$LOGGER_PID"
    attempts=$((attempts+1))
    if [ "$attempts" -ge 100 ]; then
        echo '로그 수집기 시작 시간 초과' >&2
        exit 1
    fi
    sleep 0.1
done
```

- `while`: 조건이 참인 동안 반복 실행
- `[ ! -f 파일 ]`: 해당 파일이 존재하지 않는 경우 참
- `kill -0`: 프로세스에 종료 신호를 보내지 않고 실행 상태만 확인
- `$(( ))`: 산술 연산 수행
- `-ge`: 크거나 같음을 의미
- `>&2`: 표준 에러로 출력
- `exit 1`: 오류 상태로 스크립트 종료
- `sleep 0.1`: 0.1초 대기

로그 수집기가 정상적으로 실행되어 `/run/nflog.ready` 파일을 생성할 때까지 기다린다.

최대 100회 확인하므로 약 10초 동안 대기하며, 그전에 로그 수집기가 종료되거나 제한 시간을 초과하면 스크립트를 종료한다.

### 14) 방화벽 규칙 적용

```sh
/opt/firewall/rules.sh
```

별도의 방화벽 규칙 설정 스크립트를 실행한다.

기본 정책을 `DROP`으로 설정한 상태에서 허용할 IP 대역이나 서비스에 대한 규칙을 적용한다.

### 15) SSH 서버 실행

```sh
/usr/sbin/sshd -D -e &
SSH_PID=$!
```

- `/usr/sbin/sshd`: SSH 서버 실행 파일
- `-D`: 데몬으로 분리하지 않고 포그라운드에서 실행
- `-e`: 로그를 표준 에러로 출력
- `&`: 백그라운드 실행
- `$!`: 가장 최근에 백그라운드로 실행한 프로세스 ID 반환

SSH 서버를 백그라운드에서 실행하고 프로세스 ID를 `SSH_PID`에 저장한다.

### 16) 방화벽 준비 완료 표시

```sh
touch /run/firewall.ready
```

- `touch`: 파일이 없으면 생성하고, 있으면 수정 시간을 갱신

방화벽 규칙 적용과 SSH 서버 실행이 진행된 이후 `/run/firewall.ready` 파일을 생성하여 준비 완료 상태를 표시한다.

### 17) 프로세스 상태 확인 및 컨테이너 종료

```sh
while kill -0 "$LOGGER_PID" && kill -0 "$SSH_PID"; do
    sleep 1
done
exit 1
```

- `kill -0`: 해당 프로세스가 실행 중인지 확인
- `&&`: 두 조건이 모두 참이어야 다음 작업 실행
- `sleep 1`: 1초 대기
- `exit 1`: 오류 상태로 스크립트 종료

로그 수집기와 SSH 서버가 모두 실행 중인 동안 반복적으로 상태를 확인한다.

둘 중 하나라도 종료되면 반복문을 빠져나와 `exit 1`을 실행하여 컨테이너도 종료한다.