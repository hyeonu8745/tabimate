# TabiMate: AI와 대화하며 만드는 일본 여행 일정

> 여행 조건과 취향을 대화로 알려 주면, 서버가 실제로 다닐 수 있는 일정을 계산하고 AI가 설명을 붙여 주는 웹 서비스입니다. 일본 19개 도시를 지원합니다.

**포트폴리오 PDF:** [TabiMate 포트폴리오 보기](https://drive.google.com/file/d/1ICQvd5RABT2MeNAZZIbuUAfALq5QmhuA/view?usp=sharing) (백엔드·프론트 전체, 16장)

![플래너 화면](docs/images/planner.jpg)

- 기간: 2026.9 ～ 12 (학기 프로젝트, 1인 개발), 이후 계속 개선 중
- 배포: 개인 PC에서 Cloudflare Tunnel로 직접 배포
- 개발 기록: [TabiMate 개발기 (블로그)](https://jhuhub.tistory.com/category/%EA%B0%9C%EB%B0%9C%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8/TabiMate%20%EA%B0%9C%EB%B0%9C%EA%B8%B0)

| 저장소 | 내용 | 기술 |
|---|---|---|
| [tabimate-backend](https://github.com/hyeonu8745/tabimate-backend) | 일정 계산, API, 데이터베이스 | Java 21, Spring Boot 4, PostgreSQL + PostGIS, Flyway |
| [tabimate-frontend](https://github.com/hyeonu8745/tabimate-frontend) | 화면 | React 19, Vite, Google Maps |

## 주요 기능

- **대화로 일정 만들기:** AI가 음식·분위기·이동 제약을 묻고, 서버가 지역·관광지·식사·이동 시간을 계산합니다.
- **채팅으로 고치기:** "3일차 점심 스시로 바꿔줘" 같은 말을 명령으로 바꿔, 서버가 검사한 뒤 적용합니다.
- **되돌리기:** 고칠 때마다 새 버전으로 저장해 언제든 이전 일정으로 돌아갑니다.
- **여행 정보:** 지도와 대중교통 경로, 교통비와 예산, 날씨와 비 오는 날 대안을 보여 줍니다.

## 일정이 만들어지는 순서

![일정이 만들어지는 순서](docs/images/itinerary_flow.png)

계산은 서버가 하고, AI는 말을 이해하거나 설명을 쓰는 일만 합니다. AI가 낸 결과는 서버가 다시 검사하므로 영업시간이나 이동 시간이 맞지 않는 일정을 걸러 냅니다.

## 시스템 구성과 운영

![시스템 구성](docs/images/architecture.png)

- **배포:** 화면 빌드 결과를 백엔드 JAR에 넣어 한 주소에서 함께 엽니다. 이전 JAR를 남겨 두어 문제가 생기면 되돌립니다.
- **공개 범위:** Cloudflare Tunnel로 공유기 포트를 열지 않고 HTTPS로 공개하며, DB 포트는 서버 PC 안에서만 열립니다.
- **장애 대응:** 오류마다 요청 번호를 보여 주어 로그에서 바로 찾습니다. DB 백업과 복구 절차가 있습니다.

## 해결한 문제

| 문제 | 원인 | 해결 |
|---|---|---|
| 배포한 JAR에 클래스 169개가 빠짐 | 개발 서버를 켠 채 빌드. 파일 크기는 정상처럼 보임 | 클래스 수와 소스 수를 비교하는 등 배포 점검 36개 항목 추가 |
| 일정 되돌리기가 계속 실패 | Hibernate가 만든 제약 18개가 새 값을 막음 | 제약을 지우고, DB 구조는 Flyway로만 변경 |
| 유명 관광지가 일정에 나오지 않음 | 식당이 모인 지역 주변만 수집 | 도시 전체를 격자로 나눠 다시 수집 |

## 만든 방식

코드는 대부분 AI가 작성했습니다(백엔드는 Claude, 화면은 ChatGPT). 저는 기획과 설계 방향을 정하고, AI가 낸 코드를 빌드·테스트·화면 시험으로 확인한 뒤 커밋했으며, 배포와 운영을 맡았습니다.

실행 방법과 자세한 설명은 각 저장소에 있습니다.
