# Firewall 코드 공부 - logger.py

## 1. 라이브러리 가져오기

```python
import logging
from logging.handlers import RotatingFileHandler
import socket
import struct
```

- `logging`: 로그 기록 및 관리
- `RotatingFileHandler`: 로그 파일 크기에 따라 파일을 분할하여 관리
- `socket`: Netlink 소켓 통신 및 IP 주소 변환
- `struct`: 바이너리 데이터를 정해진 형식에 따라 패킹 및 언패킹

---

## 2. 상수 및 설정값 정의

```python
LOG_PATH = "/var/log/firewall/firewall.log"
NFLOG_GROUP = 10  # rules.sh의 --nflog-group과 같아야 한다.
NETLINK_NETFILTER = 12
NFLOG_PACKET = 0x400
NFLOG_CONFIG = 0x401
NETLINK_ACK = 2
REQUEST_WITH_ACK = 5
ATTR_PAYLOAD = 9
ATTR_PREFIX = 10
CONFIG_COMMAND = 1
CONFIG_MODE = 2
COMMAND_BIND = 1
COPY_PACKET = 2
NETLINK_HEADER_SIZE = 16
NFLOG_HEADER_SIZE = 4
PROTOCOL_NAMES = {6: "TCP", 17: "UDP", 1: "ICMP"}
```

| 상수 | 설명 |
|---|---|
| `LOG_PATH` | 로그 파일 저장 경로 |
| `NFLOG_GROUP` | NFLOG 그룹 번호 |
| `NETLINK_NETFILTER` | Netfilter 통신에 사용하는 Netlink 프로토콜 번호 |
| `NFLOG_PACKET` | NFLOG 패킷 메시지 유형 |
| `NFLOG_CONFIG` | NFLOG 설정 메시지 유형 |
| `NETLINK_ACK` | Netlink 응답 확인 메시지 유형 |
| `REQUEST_WITH_ACK` | 요청 처리 결과에 대한 응답을 요청하는 플래그 |
| `ATTR_PAYLOAD` | 패킷 데이터 속성 번호 |
| `ATTR_PREFIX` | NFLOG 접두사 속성 번호 |
| `CONFIG_COMMAND` | NFLOG 명령 설정 속성 |
| `CONFIG_MODE` | NFLOG 패킷 전달 모드 설정 속성 |
| `COMMAND_BIND` | NFLOG 그룹에 바인딩하는 명령 |
| `COPY_PACKET` | 패킷 데이터를 복사하여 전달하는 모드 |
| `NETLINK_HEADER_SIZE` | Netlink 메시지 헤더 크기인 16바이트 |
| `NFLOG_HEADER_SIZE` | NFLOG 메시지 헤더 크기인 4바이트 |
| `PROTOCOL_NAMES` | IP 프로토콜 번호와 프로토콜 이름을 매핑한 딕셔너리 |

### NFLOG 그룹 번호

```python
NFLOG_GROUP = 10
```

`rules.sh`에서 설정한 `--nflog-group 10`과 동일한 그룹 번호를 사용한다.

이를 통해 `rules.sh`에서 NFLOG로 전달한 패킷 정보를 해당 프로그램에서 수신할 수 있도록 한다.

### 프로토콜 번호

```python
PROTOCOL_NAMES = {6: "TCP", 17: "UDP", 1: "ICMP"}
```

IP 헤더에 포함된 프로토콜 번호를 사람이 읽기 쉬운 이름으로 변환하기 위한 매핑이다.

- `6`: TCP
- `17`: UDP
- `1`: ICMP

---

## 3. 데이터 정렬 함수

```python
def align4(size):
    return (size + 3) & ~3
```

Netlink 메시지의 속성 데이터는 4바이트 단위로 정렬해야 한다.

- `size`: 현재 데이터 크기
- `size + 3`: 다음 4바이트 경계까지 올림하기 위한 값
- `& ~3`: 하위 2비트를 0으로 만들어 4의 배수로 정렬

**예시**

| 입력 크기 | 정렬 결과 |
|---:|---:|
| 4 | 4 |
| 5 | 8 |
| 7 | 8 |
| 8 | 8 |
| 9 | 12 |

데이터 크기를 4바이트 단위로 맞춰 Netlink 메시지를 올바르게 처리할 수 있도록 한다.

---

## 4. Netlink 속성 데이터 파싱

