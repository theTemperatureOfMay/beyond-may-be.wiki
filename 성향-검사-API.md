# 성향 검사 질문 조회 API와 회원가입 점수 반영

**작업일**: 2026-08-07
**관련 커밋**: `dbe74db6` `[FEAT] 성향 검사 질문 조회 API와 회원가입 점수 반영`

## 개요

사용자의 여행 성향(THINKER/FOODIE/ARTIST/REMEMBERER)을 판정하기 위한 질문 목록
조회 API를 만들고, 회원가입 시 그 응답 점수를 받아 성향 타입을 계산해 저장하도록
확장했습니다.

## 구현 내용

### 성향 검사 질문 조회

- `GET /api/v1/preference-tests/questions` — 활성화된 질문과 보기 목록 조회
- `PreferenceTestService.getQuestions()`가 `Question`(활성 질문)과
  `QuestionOption`(질문별 보기, `displayOrder` 순 정렬)을 조회해 질문 ID 기준으로
  그룹핑 후 응답 조립

### 회원가입 시 점수 → 성향 타입 산출

- `POST /api/v1/users/sign-up` 요청에 `thinkerScore`, `foodieScore`, `artistScore`,
  `remembererScore` 4개 점수 필드 추가
- `UserService.resolvePreferenceType()`이 네 점수 중 최고점 유형을 성향 타입으로
  결정 (동점일 경우 `THINKER > FOODIE > ARTIST > REMEMBERER` 우선순위 적용)
- 점수가 전부 `null`이면 성향 타입도 `null` (성향 검사를 건너뛴 회원가입 허용)
- 응답(`UserSignUpResponseDto`)에 산출된 `preferenceType` 포함

## 관련 커밋

- `ab603184` `feat : 성향 검사 질문 조회 API와 회원가입 점수 반영` (feature 브랜치
  원본 커밋, 위 머지 커밋에 통합됨)

## 참고

- 이 성향 타입(`TravelPreferenceType`)은 이후 [로그아웃·MBTI 유형별 장소 추천
  API](로그아웃-MBTI-장소추천-API)와 [코스 수정·코스 챗봇 API](코스-수정-코스챗봇-API)에서
  장소의 `travelMbtiType`과 매칭하는 데 그대로 재사용됩니다.
