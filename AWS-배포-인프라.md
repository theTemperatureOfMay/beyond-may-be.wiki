# AWS 배포 인프라 (Terraform + ECS Fargate + CI/CD)

**작업 기간**: 2026-08-06 ~ 2026-08-24
**관련 커밋**: `cb19bc06` `[FEAT] AWS 배포 인프라 구축 (Terraform + ECS Fargate + CI/CD)`,
`8ea398d5` `[Chore] 배포 환경변수 설정`, `1240fbb7` `chore : GROQ_API_KEY를 SSM Parameter
Store로 관리하도록 Terraform 반영`, `5e0a9668` `chore : 한국관광공사 TourAPI 키·base URL을
배포 환경에 선반영`

## 개요

로컬에서만 돌던 Spring Boot 앱을 Terraform으로 AWS에 배포 가능하도록 인프라 전체를
구성하고, main 브랜치 push 시 자동 배포되는 CI/CD 파이프라인을 구축했습니다.

## 구현 내용

### Terraform 리소스 (`terraform/main.tf` 및 하위 모듈)

- `module "network"` — VPC/서브넷
- `aws_security_group.alb`, `aws_security_group.ecs` — ALB/ECS 보안 그룹
- `module "ecr"` — 컨테이너 이미지 저장소
- `module "rds"` — PostgreSQL 인스턴스 (`db.t4g.micro`)
- `module "ssm"` — Parameter Store (DB 비밀번호, 외부 API 키 등 민감값 관리)
- `module "alb_ecs"` — ALB + ECS Fargate 서비스
- `module "iam"` — 태스크 실행 역할 등

### 컨테이너/빌드

- `Dockerfile`, `.dockerignore` 추가 (멀티스테이지 빌드)
- `application-prod.yml` 추가 (배포 환경 프로파일 분리)
- `db/migration/V1__baseline.sql` — Flyway 베이스라인 마이그레이션

### CI/CD (`.github/workflows/deploy.yml`)

- `main` push 또는 `workflow_dispatch` 트리거
- `test` job → `deploy` job 순서로 실행 (테스트 통과해야 배포)
- OIDC 기반 AWS 자격 증명(장기 액세스 키 미사용)
- ECR 이미지 빌드·푸시 → ECS 서비스 업데이트

### 환경변수/비밀값 관리 (후속 chore 커밋)

- `GROQ_API_KEY`(코스 챗봇용)를 SSM Parameter Store로 이관
- 한국관광공사 TourAPI 키·base URL을 배포 환경에 선반영

## 설계 결정 / 참고

- 비밀값은 코드·워크플로우에 직접 넣지 않고 SSM Parameter Store로 일원화
- `AGENTS.md` 규칙상 `main` 병합·push는 운영 자동 배포를 트리거하므로, 이 인프라가
  있는 한 이후의 모든 `main` merge는 곧 배포 승인으로 취급해야 함
- 실제 운영 중에는 RDS·ECS가 꺼져 있는 시점이 있었음(2026-09-02 기준 확인) — 배포나
  데모 전에는 `aws rds describe-db-instances`, `aws ecs describe-services`로 상태를
  먼저 확인하는 습관이 필요
