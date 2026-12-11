# Firewall 코드 공부 - rules.sh

## 1. 스크립트 실행 환경 설정

```sh
#!/bin/sh
set -eu
```

- `#!/bin/sh`: 셸 스크립트를 `/bin/sh`로 실행하도록 지정
- `set -e`: 명령어 실행 중 오류가 발생하면 스크립트 종료
- `set -u`: 선언되지 않은 변수를 사용하면 스크립트 종료

---

## 2. 네트워크 인터페이스 확인

```sh
OUTSIDE=$(ip -o -4 addr show | awk '$4 == "172.28.10.2/24" {print $2}')
INSIDE=$(ip -o -4 addr show | awk '$4 == "172.28.20.2/24" {print $2}')
test -n "$OUTSIDE" && test -n "$INSIDE"
```

### 1) 외부 네트워크 인터페이스 확인

```sh
OUTSIDE=$(ip -o -4 addr show | awk '$4 == "172.28.10.2/24" {print $2}')
```

- `ip addr show`: 네트워크 인터페이스의 IP 주소 정보 확인
- `-o`: 각 정보를 한 줄로 출력
- `-4`: IPv4 주소만 표시
- `awk`: 조건에 맞는 정보를 추출
- `$4 == "172.28.10.2/24"`: 네 번째 필드가 지정된 IP 주소와 일치하는지 확인
- `{print $2}`: 조건에 맞는 행의 두 번째 필드인 인터페이스 이름 출력
- `OUTSIDE`: 외부 네트워크 인터페이스 이름 저장

### 2) 내부 네트워크 인터페이스 확인

```sh
INSIDE=$(ip -o -4 addr show | awk '$4 == "172.28.20.2/24" {print $2}')
```

- `172.28.20.2/24` 주소가 설정된 네트워크 인터페이스를 찾는다.
- 찾은 인터페이스 이름을 `INSIDE` 변수에 저장한다.

### 3) 인터페이스 확인

```sh
test -n "$OUTSIDE" && test -n "$INSIDE"
```

- `test -n`: 문자열이 비어 있지 않은지 확인
- `&&`: 앞의 명령어가 성공하면 뒤의 명령어 실행

외부 및 내부 네트워크 인터페이스가 모두 확인된 경우에만 다음 방화벽 설정을 진행한다. 하나라도 찾지 못하면 스크립트가 종료된다.

---

## 3. 기존 방화벽 규칙 초기화

```sh
iptables -F
iptables -t nat -F
iptables -X
```

### 1) 기본 테이블 규칙 삭제

```sh
iptables -F
```

- `iptables`: 방화벽 규칙 관리 명령어
- `-F` (`--flush`): 기본 테이블의 모든 체인에 설정된 규칙 삭제

### 2) NAT 테이블 규칙 삭제

```sh
iptables -t nat -F
```

- `-t nat`: NAT 테이블 지정
- `-F`: NAT 테이블의 모든 체인에 설정된 규칙 삭제

### 3) 사용자 정의 체인 삭제

```sh
iptables -X
```

- `-X` (`--delete-chain`): 사용자 정의 체인 삭제

기존에 설정된 방화벽 규칙과 사용자 정의 체인을 초기화하여 새로운 규칙을 적용할 수 있도록 한다.

단, `-F`는 체인에 등록된 규칙만 삭제하며 기본 정책(`INPUT`, `FORWARD`, `OUTPUT`)은 변경하지 않는다. 또한 `-X`는 참조 중인 체인이 없어야 삭제할 수 있다.

---

## 4. 로깅 및 트래픽 처리 체인 생성

```sh
iptables -N AUDIT_ALLOW
iptables -A AUDIT_ALLOW -j NFLOG --nflog-group 10 --nflog-prefix ALLOW --nflog-threshold 1
iptables -A AUDIT_ALLOW -j ACCEPT

iptables -N AUDIT_BLOCK
iptables -A AUDIT_BLOCK -j NFLOG --nflog-group 10 --nflog-prefix BLOCK --nflog-threshold 1
iptables -A AUDIT_BLOCK -j DROP
```

### 1) 허용 트래픽 처리 체인 생성

```sh
iptables -N AUDIT_ALLOW
```

