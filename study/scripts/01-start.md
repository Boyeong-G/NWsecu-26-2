# Firewall 코드 공부 - start.ps1

## 1. 실행 매개변수 및 오류 처리 설정

```powershell
param([switch]$Check)
$ErrorActionPreference = 'Stop'
```

### 1) 실행 매개변수 설정

```powershell
param([switch]$Check)
```

- `param()`: PowerShell 스크립트에서 사용할 매개변수 정의
- `[switch]`: 스위치형 매개변수로, 옵션을 지정하면 `$true`, 지정하지 않으면 `$false`
- `$Check`: 컨테이너 실행 후 추가 점검 스크립트를 실행할지 결정하는 옵션

예를 들어 다음과 같이 실행할 수 있다.

```powershell
.\deploy.ps1
.\deploy.ps1 -Check
```

- `.\deploy.ps1`: 기본 배포 작업 수행
- `.\deploy.ps1 -Check`: 배포 작업 후 `check.ps1`도 실행

### 2) 오류 처리 설정

```powershell
$ErrorActionPreference = 'Stop'
```

- `$ErrorActionPreference`: PowerShell의 오류 처리 방식 설정
- `'Stop'`: 일반적인 비종료 오류도 종료 오류처럼 처리하여 스크립트 실행을 중단

오류가 발생했을 때 이후 작업이 계속 진행되지 않도록 설정한다.

---

## 2. 작업 디렉터리 이동

```powershell
Push-Location (Split-Path $PSScriptRoot -Parent)
```

- `$PSScriptRoot`: 현재 실행 중인 PowerShell 스크립트가 위치한 디렉터리
- `Split-Path`: 경로의 일부를 추출하는 명령어
- `-Parent`: 현재 경로의 상위 디렉터리 반환
- `Push-Location`: 현재 디렉터리를 저장하고 지정한 디렉터리로 이동

스크립트가 위치한 디렉터리의 상위 디렉터리로 이동한다.

이렇게 하면 스크립트를 어느 위치에서 실행하더라도 프로젝트 루트 디렉터리를 기준으로 명령어를 실행할 수 있다.

---

## 3. 예외 처리 및 환경변수 파일 생성

```powershell
try {
    if (-not (Test-Path -LiteralPath '.env')) {
        $password = [guid]::NewGuid().ToString('N')
        $settings = "ADMIN_CIDRS=172.28.10.100/32`nADMIN_USER=fwadmin`nADMIN_PASSWORD=$password`nHTTP_PORT=80`nSSH_PORT=2222`n"
        [IO.File]::WriteAllText((Join-Path (Get-Location).Path '.env'), $settings, [Text.UTF8Encoding]::new($false))
        Write-Host 'Created .env with a random password and test-admin IP. Add your real administrator source IP before SSH access.'
    }