```python
def read_attributes(data):
    result = {}
    offset = 0
    while offset + 4 <= len(data):
        size, kind = struct.unpack_from("=HH", data, offset)
        if size < 4 or offset + size > len(data):
            break
        result[kind & 0x3FFF] = data[offset + 4:offset + size]
        offset += align4(size)
    return result
```

Netlink 메시지에 포함된 속성 데이터를 읽어 딕셔너리로 변환하는 함수이다.

### 1) 초기화

```python
result = {}
offset = 0
```

- `result`: 파싱한 속성 데이터를 저장할 딕셔너리
- `offset`: 현재 읽고 있는 데이터의 위치

### 2) 속성 데이터 반복 확인

```python
while offset + 4 <= len(data):
```

속성 헤더는 4바이트이므로 읽을 수 있는 데이터가 4바이트 이상 남아 있는 동안 반복한다.

### 3) 속성 헤더 읽기

```python
size, kind = struct.unpack_from("=HH", data, offset)
```

- `struct.unpack_from()`: 지정한 위치에서 바이너리 데이터를 읽어 파이썬 값으로 변환
- `=`: 네이티브 바이트 순서를 사용하지 않고 표준 크기와 정렬을 적용
- `H`: 부호 없는 2바이트 정수
- 첫 번째 `H`: 속성 전체 크기
- 두 번째 `H`: 속성 유형

속성의 크기와 유형을 추출한다.

### 4) 속성 데이터 유효성 검사

```python
if size < 4 or offset + size > len(data):
    break
```

- `size < 4`: 속성 헤더 크기보다 작은 경우
- `offset + size > len(data)`: 현재 속성의 크기가 남은 데이터 범위를 초과하는 경우

유효하지 않은 속성 데이터라면 반복을 종료한다.

### 5) 속성 데이터 저장

```python
result[kind & 0x3FFF] = data[offset + 4:offset + size]
```

- `kind & 0x3FFF`: 속성 유형에서 상위 플래그 비트를 제외한 유형 번호 추출
- `data[offset + 4:offset + size]`: 속성 헤더를 제외한 실제 데이터 추출

속성 유형을 딕셔너리의 키로 사용하고 실제 데이터를 값으로 저장한다.

### 6) 다음 속성으로 이동

```python
offset += align4(size)
```

현재 속성의 크기를 4바이트 단위로 정렬한 만큼 이동하여 다음 속성을 읽는다.

---

## 5. 패킷 정보 추출

```python
def decode(data):
    attributes = read_attributes(data)
    packet = attributes.get(ATTR_PAYLOAD, b"")
    if len(packet) < 20 or packet[0] >> 4 != 4:
        return None
    ip_header_size = (packet[0] & 15) * 4
    if ip_header_size < 20 or len(packet) < ip_header_size:
        return None
    protocol = packet[9]
    fragment_offset = struct.unpack_from("!H", packet, 6)[0] & 0x1FFF
    destination_port = None
    if protocol in (6, 17) and fragment_offset == 0 and len(packet) >= ip_header_size + 4:
        destination_port = struct.unpack_from("!H", packet, ip_header_size + 2)[0]
    return {
        "timestamp": datetime.datetime.now(datetime.timezone.utc).isoformat(),
        "action": attributes.get(ATTR_PREFIX, b"UNKNOWN").rstrip(b"\0").decode("ascii", "replace"),
        "src_ip": socket.inet_ntoa(packet[12:16]),
        "dst_ip": socket.inet_ntoa(packet[16:20]),
        "dst_port": destination_port,
        "protocol": PROTOCOL_NAMES.get(protocol, str(protocol)),
    }
```

NFLOG에서 전달받은 패킷 데이터에서 IP 주소, 포트, 프로토콜, 처리 결과 및 시간을 추출한다.

### 1) Netlink 속성 데이터 추출

```python
attributes = read_attributes(data)
packet = attributes.get(ATTR_PAYLOAD, b"")
```

- `read_attributes(data)`: Netlink 속성 데이터를 딕셔너리로 변환
- `ATTR_PAYLOAD`: 실제 패킷 데이터가 저장된 속성 번호
- `.get(ATTR_PAYLOAD, b"")`: 해당 속성이 존재하면 데이터를 가져오고, 없으면 빈 바이트 문자열 반환

### 2) IPv4 패킷 확인

