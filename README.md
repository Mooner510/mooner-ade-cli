# ADE CLI

명령이나 메시지를 받을 PC에서 실행하는 MoonerADE CLI입니다. Windows, macOS, Linux에서 실행 파일 하나로 설치합니다. 다운로드는 GitHub 계정 없이 이용할 수 있습니다. 기기 등록과 연결에는 MoonerADE Hub 계정을 사용합니다.

[다운로드](https://github.com/Mooner510/mooner-ade-cli/releases/latest) · [설치 및 데이터 승계 안내](https://github.com/Mooner510/mooner-ade-cli/releases/latest/download/ADE_CLI_INSTALL.md) · [소스 코드](https://github.com/Mooner510/mooner-ade/tree/master/apps/ade-cli/go)

## macOS와 Linux에서 설치

다음 명령으로 OS와 CPU에 맞는 바이너리를 받고, SHA-256을 확인한 뒤 사용자 실행 파일 디렉터리에 설치합니다.

```sh
(
  set -eu
  case "$(uname -s)" in
    Darwin) os=darwin ;;
    Linux) os=linux ;;
    *) printf '%s\n' 'macOS 또는 Linux에서 실행하세요.' >&2; exit 1 ;;
  esac
  case "$(uname -m)" in
    x86_64|amd64) cpu=amd64 ;;
    arm64|aarch64) cpu=arm64 ;;
    *) printf '%s\n' '지원되는 CPU는 AMD64와 ARM64입니다.' >&2; exit 1 ;;
  esac
  asset="ade-$os-$cpu"
  base="https://github.com/Mooner510/mooner-ade-cli/releases/download/v0.1.0"
  tmp=$(mktemp -d)
  trap 'rm -f "$tmp/$asset" "$tmp/ade-cli-SHA256SUMS"; rmdir "$tmp"' EXIT
  curl -fsSL "$base/$asset" -o "$tmp/$asset"
  curl -fsSL "$base/ade-cli-SHA256SUMS" -o "$tmp/ade-cli-SHA256SUMS"
  (
    cd "$tmp"
    entry=$(awk -v file="$asset" '$2 == file { print; count++ } END { if (count != 1) exit 1 }' ade-cli-SHA256SUMS)
    if command -v sha256sum >/dev/null 2>&1; then
      printf '%s\n' "$entry" | sha256sum -c
    else
      printf '%s\n' "$entry" | shasum -a 256 -c
    fi
  )
  mkdir -p "$HOME/.local/bin"
  install -m 755 "$tmp/$asset" "$HOME/.local/bin/ade"
  "$HOME/.local/bin/ade" --help
)
```

`ade`로 실행하려면 사용자 PATH에 `$HOME/.local/bin`을 추가합니다.

## Windows에서 설치

PowerShell에서 실행합니다.

```powershell
& {
  $ErrorActionPreference = 'Stop'
  $architecture = [System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture
  $asset = switch ($architecture.ToString()) {
    'X64'   { 'ade-windows-amd64.exe' }
    'Arm64' { 'ade-windows-arm64.exe' }
    default { throw '지원되는 CPU는 AMD64와 ARM64입니다.' }
  }
  $base = 'https://github.com/Mooner510/mooner-ade-cli/releases/download/v0.1.0'
  $tmp = Join-Path ([System.IO.Path]::GetTempPath()) ([guid]::NewGuid().ToString())
  New-Item -ItemType Directory -Path $tmp | Out-Null
  try {
    $binary = Join-Path $tmp $asset
    $sums = Join-Path $tmp 'ade-cli-SHA256SUMS'
    Invoke-WebRequest -UseBasicParsing -Uri "$base/$asset" -OutFile $binary
    Invoke-WebRequest -UseBasicParsing -Uri "$base/ade-cli-SHA256SUMS" -OutFile $sums
    $pattern = '^([a-f0-9]{64})\s+\*?' + [regex]::Escape($asset) + '$'
    $entries = @(Get-Content -LiteralPath $sums | Where-Object { $_ -match $pattern })
    if ($entries.Count -ne 1) { throw '실행 파일의 체크섬 항목을 확인하세요.' }
    $expected = [regex]::Match($entries[0], $pattern).Groups[1].Value
    if ((Get-FileHash -LiteralPath $binary -Algorithm SHA256).Hash -ne $expected) {
      throw '다운로드한 실행 파일의 체크섬이 일치하지 않습니다.'
    }
    $bin = Join-Path $env:LOCALAPPDATA 'Programs\ADE'
    New-Item -ItemType Directory -Force -Path $bin | Out-Null
    $exe = Join-Path $bin 'ade.exe'
    Copy-Item -LiteralPath $binary -Destination $exe
    & $exe --help
  } finally {
    Remove-Item -LiteralPath $tmp -Recurse -Force
  }
}
```

`ade`로 실행하려면 사용자 PATH에 `%LOCALAPPDATA%\Programs\ADE`를 추가합니다.

## 대상 PC 등록

```sh
ade login --host --name work-pc
ade host
```

로그인 명령이 출력한 주소를 열고 기기 코드를 승인합니다. 같은 Hub 계정으로 로그인한 CLI 게이트 0.2.0의 **CLI 기기와 대화**에서 `work-pc`를 선택하세요. 메시지만 받을 PC는 `ade host --messages-only`로 실행합니다. 기존 Node CLI에서 전환할 때는 같은 OS 사용자와 상태 디렉터리를 사용합니다.
