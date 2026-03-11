# CLAUDE.md — FamilyInsta

AI 어시스턴트(Claude 등)가 이 프로젝트를 이해하고 기여하기 위한 가이드입니다.

---

## 프로젝트 개요

**FamilyInsta**는 가족 구성원끼리 사진과 추억을 공유하는 비공개 소셜 플랫폼입니다.
Instagram과 유사한 UX를 가족 전용으로 제공하는 것을 목표로 합니다.

> 이 문서는 코드베이스가 성장함에 따라 지속적으로 업데이트되어야 합니다.

---

## 현재 상태

- 레포지토리 초기화 완료, 코드베이스 구축 예정
- 브랜치 전략: `main` (프로덕션), `dev` (개발 통합), `claude/*` (AI 작업 브랜치)

---

## 기술 스택 (예정)

> 스택이 확정되면 이 섹션을 업데이트하세요.

| 레이어 | 기술 |
|--------|------|
| 프론트엔드 | (예: Next.js / React Native) |
| 백엔드 | (예: Node.js + Express / FastAPI) |
| 데이터베이스 | (예: PostgreSQL + Prisma) |
| 스토리지 | (예: AWS S3 / Cloudflare R2) |
| 인증 | (예: NextAuth / Supabase Auth) |
| 배포 | (예: Vercel / Railway) |

---

## 레포지토리 구조 (예정)

```
FamilyInsta/
├── CLAUDE.md              # 이 파일
├── README.md              # 사용자용 문서
├── .env.example           # 환경 변수 템플릿
├── package.json           # 의존성 및 스크립트
│
├── src/
│   ├── app/               # Next.js App Router (또는 pages/)
│   │   ├── (auth)/        # 인증 관련 라우트
│   │   ├── (feed)/        # 피드 관련 라우트
│   │   └── api/           # API 라우트 핸들러
│   │
│   ├── components/        # 재사용 가능한 UI 컴포넌트
│   │   ├── ui/            # 기본 UI 요소 (버튼, 입력 등)
│   │   ├── feed/          # 피드 관련 컴포넌트
│   │   └── layout/        # 레이아웃 컴포넌트
│   │
│   ├── lib/               # 유틸리티 및 헬퍼
│   │   ├── auth.ts        # 인증 설정
│   │   ├── db.ts          # 데이터베이스 클라이언트
│   │   └── storage.ts     # 파일 스토리지 유틸
│   │
│   ├── hooks/             # 커스텀 React 훅
│   ├── types/             # TypeScript 타입 정의
│   └── styles/            # 전역 스타일
│
├── prisma/                # DB 스키마 및 마이그레이션 (Prisma 사용 시)
│   ├── schema.prisma
│   └── migrations/
│
└── tests/                 # 테스트 파일
    ├── unit/
    └── e2e/
```

---

## 개발 워크플로우

### 환경 설정

```bash
# 의존성 설치
npm install

# 환경 변수 설정
cp .env.example .env.local
# .env.local 파일을 편집하여 값 입력

# 데이터베이스 마이그레이션 (Prisma 사용 시)
npx prisma migrate dev

# 개발 서버 시작
npm run dev
```

### 주요 스크립트

```bash
npm run dev        # 개발 서버 (http://localhost:3000)
npm run build      # 프로덕션 빌드
npm run start      # 프로덕션 서버 시작
npm run lint       # ESLint 실행
npm run typecheck  # TypeScript 타입 검사
npm run test       # 테스트 실행
npm run test:e2e   # E2E 테스트 실행
```

---

## 코딩 컨벤션

### 일반 원칙

- **언어**: TypeScript 사용 (any 타입 금지)
- **포맷**: Prettier 자동 포맷 (저장 시 적용)
- **린트**: ESLint 규칙 준수 (경고도 수정)
- **커밋**: Conventional Commits 형식 사용

### 커밋 메시지 형식

```
<type>(<scope>): <한국어 또는 영어 설명>

feat(feed): 무한 스크롤 기능 추가
fix(auth): 로그인 토큰 만료 처리 수정
refactor(storage): 이미지 업로드 로직 분리
docs: CLAUDE.md 업데이트
```

타입: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `style`

### 컴포넌트 작성 규칙

- 컴포넌트는 `PascalCase` 파일명 사용
- 각 컴포넌트는 단일 책임 원칙 준수
- Props 타입은 인터페이스로 명시적 정의
- 서버 컴포넌트 우선, 클라이언트 컴포넌트는 필요 시에만 `"use client"` 선언

### API 설계 원칙

- RESTful 또는 tRPC 방식 통일
- 에러 응답: `{ error: string, code: string }` 형태
- 성공 응답: `{ data: T, message?: string }` 형태
- 인증이 필요한 엔드포인트는 미들웨어로 일괄 처리

---

## 핵심 도메인 모델 (예정)

```
User (사용자)
  - id, name, email, avatarUrl
  - familyId (가족 그룹)

Family (가족 그룹)
  - id, name, inviteCode
  - members: User[]

Post (게시물)
  - id, authorId, familyId
  - mediaUrls: string[]
  - caption, createdAt

Comment (댓글)
  - id, postId, authorId, content

Reaction (반응/좋아요)
  - id, postId, authorId, type
```

---

## 환경 변수

`.env.example` 파일을 참조하세요. 주요 변수:

```bash
# 데이터베이스
DATABASE_URL=

# 인증
NEXTAUTH_SECRET=
NEXTAUTH_URL=

# 파일 스토리지
STORAGE_BUCKET=
STORAGE_ACCESS_KEY=
STORAGE_SECRET_KEY=

# 기타
NEXT_PUBLIC_APP_URL=
```

> 절대로 `.env.local` 또는 실제 시크릿 값을 커밋하지 마세요.

---

## 보안 주의사항

- 모든 API 엔드포인트에서 인증 및 권한 검증 필수
- 파일 업로드 시 타입/크기 검증 (이미지만 허용, 최대 10MB)
- 가족 그룹 데이터는 해당 가족 구성원만 접근 가능
- SQL 인젝션 방지: ORM 사용, 원시 쿼리 금지
- XSS 방지: 사용자 입력 항상 이스케이프 처리

---

## AI 어시스턴트를 위한 지침

이 레포지토리에서 작업 시 다음을 따르세요:

1. **브랜치**: 항상 `claude/` 접두사 브랜치에서 작업
2. **코드 변경 전**: 관련 파일을 먼저 읽고 기존 패턴 파악
3. **과도한 추상화 금지**: 현재 필요한 것만 구현
4. **타입 안전성**: TypeScript 타입을 항상 명시적으로 정의
5. **테스트**: 새 기능 추가 시 기본 테스트 포함
6. **한국어 우선**: 주석, 커밋 메시지, 문서는 한국어 허용
7. **이 파일 업데이트**: 코드베이스 구조 변경 시 CLAUDE.md도 함께 업데이트

---

## 관련 문서

- [README.md](./README.md) — 프로젝트 소개 및 설치 가이드
- [prisma/schema.prisma](./prisma/schema.prisma) — 데이터베이스 스키마 (생성 후)
- [.env.example](./.env.example) — 환경 변수 목록 (생성 후)

---

*마지막 업데이트: 2026-03-11*
