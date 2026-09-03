# 회원가입·로그인 API

**작업일**: 2026-07-31
**관련 PR**: [#5](https://github.com/theTemperatureOfMay/beyond-may-be/pull/5)
**관련 커밋**: `8f2be829` `[FEAT] 닉네임 기반 회원가입/로그인 기능 구현 (#5)`

## 개요

초기에 있던 MBTI/Team 연동 기반 User 모델을 걷어내고, **닉네임 + 4자리 식별코드**
조합만으로 회원을 식별하는 단순한 인증 체계로 새로 구현했습니다.

## 구현 내용

- `POST /api/v1/users/sign-up` — 닉네임으로 회원가입, 서버가 고유한 식별코드를 발급
- `POST /api/v1/users/login` — 닉네임 + 식별코드로 로그인
- `User` 엔티티를 `nickname` + `identificationCode` 두 필드 중심으로 단순화하고
  `(nickname, identification_code)` unique 제약 추가
- 기존 `AuthController`(`/api/auth/login`)를 제거하고 `UserController`
  (`/api/v1/users/*`)로 인증 관련 엔드포인트를 통합
- `UserRepository`에 `existsByNicknameAndIdentificationCode`,
  `findByNicknameAndIdentificationCode` 조회 메서드 추가

## 설계 결정

- 기존에 있던 `Mbti`, `Team` 연관관계는 이 시점에는 아직 붙이지 않고 User를 최소
  단위로 단순화 (이후 성향 검사·코스 기능에서 순차적으로 확장됨)
- 로그인에 비밀번호 대신 서버가 발급한 식별코드를 쓰는 방식을 채택 (닉네임 기반
  가벼운 인증 — 별도 회원 정보 입력 없이 참여 가능하게 하려는 제품 방향과 연결)

## 관련 커밋

- `3f388521` `fix: 코드 포맷 위반 수정 (spotlessJavaCheck)`