```

### 1) 예외 처리 시작

```powershell
try {
```

- `try`: 오류가 발생할 가능성이 있는 명령어를 실행하는 블록
- 오류가 발생하면 `finally` 블록으로 이동하여 정리 작업을 수행한다.

### 2) `.env` 파일 존재 여부 확인

```powershell
if (-not (Test-Path -LiteralPath '.env')) {
```

- `Test-Path`: 지정한 경로에 파일이나 디렉터리가 존재하는지 확인
- `-LiteralPath`: 경로에 포함된 특수문자를 와일드카드로 해석하지 않고 그대로 사용
- `-not`: 조건의 결과를 반대로 변환

`.env` 파일이 존재하지 않는 경우에만 환경변수 파일을 생성한다.

### 3) 관리자 비밀번호 생성

```powershell
$password = [guid]::NewGuid().ToString('N')
```

- `[guid]`: GUID(Globally Unique Identifier) 데이터 형식
- `NewGuid()`: 새로운 GUID 생성
- `ToString('N')`: GUID를 하이픈 없이 문자열로 변환

무작위 GUID를 생성하여 관리자 계정의 초기 비밀번호로 사용한다.

### 4) 환경변수 내용 구성

```powershell
$settings = "ADMIN_CIDRS=172.28.10.100/32`nADMIN_USER=fwadmin`nADMIN_PASSWORD=$password`nHTTP_PORT=80`nSSH_PORT=2222`n"
```

`.env` 파일에 저장할 환경변수를 문자열로 구성한다.

| 환경변수 | 초기 설정값 | 설명 |
|---|---|---|
| `ADMIN_CIDRS` | `172.28.10.100/32` | SSH 접속을 허용할 관리자 IP 대역 |
| `ADMIN_USER` | `fwadmin` | 관리자 계정 이름 |
| `ADMIN_PASSWORD` | `$password` | 생성한 무작위 비밀번호 |
| `HTTP_PORT` | `80` | 호스트에서 사용할 HTTP 포트 |
| `SSH_PORT` | `2222` | 호스트에서 사용할 SSH 포트 |

- `` `n ``: 문자열 내부에서 줄바꿈을 표현하는 PowerShell 이스케이프 문자
- `$password`: 앞에서 생성한 비밀번호 변수의 값으로 치환

각 환경변수를 줄바꿈으로 구분하여 `.env` 파일에 저장할 문자열을 구성한다.

### 5) `.env` 파일 생성 및 저장

```powershell
[IO.File]::WriteAllText((Join-Path (Get-Location).Path '.env'), $settings, [Text.UTF8Encoding]::new($false))
```

- `[IO.File]::WriteAllText()`: 지정한 경로에 문자열을 파일로 저장
- `Get-Location`: 현재 작업 디렉터리 확인
- `.Path`: 현재 디렉터리의 전체 경로 반환
- `Join-Path`: 디렉터리 경로와 파일명을 결합
- `[Text.UTF8Encoding]::new($false)`: BOM(Byte Order Mark)이 없는 UTF-8 인코딩 지정

현재 프로젝트 루트 디렉터리에 `.env` 파일을 생성하고 환경변수를 저장한다.

### 6) 파일 생성 안내 메시지 출력

```powershell
Write-Host 'Created .env with a random password and test-admin IP. Add your real administrator source IP before SSH access.'
```

- `Write-Host`: PowerShell 콘솔에 메시지 출력

`.env` 파일이 생성되었음을 알리고, 실제 SSH 접속을 위해 관리자 출발지 IP를 수정해야 한다는 안내를 출력한다.

---

## 4. Docker Compose 설정 검증

```powershell
docker compose config --quiet
if ($LASTEXITCODE -ne 0) { throw 'Invalid Compose configuration' }
```

### 1) Docker Compose 설정 검증

```powershell
docker compose config --quiet
```

- `docker compose config`: Docker Compose 설정 파일을 읽고 유효한 구성인지 확인
- `--quiet`: 설정 내용을 출력하지 않고 유효성 검사만 수행

Docker Compose 파일과 환경변수를 바탕으로 구성이 올바른지 확인한다.

### 2) 명령어 실행 결과 확인

```powershell
if ($LASTEXITCODE -ne 0) { throw 'Invalid Compose configuration' }
```

- `$LASTEXITCODE`: 마지막으로 실행한 외부 프로그램의 종료 코드
- `0`: 일반적으로 명령어가 정상적으로 실행되었음을 의미
- `-ne`: 같지 않음을 의미
- `throw`: 예외를 발생시켜 현재 실행 흐름을 중단

Docker Compose 설정 검증에 실패하면 오류 메시지를 출력하고 배포 작업을 중단한다.

---

## 5. Docker 컨테이너 빌드 및 실행

```powershell
docker compose up -d --build --wait
if ($LASTEXITCODE -ne 0) { throw 'Container startup failed. Inspect: docker compose logs' }
```

### 1) 컨테이너 빌드 및 실행

```powershell
docker compose up -d --build --wait
```

- `docker compose up`: Docker Compose에 정의된 서비스 생성 및 실행
- `-d`: 백그라운드 모드로 실행
- `--build`: 컨테이너 실행 전에 이미지 빌드
- `--wait`: 서비스가 실행 상태 또는 설정된 헬스 체크의 정상 상태가 될 때까지 대기

Docker Compose 설정에 따라 이미지를 빌드하고 컨테이너를 백그라운드에서 실행한다.

### 2) 컨테이너 실행 결과 확인

```powershell
if ($LASTEXITCODE -ne 0) { throw 'Container startup failed. Inspect: docker compose logs' }
```

컨테이너 실행 명령어의 종료 코드를 확인한다.

실행에 실패하면 예외를 발생시키고 컨테이너 로그를 확인하라는 메시지를 출력한다.

---

## 6. 배포 완료 메시지 출력

```powershell
Write-Host 'Web: http://localhost/ (or HTTP_PORT in .env). Logs: logs/firewall.log'
```

- `Write-Host`: 콘솔에 배포 관련 안내 메시지 출력
- `http://localhost/`: 로컬 환경에서 웹 서비스에 접속할 주소
- `HTTP_PORT`: `.env`에 지정된 HTTP 포트
- `logs/firewall.log`: 방화벽 로그 파일 경로

컨테이너 실행이 완료되면 웹 서비스 접속 주소와 로그 파일 위치를 안내한다.

---

## 7. 선택적 상태 점검

```powershell
if ($Check) { & (Join-Path $PSScriptRoot 'check.ps1') }
```

- `$Check`: 실행 시 `-Check` 옵션을 전달했는지 확인
- `Join-Path`: 스크립트 경로와 파일명을 결합
- `$PSScriptRoot`: 현재 `deploy.ps1`이 위치한 디렉터리
- `&`: 호출 연산자로 지정한 경로의 스크립트 실행
- `check.ps1`: 추가 상태 점검을 수행하는 스크립트

`-Check` 옵션이 전달된 경우에만 `deploy.ps1`과 같은 디렉터리에 있는 `check.ps1`을 실행한다.

---

## 8. 작업 디렉터리 복귀

```powershell
} finally {
    Pop-Location
}
```

- `finally`: 오류 발생 여부와 관계없이 실행되는 정리 작업 블록
- `Pop-Location`: `Push-Location`으로 저장한 이전 작업 디렉터리로 복귀

배포 작업이 정상적으로 끝나거나 중간에 오류가 발생하더라도 원래 작업 디렉터리로 돌아간다.

---

## 9. 전체 동작 흐름

```text
deploy.ps1 실행
      |
      v
실행 옵션 및 오류 처리 설정
      |
      v
프로젝트 루트 디렉터리 이동
      |
      v
.env 파일 존재 여부 확인
      |
      +---- 존재하지 않음
      |         |
      |         v
      |    관리자 비밀번호 생성
      |         |
      |         v
      |    환경변수 구성 및 .env 저장
      |
      v
Docker Compose 설정 검증
      |
      v
Docker 이미지 빌드 및 컨테이너 실행
      |
      v
배포 완료 메시지 출력
      |
      v
-Check 옵션 확인
      |
      +---- 지정됨
      |       |
      |       v
      |    check.ps1 실행
      |
      v
원래 작업 디렉터리로 복귀
      |
      v
스크립트 종료
```

## 10. 전체 역할 정리

| 구분 | 주요 역할 |
|---|---|
| 매개변수 설정 | 추가 점검 실행 여부 결정 |
| 오류 처리 | 오류 발생 시 실행 중단 |
| 작업 디렉터리 이동 | 프로젝트 루트를 기준으로 명령어 실행 |
| `.env` 생성 | 초기 환경변수 및 관리자 비밀번호 설정 |
| 설정 검증 | Docker Compose 구성 확인 |
| 컨테이너 실행 | 이미지 빌드 및 컨테이너 실행 |
| 상태 점검 | 선택적으로 `check.ps1` 실행 |
| 디렉터리 복귀 | 원래 작업 위치로 복귀 |

`deploy.ps1`은 Windows 환경에서 Firewall 프로젝트의 초기 환경변수 설정부터 Docker 컨테이너 빌드 및 실행까지 자동화하는 배포 스크립트이다.