# Firewall 코드 공부 - check.ps1

## 1. 기본 설정

```powershell
$ErrorActionPreference = 'Stop'
Push-Location (Split-Path $PSScriptRoot -Parent)
```

### 1) 오류 처리 설정

```powershell
$ErrorActionPreference = 'Stop'
```

- `$ErrorActionPreference`: PowerShell에서 오류가 발생했을 때 처리하는 기본 동작을 지정하는 변수
- `'Stop'`: PowerShell의 비종료 오류를 종료 오류로 처리하여 스크립트 실행을 중단하도록 설정

단, Docker와 같은 외부 프로그램의 종료 코드는 자동으로 예외 처리되지 않으므로 `$LASTEXITCODE`를 별도로 확인해야 함.

### 2) 작업 디렉터리 변경

```powershell
Push-Location (Split-Path $PSScriptRoot -Parent)
```

- `$PSScriptRoot`: 현재 실행 중인 PowerShell 스크립트가 위치한 디렉터리
- `Split-Path`: 경로의 일부를 추출하는 명령어
- `-Parent`: 현재 경로의 상위 디렉터리를 반환
- `Push-Location`: 현재 디렉터리를 저장한 후 지정한 디렉터리로 이동

스크립트가 어느 위치에서 실행되더라도 프로젝트 루트 디렉터리를 기준으로 명령어를 실행할 수 있도록 설정함.

---

## 2. 테스트 시작 시각 기록

```powershell
try {
    $startedAt = [DateTimeOffset]::UtcNow.ToString('o')
```

### 1) 테스트 시작 시각 저장

- `[DateTimeOffset]::UtcNow`: 현재 UTC 시각을 가져옴
- `ToString('o')`: 날짜와 시간을 ISO 8601 형식으로 변환
- `$startedAt`: 테스트 시작 시각을 저장하는 변수

이후 생성된 방화벽 로그 중 테스트 시작 시각 이후에 기록된 로그를 구분하는 데 사용함.

---

## 3. 방화벽 허용·차단 테스트

### 1) 허용 클라이언트 테스트

```powershell
docker compose --profile test run --rm test-allowed
if ($LASTEXITCODE -ne 0) { throw 'Allowed client checks failed' }
```

- `docker compose`: Docker Compose 명령어 실행
- `--profile test`: `test` 프로필에 포함된 서비스를 활성화
- `run`: 지정한 서비스를 일회성 컨테이너로 실행
- `--rm`: 컨테이너 종료 후 자동 삭제
- `test-allowed`: 허용 클라이언트 테스트 서비스

허용된 클라이언트가 방화벽을 통과하여 내부 웹 서버에 접근할 수 있는지 확인함.

### 2) 실행 결과 확인

```powershell
if ($LASTEXITCODE -ne 0) { throw 'Allowed client checks failed' }
```

- `$LASTEXITCODE`: 가장 최근에 실행한 외부 프로그램의 종료 코드
- `-ne 0`: 종료 코드가 0이 아닌 경우를 의미
- `throw`: 지정한 오류 메시지를 발생시키고 실행을 중단

일반적으로 종료 코드가 `0`이면 성공, `0`이 아니면 실패를 의미함.

### 3) 차단 클라이언트 테스트

```powershell
docker compose --profile test run --rm test-blocked
if ($LASTEXITCODE -ne 0) { throw 'Blocked client checks failed' }
```

- `test-blocked`: 차단 클라이언트 테스트 서비스

차단된 클라이언트가 내부 웹 서버에 접근할 수 없는지 확인함.

테스트가 실패하면 `throw`를 통해 이후 테스트를 진행하지 않음.

---

## 4. 로그 디코더 테스트

### 1) 프로젝트 경로 저장

```powershell
$root = (Get-Location).Path
```

- `Get-Location`: 현재 작업 디렉터리 정보를 반환
- `.Path`: 디렉터리의 전체 경로를 가져옴
- `$root`: 프로젝트 루트 경로를 저장하는 변수

이후 Docker 컨테이너에 프로젝트 디렉터리를 마운트할 때 사용함.

### 2) 로그 디코더 단위 테스트 실행

```powershell
docker run --rm --network none --mount "type=bind,source=$root,target=/work,readonly" --workdir /work --entrypoint python3 nw26-firewall:local -m unittest discover -s tests -p test_logger.py
if ($LASTEXITCODE -ne 0) { throw 'Log decoder checks failed' }
```

`docker run`을 사용하여 방화벽 이미지에서 로그 디코더의 단위 테스트를 실행함.

- `--rm`: 컨테이너 종료 후 자동 삭제
- `--network none`: 컨테이너의 네트워크 연결 비활성화
- `--mount`: 호스트 디렉터리를 컨테이너에 마운트
  - `type=bind`: 바인드 마운트 방식 사용
  - `source=$root`: 호스트의 프로젝트 디렉터리
  - `target=/work`: 컨테이너 내부에서 마운트할 경로
  - `readonly`: 읽기 전용으로 마운트
- `--workdir /work`: 컨테이너의 작업 디렉터리를 `/work`로 설정
- `--entrypoint python3`: 컨테이너의 기본 실행 명령어 대신 `python3` 실행
- `nw26-firewall:local`: 테스트에 사용할 Docker 이미지

### 3) unittest 실행 옵션

```powershell
-m unittest discover -s tests -p test_logger.py
```