- `-N` (`--new-chain`): 새로운 사용자 정의 체인 생성
- `AUDIT_ALLOW`: 허용할 트래픽을 처리하는 사용자 정의 체인

### 2) 허용 트래픽 로그 기록

```sh
iptables -A AUDIT_ALLOW -j NFLOG --nflog-group 10 --nflog-prefix ALLOW --nflog-threshold 1
```

- `-A`: 지정한 체인의 마지막에 규칙 추가
- `-j NFLOG`: 패킷 정보를 NFLOG로 전달
- `--nflog-group 10`: NFLOG 그룹 번호를 `10`으로 지정
- `--nflog-prefix ALLOW`: 로그에 `ALLOW` 접두사 추가
- `--nflog-threshold 1`: 패킷 1개마다 로그 전달

### 3) 허용 트래픽 통과

```sh
iptables -A AUDIT_ALLOW -j ACCEPT
```

- `-j ACCEPT`: 해당 패킷을 허용

허용 대상 패킷을 NFLOG로 기록한 뒤 실제 네트워크 통신을 허용한다.

### 4) 차단 트래픽 처리 체인 생성

```sh
iptables -N AUDIT_BLOCK
```

- `AUDIT_BLOCK`: 차단할 트래픽을 처리하는 사용자 정의 체인

### 5) 차단 트래픽 로그 기록

```sh
iptables -A AUDIT_BLOCK -j NFLOG --nflog-group 10 --nflog-prefix BLOCK --nflog-threshold 1
```

- `-j NFLOG`: 패킷 정보를 NFLOG로 전달
- `--nflog-group 10`: NFLOG 그룹 번호를 `10`으로 지정
- `--nflog-prefix BLOCK`: 로그에 `BLOCK` 접두사 추가
- `--nflog-threshold 1`: 패킷 1개마다 로그 전달

### 6) 차단 트래픽 폐기

```sh
iptables -A AUDIT_BLOCK -j DROP
```

- `-j DROP`: 해당 패킷을 차단하고 폐기

차단 대상 패킷을 NFLOG로 기록한 뒤 네트워크 통신을 차단한다.

**체인 처리 흐름**

```text
AUDIT_ALLOW
    |
    v
NFLOG (ALLOW 로그 기록)
    |
    v
ACCEPT (패킷 허용)


AUDIT_BLOCK
    |
    v
NFLOG (BLOCK 로그 기록)
    |
    v
DROP (패킷 차단)
```

---

## 5. INPUT 체인 규칙 설정

`INPUT` 체인은 방화벽 컨테이너 자체를 목적지로 하는 패킷을 처리한다.

```sh
iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate INVALID -j AUDIT_BLOCK
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
for cidr in $ADMIN_CIDRS; do
    iptables -A INPUT -i "$OUTSIDE" -s "$cidr" -p tcp --dport 22 -m conntrack --ctstate NEW -j AUDIT_ALLOW
done
iptables -A INPUT -j AUDIT_BLOCK
```

### 1) 로컬 통신 허용

```sh
iptables -A INPUT -i lo -j ACCEPT
```

- `-i`: 패킷이 들어오는 네트워크 인터페이스 지정
- `lo`: 루프백 인터페이스
- `-j ACCEPT`: 패킷 허용

컨테이너 내부에서 발생하는 로컬 통신을 허용한다.

### 2) 잘못된 연결 상태 차단

```sh
iptables -A INPUT -m conntrack --ctstate INVALID -j AUDIT_BLOCK
```

- `-m conntrack`: 연결 추적 모듈 사용
- `--ctstate INVALID`: 유효하지 않은 연결 상태의 패킷 지정
- `-j AUDIT_BLOCK`: 로그 기록 후 패킷 차단

연결 추적 기준으로 유효하지 않은 패킷을 차단한다.

### 3) 기존 연결 및 관련 연결 허용

```sh
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

- `ESTABLISHED`: 이미 연결이 성립된 상태
- `RELATED`: 기존 연결과 관련된 새로운 연결 상태
- `-j ACCEPT`: 패킷 허용

이미 성립된 연결의 후속 패킷과 기존 연결에 관련된 패킷을 허용한다.

### 4) 관리자 IP 대역의 SSH 접속 허용

```sh
for cidr in $ADMIN_CIDRS; do
    iptables -A INPUT -i "$OUTSIDE" -s "$cidr" -p tcp --dport 22 -m conntrack --ctstate NEW -j AUDIT_ALLOW
