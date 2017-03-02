# 배포 과정
- **언어 로케일**을 로딩한다.

- `HKEY_CLASSES_ROOT\Directory\Background\shell\JetbrainLauncher`<br>
`HKEY_CLASSES_ROOT\Directory\shell\JetbrainLauncher`<br>
레지스트리에 `(기본값)`으로 **메뉴 제목**을, `Icon` 키로 메뉴에 나타낼 **아이콘**의 경로를 입력한다.

- `HKEY_CLASSES_ROOT\Directory\Background\shell\JetbrainLauncher\command`<br> `HKEY_CLASSES_ROOT\Directory\shell\JetbrainLauncher\command`<br>
레지스트리에 `(기본값)`으로 Python Script 컴파일 명령어 `"<python 경로>" "<스크립트 경로>" "%V"`를 입력한다.

- `Android Studio`, `IntelliJ`, `Pycharm`의 실행파일 경로를 준비한다.

### **Install Manager**가 알고 있어야 할 정보
- 사용 언어
- 스크립트를 설치할 경로
- `Python`, `Android Studio`, `IntelliJ`, `Pycharm`의 실행파일 경로

# 삭제 과정
- 다음과 같은 레지스트리를 삭제한다.
    - `HKEY_CLASSES_ROOT\Directory\Background\shell\JetbrainLauncher`
    - `HKEY_CLASSES_ROOT\Directory\shell\JetbrainLauncher`

- 스크립트를 설치했던 directory를 삭제한다.