- `-m unittest`: Python의 `unittest` 모듈 실행
- `discover`: 테스트 파일을 자동으로 검색하여 실행
- `-s tests`: 테스트 파일을 검색할 시작 디렉터리 지정
- `-p test_logger.py`: `test_logger.py` 패턴에 해당하는 파일만 검색

`logger.py`의 로그 디코딩 기능이 정상적으로 동작하는지 단위 테스트를 수행함.

### 4) 테스트 결과 확인

```powershell
if ($LASTEXITCODE -ne 0) { throw 'Log decoder checks failed' }
```

로그 디코더 테스트가 실패하면 오류를 발생시키고 이후 테스트를 중단함.

---

## 5. 실제 방화벽 로그 테스트

```powershell
docker run --rm --network none --mount "type=bind,source=$root,target=/work,readonly" --workdir /work --entrypoint python3 nw26-firewall:local tests/check_logs.py $startedAt
if ($LASTEXITCODE -ne 0) { throw 'Real firewall log checks failed' }
```

### 1) 실제 방화벽 로그 검사

앞서 실행한 허용·차단 클라이언트 테스트에서 생성된 실제 방화벽 로그를 검사함.

- `tests/check_logs.py`: 실제 방화벽 로그를 확인하는 테스트 스크립트
- `$startedAt`: 테스트 시작 시각을 전달하는 인자

테스트 시작 시각 이후에 생성된 로그를 대상으로 허용 및 차단 이벤트가 정상적으로 기록되었는지 확인함.

### 2) 테스트 결과 확인

```powershell
if ($LASTEXITCODE -ne 0) { throw 'Real firewall log checks failed' }
```

실제 방화벽 로그 검사에 실패하면 오류를 발생시키고 이후 테스트를 중단함.

---

## 6. API 로그 조회 테스트

### 1) API 이미지 확인

```powershell
$apiImage = docker compose images -q api
if ($LASTEXITCODE -ne 0 -or -not $apiImage) { throw 'API image not found' }
```

- `docker compose images`: Docker Compose 프로젝트에서 사용하는 이미지 정보 확인
- `-q`: 이미지의 상세 정보 대신 이미지 ID만 출력
- `api`: API 서비스에 연결된 이미지 지정
- `$apiImage`: 조회한 API 이미지 ID 저장

이미지 조회 명령어가 실패하거나 이미지 ID가 반환되지 않으면 오류를 발생시킴.

### 2) API 로그 조회 테스트 실행

```powershell
docker run --rm --network none --mount "type=bind,source=$root,target=/work,readonly" --entrypoint node $apiImage --test /work/tests/test_api.cjs
if ($LASTEXITCODE -ne 0) { throw 'API log reader checks failed' }
```

API 이미지에서 Node.js를 실행하여 API의 로그 조회 기능을 테스트함.

- `--rm`: 컨테이너 종료 후 자동 삭제
- `--network none`: 컨테이너의 네트워크 연결 비활성화
- `--mount`: 프로젝트 디렉터리를 컨테이너에 읽기 전용으로 마운트
- `--entrypoint node`: 컨테이너의 기본 실행 명령어 대신 Node.js 실행
- `$apiImage`: 앞에서 확인한 API 이미지 ID
- `--test`: Node.js의 내장 테스트 러너 실행 옵션
- `/work/tests/test_api.cjs`: 실행할 API 테스트 파일

API의 로그 조회 기능이 정상적으로 동작하는지 확인함.

### 3) 테스트 결과 확인

```powershell
if ($LASTEXITCODE -ne 0) { throw 'API log reader checks failed' }
```

API 테스트가 실패하면 오류를 발생시킴.

---

## 7. 작업 디렉터리 복구

```powershell
} finally {
    Pop-Location
}
```

- `finally`: `try` 블록에서 정상적으로 실행되거나 오류가 발생하더라도 마지막에 실행되는 블록
- `Pop-Location`: `Push-Location`으로 저장했던 이전 작업 디렉터리로 복귀

테스트 도중 오류가 발생하더라도 작업 디렉터리가 변경된 상태로 남지 않도록 처리함.

---

## 8. 전체 실행 흐름

| 순서 | 작업 | 설명 |
|---|---|---|
| 1 | 기본 설정 | 오류 처리 방식 지정 및 프로젝트 루트로 이동 |
| 2 | 시작 시각 기록 | 테스트 시작 시각을 UTC로 저장 |
| 3 | 허용 클라이언트 테스트 | 허용된 클라이언트의 접근 확인 |
| 4 | 차단 클라이언트 테스트 | 차단된 클라이언트의 접근 차단 확인 |
| 5 | 로그 디코더 테스트 | `logger.py`의 로그 디코딩 기능 검증 |
| 6 | 실제 방화벽 로그 테스트 | 실제 방화벽 로그의 허용·차단 기록 검증 |
| 7 | API 이미지 확인 | API 서비스의 Docker 이미지 ID 조회 |
| 8 | API 로그 조회 테스트 | API의 로그 조회 기능 검증 |
| 9 | 디렉터리 복구 | 기존 작업 디렉터리로 복귀 |

**핵심 역할**

이 스크립트는 방화벽의 네트워크 접근 제어부터 로그 수집 및 디코딩, 실제 로그 검증, API 로그 조회까지 전체 기능을 순차적으로 테스트함.

각 단계에서 종료 코드를 확인하므로 앞선 테스트가 실패하면 이후 테스트는 실행하지 않음.