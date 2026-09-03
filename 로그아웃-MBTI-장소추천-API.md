# 로그아웃·MBTI 유형별 장소 추천 API

**작업일**: 2026-08-26
**관련 커밋**: `3aa284fd` `[FEAT] 로그아웃, MBTI 유형별 장소 추천 API 추가`

## 개요

인증 토큰을 무효화하는 로그아웃 API와, 성향 타입(THINKER/FOODIE/ARTIST/
REMEMBERER)에 맞는 장소를 무작위로 추천해주는 API를 추가했습니다.

## 구현 내용

### 로그아웃 — `POST /api/v1/users/logout`

- `Authorization: Bearer {token}` 헤더에서 토큰을 추출해 `AuthTokenService.revoke()`
  호출로 무효화
- 응답은 `ApiResponse<Void>`(성공만 반환, 별도 payload 없음)

### MBTI 유형별 장소 추천 — `GET /api/v1/places/recommendations?type={THINKER|FOODIE|ARTIST|REMEMBERER}`

- `PlaceRepository.findByTravelMbtiTypeAndActiveTrue(type)`으로 해당 성향의
  활성 장소를 모두 조회한 뒤 셔플하고 상위 6개(`RECOMMENDATION_COUNT`)만 반환
- 응답은 장소 상세 응답(`PlaceDtos.DetailResponse`)과 동일한 형태의 목록

## 참고

- 여기서 쓰는 성향 타입은 [성향 검사 API](성향-검사-API)에서 회원가입 시 계산해
  저장한 값과 같은 `TravelPreferenceType` enum을 공유합니다.
- 이 엔드포인트의 saved example이 이후 [코스 조회 응답 summary 필드
  추가](코스-summary-필드-추가) 작업에서, 코스 관련 응답들과 필드 형태를 맞추는
  기준(레퍼런스)으로 쓰였습니다.
