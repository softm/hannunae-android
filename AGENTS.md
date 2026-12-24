## 한눈·해요 공통 개발 기준 (작업 전 필수 참조)

- 모든 신규 개발·수정·검토 작업을 시작하기 전에 [중앙 AGENTS.md](https://github.com/softm/hannun-development-standards/blob/main/AGENTS.md), [COMMON-LIBRARIES.md](https://github.com/softm/hannun-development-standards/blob/main/COMMON-LIBRARIES.md), [library-inventory.json](https://github.com/softm/hannun-development-standards/blob/main/library-inventory.json), [ANDROID.md](https://github.com/softm/hannun-development-standards/blob/main/ANDROID.md) 및 해당 분야의 세부 지침을 우선 확인한다.
- 대상 서비스 최신 main과 현재 적용된 공통 라이브러리의 실제 버전/commit, 공개 API, 호환성 및 중복 구현을 먼저 확인한다. 재사용 기능은 독립 공통 모듈을 우선 사용하며 전체 앱 템플릿이나 공통 소스를 복제하지 않는다.
- 중앙 기준을 접근할 수 없으면 해당 사실을 기록하고 기존 pin과 서비스 동작을 유지한다. 사용자 최신 지시 및 서비스별 승인된 예외를 우선하며 고유 기능·데이터·테마·운영 설정은 보존한다.
- 공통 라이브러리 변경은 호환성, 고정 버전, 검증 및 롤백을 기록한다. main 병합·운영 배포·릴리스·앱 게시·광고/인증 변경은 별도 요청 범위에서만 수행한다.

# 한눈애 Android

- 순수 HTML/CSS/일반 JavaScript 웹 콘텐츠를 이 앱의 web-assets에 번들한다. 현대 웹 프레임워크나 앱 전체 템플릿을 복제하지 않는다.
- 반복 WebView 기능은 고정된 submodule libraries/hannun-webview-android의 독립 library 모듈로만 공유한다.
- 광고는 hannun-admob-android 1.0.4, 업데이트는 hannun-in-app-update-android 1.0.0을 사용한다.
- 하단 compact native + 같은 지면 adaptive fallback, 시간 기반 interstitial, 종료 확인창 300×250, UMP/개인정보 옵션, 실패 시 빈 공간 제거를 유지한다.
- 운영 AdMob 앱/지면 ID는 이 앱용으로 새로 발급하며 다른 앱의 운영 ID를 복사하지 않는다. Debug는 Google 공식 테스트 ID만 사용한다.
- Release 운영 ID가 모두 설정되지 않으면 광고와 SDK 자동 초기화 provider를 제거하고 일반 종료창을 사용한다.
- WebView UA의 AdMobNative/1, AdFit 네트워크 차단 및 빈 컨테이너 제거를 유지한다. AdFit을 공통 지면으로 추가하지 않는다.
- Java 17, compileSdk/targetSdk 36, minSdk 24.
- 운영 서명은 기존 softm.keystore.jks만 사용한다. 신규 운영키 생성이나 업로드 키 reset을 하지 않는다. 키/비밀번호는 커밋하지 않는다.
- 운영 서명 미설정 상태는 unsigned release다. Debug APK를 Play 출시 완료로 표현하지 않는다.
