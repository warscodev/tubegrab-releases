# TubeGrab

YouTube·Instagram의 영상과 음원을 저장하는 개인용 데스크톱 앱 **TubeGrab**의 배포 저장소입니다.
소스 코드는 포함되어 있지 않으며, 새 버전의 설치 파일만 **Releases**에 올라옵니다.

## 설치 파일

- **macOS (Apple 실리콘·Intel 공용)**: `.dmg`
- **Windows**: `.exe` (권장) 또는 `.msi`

한 번 설치해 두면 이후 새 버전은 앱에서 바로 안내하고 설치할 수 있습니다.

## 처음 실행할 때 보안 경고가 뜨는 경우

Apple·Microsoft 인증서로 서명되지 않은 앱이라 처음 실행할 때 보안 경고가 표시됩니다. 아래 방법으로 열어 주세요.

- **macOS**: 앱을 우클릭한 뒤 **열기**를 선택합니다. 그래도 실행되지 않으면 터미널에서 아래 명령어를 실행해 주세요.

  ```bash
  xattr -dr com.apple.quarantine /Applications/TubeGrab.app
  ```

- **Windows**: SmartScreen 경고 창에서 **추가 정보** › **실행**을 차례로 선택합니다.