```python
if len(packet) < 20 or packet[0] >> 4 != 4:
    return None
```

- `len(packet) < 20`: IPv4 기본 헤더 크기인 20바이트보다 작은 경우
- `packet[0] >> 4`: 첫 번째 바이트의 상위 4비트에서 IP 버전 추출
- `!= 4`: IPv4가 아닌 경우

IPv4 패킷이 아니거나 헤더를 읽기에 데이터가 부족하면 `None`을 반환한다.

### 3) IP 헤더 크기 계산

```python
ip_header_size = (packet[0] & 15) * 4
if ip_header_size < 20 or len(packet) < ip_header_size:
    return None
```

- `packet[0] & 15`: 첫 번째 바이트의 하위 4비트에서 IHL(Internet Header Length) 추출
- `* 4`: IHL은 4바이트 단위이므로 실제 바이트 크기로 변환
- `ip_header_size < 20`: IPv4 헤더의 최소 크기보다 작은 경우
- `len(packet) < ip_header_size`: 실제 패킷 데이터가 헤더 크기보다 작은 경우

IPv4 헤더의 실제 크기를 계산하고 유효성을 확인한다.

### 4) 프로토콜 번호 추출

```python
protocol = packet[9]
```

IPv4 헤더의 10번째 바이트에 저장된 프로토콜 번호를 추출한다.

해당 번호를 이용해 TCP, UDP, ICMP 등의 프로토콜을 구분한다.

### 5) IP 단편화 확인

```python
fragment_offset = struct.unpack_from("!H", packet, 6)[0] & 0x1FFF
```

- `!H`: 네트워크 바이트 순서(Big Endian)의 2바이트 부호 없는 정수
- `packet[6]`: IPv4 헤더의 플래그 및 단편화 오프셋 필드 시작 위치
- `& 0x1FFF`: 단편화 오프셋에 해당하는 하위 13비트 추출

단편화 오프셋이 `0`이면 첫 번째 조각이거나 단편화되지 않은 패킷이다.

### 6) 목적지 포트 추출

```python
destination_port = None
if protocol in (6, 17) and fragment_offset == 0 and len(packet) >= ip_header_size + 4:
    destination_port = struct.unpack_from("!H", packet, ip_header_size + 2)[0]
```

- `protocol in (6, 17)`: TCP 또는 UDP 패킷인지 확인
- `fragment_offset == 0`: 첫 번째 조각이거나 단편화되지 않은 패킷인지 확인
- `len(packet) >= ip_header_size + 4`: 목적지 포트까지 읽을 수 있는 데이터가 있는지 확인
- `ip_header_size + 2`: IP 헤더 이후 2바이트 크기의 출발지 포트를 건너뛴 위치
- `!H`: 네트워크 바이트 순서의 2바이트 정수로 변환

TCP 또는 UDP 패킷의 목적지 포트를 추출한다.

그 외의 프로토콜이거나 포트를 추출할 수 없는 경우에는 `None`을 유지한다.

### 7) 로그 데이터 구성

```python
return {
    "timestamp": datetime.datetime.now(datetime.timezone.utc).isoformat(),
    "action": attributes.get(ATTR_PREFIX, b"UNKNOWN").rstrip(b"\0").decode("ascii", "replace"),
    "src_ip": socket.inet_ntoa(packet[12:16]),
    "dst_ip": socket.inet_ntoa(packet[16:20]),
    "dst_port": destination_port,
    "protocol": PROTOCOL_NAMES.get(protocol, str(protocol)),
}
```

| 필드 | 설명 |
|---|---|
| `timestamp` | 패킷을 처리한 시각(UTC 기준) |
| `action` | `ALLOW` 또는 `BLOCK` 접두사 |
| `src_ip` | 출발지 IP 주소 |
| `dst_ip` | 목적지 IP 주소 |
| `dst_port` | 목적지 포트 번호 |
| `protocol` | 프로토콜 이름 |

**주요 처리 내용**

- `datetime.datetime.now(datetime.timezone.utc).isoformat()`: 현재 UTC 시간을 ISO 8601 형식으로 변환
- `attributes.get(ATTR_PREFIX, b"UNKNOWN")`: NFLOG 접두사 추출
- `.rstrip(b"\0")`: 데이터 끝에 포함된 널 바이트 제거
- `.decode("ascii", "replace")`: 바이트 데이터를 문자열로 변환
- `socket.inet_ntoa(packet[12:16])`: IPv4 출발지 주소를 문자열로 변환
- `socket.inet_ntoa(packet[16:20])`: IPv4 목적지 주소를 문자열로 변환
- `PROTOCOL_NAMES.get(protocol, str(protocol))`: 프로토콜 번호를 이름으로 변환하고, 매핑에 없으면 번호를 문자열로 반환

