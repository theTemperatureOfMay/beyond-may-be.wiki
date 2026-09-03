# 팀 탐험 실시간 통신 (Socket.IO) — 구현 후 대체됨

**작업일**: 2026-08-16 ~ 08-17
**관련 커밋**: `1bc94bea` `feat : 팀 탐험 실시간 통신(Socket.IO) 백엔드 구현`,
`3ed80dc9` `merge : main의 k6 성능 테스트 관측 환경을 반영`,
`e952a82c` `style: spotless 포맷 위반 추가 수정`

> ⚠️ **이 구현은 이후 팀 결정으로 제거되고 STOMP 기반으로 재설계됐습니다.**
> 아래 내용은 "한때 이렇게 구현했었다"는 이력이며, 현재 `main`에는 이 코드가 남아있지
> 않습니다. 대체 경위는 이 문서 맨 아래 참고.

## 개요

팀 탐험(코스를 함께 도는 팀원들의 실시간 위치·진행 상황 공유) 기능의 백엔드를
Socket.IO(`netty-socketio`) 기반으로 처음 구현했습니다.

## 구현 내용

- 최소 인증 토큰(opaque token) 체계 도입, `SecurityConfig`를 `denyAll`에서
  `authenticated`로 전환
- REST API: 코스 확정/상세 조회, 팀 합류, 팀원 목록 조회, 탐험 시작, 방문 인증(GPS
  100m 반경 재검증)
- Socket.IO 실시간 이벤트: `visit:confirmed`, `member:progress`,
  `member:location`, `member:joined`, `exploration:state`
- 나의 성향 조회 API 추가
- `docs/adr/0012-team-exploration-realtime-channel.md` 작성 및 관련 문서
  (`mvp.md`, `open-questions.md`, `backend.md`) 갱신

## 왜 나중에 제거됐는가 (ADR-0021)

2026-08-25, 팀원(LJYeon12)이
[ADR-0021](https://github.com/theTemperatureOfMay/beyond-may-be/blob/main/docs/adr/0021-remove-premature-exploration-realtime-implementation.md)로
이 구현을 되돌렸습니다. 사유 요약:

- 팀 탐험 지도 기능은 담당자가 별도로 설계한 계약이 있었는데, 이 구현은 그 계약이
  확정되기 전에 먼저 만들어진 것이었음
- 확정되지 않은 계약 위에 구현을 쌓기보다, 일단 제거하고 새 설계(STOMP 기반)가
  확정된 뒤 다시 구현하는 쪽을 선택
- `netty-socketio` 의존성, 실시간 핸들러·이벤트 DTO·브로드캐스트 코드와
  `GET .../members`, `POST .../start`, `POST .../visits` REST API를 제거
- 단, HTTP opaque 토큰 인증 자체와 `Exploration`/`Visit` 관련 Entity·DB 마이그레이션은
  유지 (데이터 손실 없음), 코스 미리보기·합류 API도 그대로 보존
- 이후 `467b37a4 feat : WebSocket STOMP 인증 기반 설정`(2026-08-28, LJYeon12)로
  STOMP 기반 실시간 계층이 새로 구현됨

## 참고

- 이 기능이 다루던 도메인(성향 조회 API 등)은 [성향 검사
  API](성향-검사-API)와 연결되어 있었음
