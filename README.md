# TubeGrab 설치 파일

YouTube·Instagram 영상과 음원을 받는 개인용 데스크톱 앱 TubeGrab의 배포 저장소입니다. 코드는 여기에 없고, 새 버전의 설치 파일만 [Releases](https://github.com/warscodev/tubegrab-releases/releases/latest)에 올라옵니다.

- macOS (Apple 실리콘·Intel 공용): `.dmg`
- Windows: `.exe`(권장) 또는 `.msi`

한 번 설치하면 이후 새 버전은 앱이 알려 주고 직접 설치까지 합니다.

## 서명 안 된 앱 열기

Apple·Microsoft 인증서로 서명하지 않은 앱이라 처음 열 때 경고가 나옵니다.

- macOS: 앱을 우클릭 › 열기. 그래도 막히면 터미널에서 다음을 실행합니다.

  ```bash
  xattr -dr com.apple.quarantine /Applications/TubeGrab.app
  ```

- Windows: SmartScreen 경고에서 "추가 정보" › "실행".
