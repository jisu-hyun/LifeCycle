# LifeCycle

안드로이드 Activity 생명주기 콜백과 `onSaveInstanceState` 상태 복원을 간단히 확인하는 미니 샘플입니다.

## 무엇을 확인할 수 있나요

- Activity 생명주기 로그/토스트: `onCreate` → `onStart` → `onResume` … `onPause` → `onStop` → `onDestroy`
- 화면 회전/프로세스 재생성 상황에서 `onSaveInstanceState`로 텍스트 상태 복원

## 기술 스택

- Kotlin
- AndroidX / Material
- View 기반 UI(XML)

## 실행 방법

- Android Studio에서 프로젝트 열기
- `app` 실행 (Run)

## 참고

- 로컬 환경 경로가 들어가는 `local.properties`는 저장소에 포함하지 않습니다.

