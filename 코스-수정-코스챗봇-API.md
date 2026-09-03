# 코스 수정·코스 챗봇 API

**작업일**: 2026-08-23
**관련 커밋**: `66ea3663` / `e02d9dfd` `feat : 코스 수정·코스 챗봇 API 구현`,
`bd509d0f` `style : spotlessJavaCheck 포맷 위반 수정 및 로컬 실행 환경 정비`,
`52b83ed7` `style : spotlessJavaCheck 실제 위반 수정(CI 로그 diff 기준)`,
`6711fbdb` `docs : ADR 번호 충돌 해소(0013 -> 0014)`,
`267c84ce` `chore : Gradle 데몬 JVM을 21로 고정(daemon-jvm 툴체인)`
**관련 ADR**: [ADR-0014 코스 편집 챗봇 상태 소유권](https://github.com/theTemperatureOfMay/beyond-may-be/blob/main/docs/adr/0014-course-edit-chatbot-state-ownership.md)
(작업 당시 번호는 0013, 이후 충돌 해소로 0014로 변경됨)

## 개요

확정 전(DRAFT) 코스를 사용자가 직접 수정하거나, AI 챗봇에게 자연어로 수정을
요청해 미리보기 후 적용할 수 있는 기능 전체를 구현했습니다.

## 구현 내용

### 1. 직접 코스 수정 — `PUT /api/v1/courses/{courseId}/places`

- 순서 변경·삭제·추가를 지원하는 순수 CRUD (Groq 미사용). 요청 `places` 배열이
  코스의 최종 상태 전체를 대체하며, 배열에서 빠진 장소는 삭제로 취급
- 검증: 소유자·DRAFT 상태 확인, 중복 `placeId`, 여행 기간별 최소 장소 수, day
  범위, (day, visitOrder) 슬롯 중복
- 코스에 없던 새 `placeId`도 실제 `places` 테이블에 있으면 추가 가능 (없으면
  `COURSE_PLACE_NOT_FOUND`)
- 새로 추가된 장소의 `estimatedStayMinutes`는 기본 60분, 기존 장소는 이전 값 유지

### 2. DRAFT 코스 조회 — `GET /api/v1/courses/{courseId}/draft`

- 소유자 인증이 필요한 별도 엔드포인트
- 기존 `GET /api/v1/courses/{courseId}`(CONFIRMED 전용, 인증 없는 공개 공유
  미리보기)는 그대로 유지

### 3. 코스 챗봇 (AI 코스 수정 요청)

- `POST /api/v1/courses/{courseId}/chat`: 자유 텍스트(최대 150자)를 Groq에 보내
  코스 재배치 미리보기(`COURSE_REVISION`) 또는 실제 활성 장소 중에서만 고른
  추천(`ADD_RECOMMENDATION`)을 반환. DB에 저장하지 않는 stateless 미리보기이며
  `Course.aiRevisionCount`로 2회 제한 (초과 시 `COURSE_AI_REVISION_LIMIT_EXCEEDED`)
- `POST /api/v1/courses/{courseId}/chat/apply`: 미리보기(`proposedPlaces`)를 실제로
  저장. 검증 로직은 직접 수정(1번)과 동일하게 재사용

### 4. 추천 장소 추가 — `POST /api/v1/courses/{courseId}/places/{placeId}`

- 챗봇이 추천한 장소를 추가하면 Groq에게 기존 코스 전체 + 새 장소를 다시 보내
  동선을 재배치받아 즉시 저장 (미리보기 단계 없음)
- `aiRevisionCount`와 무관하게 동작 (3번의 텍스트 요청 횟수 제한과 분리)

### 5. `GroqCourseChatClient` 신뢰성 개선 (실사용 테스트 중 발견한 문제 수정)

- 장소 간 실제 이동 거리(Haversine, 기존 `GeoDistanceCalculator` 재사용)를 서버가
  미리 계산해 `distancesMeters`로 프롬프트에 포함 — 이전에는 좌표만 주고 모델이
  직접 암산해 부정확했음
- 응답의 일자별 장소 목록을 숫자 배열 대신 콤마 구분 문자열로 받도록 변경
  (예: `"103,101,102,2"`) — 모델이 숫자 배열을 쓸 때 콤마를 빠뜨리고 자릿수를
  이어붙이는 실패가 재현되어, 더 안정적인 형식으로 전환 (숫자 배열 하위 호환도 유지)
- 응답 검증 실패·파싱 실패 시 최대 2회까지 자동 재시도
- 실패 시 로그에 기대 `placeId` 집합과 Groq 원본 응답 전체를 남기도록 강화
- `CoursePlace` 저장 시 IDENTITY 전략으로 인한 즉시 INSERT가, 아직 flush되지 않은
  삭제와 충돌하는 문제를 `coursePlaceRepository.flush()` 추가로 해결
  (`deleteByCourseId` → `flush` → `saveAll` 순서를 회귀 테스트로 고정)

## 설계 결정 (ADR-0014)

- 코스 편집 되돌리기(undo) 이력은 백엔드가 갖지 않고 프런트엔드 로컬 상태로 소유
- 챗봇 미리보기는 stateless — 서버는 미리보기 자체를 저장하지 않음
- DRAFT 조회는 소유자 전용 별도 엔드포인트로, 공개 공유 미리보기(CONFIRMED)와 분리

## 후속 작업

- 이 API들의 응답에서 `travelMbtiType`·`summary` 필드 일관성 문제가 발견되어
  [코스 조회 응답 summary 필드 추가](코스-summary-필드-추가)에서 정리함