---

## 6. Netlink 설정 메시지 전송

```python
def send_config(sock, sequence, kind, payload):
    attribute = struct.pack("=HH", 4 + len(payload), kind) + payload
    attribute += b"\0" * (align4(len(attribute)) - len(attribute))
    body = struct.pack("!BBH", socket.AF_INET, 0, NFLOG_GROUP) + attribute
    header = struct.pack("=IHHII", NETLINK_HEADER_SIZE + len(body),
                         NFLOG_CONFIG, REQUEST_WITH_ACK, sequence, 0)
    sock.sendto(header + body, (0, 0))
    reply = sock.recv(65536)
    if len(reply) < 20 or struct.unpack_from("=H", reply, 4)[0] != NETLINK_ACK:
        raise RuntimeError("Unexpected netlink configuration reply")
    error = struct.unpack_from("=i", reply, 16)[0]
    if error:
        raise OSError(-error, os.strerror(-error))
```

NFLOG를 사용하기 위한 설정 메시지를 커널에 전송하고 응답을 확인하는 함수이다.

### 1) 속성 데이터 생성

```python
attribute = struct.pack("=HH", 4 + len(payload), kind) + payload
```

- `struct.pack("=HH", ...)`: 속성 크기와 유형을 2바이트 정수로 패킹
- `4 + len(payload)`: 속성 헤더 4바이트와 실제 데이터 크기를 합산
- `kind`: 설정할 속성 유형
- `payload`: 속성에 포함할 실제 데이터

### 2) 4바이트 정렬

```python
attribute += b"\0" * (align4(len(attribute)) - len(attribute))
```

속성 데이터의 크기를 4바이트 단위로 맞추기 위해 필요한 만큼 널 바이트(`\0`)를 추가한다.

### 3) NFLOG 메시지 본문 생성

```python
body = struct.pack("!BBH", socket.AF_INET, 0, NFLOG_GROUP) + attribute
```

- `!`: 네트워크 바이트 순서(Big Endian)
- `B`: 1바이트 부호 없는 정수
- `H`: 2바이트 부호 없는 정수
- `socket.AF_INET`: IPv4 주소 체계 지정
- `0`: 패밀리 버전 필드
- `NFLOG_GROUP`: NFLOG 그룹 번호

NFLOG 설정에 필요한 기본 정보와 속성 데이터를 결합한다.

### 4) Netlink 헤더 생성

```python
header = struct.pack("=IHHII", NETLINK_HEADER_SIZE + len(body),
                     NFLOG_CONFIG, REQUEST_WITH_ACK, sequence, 0)
```

- `I`: 4바이트 부호 없는 정수
- `H`: 2바이트 부호 없는 정수
- 첫 번째 `I`: 전체 메시지 크기
- 첫 번째 `H`: 메시지 유형
- 두 번째 `H`: 요청 플래그
- 두 번째 `I`: 요청 순서 번호
- 마지막 `I`: 포트 ID

Netlink 통신에 필요한 메시지 헤더를 생성한다.

### 5) 설정 메시지 전송

```python
sock.sendto(header + body, (0, 0))
reply = sock.recv(65536)
```

- `sock.sendto()`: Netlink 소켓을 통해 커널에 설정 메시지 전송
- `(0, 0)`: 커널을 대상으로 메시지 전송
- `sock.recv(65536)`: 커널에서 전달하는 응답 수신

### 6) 응답 확인

```python
if len(reply) < 20 or struct.unpack_from("=H", reply, 4)[0] != NETLINK_ACK:
    raise RuntimeError("Unexpected netlink configuration reply")
```

응답 메시지의 크기와 유형을 확인한다.

예상한 Netlink ACK 응답이 아니면 예외를 발생시킨다.

```python
error = struct.unpack_from("=i", reply, 16)[0]
if error:
    raise OSError(-error, os.strerror(-error))
```