done
```

- `for cidr in $ADMIN_CIDRS`: `ADMIN_CIDRS`에 지정된 IP 대역을 하나씩 반복
- `-i "$OUTSIDE"`: 외부 네트워크 인터페이스로 들어오는 패킷 지정
- `-s "$cidr"`: 출발지 IP 대역 지정
- `-p tcp`: TCP 프로토콜 지정
- `--dport 22`: 목적지 포트를 `22`번으로 지정
- `--ctstate NEW`: 새롭게 시작되는 연결 지정
- `-j AUDIT_ALLOW`: 로그 기록 후 패킷 허용

`ADMIN_CIDRS`에 등록된 IP 대역에서 들어오는 SSH 접속만 허용한다.

### 5) 나머지 INPUT 패킷 차단

```sh
iptables -A INPUT -j AUDIT_BLOCK
```

앞선 규칙에 해당하지 않는 모든 INPUT 패킷은 로그를 기록한 뒤 차단한다.

---

## 6. FORWARD 체인 규칙 설정

`FORWARD` 체인은 방화벽 컨테이너를 통과하여 다른 네트워크로 전달되는 패킷을 처리한다.

```sh
iptables -A FORWARD -m conntrack --ctstate INVALID -j AUDIT_BLOCK
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A FORWARD -i "$OUTSIDE" -o "$INSIDE" -d 172.28.20.10 -p tcp --dport 80 -m conntrack --ctstate NEW -j AUDIT_ALLOW
iptables -A FORWARD -j AUDIT_BLOCK
```

### 1) 잘못된 연결 상태 차단

```sh
iptables -A FORWARD -m conntrack --ctstate INVALID -j AUDIT_BLOCK
```

연결 추적 기준으로 유효하지 않은 패킷을 로그 기록 후 차단한다.

### 2) 기존 연결 및 관련 연결 허용

```sh
iptables -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

이미 성립된 연결의 후속 패킷과 기존 연결에 관련된 패킷을 허용한다.

### 3) 외부에서 내부 웹 서버로 들어오는 HTTP 연결 허용

```sh
iptables -A FORWARD -i "$OUTSIDE" -o "$INSIDE" -d 172.28.20.10 -p tcp --dport 80 -m conntrack --ctstate NEW -j AUDIT_ALLOW
```

- `-i "$OUTSIDE"`: 외부 네트워크 인터페이스로 들어오는 패킷
- `-o "$INSIDE"`: 내부 네트워크 인터페이스로 나가는 패킷
- `-d 172.28.20.10`: 목적지 IP 주소 지정
- `-p tcp`: TCP 프로토콜 지정
- `--dport 80`: 목적지 포트를 `80`번으로 지정
- `--ctstate NEW`: 새롭게 시작되는 연결 지정
- `-j AUDIT_ALLOW`: 로그 기록 후 패킷 허용

외부에서 내부 네트워크의 웹 서버(`172.28.20.10`)로 전달되는 새로운 HTTP 연결만 허용한다.

### 4) 나머지 FORWARD 패킷 차단

```sh
iptables -A FORWARD -j AUDIT_BLOCK
```

앞선 규칙에 해당하지 않는 모든 FORWARD 패킷은 로그를 기록한 뒤 차단한다.

---

## 7. NAT 규칙 설정

NAT(Network Address Translation)는 패킷의 출발지 또는 목적지 IP 주소를 변환하는 기능이다.

### 1) DNAT 설정

```sh
iptables -t nat -A PREROUTING -i "$OUTSIDE" -d 172.28.10.2 -p tcp --dport 80 -j DNAT --to-destination 172.28.20.10:80
```

- `-t nat`: NAT 테이블 지정
- `-A PREROUTING`: PREROUTING 체인의 마지막에 규칙 추가
- `-i "$OUTSIDE"`: 외부 네트워크 인터페이스로 들어오는 패킷 지정
- `-d 172.28.10.2`: 목적지 IP 주소 지정
- `-p tcp`: TCP 프로토콜 지정
- `--dport 80`: 목적지 포트를 `80`번으로 지정
- `-j DNAT`: 목적지 IP 주소 및 포트 변환
- `--to-destination 172.28.20.10:80`: 변환할 목적지 IP 주소와 포트 지정

