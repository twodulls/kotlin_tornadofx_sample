# Active On / Off — TornadoFX Sample

환경(dev/stage/prod)과 대상 오브젝트를 선택하고, ID 목록을 입력해 Active 상태를 On/Off 처리하는 Kotlin 데스크탑 GUI 샘플 애플리케이션입니다.

---

## 실행 환경

| 항목 | 버전 |
|------|------|
| OS | macOS |
| IDE | IntelliJ IDEA |
| JDK | 1.8 |
| Kotlin | 1.7.22 |
| TornadoFX | 1.7.17 |
| Build | Maven |

---

## 프로젝트 구조

```
src/main/kotlin/com/example/demo/
├── app/
│   ├── MyApp.kt            # 앱 진입점 (App 클래스 및 main 함수)
│   └── Styles.kt           # 전역 CSS 스타일 정의
├── controller/
│   └── ParamController.kt  # ID 문자열을 리스트로 파싱하는 컨트롤러
└── view/
    └── MainView.kt         # 메인 화면 UI
```

---

## 주요 기능

- **Environment 선택** — `dev` / `stage` / `prod` 중 선택 (ComboBox)
- **Test-Object 선택** — Object 1 / 2 / 3 중 선택 (RadioButton)
- **ID 입력** — 세미콜론(`;`)으로 구분된 ID 목록 입력 (TextField)
- **Active 상태 선택** — `On` / `Off` 선택 (ComboBox)
- **Proceed** — 선택한 파라미터를 콘솔에 출력
- **Exit** — 애플리케이션 종료

---

## 실행 방법

```bash
mvn clean compile exec:java -Dexec.mainClass="com.example.demo.app.MyAppKt"
```

또는 IntelliJ에서 `MyApp.kt`의 `main` 함수를 직접 실행합니다.

---

## 참고 사항

- TornadoFX는 **JDK 1.8** 에서만 정상 동작합니다.
- IntelliJ에서 TornadoFX 플러그인 설치 후 사용을 권장합니다.

### TornadoFX 현황

TornadoFX는 사실상 **유지보수가 중단된 프레임워크**입니다.

- 마지막 공식 릴리즈: **1.7.20 (2019년)**
- GitHub 저장소의 활동이 거의 없으며 신규 기능 개발 및 버그 수정이 이루어지지 않음
- Kotlin 최신 버전과의 호환성 문제가 지속적으로 발생 (JPS 플러그인 버전 충돌 등)
- 기반 기술인 JavaFX 역시 JDK 11부터 별도 분리되어 생태계가 위축됨
- 커뮤니티 규모가 작아 문제 발생 시 해결 레퍼런스를 찾기 어려움

### 대체 방안

새로운 Kotlin 데스크탑 개발에는 **Compose Multiplatform** 사용을 권장합니다.

| 항목 | TornadoFX | Compose Multiplatform |
|------|-----------|-----------------------|
| 유지보수 | 사실상 중단 | JetBrains 공식 지원 (활발) |
| 지원 플랫폼 | Desktop only (JavaFX 기반) | Desktop / Android / iOS / Web |
| UI 패러다임 | 명령형 (Imperative) | 선언형 (Declarative) |
| Kotlin 호환성 | 버전 충돌 빈번 | Kotlin과 함께 발전 |
| 커뮤니티 | 소규모 | 빠르게 성장 중 |

**마이그레이션 참고:**
- [Compose Multiplatform 공식 문서](https://www.jetbrains.com/compose-multiplatform/)
- [Compose for Desktop 시작 가이드](https://github.com/JetBrains/compose-multiplatform#compose-multiplatform)

---

## Screenshot

<img width="200" alt="앱 실행 화면 1" src="https://user-images.githubusercontent.com/25242202/105573390-9b80eb80-5da0-11eb-8f62-255455116567.png">

<img width="563" alt="앱 실행 화면 2" src="https://user-images.githubusercontent.com/25242202/105573421-cff4a780-5da0-11eb-8e57-6f8d39ac9255.png">