- `=i`: 표준 크기의 4바이트 부호 있는 정수로 변환
- `reply[16]`: Netlink ACK 메시지의 오류 코드 위치
- `error`: 커널에서 전달한 오류 코드
- `os.strerror(-error)`: 오류 코드를 사람이 읽을 수 있는 오류 메시지로 변환

오류 코드가 존재하면 해당 오류를 예외로 발생시킨다.

---

## 7. 로그 파일 설정

```python
def open_log():
    log = logging.getLogger("firewall")
    log.setLevel(logging.INFO)
    handler = RotatingFileHandler(LOG_PATH, maxBytes=10 * 1024 * 1024, backupCount=5)
    handler.setFormatter(logging.Formatter("%(message)s"))
    log.addHandler(handler)
    return log
```

패킷 정보를 기록할 로거를 생성하고 로그 파일을 관리하는 함수이다.

### 1) 로거 생성

```python
log = logging.getLogger("firewall")
log.setLevel(logging.INFO)
```

- `logging.getLogger("firewall")`: `firewall`이라는 이름의 로거 생성 또는 가져오기
- `setLevel(logging.INFO)`: INFO 이상의 로그 기록

### 2) 로그 파일 크기 및 백업 설정

```python
handler = RotatingFileHandler(LOG_PATH, maxBytes=10 * 1024 * 1024, backupCount=5)
```

- `RotatingFileHandler`: 로그 파일 크기에 따라 기존 파일을 백업하고 새 파일 생성
- `LOG_PATH`: 로그 파일 저장 경로
- `maxBytes=10 * 1024 * 1024`: 로그 파일 최대 크기를 10MB로 설정
- `backupCount=5`: 백업 로그 파일을 최대 5개까지 유지

로그 파일이 10MB에 도달하면 기존 로그 파일을 백업하고 새로운 로그 파일을 생성한다.

### 3) 로그 출력 형식 설정

```python
handler.setFormatter(logging.Formatter("%(message)s"))
```

- `setFormatter()`: 로그 출력 형식 지정
- `%(message)s`: 로그 메시지 내용만 출력

### 4) 로거에 핸들러 추가

```python
log.addHandler(handler)
return log
```

설정한 파일 핸들러를 로거에 연결하고 로거 객체를 반환한다.

---

## 8. NFLOG 소켓 생성 및 설정

```python
def open_nflog():
    sock = socket.socket(socket.AF_NETLINK, socket.SOCK_RAW, NETLINK_NETFILTER)
    sock.setsockopt(socket.SOL_SOCKET, socket.SO_RCVBUF, 4 * 1024 * 1024)
    sock.bind((0, 0))
    send_config(sock, 1, CONFIG_COMMAND, bytes([COMMAND_BIND]))
    send_config(sock, 2, CONFIG_MODE, struct.pack("!IBB", 128, COPY_PACKET, 0))
    return sock
```

커널에서 전달하는 NFLOG 패킷 정보를 수신하기 위한 Netlink 소켓을 생성하고 설정하는 함수이다.

### 1) Netlink 소켓 생성

```python
sock = socket.socket(socket.AF_NETLINK, socket.SOCK_RAW, NETLINK_NETFILTER)
```

- `socket.AF_NETLINK`: Netlink 통신을 위한 주소 체계 지정
- `socket.SOCK_RAW`: 원시 소켓 생성
- `NETLINK_NETFILTER`: Netfilter 관련 통신을 위한 프로토콜 지정

커널의 Netfilter 기능과 통신할 수 있는 소켓을 생성한다.

### 2) 수신 버퍼 크기 설정

```python
sock.setsockopt(socket.SOL_SOCKET, socket.SO_RCVBUF, 4 * 1024 * 1024)
```

- `setsockopt()`: 소켓 옵션 설정
- `SOL_SOCKET`: 소켓 자체에 대한 옵션 지정
- `SO_RCVBUF`: 수신 버퍼 크기 설정
- `4 * 1024 * 1024`: 수신 버퍼 크기를 4MB로 설정

패킷 로그가 전달될 때 수신 버퍼가 부족해지는 상황을 줄이기 위해 버퍼 크기를 늘린다.

### 3) 소켓 바인딩

```python
sock.bind((0, 0))
```

Netlink 소켓을 로컬 주소에 바인딩한다.

- 첫 번째 `0`: 커널이 포트 ID를 자동으로 할당하도록 설정
- 두 번째 `0`: 특정 멀티캐스트 그룹에 바인딩하지 않음

