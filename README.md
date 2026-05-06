# Running App

Running App은 러닝 활동 기록, 챌린지, 트레이닝 플랜을 제공하는 풀스택 러닝 애플리케이션입니다. Spring Boot 백엔드, React 웹 프론트엔드, SwiftUI iOS 앱, Redis 캐싱, 비동기 이벤트 처리, k6 성능 테스트와 배포 문서를 함께 포함합니다.

## 문제 의식

러닝 서비스는 활동 저장 뒤 사용자 레벨, 챌린지 진행률, 플랜 진행 상태가 함께 바뀝니다. 이 저장소는 활동 저장 응답과 후속 계산을 분리하기 위해 Spring Event 기반 비동기 처리를 사용하고, 조회 성능을 위해 Redis 캐싱과 캐시 워밍 스케줄러를 구성합니다.

## 주요 기능

- 회원가입, 로그인, JWT 인증
- 러닝 활동 생성, 목록, 상세, 삭제
- 주간/월간/전체 활동 요약과 통계
- 챌린지 목록, 추천, 참여, 진행률 조회
- 트레이닝 플랜 목록, 추천, 시작, 주차별 스케줄 조회
- 활동 완료 이벤트 기반 사용자 레벨, 챌린지, 플랜 진행률 갱신
- Redis 캐싱과 캐시 워밍 스케줄러
- Bucket4j 기반 rate limiting
- Actuator, Prometheus, 비즈니스 메트릭
- React/Vite 웹 프론트엔드
- SwiftUI iOS 앱과 HealthKit/CoreLocation 연동 코드
- k6 부하 테스트와 성능 비교 문서

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Backend | Java 17, Spring Boot 3.3.5, Spring Web, Spring Security |
| Data / Cache | Spring Data JPA, H2, PostgreSQL, Redis |
| Async / Resilience | Spring Events, `@Async`, Spring Retry, Bucket4j |
| Observability | Actuator, Micrometer Prometheus, structured logging |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, Leaflet |
| iOS | SwiftUI, HealthKit, CoreLocation |
| Test / Perf | JUnit 5, MockMvc, k6, JaCoCo |
| Infra | Docker Compose, Nginx 설정 예시, deployment docs |

## 구조

```text
.
├── src/main/java/com/runningapp/   # Spring Boot 백엔드
│   ├── controller/                 # Auth, Activity, Challenge, Plan API
│   ├── service/                    # 도메인 서비스
│   ├── event/                      # 활동 이벤트와 listener
│   ├── scheduler/                  # 집계, 챌린지, 캐시 워밍
│   ├── security/                   # JWT 인증
│   └── config/                     # Redis, metrics, rate limit, async 등
├── frontend/                       # React 웹 앱
├── ios/                            # SwiftUI iOS 앱
├── docs/                           # 사용법, 성능, 배포 문서
├── k6/                             # 부하 테스트와 결과 JSON
└── docker-compose.yml
```

## 실행 방법

백엔드 기본 설정은 H2를 사용합니다. Redis 캐시를 함께 확인하려면 Redis를 실행한 뒤 애플리케이션을 시작합니다.

```bash
docker compose up -d postgres redis
./gradlew bootRun
```

전체 컨테이너 실행은 다음 명령을 사용합니다.

```bash
docker compose up --build
```

테스트와 커버리지 리포트는 Gradle로 실행합니다.

```bash
./gradlew test
./gradlew jacocoTestReport
```

웹 프론트엔드는 `frontend/`에서 실행합니다.

```bash
cd frontend
npm install
npm run dev
```

iOS 앱은 Xcode에서 `ios/RunningApp/RunningApp.xcodeproj`를 열어 실행합니다. 위치 권한과 HealthKit capability 설정은 `ios/README.md`에 정리되어 있습니다.

## API 요약

| 영역 | 대표 경로 |
| --- | --- |
| 인증 | `POST /api/auth/signup`, `POST /api/auth/login`, `GET /api/auth/me` |
| 활동 | `GET/POST /api/activities`, `GET/DELETE /api/activities/{id}` |
| 활동 통계 | `GET /api/activities/summary`, `GET /api/activities/stats` |
| 챌린지 | `GET /api/challenges`, `POST /api/challenges/{id}/join` |
| 플랜 | `GET /api/plans`, `POST /api/plans/{id}/start` |
| 운영 | `/actuator/health`, `/actuator/prometheus`, `/swagger-ui.html` |

## 성능과 운영 문서

- Redis 캐싱으로 조회 API 응답 시간을 70~86% 단축한 기록이 `docs/PERFORMANCE.md`와 `docs/PERFORMANCE-COMPARISON.md`에 정리되어 있습니다.
- k6 100 VU 기준 처리량을 약 29% 끌어올린 비교 결과를 성능 문서와 `k6/` 결과 JSON으로 남겼습니다.
- 활동 저장 후 레벨, 챌린지, 플랜 진행률 계산을 Spring Event 기반 비동기 처리로 분리해 사용자 응답 경로와 후속 계산 경로를 나눴습니다.

- `docs/PERFORMANCE.md`: 성능 개선 기록
- `docs/PERFORMANCE-COMPARISON.md`: baseline/optimized 비교
- `docs/DEPLOY_NCP.md`: NCP 배포 절차
- `docs/USAGE_GUIDE.md`: API 사용 흐름
- `docs/PROJECT_OVERVIEW.md`: 프로젝트 개요
- `frontend/README.md`: 웹 프론트엔드 실행
- `ios/README.md`: iOS 실행과 권한 설정

## 참고 사항

- 루트 README에서는 현재 운영 중인 외부 URL을 단정하지 않습니다. 배포 절차와 설정은 `docs/`에 있는 문서를 기준으로 확인합니다.
- `k6/`에는 baseline, async event, Redis caching, compression 관련 결과 JSON과 테스트 스크립트가 함께 들어 있습니다.
