# TubeGrab

YouTube·Instagram·X(트위터) 등의 영상과 음원, Instagram 사진을 저장하는 앱입니다. 설치 파일은 [Releases](https://github.com/warscodev/tubegrab-releases/releases) 페이지에서만 배포합니다.

## 설치 파일

- **macOS (Apple 실리콘·Intel 공용)**: `.dmg`
- **Windows**: `.exe` (권장) 또는 `.msi`
- **Android 11 이상 (arm64)**: `.apk`

새 버전이 나오면 앱이 알려 주고, 앱에서 바로 업데이트할 수 있습니다.

## 보안 경고가 나올 때

Apple·Microsoft 서명 없이 스토어 밖에서 배포하는 앱이라 설치하거나 처음 열 때 보안 경고가 나올 수 있습니다.

- **macOS**
  - **일반 보안 경고**: 경고 창을 닫고 **시스템 설정** › **개인정보 보호 및 보안**에서 아래로 내려 **그래도 열기**를 클릭합니다. 경고가 다시 나오면 **열기**를 클릭합니다. (**그래도 열기** 버튼은 앱을 열려고 한 뒤 약 1시간 동안만 보입니다. 버튼이 없으면 앱을 다시 한번 열어 보세요.)
  - **"손상되었다"는 경고**: 터미널에서 아래 명령어를 실행한 뒤 앱을 다시 열어 주세요.

    ```bash
    xattr -dr com.apple.quarantine /Applications/TubeGrab.app
    ```

- **Windows**: SmartScreen 경고 창에서 **추가 정보**를 누르면 나타나는 **실행** 버튼을 클릭합니다.
- **Android**: "출처를 알 수 없는 앱" 경고가 나오면 **설정**으로 이동해 방금 파일을 연 앱(브라우저나 파일 앱)의 **이 출처 허용**을 켠 뒤 돌아와 설치합니다.

## 설치 파일 확인하기

내려받은 파일이 릴리스에 올라온 원본과 같은지 확인값(SHA-256)으로 확인할 수 있습니다.

1. 아래 명령어를 실행해 내려받은 파일의 확인값을 구합니다.
   - macOS(터미널): `shasum -a 256 ~/Downloads/TubeGrab_*.dmg`
   - Windows(PowerShell): `Get-FileHash $HOME\Downloads\TubeGrab_*.exe`
2. 출력된 값을 같은 릴리스의 `TubeGrab_<버전>_SHA256.txt` 내용과 비교합니다. 대소문자는 구분하지 않습니다.