### 4) NFLOG 그룹 바인딩

```python
send_config(sock, 1, CONFIG_COMMAND, bytes([COMMAND_BIND]))
```

- `CONFIG_COMMAND`: NFLOG 명령 설정
- `bytes([COMMAND_BIND])`: 그룹 바인딩 명령을 바이트 데이터로 변환
- `sequence=1`: 요청 순서 번호

NFLOG 그룹에 소켓을 바인딩하여 해당 그룹의 패킷 로그를 수신할 수 있도록 설정한다.

### 5) 패킷 복사 모드 설정

```python
send_config(sock, 2, CONFIG_MODE, struct.pack("!IBB", 128, COPY_PACKET, 0))
```

- `CONFIG_MODE`: NFLOG 전달 모드 설정
- `!`: 네트워크 바이트 순서
- `I`: 4바이트 부호 없는 정수
- `B`: 1바이트 부호 없는 정수
- `128`: 패킷 복사 크기
- `COPY_PACKET`: 패킷 복사 모드
- `0`: 추가 설정값
- `sequence=2`: 요청 순서 번호

커널에서 패킷 데이터를 최대 128바이트까지 복사하여 전달하도록 설정한다.

### 6) 소켓 반환

```python
return sock
```

설정이 완료된 Netlink 소켓을 반환한다.

---

## 9. Netlink 메시지에서 패킷 이벤트 읽기

```python
def read_events(data):
    offset = 0
    packet_start = NETLINK_HEADER_SIZE + NFLOG_HEADER_SIZE
    while offset + NETLINK_HEADER_SIZE <= len(data):
        size, kind = struct.unpack_from("=IH", data, offset)
        if size < NETLINK_HEADER_SIZE or offset + size > len(data):
            raise RuntimeError("Truncated netlink message")
        if kind == NFLOG_PACKET and size >= packet_start:
            event = decode(data[offset + packet_start:offset + size])
            if event:
                yield event
        offset += align4(size)
```

Netlink로 수신한 데이터에서 NFLOG 패킷 메시지를 찾아 패킷 정보를 추출하는 함수이다.

### 1) 초기 위치 설정

```python
offset = 0
packet_start = NETLINK_HEADER_SIZE + NFLOG_HEADER_SIZE
```

- `offset`: 현재 읽고 있는 메시지 위치
- `NETLINK_HEADER_SIZE`: Netlink 헤더 크기인 16바이트
- `NFLOG_HEADER_SIZE`: NFLOG 헤더 크기인 4바이트
- `packet_start`: 두 헤더를 제외한 실제 속성 데이터 시작 위치

### 2) Netlink 메시지 반복 확인

```python
while offset + NETLINK_HEADER_SIZE <= len(data):
```

Netlink 헤더를 읽을 수 있는 데이터가 남아 있는 동안 반복한다.

### 3) 메시지 헤더 읽기

```python
size, kind = struct.unpack_from("=IH", data, offset)
```

- `I`: 전체 메시지 크기
- `H`: 메시지 유형
- `size`: 메시지 전체 크기
- `kind`: 메시지 유형

### 4) 메시지 유효성 검사

```python
if size < NETLINK_HEADER_SIZE or offset + size > len(data):
    raise RuntimeError("Truncated netlink message")
```

메시지 크기가 헤더보다 작거나 실제 데이터 범위를 초과하면 예외를 발생시킨다.

### 5) NFLOG 패킷 메시지 확인

```python
if kind == NFLOG_PACKET and size >= packet_start:
```

- `kind == NFLOG_PACKET`: NFLOG 패킷 메시지인지 확인
- `size >= packet_start`: Netlink 헤더와 NFLOG 헤더를 포함할 수 있는 최소 크기인지 확인

### 6) 패킷 데이터 추출

```python
event = decode(data[offset + packet_start:offset + size])
```

Netlink 헤더와 NFLOG 헤더를 제외한 속성 데이터를 `decode()` 함수에 전달한다.

### 7) 이벤트 반환

```python
if event:
    yield event
```

패킷 정보 추출에 성공하면 `yield`를 사용하여 이벤트를 하나씩 반환한다.

`yield`를 사용하므로 모든 이벤트를 한 번에 생성하지 않고 순차적으로 전달할 수 있다.

### 8) 다음 메시지로 이동

```python
offset += align4(size)
```

