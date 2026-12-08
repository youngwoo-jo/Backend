# 🌱 FarmUs Backend — 조영우 기여 정리

> 이 저장소는 팀 프로젝트 [Farm-uss/Backend](https://github.com/Farm-uss/Backend)를 포크한 것으로,
> **제가 맡은 부분을 정리한 포트폴리오용 문서**입니다. 원본 코드는 팀 저장소에 있습니다.

- **프로젝트:** 작물 원격 관리 스마트팜 서비스 (캡스톤디자인, 팀 5명, 팀 우수작품상)
- **기간:** 2025.12 ~ 2026.06
- **담당:** 백엔드 개발, 팀 공용 서버 구성·운영
- **기술:** Java, Spring Boot, WebClient, PostgreSQL, Docker, Linux, OpenAI API

<br>

## 1. 담당 기능

| 기능 | 내용 | 관련 커밋 |
|---|---|---|
| 스케줄 API | 관수·조명 스케줄 CRUD → 시간 기반·조건 기반 API 분리, 중복 스케줄 검증 추가 | [b1bde9a](https://github.com/Farm-uss/Backend/commit/b1bde9ac50414ff84dedda173c444b667c76c230), [c98fabc](https://github.com/Farm-uss/Backend/commit/c98fabc51fe846dfca630f363585d719a69de4b9) |
| AI 챗봇 | WebClient로 OpenAI Responses API 호출, 응답에서 답변 텍스트만 추출 | [10419ec](https://github.com/Farm-uss/Backend/commit/10419ec2eee8819c67d4038dce48e9f9256c28c4) |
| 대시보드 | 센서 상태·측정값 대시보드 API | [86ed28f](https://github.com/Farm-uss/Backend/commit/86ed28f4b7184e5095856c0e2e7a070ddb134e71) |
| 작물 기준 데이터 | 작물 생육 환경 기준 데이터 추가 | [407661b](https://github.com/Farm-uss/Backend/commit/407661b5acff0331c4f33d367779a9b99baa0496) |
| 로그인 | 카카오 로그인, 자동 로그인 | [ef1eb89](https://github.com/Farm-uss/Backend/commit/ef1eb892d6f671acf27ba2f701ba01c438cd201e), [d3da0c6](https://github.com/Farm-uss/Backend/commit/d3da0c64b7a06b86576dd4f4887d2c4fdcee9824) |

<br>

## 2. AI 챗봇 연동

```
사용자 질문 → Spring Boot (빈 입력 확인) → OpenAI Responses API → 답변 텍스트 추출 → 응답
```

- 사용자가 짧고 바로 이해할 수 있도록 **한국어로 한두 문장 이내로 답하도록 지시**하고, 출력 토큰 상한(300)을 설정했습니다.
- 빈 입력은 외부 API를 호출하기 전에 안내 메시지를 반환합니다.
- 응답에서 `output_text`를 찾지 못하면 "응답을 생성하지 못했습니다."를 반환합니다.

<br>

## 3. 팀 공용 서버 구성·운영

- 집의 공유기에 연결한 **Linux 노트북에 Docker로 PostgreSQL**을 구성했습니다.
- **포트포워딩**으로 팀원들이 외부에서 API에 접속해 기능을 연동하고 테스트할 수 있도록 했습니다.
- **SSH**로 원격 접속해 서버를 관리하고, 코드가 통합될 때마다 변경 사항을 반영했습니다.

### 장애 대응: 재부팅 후 백엔드 반복 재시작

| 단계 | 내용 |
|---|---|
| 현상 | 서버 재부팅 후 백엔드 컨테이너가 반복해서 재시작되며 팀 연동 테스트 중단 |
| 원인 확인 | 컨테이너 상태와 로그를 확인해 DB 컨테이너가 실행되지 않은 것을 확인 |
| 조치 | DB를 먼저 실행한 뒤 백엔드를 재시작해 테스트 재개 |
| 보완 | DB 컨테이너에도 자동 재시작 정책을 적용해 재부팅 후 실행 설정 보완 |

<br>

## 4. 돌아보며

- **배운 점:** 문제가 드러난 기능만이 아니라, 그 기능이 의존하는 구성 요소(DB, 컨테이너)의 상태까지 확인해야 한다는 것을 배웠습니다.
- **다시 한다면:** 백엔드 단위 테스트를 작성하고, 장애 대응 절차와 서버 구성 방법을 문서로 남기겠습니다.