외부 인터페이스의 IP 주소(`172.28.10.2`)로 들어오는 HTTP 요청의 목적지를 내부 웹 서버(`172.28.20.10:80`)로 변경한다.

### 2) SNAT 설정

```sh
iptables -t nat -A POSTROUTING -o "$INSIDE" -d 172.28.20.10 -p tcp --dport 80 -j SNAT --to-source 172.28.20.2
```

- `-t nat`: NAT 테이블 지정
- `-A POSTROUTING`: POSTROUTING 체인의 마지막에 규칙 추가
- `-o "$INSIDE"`: 내부 네트워크 인터페이스로 나가는 패킷 지정
- `-d 172.28.20.10`: 목적지 IP 주소 지정
- `-p tcp`: TCP 프로토콜 지정
- `--dport 80`: 목적지 포트를 `80`번으로 지정
- `-j SNAT`: 출발지 IP 주소 변환
- `--to-source 172.28.20.2`: 변환할 출발지 IP 주소 지정

내부 웹 서버로 전달되는 패킷의 출발지 IP 주소를 방화벽의 내부 인터페이스 주소(`172.28.20.2`)로 변경한다.

이를 통해 내부 웹 서버는 외부 클라이언트의 실제 IP 주소 대신 방화벽의 내부 IP 주소를 출발지로 인식한다.

**전체 패킷 전달 흐름**

```text
외부 클라이언트
      |
      | HTTP 요청
      v
방화벽 외부 인터페이스
172.28.10.2:80
      |
      | DNAT
      | 목적지 주소 변경
      v
방화벽 FORWARD 체인
      |
      | 허용 규칙 확인
      v
      | SNAT
      | 출발지 주소 변경
      v
내부 웹 서버
172.28.20.10:80
```

---

## 8. 방화벽 규칙 저장

```sh
iptables-save > /var/log/firewall/active-rules.txt
sed -i '/^# /d' /var/log/firewall/active-rules.txt
```

### 1) 현재 방화벽 규칙 저장

```sh
iptables-save > /var/log/firewall/active-rules.txt
```

- `iptables-save`: 현재 설정된 iptables 규칙을 출력
- `>`: 명령어의 출력 결과를 파일에 저장하며 기존 파일이 있으면 덮어씀
- `/var/log/firewall/active-rules.txt`: 규칙을 저장할 파일 경로

현재 적용된 방화벽 규칙을 `/var/log/firewall/active-rules.txt` 파일에 저장한다.

### 2) 주석 행 삭제

```sh
sed -i '/^# /d' /var/log/firewall/active-rules.txt
```

- `sed`: 텍스트를 검색하고 수정하는 명령어
- `-i`: 파일 내용을 직접 수정
- `/^# /d`: `# `로 시작하는 행 삭제
  - `^`: 행의 시작
  - `# `: 주석 기호와 공백
  - `d`: 해당 행 삭제

저장된 방화벽 규칙 파일에서 `# `로 시작하는 주석 행을 삭제한다.

---

## 9. 전체 역할 정리

| 구분 | 주요 역할 |
|---|---|
| 네트워크 인터페이스 확인 | 외부 및 내부 인터페이스 식별 |
| 기존 규칙 초기화 | 기존 방화벽 및 NAT 규칙 삭제 |
| 사용자 정의 체인 생성 | 허용 및 차단 트래픽 로깅 |
| INPUT 규칙 | 방화벽 자체로 들어오는 SSH 접속 제어 |
| FORWARD 규칙 | 외부에서 내부 웹 서버로 전달되는 트래픽 제어 |
| DNAT | 외부 목적지 주소를 내부 웹 서버 주소로 변경 |
| SNAT | 내부 웹 서버로 전달되는 패킷의 출발지 주소 변경 |
| 규칙 저장 | 현재 방화벽 규칙을 파일로 저장 |

`rules.sh`는 외부에서 들어오는 SSH 접속을 관리자 IP 대역으로 제한하고, 외부 HTTP 요청은 내부 웹 서버로 전달하도록 방화벽 규칙과 NAT를 설정한다. 또한 허용 및 차단된 패킷을 NFLOG로 기록하여 트래픽을 추적할 수 있도록 한다.