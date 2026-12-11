# Firewall 코드 공부 - validate.py

## 1. 라이브러리 가져오기

```python
import ipaddress
```

- `ipaddress`: IP 주소와 네트워크 대역을 검증하고 처리하는 라이브러리

## 2. 관리자 사용자 이름 검증

```python
username = os.environ.get("ADMIN_USER", "")
if not re.fullmatch(r"[a-z][a-z0-9_-]{0,30}", username):
    raise SystemExit("ADMIN_USER must be a normal lowercase Linux username")
```

- `os.environ.get()`: 지정한 환경변수의 값을 가져옴
- `"ADMIN_USER"`: 조회할 환경변수 이름
- `""`: 환경변수가 존재하지 않을 경우 반환할 기본값
- `re.fullmatch()`: 문자열 전체가 정규표현식과 일치하는지 검사
- `r""`: 문자열 내부의 백슬래시를 별도로 해석하지 않는 Raw String
- `raise SystemExit()`: 지정한 메시지를 출력하고 프로그램 종료

정규표현식 `r"[a-z][a-z0-9_-]{0,30}"`의 의미는 다음과 같다.

| 패턴 | 의미 |
|---|---|
| `[a-z]` | 첫 번째 문자는 소문자 영문자 |
| `[a-z0-9_-]` | 소문자 영문자, 숫자, 밑줄(`_`), 하이픈(`-`) 허용 |
| `{0,30}` | 앞의 문자 집합에 해당하는 문자가 0~30개까지 올 수 있음 |

즉, 관리자 사용자 이름은 소문자 영문자로 시작해야 하며, 전체 길이는 1~31자여야 한다.

조건을 만족하지 않으면 오류 메시지를 출력하고 프로그램을 종료한다.

## 3. 관리자 비밀번호 검증

```python
password = os.environ.get("ADMIN_PASSWORD", "")
if len(password) < 12 or password == "CHANGE_ME" or any(c in password for c in "\r\n:"):
    raise SystemExit("Set ADMIN_PASSWORD to 12+ characters without newline or colon")
```

- `os.environ.get()`: 관리자 비밀번호 환경변수 조회
- `len()`: 문자열 길이 반환
- `or`: 여러 조건 중 하나라도 참이면 전체 조건을 참으로 처리
- `any()`: 반복 가능한 객체의 요소 중 하나라도 참이면 `True` 반환

비밀번호 검증 조건은 다음과 같다.

| 조건 | 의미 |
|---|---|
| `len(password) < 12` | 비밀번호 길이가 12자 미만이면 거부 |
| `password == "CHANGE_ME"` | 기본 예시 비밀번호 사용 금지 |
| `any(c in password for c in "\r\n:")` | 줄바꿈 문자 또는 콜론(`:`) 포함 여부 검사 |

`any(c in password for c in "\r\n:")`는 `\r`, `\n`, `:` 중 하나라도 비밀번호에 포함되어 있는지 확인한다.

비밀번호가 조건을 만족하지 않으면 오류 메시지를 출력하고 프로그램을 종료한다.

## 4. 관리자 접근 허용 IP 대역 검증

```python
admin_networks = os.environ.get("ADMIN_CIDRS", "").split()
if not admin_networks:
    raise SystemExit("ADMIN_CIDRS requires one or more space-separated IPv4 CIDRs")
```

- `os.environ.get()`: 관리자 접근 허용 IP 대역 환경변수 조회
- `split()`: 문자열을 공백 기준으로 분리하여 리스트로 반환
- `if not`: 리스트가 비어 있는지 확인

`ADMIN_CIDRS`에는 관리자 접속을 허용할 IP 대역을 CIDR 형식으로 입력한다.

예를 들어 다음과 같이 설정할 수 있다.

```text
ADMIN_CIDRS="192.168.1.0/24 10.0.0.0/16"
```

공백을 기준으로 여러 IP 대역을 분리하여 `admin_networks` 리스트에 저장한다.

환경변수가 비어 있거나 IP 대역이 하나도 입력되지 않으면 프로그램을 종료한다.

## 5. IP 대역별 유효성 검사

```python
for address in admin_networks:
    network = ipaddress.ip_network(address, strict=True)
    if network.version != 4 or network.prefixlen == 0:
        raise SystemExit("Use specific IPv4 CIDRs; 0.0.0.0/0 is prohibited")
```

- `for`: 리스트의 요소를 하나씩 반복
- `ipaddress.ip_network()`: 문자열을 IP 네트워크 객체로 변환하고 유효성 검사
- `strict=True`: 네트워크 주소에 호스트 비트가 설정되어 있으면 오류 발생
- `network.version`: IP 주소 버전 확인 (IPv4는 4, IPv6는 6)
- `network.prefixlen`: CIDR 프리픽스 길이 확인
- `!=`: 같지 않음을 의미

IP 대역 검증 조건은 다음과 같다.

| 조건 | 의미 |
|---|---|
| `network.version != 4` | IPv4가 아닌 IP 대역 거부 |
| `network.prefixlen == 0` | 모든 IPv4 주소를 포함하는 `/0` 대역 거부 |

예를 들어 다음과 같이 처리된다.

| 입력값 | 결과 |
|---|---|
| `192.168.1.0/24` | 허용 |
| `10.0.0.0/16` | 허용 |
| `192.168.1.10/24` | 거부 (네트워크 주소가 아님) |
| `2001:db8::/32` | 거부 (IPv6) |
| `0.0.0.0/0` | 거부 (전체 IPv4 대역) |

`strict=True`를 사용하면 `192.168.1.10/24`처럼 호스트 비트가 설정된 주소는 네트워크 주소인 `192.168.1.0/24`로 자동 변환하지 않고 오류를 발생시킨다.

또한 모든 IP 주소를 포함하는 `0.0.0.0/0`은 관리자 접근 허용 범위로 지정할 수 없도록 제한한다.

## 6. 전체 역할 정리

`validate.py`는 방화벽 컨테이너 실행 전에 환경변수의 유효성을 검사하는 스크립트다.

| 검증 항목 | 환경변수 | 검증 내용 |
|---|---|---|
| 관리자 사용자 이름 | `ADMIN_USER` | 소문자 영문자로 시작하는 1~31자 형식 |
| 관리자 비밀번호 | `ADMIN_PASSWORD` | 12자 이상, 기본 비밀번호 및 특정 문자 제한 |
| 관리자 접근 허용 IP | `ADMIN_CIDRS` | 하나 이상의 유효한 IPv4 CIDR 대역 |

모든 검증을 통과하면 스크립트가 정상적으로 종료되고, `entrypoint.sh`에서 이어서 관리자 계정 생성 및 방화벽 초기화 작업을 진행한다.