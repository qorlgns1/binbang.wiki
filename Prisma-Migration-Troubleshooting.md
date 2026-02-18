# Prisma 마이그레이션 완전 가이드

> 작성일: 2026-02-18
> 공식 문서 참고: https://www.prisma.io/docs/orm/prisma-migrate

---

## 목차

1. [핵심 개념](#1-핵심-개념)
2. [마이그레이션 히스토리 구조](#2-마이그레이션-히스토리-구조)
3. [주요 명령어](#3-주요-명령어)
4. [워크플로우](#4-워크플로우)
5. [실제 겪은 문제와 해결](#5-실제-겪은-문제와-해결)
6. [운영 규칙](#6-운영-규칙)

---

## 1. 핵심 개념

### 마이그레이션이란

Prisma Migrate는 `schema.prisma`(선언적 정의)를 기반으로 SQL 마이그레이션을 자동 생성합니다.
마이그레이션은 DB 스키마 변경사항을 **추적하고 버전 관리**하는 수단입니다.

### 두 가지 소스 오브 트루스

Prisma는 두 곳에서 마이그레이션 상태를 추적합니다.

| 위치 | 역할 |
|------|------|
| `prisma/migrations/` 폴더 | 마이그레이션 파일 (소스 오브 트루스) |
| DB의 `_prisma_migrations` 테이블 | 각 환경의 적용 상태 추적 |

**이 둘이 일치하지 않으면 에러가 발생합니다.** 가장 흔한 문제의 원인입니다.

### 쉐도우 데이터베이스 (Shadow Database)

`prisma migrate dev` 실행 시 Prisma는 내부적으로 **쉐도우 DB**를 생성합니다.

```
기존 마이그레이션을 쉐도우 DB에 재실행
  → 스키마 드리프트 감지
  → schema.prisma와 비교
  → 새 마이그레이션 자동 생성
```

> **주의**: `prisma migrate dev`는 개발 환경 전용입니다. 프로덕션에서는 절대 사용하지 않습니다.

---

## 2. 마이그레이션 히스토리 구조

### 파일 구조

```
prisma/
  ├─ schema.prisma
  └─ migrations/
       ├─ migration_lock.toml          ← DB provider 고정 (수정 금지)
       ├─ 0_current_baseline/
       │    └─ migration.sql           ← 베이스라인 스냅샷
       └─ 20260217115502_add_message_count/
            └─ migration.sql           ← 증분 변경사항
```

### 폴더 명명 규칙

- 자동 생성 시: `YYYYMMDDHHMMSS_<name>` (타임스탬프 순서로 정렬)
- 베이스라인 시: `0_<name>` (알파벳 가장 앞에 위치)

> **⚠️ 중요**: Prisma는 마이그레이션을 **알파벳 오름차순**으로 적용합니다.
> `0_current_baseline` < `0_init` (c < i) → baseline이 먼저 실행됩니다.

### `_prisma_migrations` 테이블

```sql
SELECT migration_name, finished_at IS NOT NULL as applied
FROM _prisma_migrations
ORDER BY started_at;
```

이 테이블이 하는 일:
- 어떤 마이그레이션이 실행됐는지 기록
- 파일이 삭제/수정된 마이그레이션 감지
- `prisma migrate deploy` 시 미적용 마이그레이션만 골라서 실행

---

## 3. 주요 명령어

### `prisma migrate dev` — 개발 환경 전용

스키마 변경 → 마이그레이션 생성 + 적용 + 쉐도우 DB 검증까지 한 번에.

```bash
# 기본 실행
prisma migrate dev

# 마이그레이션 이름 지정
prisma migrate dev --name add_user_profile

# 파일만 생성, 적용은 안 함 (SQL 검토용)
prisma migrate dev --create-only
```

**내부 동작 순서:**
1. 쉐도우 DB에서 기존 마이그레이션 히스토리 재실행
2. 스키마 드리프트 감지 (수정/삭제된 마이그레이션 파일)
3. 대기 중인 마이그레이션을 쉐도우 DB에 적용
4. `schema.prisma` 변경사항으로 새 마이그레이션 SQL 생성
5. 개발 DB에 적용 + `_prisma_migrations` 업데이트

---

### `prisma migrate deploy` — 프로덕션/CI 전용

`_prisma_migrations`에 없는 마이그레이션만 순서대로 적용합니다.

```bash
prisma migrate deploy
```

- 쉐도우 DB 사용 안 함
- 실패한 마이그레이션이 있으면 중단 (다음 마이그레이션 적용 불가)
- 이미 적용된 마이그레이션은 스킵

---

### `prisma migrate status` — 현재 상태 확인

```bash
prisma migrate status
```

출력 예시:
```
3 migrations found in prisma/migrations

Following migrations have not yet been applied:
20260217115502_add_message_count_to_travel_conversation

To apply migrations in production run prisma migrate deploy.
```

---

### `prisma migrate resolve` — DB 기록 수동 조정

SQL을 실제로 실행하지 않고 `_prisma_migrations` 테이블 기록만 변경합니다.

```bash
# 이미 적용된 것으로 표시 (SQL 실행 없음)
prisma migrate resolve --applied "0_current_baseline"

# 실패 상태를 롤백으로 표시 (다음 migrate deploy 실행 가능하게)
prisma migrate resolve --rolled-back "20260217115502_..."
```

> **언제 사용하나?**
> - 기존 DB에 baseline 마이그레이션을 적용 없이 등록할 때
> - 실패한 마이그레이션을 수동으로 해결했을 때

---

### `prisma migrate reset` — 로컬 DB 초기화

**⚠️ 모든 데이터 삭제. 로컬/CI 전용.**

```bash
prisma migrate reset --force
```

- 모든 테이블 DROP
- `_prisma_migrations` 초기화
- 모든 마이그레이션을 처음부터 순서대로 재실행

---

### `prisma migrate diff` — 스키마 비교 및 SQL 생성

두 상태를 비교해서 SQL을 생성합니다. 베이스라인 생성에 활용합니다.

```bash
# 빈 DB → 현재 스키마 기준으로 전체 SQL 생성
prisma migrate diff \
  --from-empty \
  --to-schema-datamodel prisma/schema.prisma \
  --script > prisma/migrations/0_current_baseline/migration.sql
```

---

## 4. 워크플로우

### 개발 환경 — 일반 마이그레이션 추가

```bash
# 1. schema.prisma 수정
# 2. 마이그레이션 생성 + 적용
prisma migrate dev --name <description>
# 3. 생성된 migration.sql 검토
# 4. git commit
```

---

### 프로덕션 배포

```bash
# CI/CD 또는 서버에서
prisma migrate deploy
```

---

### 베이스라이닝 (Baselining) — 기존 DB에 Prisma 도입

이미 운영 중인 DB에 Prisma Migrate를 처음 도입하거나, 마이그레이션 히스토리를 초기화할 때 사용합니다.

```bash
# 1. 현재 스키마 전체를 담은 baseline SQL 생성
prisma migrate diff \
  --from-empty \
  --to-schema-datamodel prisma/schema.prisma \
  --script > prisma/migrations/0_current_baseline/migration.sql

# 2. 기존 DB에는 "이미 적용된 것"으로 등록 (SQL 실행 안 함)
prisma migrate resolve --applied "0_current_baseline"

# 3. 이후 신규 마이그레이션은 정상 적용
prisma migrate deploy
```

**새 환경(fresh DB)에서는:**
```bash
# 처음부터 실행 → 0_current_baseline SQL이 실제로 실행됨
prisma migrate deploy
```

---

### 마이그레이션 스쿼시 (Squashing) — 여러 마이그레이션을 하나로 통합

누적된 마이그레이션이 너무 많아 정리가 필요할 때.

```bash
# 1. 전체 스키마를 담은 squashed 마이그레이션 생성
prisma migrate diff \
  --from-empty \
  --to-schema-datamodel ./prisma/schema.prisma \
  --script > ./prisma/migrations/0_squashed/migration.sql

# 2. 기존 환경(서버)에서 "이미 적용된 것"으로 등록
prisma migrate resolve --applied "0_squashed"

# 3. 기존 마이그레이션 폴더 삭제
rm -rf prisma/migrations/0_init/
rm -rf prisma/migrations/20250204100000_*/
# ... (squash에 포함된 마이그레이션 모두 삭제)

# 4. DB의 _prisma_migrations도 정리
# DELETE FROM _prisma_migrations WHERE migration_name NOT IN ('0_squashed', '새_마이그레이션');
```

> **⚠️ 주의**: 커스텀 SQL (뷰, 트리거, 수동 수정)이 포함된 마이그레이션은 squash 후 수동으로 재추가 필요.

---

### 스키마 드리프트 (Schema Drift) 복구

DB 스키마가 마이그레이션 히스토리와 달라진 상태 (주로 `prisma db push`나 수동 ALTER 사용 후 발생).

```bash
# 방법 1: 수동 변경 무시하고 마이그레이션으로 덮어쓰기
prisma migrate reset

# 방법 2: 수동 변경을 마이그레이션으로 캡처
prisma db pull              # DB → schema.prisma 반영
prisma migrate dev --name introspected_change
```

---

## 5. 실제 겪은 문제와 해결

> 3개 환경(local, development, production) 운영 중 마이그레이션이 꼬인 실제 사례

**발생 경위:**
1. `development`에 대량의 테스트 커밋 → DB 마이그레이션 기록이 쌓임
2. `local`에서 기능 단위 커밋 → 파일 구조와 dev DB 상태가 달라짐
3. `production`에 직접 접속해 `0_current_baseline`을 수동 생성
4. 이 baseline이 git으로 커밋되어 다른 환경에 퍼지며 추가 혼란 발생

---

### 문제 1: 빈 마이그레이션 폴더

**에러:**
```
Error: P3015
Could not find the migration file at migration.sql.
```

**원인:** `prisma migrate dev` 도중 강제 종료되면 폴더만 생기고 `migration.sql`이 없는 상태가 됩니다.

**확인:**
```bash
ls prisma/migrations/20260216224714_public_seo_snapshot/
# 출력 없음 = 빈 폴더

git ls-files --error-unmatch prisma/migrations/20260216224714_public_seo_snapshot/
# "UNTRACKED" = git에도 없음
```

**해결:**
```bash
rm -rf prisma/migrations/20260216224714_public_seo_snapshot/
```

---

### 문제 2: migrations/ 안에 엉뚱한 폴더

**에러:** 동일한 P3015 에러가 빈 폴더 삭제 후에도 반복.

**원인:** `prisma/migrations/docs/` 같은 **마이그레이션과 무관한 폴더**가 있으면 Prisma가 이것도 마이그레이션으로 인식합니다.

```
prisma/migrations/
  ├─ 0_current_baseline/   ✅
  ├─ 20260217115502_.../   ✅
  └─ docs/                 ❌ ← Prisma가 migration.sql을 찾으려 함
       └─ backlog/
```

**확인:**
```bash
for dir in prisma/migrations/*/; do
  echo "$dir: $(ls $dir 2>/dev/null || echo EMPTY)"
done
```

**해결:**
```bash
rm -rf prisma/migrations/docs/
```

> **교훈:** `prisma/migrations/` 안에는 마이그레이션 폴더와 `migration_lock.toml`만 있어야 합니다.

---

### 문제 3: 두 개의 베이스라인 충돌

**에러:**
```
ERROR: relation "User" already exists  (또는 다른 테이블)
```

**원인:** `0_init`과 `0_current_baseline`이 동시에 존재했습니다. Prisma는 알파벳 순서로 적용하므로 `0_current_baseline`(c)이 `0_init`(i)보다 먼저 실행됩니다. baseline이 모든 테이블을 만든 뒤, `0_init`이 같은 테이블을 또 만들려다 충돌합니다.

**해결:**
```bash
# _prisma_migrations 상태 확인
prisma migrate status

# 어느 쪽이 이미 테이블을 만들었는지 파악 후
# 나머지를 --applied로 스킵 처리
prisma migrate resolve --applied "0_init"
```

---

### 문제 4: 마이그레이션 체인 불완전 (테이블 생성 누락)

**에러:**
```
Error: P3018
Migration: 20260217115502_add_message_count_to_travel_conversation
Database error: ERROR: relation "TravelConversation" does not exist
```

**원인:** `TravelConversation` 테이블이 `0_current_baseline`에만 있었고, numbered migration 체인에는 이 테이블을 **생성하는 마이그레이션이 없었습니다.** baseline이 `--applied`로만 등록되고 SQL이 실제로 실행되지 않아 테이블이 존재하지 않았습니다.

**확인:**
```bash
grep -r "CREATE TABLE.*TravelConversation" prisma/migrations/ --include="*.sql" -l
# 결과가 0_current_baseline만 나오면 체인 불완전
```

**해결:** 마이그레이션 체인을 `0_current_baseline` 하나로 스쿼시합니다. baseline이 모든 테이블을 포함하므로, 이후에는 baseline에 없는 변경사항만 마이그레이션으로 추가합니다.

---

### 문제 5: 환경 간 `_prisma_migrations` 불일치

**증상:** 로컬은 정상인데 서버에서 에러, 또는 반대 상황.

**원인:** 각 환경의 DB 상태가 달랐습니다.

| 환경 | `_prisma_migrations` 상태 |
|------|--------------------------|
| local | `0_current_baseline` Applied, 나머지 미적용 |
| development | 26개 개별 마이그레이션 Applied, baseline 미기록 |
| production | baseline Applied (via `--applied`), 일부만 Applied |

**진단:**
```bash
# 각 환경에서 실행
prisma migrate status

# 또는 DB 직접 조회
docker exec <container> psql -U postgres -d <db> -c \
  "SELECT migration_name, finished_at IS NOT NULL as applied
   FROM _prisma_migrations ORDER BY started_at;"
```

**해결 — 환경별 `_prisma_migrations` 정리:**
```sql
-- 최종 마이그레이션만 남기고 나머지 삭제
DELETE FROM _prisma_migrations
WHERE migration_name NOT IN (
  '0_current_baseline',
  '20260217115502_add_message_count_to_travel_conversation'
);
```

그 후:
```bash
prisma migrate deploy
# → _prisma_migrations에 없는 마이그레이션만 실행됨
```

---

### 최종 해결: 스쿼시로 완전 정리

**결과:** 27개 마이그레이션 → 2개

```
이전:                           이후:
0_init                          0_current_baseline     ← 전체 스키마 스냅샷
20250204100000_...              20260217115502_...     ← 이후 유일한 변경
... (25개)
```

**3개 환경 모두 적용 순서:**
1. 파일 정리 (로컬에서 불필요한 폴더 삭제 후 커밋 + 푸시)
2. 각 서버 SSH 접속 → DB `_prisma_migrations` 정리
3. `prisma migrate deploy` 실행
4. `prisma migrate status` → `Database schema is up to date!` 확인

---

## 6. 운영 규칙

| 규칙 | 이유 |
|------|------|
| `prisma db push` 사용 금지 | 마이그레이션 기록 없이 스키마 변경 → 추적 불가, 팀 공유 불가 |
| 배포된 마이그레이션 파일 수정/삭제 금지 | `_prisma_migrations`와 불일치 → 에러 |
| `migrations/` 안에 마이그레이션 외 다른 폴더 금지 | Prisma가 마이그레이션으로 인식해 에러 발생 |
| 베이스라인은 하나만 유지 | 알파벳 순서 충돌로 테이블 중복 생성 시도 |
| `prisma migrate reset`은 로컬/CI 전용 | 모든 데이터 삭제 → 프로덕션에서 절대 사용 금지 |
| `prisma migrate dev`는 개발 환경 전용 | 쉐도우 DB가 필요하고, 프로덕션 DB에 위험 |
| 마이그레이션 커밋 전 반드시 검토 | 자동 생성 SQL에 의도치 않은 DROP/ALTER 포함될 수 있음 |

---

## 빠른 참조 — 치트시트

```bash
# 현재 상태 확인
prisma migrate status

# 개발 환경: 마이그레이션 생성 + 적용
prisma migrate dev --name <description>

# 프로덕션 배포
prisma migrate deploy

# 마이그레이션 "완료"로 표시 (SQL 실행 없음)
prisma migrate resolve --applied "<migration_name>"

# 마이그레이션 "실패"로 표시
prisma migrate resolve --rolled-back "<migration_name>"

# 로컬 DB 초기화 (데이터 전부 삭제)
PRISMA_USER_CONSENT_FOR_DANGEROUS_AI_ACTION="yes" prisma migrate reset --force

# 현재 스키마 전체를 SQL로 출력 (베이스라인 생성용)
prisma migrate diff \
  --from-empty \
  --to-schema-datamodel prisma/schema.prisma \
  --script > prisma/migrations/0_current_baseline/migration.sql
```

---

## Prisma 필수 개념 가이드

> 참고: https://www.prisma.io/docs
> 추가일: 2026-02-18

---

### 7. Prisma ORM 전체 구조

Prisma는 3개의 독립된 도구로 구성된다.

| 도구 | 역할 |
|------|------|
| **Prisma Schema** | DB 연결 설정 + 데이터 모델 선언 (단일 소스 오브 트루스) |
| **Prisma Client** | 자동 생성되는 타입 안전 쿼리 빌더 |
| **Prisma Migrate** | 스키마 변경을 SQL 마이그레이션으로 변환/적용 |

작동 흐름:
```
schema.prisma 수정
  → prisma migrate dev  (마이그레이션 생성 + DB 적용)
  → prisma generate     (Prisma Client 재생성)
  → 코드에서 타입 안전 쿼리 사용
```

---

### 8. Prisma Schema 완전 이해

#### 파일 구조 — 3개 블록

```prisma
// 1. datasource: DB 연결 정보
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// 2. generator: 생성할 클라이언트 지정
generator client {
  provider = "prisma-client-js"
}

// 3. model: 데이터 모델 (= DB 테이블)
model User {
  id    Int    @id @default(autoincrement())
  email String @unique
}
```

#### 스칼라 타입

| Prisma 타입 | PostgreSQL 타입 | 용도 |
|------------|----------------|------|
| `Int` | INTEGER | 정수 |
| `String` | TEXT | 문자열 |
| `Boolean` | BOOLEAN | 참/거짓 |
| `DateTime` | TIMESTAMP | 날짜/시간 |
| `Json` | JSONB | JSON 데이터 |
| `Float` | DOUBLE PRECISION | 실수 |
| `BigInt` | BIGINT | 큰 정수 |
| `Decimal` | DECIMAL | 정밀 소수 |
| `Bytes` | BYTEA | 바이너리 |

#### 타입 수정자

```prisma
name   String    // 필수 (NOT NULL)
name   String?   // 선택적 (NULL 허용)
tags   String[]  // 배열
```

#### 필드 어노테이션

```prisma
model Post {
  id        Int      @id @default(autoincrement())  // PK + 자동 증가
  uuid      String   @id @default(uuid())           // UUID PK
  email     String   @unique                        // 유니크 제약
  createdAt DateTime @default(now())               // 생성 시간 자동
  updatedAt DateTime @updatedAt                    // 수정 시간 자동
  dbField   String   @map("db_column_name")        // DB 컬럼명 매핑
  bio       String   @db.Text                      // DB 네이티브 타입
}
```

#### 모델 레벨 어노테이션

```prisma
model UserProfile {
  firstName String
  lastName  String
  email     String

  @@id([firstName, lastName])        // 복합 PK
  @@unique([firstName, lastName])    // 복합 유니크
  @@index([email])                   // 인덱스
  @@map("user_profiles")             // 테이블명 매핑
}
```

#### Enum

```prisma
model User {
  role Role @default(USER)
}

enum Role {
  USER
  ADMIN
  MODERATOR
}
```

---

### 9. 관계(Relations) 정의

#### 1:N (일대다) — 가장 흔한 패턴

```prisma
model User {
  id    Int    @id @default(autoincrement())
  posts Post[]  // 관계 필드 (DB 컬럼 없음)
}

model Post {
  id       Int  @id @default(autoincrement())
  author   User @relation(fields: [authorId], references: [id])
  authorId Int  // 실제 FK 컬럼
}
```

- `fields`: 이 모델에서 FK 역할을 하는 필드
- `references`: 상대 모델에서 참조하는 필드 (보통 PK)
- `Post[]`는 DB 컬럼이 아닌 Prisma 관계 필드 (가상)

#### 1:1 (일대일)

```prisma
model User {
  id      Int      @id @default(autoincrement())
  profile Profile?
}

model Profile {
  id     Int  @id @default(autoincrement())
  user   User @relation(fields: [userId], references: [id])
  userId Int  @unique  // @unique 필수 — 1:1 보장
}
```

#### N:N (다대다) — Implicit (중간 테이블 자동)

```prisma
model Post {
  tags Tag[]
}

model Tag {
  posts Post[]
}
// Prisma가 _PostToTag 중간 테이블 자동 생성
```

#### N:N — Explicit (중간 테이블 직접 정의)

```prisma
// 중간 테이블에 추가 필드가 필요할 때
model PostTag {
  post      Post     @relation(fields: [postId], references: [id])
  postId    Int
  tag       Tag      @relation(fields: [tagId], references: [id])
  tagId     Int
  createdAt DateTime @default(now())  // 추가 필드

  @@id([postId, tagId])
}
```

#### Referential Actions (참조 작업)

부모 레코드 삭제/수정 시 자식 레코드 처리 방식.

```prisma
model Post {
  author   User @relation(fields: [authorId], references: [id],
                          onDelete: Cascade, onUpdate: Cascade)
  authorId Int
}
```

| Action | 의미 |
|--------|------|
| `Cascade` | 부모 삭제 시 자식도 삭제 |
| `Restrict` | 자식이 있으면 부모 삭제 거부 |
| `SetNull` | 부모 삭제 시 FK를 NULL로 (FK가 optional이어야 함) |
| `NoAction` | DB에 위임 (기본값) |
| `SetDefault` | 기본값으로 설정 |

---

### 10. Prisma Client 쿼리 완전 가이드

#### PrismaClient 인스턴스 — 싱글톤 필수

```typescript
// lib/prisma.ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient };

export const prisma =
  globalForPrisma.prisma ?? new PrismaClient({ log: ["error"] });

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
```

> Next.js 개발 서버는 HMR(Hot Module Reload) 시 모듈을 재실행한다.
> `global`에 저장하지 않으면 PrismaClient 인스턴스가 계속 새로 생성되어 연결 수 초과 에러 발생.

#### CRUD 메서드 전체

```typescript
// 단일 조회 (없으면 null)
const user = await prisma.user.findUnique({ where: { id: 1 } });

// 단일 조회 (없으면 에러)
const user = await prisma.user.findUniqueOrThrow({ where: { id: 1 } });

// 첫 번째 일치
const user = await prisma.user.findFirst({ where: { role: "ADMIN" } });

// 전체/조건 조회
const users = await prisma.user.findMany({
  where: { role: "USER" },
  orderBy: { createdAt: "desc" },
  skip: 0,
  take: 20,
  select: { id: true, email: true },
});

// 생성
const user = await prisma.user.create({
  data: { email: "alice@example.com", name: "Alice" },
});

// 수정
const user = await prisma.user.update({
  where: { id: 1 },
  data: { name: "Bob" },
});

// upsert (있으면 수정, 없으면 생성)
const user = await prisma.user.upsert({
  where: { email: "alice@example.com" },
  update: { name: "Alice Updated" },
  create: { email: "alice@example.com", name: "Alice" },
});

// 삭제
await prisma.user.delete({ where: { id: 1 } });

// 다건 수정
await prisma.user.updateMany({
  where: { role: "USER" },
  data: { verified: true },
});

// 다건 삭제
await prisma.user.deleteMany({ where: { createdAt: { lt: cutoff } } });

// 카운트
const count = await prisma.user.count({ where: { role: "ADMIN" } });
```

#### Where 필터 연산자

```typescript
await prisma.post.findMany({
  where: {
    title: { contains: "prisma" },          // LIKE '%prisma%'
    title: { startsWith: "intro" },         // LIKE 'intro%'
    title: { endsWith: ".md" },             // LIKE '%.md'
    views: { gt: 100 },                     // > 100
    views: { gte: 100 },                    // >= 100
    views: { lt: 1000 },                    // < 1000
    views: { lte: 1000 },                   // <= 1000
    status: { in: ["DRAFT", "PUBLISHED"] }, // IN (...)
    status: { notIn: ["DELETED"] },         // NOT IN (...)
    author: { is: null },                   // IS NULL
    author: { isNot: null },                // IS NOT NULL

    // 복합 조건
    AND: [{ published: true }, { views: { gt: 50 } }],
    OR: [{ title: { contains: "a" } }, { title: { contains: "b" } }],
    NOT: { deleted: true },
  },
});
```

#### Select vs Include

```typescript
// select: 원하는 필드만 (관계 포함 가능)
const user = await prisma.user.findUnique({
  where: { id: 1 },
  select: {
    email: true,
    posts: {
      select: { title: true, createdAt: true },
      where: { published: true },
      orderBy: { createdAt: "desc" },
      take: 5,
    },
  },
});

// include: 모든 스칼라 필드 + 관계 추가
const user = await prisma.user.findUnique({
  where: { id: 1 },
  include: { posts: true },
});

// ❌ select와 include 동시 사용 불가
```

#### 관계 쓰기 — Nested Writes

```typescript
// 함께 생성 (create)
await prisma.user.create({
  data: {
    email: "alice@example.com",
    posts: {
      create: [{ title: "첫 번째 포스트" }, { title: "두 번째 포스트" }],
    },
  },
});

// 기존 레코드 연결 (connect)
await prisma.post.update({
  where: { id: 1 },
  data: { author: { connect: { id: 7 } } },
});

// 연결 해제 (disconnect)
await prisma.post.update({
  where: { id: 1 },
  data: { author: { disconnect: true } },
});

// connectOrCreate: 있으면 연결, 없으면 생성
await prisma.post.create({
  data: {
    title: "새 포스트",
    tags: {
      connectOrCreate: {
        where: { name: "prisma" },
        create: { name: "prisma" },
      },
    },
  },
});
```

#### 원자적 업데이트

```typescript
// increment / decrement / multiply / divide / set
await prisma.post.update({
  where: { id: 1 },
  data: {
    views: { increment: 1 },
    score: { multiply: 2 },
  },
});
```

---

### 11. 트랜잭션

#### Sequential 트랜잭션 — 독립 쿼리 묶음

```typescript
const [postCount, commentCount] = await prisma.$transaction([
  prisma.post.count(),
  prisma.comment.count(),
]);
```

#### Interactive 트랜잭션 — 결과 기반 로직

```typescript
const result = await prisma.$transaction(async (tx) => {
  // tx는 PrismaClient와 동일한 API
  const sender = await tx.account.update({
    where: { id: senderId },
    data: { balance: { decrement: amount } },
  });

  if (sender.balance < 0) {
    throw new Error("잔액 부족"); // throw하면 전체 롤백
  }

  return tx.account.update({
    where: { id: receiverId },
    data: { balance: { increment: amount } },
  });
});
```

**트랜잭션 옵션:**

```typescript
await prisma.$transaction(async (tx) => { ... }, {
  maxWait: 5000,   // 트랜잭션 획득 대기 시간 (기본 2000ms)
  timeout: 10000,  // 트랜잭션 실행 제한 시간 (기본 5000ms)
});
```

**주의사항:**
- 트랜잭션 안에서 외부 API 호출, 느린 쿼리 금지 → deadlock 유발
- `throw`하면 자동 롤백, 정상 반환하면 커밋
- 트랜잭션 안에서는 `prisma` 대신 반드시 `tx` 사용

---

### 12. Prisma 사용 시 흔한 실수 모음

#### 실수 1: Next.js에서 PrismaClient 매번 생성

```typescript
// ❌ 잘못된 예 — 요청마다 새 인스턴스 생성
export async function GET() {
  const prisma = new PrismaClient();
  return prisma.user.findMany();
}

// ✅ 올바른 예 — 싱글톤 import
import { prisma } from "@/lib/prisma";
export async function GET() {
  return prisma.user.findMany();
}
```

#### 실수 2: findUnique에 unique하지 않은 필드 사용

```typescript
// ❌ name은 @unique가 아니므로 에러
await prisma.user.findUnique({ where: { name: "Alice" } });

// ✅ @id 또는 @unique 필드만 사용 가능
await prisma.user.findUnique({ where: { id: 1 } });
await prisma.user.findFirst({ where: { name: "Alice" } }); // 여러 건 중 첫 번째
```

#### 실수 3: select + include 동시 사용

```typescript
// ❌ 컴파일 에러
await prisma.user.findMany({ select: { id: true }, include: { posts: true } });

// ✅ select 안에서 관계 포함
await prisma.user.findMany({ select: { id: true, posts: true } });
```

#### 실수 4: 트랜잭션 안에서 `prisma` 사용

```typescript
// ❌ tx 대신 prisma 사용 → 트랜잭션 밖에서 실행됨
await prisma.$transaction(async (tx) => {
  await prisma.user.update(...); // 잘못됨
});

// ✅ tx 사용
await prisma.$transaction(async (tx) => {
  await tx.user.update(...);
});
```

#### 실수 5: `prisma migrate dev`를 프로덕션에서 실행

```bash
# ❌ 프로덕션에서 절대 금지
prisma migrate dev

# ✅ 프로덕션은 deploy만
prisma migrate deploy
```

#### 실수 6: `prisma generate` 없이 배포

```bash
# 스키마 변경 후 generate 없이 배포하면 타입 불일치
# ✅ 항상 세트로 실행
prisma migrate deploy
prisma generate
```
