
# 체크리스트 | Check List App

**Flutter와 Dart를 활용한 모바일 일정 및 할 일 관리 앱**


<img src="docs/images/CheckList_main.png" alt="체크리스트 앱 메인 화면" width="200">

- 프로젝트 유형: 개인 모바일 앱 개발 프로젝트
- 개발 범위: 모바일 UI → 할 일 관리 → 드래그 앤 드롭 → 로컬 데이터 저장
- 대상 플랫폼: Android, iOS

## 1. 프로젝트 소개 및 개발 배경

일상에서 해야 할 일을 간편하게 등록하고 진행 여부를 확인할 수 있는 체크리스트 앱입니다.

Flutter와 Dart를 활용하여 모바일 앱의 화면 구성과 상태 관리 방법을 학습하고 할 일의 추가 및 삭제와 완료 처리를 구현했습니다.
앱을 종료한 뒤에도 기존 체크리스트를 다시 확인할 수 있도록 로컬 저장 기능을 적용했습니다.

## 2. 주요 기능

- 할 일 입력 및 추가
- 입력창의 키보드 제출 또는 추가 버튼을 통한 항목 등록
- 공백으로만 이루어진 입력 차단
- 체크박스를 통한 완료 상태 변경
- 완료된 항목의 취소선 및 색상 변경
- 드래그 앤 드롭을 활용한 목록 순서 변경
- 개별 항목 삭제
- SharedPreferences 기반 할 일 목록과 완료 상태 및 순서 저장
- 앱 재실행 시 기존 체크리스트 복원

## 3. 기술 스택

| 영역                  | 기술                             |
| --------------------- | -------------------------------- |
| Language              | Dart (SDK ^3.11.0)               |
| Framework             | Flutter                          |
| UI                    | Material Design, Flutter Widgets |
| State Management      | StatefulWidget, setState         |
| Local Storage         | shared_preferences               |
| Serialization         | dart:convert, JSON               |
| Android Build         | Gradle, Kotlin, Java 17          |
| iOS Build             | Xcode, Swift                     |
| Dependency Management | pubspec.yaml, Flutter Pub        |
| Version Control       | Git, GitHub                      |

## 4. 시스템 아키텍처

```mermaid
flowchart TD
    A["사용자"] --> B["CheckListPage"]
    B --> C["추가 / 완료 / 삭제 / 순서 변경"]
    C --> D["setState"]
    D --> E["tasks 목록"]
    E --> F["화면 갱신"]
    E --> G["JSON 직렬화"]
    G --> H["SharedPreferences"]
    H -->|앱 실행 시| I["JSON 역직렬화"]
    I --> E
```

별도의 백엔드 서버나 데이터베이스 없이 모바일 앱 내부에서 할 일과 상태를 관리합니다.
목록이 변경될 때 화면 상태를 갱신하고 변경된 데이터를 기기의 로컬 저장소에 저장하도록 구성했습니다.

## 5. 데이터 구조 및 저장 방식

할 일 목록은 `List<Map<String, dynamic>>` 자료형으로 관리합니다.

| 필드 | 자료형 | 의미       |
| ---- | ------ | ---------- |
| text | String | 할 일 내용 |
| done | bool   | 완료 여부  |

저장 형식 예시:

```json
[
  {
    "text": "오늘 할 일 정리하기",
    "done": true
  },
  {
    "text": "프로젝트 복습하기",
    "done": false
  }
]
```

### 로컬 데이터 저장 및 복원

| 단계      | 처리 방식                                       |
| --------- | ----------------------------------------------- |
| 상태 변경 | tasks 목록에 추가, 수정, 삭제 및 정렬 반영      |
| 직렬화    | jsonEncode를 사용하여 목록을 JSON 문자열로 변환 |
| 저장      | SharedPreferences의 tasks 키에 문자열 저장      |
| 복원      | initState에서 loadTasks 호출                    |
| 역직렬화  | jsonDecode로 기존 목록을 복원하고 화면 갱신     |

완료 상태뿐 아니라 목록의 순서도 함께 저장합니다.

## 6. 주요 기능 구현

| 함수         | 역할                                        |
| ------------ | ------------------------------------------- |
| main()       | Flutter 앱 실행                             |
| initState()  | 화면 초기화 및 저장된 목록 불러오기         |
| loadTasks()  | 로컬 저장 데이터를 읽어 목록 복원           |
| saveTasks()  | 목록을 JSON 문자열로 저장                   |
| addTask()    | 빈 입력 확인 후 할 일 추가 및 입력창 초기화 |
| toggleDone() | 해당 항목의 완료 상태 반전                  |
| deleteTask() | 해당 항목 삭제                              |
| onReorder    | 이동 위치 보정 및 목록 순서 변경            |

### 드래그 앤 드롭

