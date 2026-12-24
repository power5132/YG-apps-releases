# YG-apps-releases

윤구 개인 앱들의 배포용 저장소. 소스는 비공개 저장소에 있고, 여기에는 설치 파일(APK)과 버전 정보만 둔다.

| 앱 | 폴더 | 최신 정보 |
|---|---|---|
| 화면 실시간 번역 (안드로이드) | [screen-translator](screen-translator) | [latest.json](screen-translator/latest.json) |
| STP 뷰어 (Windows) | [stp-viewer](stp-viewer) | [latest.json](stp-viewer/latest.json) |
| 매크로 모음 (Windows) | [macro-center](macro-center) | [full.json](macro-center/full.json) |

- APK는 각 앱 폴더가 아니라 [Releases](../../releases)에 `앱이름-v버전` 태그로 올린다(저장소가 무거워지지 않게).
- 앱은 자기 폴더의 `latest.json`을 보고 더 높은 `versionCode`가 있으면 `apk`를 받아 `sha256`을 확인한 뒤 설치한다.
- 안드로이드는 같은 서명키로 만든 APK만 업데이트로 받아 주므로, 다른 사람이 만든 APK는 설치되지 않는다.
