# WIM Desk

Google Chat·Gmail·GitHub에서 내가 할 일만 모아 보여 주는 앱의 설치 파일입니다. 코드는 없습니다.

회사 Google 계정으로만 로그인할 수 있습니다.

## 설치

| | Mac | Windows |
|---|---|---|
| 필요한 것 | Apple Silicon(M1 이후), macOS 26.5 이상 | Windows 11 |
| 받을 파일 | [최신 Release](../../releases/latest)의 `…-mac.dmg` | [최신 Release](../../releases/latest)의 `…-windows-x64-setup.exe` |
| 설치 | 열어서 응용 프로그램으로 끌어다 놓기 | 실행(관리자 권한 필요 없음) |
| 처음 한 번 막히면 | 시스템 설정 → 개인정보 보호 및 보안 → **그래도 열기** | **추가 정보** → **실행** |

터미널 한 줄로 설치하면 막히지 않습니다.

```bash
# Mac
curl -fsSL https://github.com/WIM-Corporation/wimdesk-dist/releases/latest/download/install-release.sh | bash
```
```powershell
# Windows (PowerShell)
$f = "$env:TEMP\whip-install.ps1"; iwr -useb https://github.com/WIM-Corporation/wimdesk-dist/releases/latest/download/install-release.ps1 -OutFile $f; powershell -NoProfile -ExecutionPolicy Bypass -File $f
```

처음 켜면 설정 화면이 순서대로 안내합니다. 새 버전은 앱이 스스로 받아 업데이트합니다(업데이트 파일은 서명으로 확인).
Whip을 쓰던 분은 그대로 업데이트되고, 자료와 설정도 그대로입니다.