```mermaid
flowchart TD
    A["드래그 핸들 선택"] --> B["항목 이동"]
    B --> C{"newIndex > oldIndex"}
    C -->|예| D["newIndex 1 감소"]
    C -->|아니요| E["기존 이동 위치 사용"]
    D --> F["기존 항목 제거"]
    E --> F
    F --> G["새 위치에 삽입"]
    G --> H["화면 갱신 및 목록 저장"]
```

`ReorderableListView.builder`와 `ReorderableDragStartListener`를 활용했습니다.
아래 방향으로 항목을 이동할 때 기존 항목을 제거하면서 발생하는 인덱스 변화를 보정합니다.

## 7. 서비스 화면 및 UI 구성

| UI 요소                      | 역할                            |
| ---------------------------- | ------------------------------- |
| AppBar                       | 체크리스트 제목 표시            |
| TextField                    | 할 일 입력                      |
| ElevatedButton               | 할 일 추가                      |
| ReorderableListView          | 스크롤 가능한 목록 및 순서 변경 |
| Checkbox                     | 완료 및 미완료 상태 변경        |
| IconButton                   | 개별 항목 삭제                  |
| ReorderableDragStartListener | 드래그 시작 핸들                |

분홍색 계열의 배경과 흰색 카드 형태를 적용했습니다.
완료 항목은 회색 글씨와 취소선으로 표시하여 미완료 항목과 구분합니다.

## 8. 구현 과정에서 적용한 처리

| 항목                   | 적용 방법                               |
| ---------------------- | --------------------------------------- |
| 빈 항목 등록 방지      | trim().isEmpty 검사                     |
| 입력 편의성            | 추가 버튼과 키보드 제출 이벤트 연결     |
| 화면과 데이터 동기화   | setState를 통한 목록과 완료 상태 갱신   |
| 앱 종료 후 데이터 유지 | SharedPreferences 및 JSON 직렬화        |
| 드래그 이동 위치 처리  | 기존 위치와 새 위치 비교 및 인덱스 보정 |
| 완료 항목 구분         | Checkbox와 조건부 TextStyle 적용        |

## 9. 프로젝트 구조

```text
checklist-app/
├── lib/
│   └── main.dart         # 앱 실행, UI, 할 일 상태 및 저장 로직
├── android/              # Android 앱 빌드 설정
├── ios/                  # iOS 앱 빌드 설정
├── test/
│   └── widget_test.dart  # 기본 위젯 테스트 파일
├── analysis_options.yaml
├── pubspec.yaml
├── pubspec.lock
└── README.md
```

## 10. 실행 방법

Dart SDK 3.11 이상을 지원하는 Flutter 환경과 Android SDK 또는 Xcode가 필요합니다.

### 패키지 설치

프로젝트 루트에서 실행

```bash
flutter pub get
```

### 개발 환경 및 기기 확인

```bash
flutter doctor
flutter devices
```

Android 에뮬레이터 또는 연결된 모바일 기기를 준비한 뒤 실행

```bash
flutter run
```

### Android APK 빌드

```bash
flutter build apk
```

빌드 산출물 경로:

```text
build/app/outputs/flutter-apk/app-release.apk
```

현재 Android release 설정은 디버그 서명 키를 사용합니다.
스토어 배포에는 별도의 릴리스 서명 설정이 필요합니다.
iOS 빌드 및 실행에는 macOS와 Xcode 환경이 필요합니다.

## 11. 한계 및 개선 방향

- **목록 식별:** 현재 항목의 텍스트를 ValueKey로 사용하므로 동일한 내용의 항목이 중복될 경우 고유 ID 기반 식별 방식으로 개선 필요
- **데이터 관리:** 기기 내부 저장 방식으로 별도 계정 및 기기 간 동기화 기능은 제공하지 않음
- **코드 구조:** 현재 UI와 상태 관리 및 저장 로직이 main.dart에 함께 구성되어 있어 기능 확장 시 분리 가능
- **테스트:** 기본 카운터 예제 기반 위젯 테스트가 남아 있어 실제 체크리스트 기능에 맞춘 테스트 작성 필요
- **개선 계획:** 항목 수정, 날짜별 일정 관리, 카테고리 분류 및 테스트 보강

## 12. 개발 과정

| 단계        | 주요 작업                                       |
| ----------- | ----------------------------------------------- |
| 앱 구성     | Flutter 프로젝트 및 MaterialApp 구성            |
| UI 구현     | 입력창, 추가 버튼 및 체크리스트 카드 구성       |
| 상태 관리   | 할 일 추가, 삭제 및 완료 상태 변경              |
| 기능 개선   | 드래그 앤 드롭 및 순서 변경                     |
| 데이터 저장 | JSON과 SharedPreferences 기반 목록 저장 및 복원 |

---

GitHub: [Check List App](https://github.com/sojung627/checklist-app)
