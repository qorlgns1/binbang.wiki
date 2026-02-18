# Prisma 마이그레이션 트러블슈팅 가이드

> 작성일: 2026-02-18
> 실제 겪은 문제와 해결 과정을 기록한 문서입니다.

---

## 배경

`local → development → production` 3단계 환경을 운영하면서 마이그레이션이 꼬인 사례입니다.

**발생 경위:**
1. `development` 서버에 대량의 테스트 커밋을 진행하며 마이그레이션 기록이 쌓임
2. `local`에서 기능 단위로 커밋하며 마이그레이션 파일 구조가 달라짐
3. `production` 서버에 직접 접속해 `0_current_baseline` 마이그레이션을 수동 생성
4. `0_current_baseline`이 git 커밋되어 나머지 환경에도 퍼지며 추가 혼란 발생

---

## 문제 1: 빈 마이그레이션 폴더

### 증상

```
Error: P3015
Could not find the migration file at migration.sql.
Please delete the directory or restore the migration file.
```

### 원인

`prisma migrate dev` 실행 중 강제 종료되거나 실패하면, 폴더는 생성되지만 `migration.sql`이 없는 빈 폴더가 남습니다.

```
prisma/migrations/
  └─ 20260216224714_public_seo_snapshot/   ← migration.sql 없음!
```

Prisma는 `migrations/` 디렉토리 내 **모든 폴더**에 `migration.sql`이 있어야 한다고 가정합니다.

### 확인 방법

```bash
ls prisma/migrations/20260216224714_public_seo_snapshot/
# 출력이 없으면 빈 폴더

git ls-files --error-unmatch prisma/migrations/20260216224714_public_seo_snapshot/
# "UNTRACKED" → git에 없는 로컬 전용 폴더
```

### 해결

```bash
# git에 추적되지 않는 빈 폴더라면 그냥 삭제
rm -rf prisma/migrations/20260216224714_public_seo_snapshot/
```

---

## 문제 2: migrations/ 폴더 안에 엉뚱한 디렉토리

### 증상

```
Error: P3015
Could not find the migration file at migration.sql.
```

분명히 빈 폴더를 삭제했는데 같은 에러가 반복됨.

### 원인

`prisma/migrations/` 안에 `docs/`, `scripts/` 같은 **마이그레이션과 무관한 폴더**가 존재했습니다. Prisma는 이 폴더들도 마이그레이션으로 인식하고 `migration.sql`을 찾으려 합니다.

```
prisma/migrations/
  ├─ 0_current_baseline/
  ├─ 20260217115502_.../
  └─ docs/          ← Prisma가 마이그레이션으로 인식!
       └─ backlog/
```

### 확인 방법

```bash
# migrations 폴더 내 모든 항목 나열
for dir in prisma/migrations/*/; do
  echo "$dir: $(ls $dir 2>/dev/null || echo EMPTY)"
done
```

### 해결

```bash
rm -rf prisma/migrations/docs/
```

> **교훈:** `prisma/migrations/` 안에는 마이그레이션 폴더와 `migration_lock.toml`만 있어야 합니다.

---

## 문제 3: 두 개의 베이스라인이 공존 (알파벳 순서 충돌)

### 증상

```bash
pnpm --filter @workspace/db exec prisma migrate deploy
# → "relation already exists" 에러
```

또는

```bash
prisma migrate status
# 28개의 미적용 마이그레이션이 있다고 표시되지만 DB엔 이미 테이블이 존재
```

### 원인

`0_init`과 `0_current_baseline`이 동시에 존재했습니다.

```
prisma/migrations/
  ├─ 0_current_baseline/   ← c
  ├─ 0_init/               ← i
  └─ ...
```

**Prisma는 마이그레이션을 알파벳 순서로 적용합니다.** `c < i` 이므로 `0_current_baseline`이 먼저 실행됩니다. 이 baseline이 모든 테이블을 생성한 뒤, `0_init`이 같은 테이블을 다시 만들려다 충돌합니다.

### 핵심 원칙

> Prisma migrations 폴더 내 **베이스라인은 하나만 존재**해야 합니다.

### 해결

`_prisma_migrations` 테이블을 확인해 어떤 baseline이 실제로 적용됐는지 파악 후, 나머지 하나를 `--applied`로 표시합니다.

```bash
# 0_current_baseline이 실제로 실행된 경우 → 0_init을 skip 처리
prisma migrate resolve --applied "0_init"

# 반대의 경우
prisma migrate resolve --applied "0_current_baseline"
```

---

## 문제 4: 마이그레이션 체인 불완전 (특정 테이블 생성 마이그레이션 누락)

### 증상

```
Error: P3018
Migration name: 20260217115502_add_message_count_to_travel_conversation
Database error: ERROR: relation "TravelConversation" does not exist
```

`20260217115502`는 `TravelConversation` 테이블에 컬럼을 추가하는 마이그레이션인데, 테이블 자체가 없다는 에러.

### 원인

`TravelConversation` 테이블이 오직 `0_current_baseline/migration.sql` 에만 존재하고, `0_init` + numbered migrations 체인에는 이 테이블을 **생성하는 마이그레이션이 없었습니다.**

즉, `0_current_baseline`은 `--applied`로 등록만 되고 SQL이 실제로 실행되지 않아서 테이블이 만들어지지 않은 것입니다.

### 확인 방법

```bash
# TravelConversation이 어느 migration에서 생성되는지 확인
grep -r "CREATE TABLE.*TravelConversation" prisma/migrations/ --include="*.sql" -l
```

### 해결

