# 쉼표

**함께 타는 사람의 몸과 마음을 챙기는 차량 앱.**
차가 앞길의 급커브·과속방지턱·가다 서다를 미리 읽어 동승자가 멀미에 대비하게 하고, 도착하면 오늘 이동을 한 줄로 남기며 잠깐 쉬어 가게 합니다.

현대차그룹 차량용 앱 개발 공모전(Pleos Playground SDK) 출품작 · 2026.10–11 · 팀 프로젝트(2인), 차량 앱·폰 앱·백엔드 개발과 배포 전담

<p align="center"><img src="docs/images/driving.gif" width="720" alt="주행 중 멀미 위험도가 길에 따라 바뀌는 차량 앱 화면"></p>

[시연 영상 (1분 55초)](docs/media/shwimpyo_demo.mp4) · [백엔드 저장소](https://github.com/HyunPer/BE)

![Pleos Connect 에뮬레이터에서 실행 중인 쉼표 차량 앱](docs/images/emulator_live.jpg)

## 왜 만들었나

차멀미는 길이 구불구불해지고 나서야 알아차립니다. 그때는 이미 늦습니다. 그런데 차는 내비 경로로 2km 앞의 급커브와 과속방지턱을 알고 있고, 브레이크와 핸들 신호로 지금 얼마나 흔들리는지도 압니다.

쉼표는 이 정보를 "미리 대비"와 "잠깐의 쉼"으로 바꿉니다. 차량을 제어하지 않고 차량 상태 조회만 씁니다. 멀미 위험도는 의학적 진단이 아니라 대비를 돕는 신호입니다.

## 화면

| 대기 (주간 · 야간) | 주행 중 (주간 · 야간) |
| --- | --- |
| ![](docs/images/car_waiting.jpg) | ![](docs/images/car_care.jpg) |
| ![](docs/images/car_waiting_night.jpg) | ![](docs/images/car_care_night.jpg) |

| 도착 요약 | 30초 숨 고르기 |
| --- | --- |
| ![](docs/images/car_arrival.jpg) | ![](docs/images/car_breathing.jpg) |

폰 앱: 가입 · 홈(어두운·밝은 모드) · 기록 · 가족

![폰 앱 화면](docs/images/phone_screens.jpg)

## 무엇을 하나

| 때 | 차량 앱 (Pleos Connect) | 폰 앱 |
| --- | --- | --- |
| 처음 | 연결 코드 6자리 표시 | 닉네임으로 가입 → 코드 입력으로 가족 연결, 가족마다 멀미 민감도·쉬는 방식 저장 |
| 탑승 | 운전석 착석 + P단을 감지해 트립 자동 시작 | — |
| 주행 중 | 멀미 위험도(0–100)와 이유("2km 안 급커브 4곳"), 가족이 고른 방식으로 쉬기 권유, 위험이 높으면 다음 휴게소 거리 | — |
| 도착 | 이동·막힘 시간, 급커브 수, 최고 위험도 요약, 정차 중 30초 숨 고르기 | "오늘 이동 어땠나요?" 기분 하나 + 한 줄 체크인, 이번 주 요약 |

## 구조

```mermaid
flowchart LR
    subgraph Car["차량 (Pleos Connect · Android Automotive)"]
        SDK["Vehicle SDK<br/>착석 · 기어 · 브레이크 · 핸들 각도"]
        NAVI["NaviHelper<br/>회전 안내 · 주의 구간 · 도착"]
        TM["TripMonitor<br/>신호 수집 · 트립 수명"]
        RISK["MotionRiskModel<br/>멀미 위험도 0–100"]
        VUI["차량 화면<br/>Jetpack Compose"]
        SDK --> TM
        NAVI --> TM
        TM --> RISK --> VUI
    end
    subgraph Phone["폰 앱 (Android)"]
        PUI["가입 · 연결 · 컨디션<br/>체크인 · 이번 주 요약"]
    end
    subgraph Server["백엔드 (Spring Boot · Kotlin)"]
        API["REST API<br/>/api/v1 · /vehicle-api/v1"]
        DB[("PostgreSQL")]
        API --> DB
    end
    TM -->|"트립 시작 · 종료 요약"| API
    API -->|"가족 컨디션"| RISK
    PUI <-->|"페어링 · 트립 · 체크인"| API
```

| 모듈 | 내용 |
| --- | --- |
| `vehicle-app` | 차량 앱. 연결·대기·주행·도착 화면, 트립 모니터(`care/TripMonitor`), 탑승 감지(`sdk/BoardingTrigger`) |
| `phone-app` | 폰 앱. 가입·차량 연결·홈·기록·가족·내 컨디션 |
| `core-api` | 서버 API 클라이언트(Retrofit)와 모델, 멀미 위험도(`care/MotionRisk`), 이번 주 요약(`care/WeeklyInsight`). 순수 Kotlin이라 PC에서 테스트 |
| `core-android` | 토큰 보관(Android Keystore AES-GCM + DataStore) |
| `core-ui` | 공용 화면 부품(Pleos 차량 렌더 이미지) |

## 고민한 것

**1. 차가 아는 정보로 멀미를 "미리" 알리기**
멀미 위험도는 앞으로의 길(NaviHelper 회전 안내에서 2km 안 급커브·U턴·회전교차로, 주의 구간의 과속방지턱·내리막)과 지금의 흔들림(최근 3분 브레이크 빈도, 1분 핸들 각도 변화량), 이동 시간을 더해 계산합니다. 항목마다 상한(급커브 40, 턱 20, 가다 서다 20, 구불길 20, 장시간 10)을 둬서 신호 하나로 점수가 튀지 않게 했습니다. 마지막에 함께 탄 가족 중 멀미를 가장 잘 타는 사람 기준으로 배율을 곱합니다. 화면에는 숫자만이 아니라 점수를 올린 이유를 항목별 막대로 보여 줍니다.

**2. 운전을 방해하지 않는 화면**
주행 중에는 큰 숫자 하나와 한 줄 상태, 짧은 권유만 둡니다. 버튼은 P단(정차)일 때만 보이고, 출발하면 읽기만 하는 화면이 됩니다. 숫자를 읽지 않아도 상태가 전해지도록, 바탕에 번지는 빛이 위험도 색(초록·주황·빨강)을 따라 바뀝니다. 주간·야간 모두 본문 글자 대비를 4.5:1 이상으로 맞췄습니다.

**3. 사용자가 아무것도 누르지 않아도 시작되기**
서드파티 앱은 시동과 함께 자동 실행될 수 없습니다. 그래서 앱이 떠 있는 동안 운전석 착석과 P단 신호를 함께 감지해 트립을 한 번만 시작하고(`BoardingTrigger`), 도착은 NaviHelper의 목적지 도착 신호로 받습니다. SDK가 없는 일반 에뮬레이터에서도 앱이 뜨고, 그때는 시간 기반으로만 계산합니다.

**4. 한 화면 설계로 여러 차량 화면 규격 맞추기**
화면은 가로 1280dp 기준으로 그리고, Pleos Connect 에뮬레이터의 앱 영역(약 1680×1210dp, 실측)처럼 세로 여유가 큰 화면에서는 `Density`를 키워 글자와 여백을 함께 확대합니다(최대 1.6배). 가로 와이드, 세로 여유가 큰 가로, 세로 화면마다 배치를 바꿉니다.

**5. 에뮬레이터 없이 검증하기**
화면은 Robolectric + Roborazzi로 실제 에뮬레이터 규격(1680×1210dp)과 와이드·세로 규격에서 PNG로 그려 확인합니다. 멀미 위험도·트립 모니터·API 클라이언트는 단위 테스트로, 가입부터 체크인까지 전체 흐름은 실제 서버를 상대로 E2E 테스트로 확인합니다(FE 48개 · BE 15개 테스트). 내비 경로 안내를 걸기 어려운 에뮬레이터를 위해, 디버그 빌드에는 실제 신호와 같은 계산 경로를 타는 1분짜리 자동 시연("가족 나들이")을 넣었습니다.

**6. 보안과 배포**
토큰은 Android Keystore(AES-GCM)로 암호화해 저장하고, HTTP는 디버그 빌드에서만 허용합니다. 서버는 내가 멤버가 아닌 차량을 404로 응답해 존재 여부를 드러내지 않고, 오류는 RFC 9457 ProblemDetail로 통일했습니다. 릴리스 APK가 접속할 HTTPS 서버는 Docker + Render(PostgreSQL)로 배포했습니다.

## 기술 스택

| 영역 | 사용 |
| --- | --- |
| 차량 앱 | Kotlin, Jetpack Compose, Pleos Vehicle SDK 2.3.2 · NaviHelper 3.0.5, Android Automotive(API 34) |
| 폰 앱 | Kotlin, Jetpack Compose, ViewModel · StateFlow, DataStore, Android Keystore |
| 공통 | Retrofit · OkHttp · kotlinx.serialization, Coroutines |
| 백엔드 | Kotlin, Spring Boot 4 (Web MVC · Data JPA · Validation), springdoc-openapi, H2(로컬) · PostgreSQL(배포) |
| 테스트 | JUnit, Robolectric, Roborazzi(화면 캡처), MockMvc, E2E |
| 빌드·배포 | Gradle 9 · AGP 9, Docker, Render |

## 실행

1. 서버: [BE 저장소](https://github.com/HyunPer/BE)에서 `./gradlew bootRun`(JDK 21, 포트 8090)
2. 차량 앱: Pleos Connect Emulator(v2.1.0, API 34)를 띄우고 `./gradlew :vehicle-app:installDebug`
3. 폰 앱: 일반 폰 에뮬레이터(API 34)에 `./gradlew :phone-app:installDebug`
4. 폰에서 가입 → 차량 화면의 연결 코드 입력 → 차량 앱 "지금 출발"(또는 Virtual Console에서 운전석 착석 + 기어 P) → 디버그 빌드 시연 패널의 **▶ 가족 나들이** → 도착 → 폰에서 체크인

| 항목 | 값 |
| --- | --- |
| 차량 앱 | minSdk 28, targetSdk 34. 개발·검증은 Pleos Connect Emulator v2.1.0(2560×1440px, 160dpi) |
| 폰 앱 | Android 9(API 28) 이상 |
| 빌드 | JDK 17 이상, Gradle 9.8.2(Wrapper 포함), AGP 9.4.1(내장 Kotlin 2.3.21) |
| SDK 저장소 | `https://nexus-playground.pleos.ai/repository/maven-releases/` (settings.gradle.kts에 설정됨) |
| 서버 주소 | 기본 `http://10.0.2.2:8090/`. 실기기는 `-Ppleos.apiBaseUrl=http://<PC IP>:8090/`, 릴리스는 `pleos.releaseApiBaseUrl`(HTTPS) |

## 테스트

```bash
./gradlew :core-api:test
./gradlew :vehicle-app:testDebugUnitTest :phone-app:testDebugUnitTest
PLEOS_E2E_BASE_URL=http://localhost:8090/ ./gradlew :core-api:test --tests '*EndToEnd*'
```

화면 캡처는 `vehicle-app/build/screens/`, `phone-app/build/screens/`에 PNG로 남습니다.

## 문서

- [에뮬레이터 세팅·시연·실측](docs/EMULATOR_QA.md)
- [데모 녹화(자동 시연 "가족 나들이")](docs/DEMO.md)
- [안드로이드 스튜디오에서 백엔드 연동하기](docs/BACKEND_GUIDE.md)
- [릴리스 APK 빌드·서명](docs/RELEASE.md) · 공모전 제출본은 `apk/` 폴더

릴리스 APK가 접속하던 데모 서버는 공모전 기간에만 운영했습니다. 직접 실행하려면 위 순서대로 로컬 서버를 띄워 주세요.
