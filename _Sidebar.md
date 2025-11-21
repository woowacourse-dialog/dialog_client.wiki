# Dialog Wiki

[🏠 홈](https://github.com/woowacourse-dialog/dialog_client/wiki)

---

## 1. 프로젝트 개요
- [프로젝트 소개](Project-Overview)
- [Kotlin Multiplatform 소개](KMP-Introduction)
- [아키텍처 개요](Architecture-Overview)
- [기술 스택](Tech-Stack)

---

## 2. 프로젝트 구조
- [모듈 구조](Module-Structure)
- [공통 모듈(shared) 구조](Shared-Module-Structure)
- [플랫폼별 모듈(Android / iOS)](Platform-Modules)
- [의존성 규칙 & 레이어 규칙](Dependency-Rules)

---

## 3. 개발 환경 & 세팅
- [공통 개발 환경 설정](Common-Environment-Setup)
- [Android 환경 설정](Android-Environment-Setup)
- [iOS 환경 설정](iOS-Environment-Setup)
- [로컬 개발용 환경 변수 & Config](Local-Config)
- [프로젝트 실행 & 디버깅 가이드](Run-and-Debug-Guide)

---

## 4. 공통(shared) 모듈 가이드
- [Shared 모듈 개요](Shared-Overview)
- [Domain 레이어](Shared-Domain)
- [Data 레이어 (Repository / DataSource)](Shared-Data)
- [Core / Utility 모듈](Shared-Core)
- [expect/actual 패턴 가이드](Expect-Actual-Guide)
- [플랫폼 의존 코드 추상화 전략](Platform-Abstraction-Strategy)

---

## 5. 플랫폼별 클라이언트
- [Android 앱 구조](Android-App-Structure)
- [Android UI & Navigation](Android-UI-Navigation)
- [iOS 앱 구조](iOS-App-Structure)
- [iOS UI & Navigation](iOS-UI-Navigation)
- [플랫폼별 공통 코드 사용 패턴](Platform-Usage-Patterns)

---

## 6. 네트워크 & 데이터
- [API 설계 & 엔드포인트 규칙](API-Design)
- [네트워크 레이어(Ktor 등) 구조](Network-Layer)
- [응답 모델 & 직렬화](Serialization-and-Models)
- [에러 처리 전략](Error-Handling)
- [로컬 캐싱 & 저장소 설계](Local-Storage-and-Cache)

---

## 7. 상태 관리 & 비즈니스 로직
- [상태 관리 전략(예: MVI / MVVM)](State-Management)
- [공통 ViewModel / Presenter 구조](Shared-ViewModel-Pattern)
- [플로우(Flow / Coroutine) 사용 규칙](Flow-Coroutine-Rules)
- [UI - 도메인 - 데이터 간 의존 방향](Layer-Interaction)

---

## 8. 테스트 전략
- [테스트 개요](Testing-Overview)
- [공통 모듈 테스트(KMP Test)](Shared-Module-Testing)
- [Android 테스트 전략](Android-Testing)
- [iOS 테스트 전략](iOS-Testing)
- [테스트 커버리지 & 기준](Test-Coverage-Policy)

---

## 9. 코드 품질 & 컨벤션
- [코딩 컨벤션(Kotlin/KMP 공통)](Coding-Conventions)
- [패키지 / 디렉터리 구조 규칙](Package-Structure-Rules)
- [Lint / Static Analysis 설정](Lint-and-Static-Analysis)
- [커밋 메시지 규칙](Commit-Message-Conventions)
- [브랜치 전략 & PR 규칙](https://github.com/woowacourse-dialog/dialog_client/wiki/%5B%EA%B3%B5%ED%86%B5%5D-Git-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5)

---

## 10. 빌드 & 배포
- [빌드 스크립트 구조(Gradle)](Build-Scripts)
- [KMP 타깃 빌드 설정](KMP-Target-Build-Config)
- [CI 파이프라인 개요](CI-Pipeline)
- [테스트 & 린트 자동화](CI-Quality-Gates)
- [릴리스 / 배포 프로세스](Release-Process)
- [버전 관리 정책](Versioning-Policy)

---

## 11. 운영 & 모니터링
- [로깅 전략](Logging-Strategy)
- [크래시 수집 & 리포팅](Crash-Reporting)
- [분석/통계 이벤트 설계](Analytics-Events)
- [성능 모니터링](Performance-Monitoring)

---

## 12. FAQ & 트러블슈팅
- [자주 묻는 질문(FAQ)](FAQ)
- [빌드/런타임 이슈 해결 가이드](Troubleshooting)
- [플랫폼별 대표 이슈 모음](Platform-Issues)

---

## 13. 부록
- [용어집(Glossary)](Glossary)
- [레퍼런스 & 참고 링크](References)
- [변경 로그(Changelog)](Changelog)
