# 사업 OS 설치 파일

사업 OS 데스크톱 앱의 설치 파일을 두는 곳입니다. 소스 코드는 여기에 없습니다.

설치 파일은 [Releases](https://github.com/coworkcity-team/business-os-releases/releases)에서 받습니다.

| | 받는 파일 | 되는 PC |
|---|---|---|
| Mac | `business-os-<버전>-arm64.dmg` | 애플 실리콘(M 칩) 맥 |
| Windows | `business-os-setup-<버전>.exe` | Windows 10·11 (x64) |

릴리스마다 파일의 크기와 SHA-256 을 적어 둡니다. 받은 파일이 같은지 확인하려면:

```
shasum -a 256 <받은 파일>                      # Mac
Get-FileHash <받은 파일> -Algorithm SHA256     # Windows PowerShell
```

만든 곳: 코워크시티 (https://www.coworkcity.co.kr)