현재 메시지 크기를 4바이트 단위로 정렬한 만큼 이동하여 다음 메시지를 읽는다.

---

## 10. 메인 실행 함수

```python
def main():
    log = open_log()
    with open_nflog() as sock:
        with open("/run/nflog.ready", "w"):
            pass
        while True:
            for event in read_events(sock.recv(262144)):
                log.info(json.dumps(event, separators=(",", ":")))
```

로그 파일과 NFLOG 소켓을 준비하고, 수신한 패킷 정보를 로그 파일에 지속적으로 기록한다.

### 1) 로거 생성

```python
log = open_log()
```

앞서 정의한 `open_log()`를 호출하여 로그 기록을 위한 로거를 생성한다.

### 2) NFLOG 소켓 생성

```python
with open_nflog() as sock:
```

`open_nflog()`를 호출하여 NFLOG 소켓을 생성한다.

`with`를 사용하므로 블록을 벗어날 때 소켓이 자동으로 닫힌다.

### 3) 로그 수집 준비 완료 표시

```python
with open("/run/nflog.ready", "w"):
    pass
```

- `/run/nflog.ready`: 로그 수집 준비 완료를 알리는 파일
- `"w"`: 쓰기 모드로 파일 열기
- `pass`: 별도의 작업 없이 빈 파일 생성

해당 파일을 생성하면 `entrypoint.sh`에서 로그 수집기가 준비되었음을 확인할 수 있다.

### 4) 패킷 로그 수집

```python
while True:
    for event in read_events(sock.recv(262144)):
        log.info(json.dumps(event, separators=(",", ":")))
```

- `while True`: 프로그램이 종료될 때까지 반복
- `sock.recv(262144)`: 최대 262,144바이트의 Netlink 데이터 수신
- `read_events()`: 수신한 데이터에서 NFLOG 패킷 이벤트 추출
- `json.dumps()`: 이벤트 데이터를 JSON 문자열로 변환
- `separators=(",", ":")`: JSON의 쉼표와 콜론 뒤에 공백을 넣지 않도록 설정
- `log.info()`: 변환된 JSON 데이터를 로그 파일에 기록

수신한 패킷 정보를 JSON 형식으로 변환하여 `firewall.log`에 지속적으로 저장한다.

---

## 11. 프로그램 실행 진입점

```python
if __name__ == "__main__":
    main()
```

- `__name__`: 현재 모듈의 실행 이름을 나타내는 변수
- `__main__`: 해당 Python 파일을 직접 실행했을 때 지정되는 이름
- `main()`: 메인 함수 실행

`logger.py`를 직접 실행한 경우에만 `main()`을 호출한다.

---

## 12. 전체 동작 흐름

```text
logger.py 실행
      |
      v
로그 파일 설정
      |
      v
Netlink 소켓 생성
      |
      v
NFLOG 그룹 바인딩 및 설정
      |
      v
nflog.ready 파일 생성
      |
      v
Netlink 패킷 데이터 수신
      |
      v
Netlink 메시지 파싱
      |
      v
NFLOG 패킷 메시지 확인
      |
      v
패킷 속성 데이터 추출
      |
      v
IPv4 패킷 정보 분석
      |
      v
JSON 데이터 생성
      |
      v
firewall.log에 기록
      |
      v
반복
```

## 13. 전체 역할 정리

| 구분 | 주요 역할 |
|---|---|
| 상수 및 설정값 | 로그 경로, NFLOG 그룹 및 메시지 유형 정의 |
| `align4()` | 데이터 크기를 4바이트 단위로 정렬 |
| `read_attributes()` | Netlink 속성 데이터 파싱 |
| `decode()` | IP 주소, 포트, 프로토콜 및 처리 결과 추출 |
| `send_config()` | NFLOG 설정 메시지를 커널에 전송 |
| `open_log()` | 로그 파일 및 로거 설정 |
| `open_nflog()` | Netlink 소켓 생성 및 NFLOG 설정 |
| `read_events()` | Netlink 메시지에서 패킷 이벤트 추출 |
| `main()` | 패킷 로그 수신 및 파일 기록 |

`logger.py`는 `rules.sh`에서 허용하거나 차단한 패킷 정보를 NFLOG를 통해 수신하고, 주요 네트워크 정보를 추출하여 JSON 형식으로 로그 파일에 저장하는 역할을 수행한다.