**근본 해결**: 마이그레이션 체인을 `0_current_baseline` 하나로 통합합니다. baseline이 모든 테이블을 포함하므로 이후 마이그레이션은 baseline에 없는 변경사항만 담으면 됩니다.

---

## 문제 5: 환경 간 `_prisma_migrations` 테이블 불일치

### 증상

로컬에서는 `prisma migrate status`가 정상인데, 서버에서 `prisma migrate deploy` 에러 발생. 또는 반대 상황.

### 원인

각 환경의 PostgreSQL `_prisma_migrations` 테이블 상태가 다릅니다.

| 환경 | `_prisma_migrations` 상태 |
|------|--------------------------|
| local | `0_current_baseline` Applied, 나머지 미적용 |
| development | 26개 개별 마이그레이션 Applied, baseline 미기록 |
| production | baseline Applied (via `--applied`), 일부 마이그레이션 Applied |

파일시스템의 마이그레이션 폴더와 DB의 `_prisma_migrations` 기록이 맞지 않으면 에러 발생.

### 확인 방법

```bash
# 각 환경에서 실행
prisma migrate status

# 또는 DB에서 직접 확인
docker exec <db-container> psql -U postgres -d <db-name> -c \
  "SELECT migration_name, finished_at IS NOT NULL as applied FROM _prisma_migrations ORDER BY started_at;"
```

### 해결: `prisma migrate resolve`

SQL을 실제로 실행하지 않고 `_prisma_migrations`에 기록만 추가/제거합니다.

```bash
# 이미 DB에 적용된 마이그레이션을 "완료"로 표시
prisma migrate resolve --applied "0_current_baseline"

# 실패 상태로 남은 마이그레이션을 "롤백"으로 표시
prisma migrate resolve --rolled-back "20260217115502_..."
```

---

## 최종 해결: 마이그레이션 스쿼시 (Squash)

### 목표

27개 마이그레이션 → 2개로 통합

```
이전:                          이후:
0_init                         0_current_baseline  ← 전체 스키마 스냅샷
20250204100000_...             20260217115502_...  ← 이후 유일한 변경사항
20250204120000_...
... (24개 더)
20260216224714_...
20260217115502_...
```

### 절차

#### 1단계: baseline 생성 (이미 있다면 내용 확인)

현재 스키마 전체를 담은 `0_current_baseline/migration.sql`이 필요합니다.

```bash
# 현재 DB → SQL 생성 (신규 환경 기준)
prisma migrate diff \
  --from-empty \
  --to-schema-datamodel prisma/schema.prisma \
  --script > prisma/migrations/0_current_baseline/migration.sql
```

#### 2단계: baseline 이후 필요한 마이그레이션 파악

```bash
# baseline에 없는 변경사항을 가진 마이그레이션 확인
grep -r "CREATE TABLE\|ALTER TABLE\|CREATE INDEX" prisma/migrations/0_current_baseline/migration.sql | sort > /tmp/baseline_objects.txt
grep -r "CREATE TABLE\|ALTER TABLE\|CREATE INDEX" prisma/migrations/20260217115502_.../migration.sql | sort > /tmp/target_objects.txt
diff /tmp/baseline_objects.txt /tmp/target_objects.txt
```

#### 3단계: 파일 정리

```bash
# baseline에 포함된 마이그레이션 폴더 삭제
rm -rf prisma/migrations/0_init/
rm -rf prisma/migrations/20250204100000_.../
# ... (baseline 이전 모든 마이그레이션)
```

#### 4단계: 각 환경 DB `_prisma_migrations` 정리

```bash
# 2개만 남기고 나머지 삭제 (DB에 직접 실행)
DELETE FROM _prisma_migrations
WHERE migration_name NOT IN (
  '0_current_baseline',
  '20260217115502_add_message_count_to_travel_conversation'
);
```

#### 5단계: 신규 환경에서 적용 확인

```bash
# DB가 완전히 비어있는 경우
prisma migrate reset --force
# 결과: 0_current_baseline → 20260217115502 순서로 정상 적용

# 기존 DB가 있는 경우 (테이블은 있지만 _prisma_migrations 비어있음)
prisma migrate resolve --applied "0_current_baseline"
prisma migrate deploy
```

---

## 핵심 명령어 치트시트

```bash
# 현재 상태 확인
prisma migrate status

# 마이그레이션 "완료"로 표시 (SQL 실행 없음)
prisma migrate resolve --applied "<migration_name>"

# 마이그레이션 "실패"로 표시
prisma migrate resolve --rolled-back "<migration_name>"

# 로컬 DB 초기화 (로컬/CI 전용, 데이터 전부 삭제)
PRISMA_USER_CONSENT_FOR_DANGEROUS_AI_ACTION="yes" prisma migrate reset --force

# 새 마이그레이션 생성 (개발 환경 전용)
prisma migrate dev --name <migration_name>

# 프로덕션 배포 (실패한 마이그레이션 있으면 중단)
prisma migrate deploy
```

---

## 규칙 및 주의사항

| 규칙 | 이유 |
|------|------|
| `prisma db push` 사용 금지 | 마이그레이션 기록 없이 스키마 변경 → 추적 불가 |
| 배포된 마이그레이션 파일 삭제 금지 | `_prisma_migrations`에 기록은 있는데 파일 없으면 에러 |
| `migrations/` 안에 마이그레이션 폴더 외 다른 폴더 금지 | Prisma가 마이그레이션으로 인식해 에러 |
| 베이스라인은 하나만 유지 | 알파벳 순서 충돌 방지 |
| 스쿼시 전 반드시 모든 환경 DB 상태 확인 | 환경별 `_prisma_migrations` 차이로 인한 충돌 방지 |
