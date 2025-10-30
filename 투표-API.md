<html>
<body>
<!--StartFragment--><html><head></head><body><h1>주민 투표 API 명세서</h1>
<h2>📌 개요</h2>
<p>주민 투표 시스템은 아파트 입주민들이 다양한 안건에 대해 투표를 진행하고 참여할 수 있는 기능을 제공합니다.</p>
<h3>기술 스택</h3>
<ul>
<li><strong>Backend</strong>: Node.js + TypeScript + Express</li>
<li><strong>Database</strong>: TypeORM + PostgreSQL</li>
<li><strong>Validation</strong>: Zod</li>
<li><strong>Style</strong>: 함수형 프로그래밍</li>
<li><strong>Test</strong>: Jest + Supertest</li>
</ul>
<hr>
<h2>🗂️ API 엔드포인트 목록</h2>
<h3>1️⃣ 투표 관련 (Polls)</h3>

Method | Endpoint | 설명 | 권한
-- | -- | -- | --
POST | /api/polls | 투표 생성 | 관리자
GET | /api/polls | 투표 목록 조회 | 전체
GET | /api/polls/:pollId | 투표 상세 조회 | 전체
PATCH | /api/polls/:pollId | 투표 수정 | 관리자
DELETE | /api/polls/:pollId | 투표 삭제 | 관리자


<hr>
<h2>🔒 권한 체계</h2>
<h3>관리자 (ADMIN)</h3>
<ul>
<li>✅ 투표 생성, 수정, 삭제</li>
<li>✅ 모든 투표 조회</li>
<li>✅ 동 제한 없이 투표 참여 가능</li>
<li>✅ 진행 중인 투표의 득표 수 확인 가능</li>
<li>✅ 스케줄러 수동 실행</li>
</ul>
<h3>입주민 (USER)</h3>
<ul>
<li>✅ 자신이 투표권자인 투표만 조회</li>
<li>✅ 투표 참여 및 취소</li>
<li>✅ 마감된 투표의 결과 확인</li>
<li>❌ 투표 생성, 수정, 삭제 불가</li>
<li>❌ 진행 중인 투표의 득표 수 확인 불가</li>
</ul>
<hr>
<h2>🔄 자동 스케줄러 (Poll Scheduler)</h2>
<h3>실행 주기</h3>
<ul>
<li><strong>Cron 표현식</strong>: <code>0 * * * *</code> (매 시간 정각)</li>
<li><strong>서버 시작 시</strong>: 자동 초기화 및 실행</li>
</ul>
<h3>처리 과정</h3>
<ol>
<li>마감 시간이 지난 투표 검색
<ul>
<li><code>endDate &lt; NOW()</code></li>
<li><code>status = 'IN_PROGRESS'</code></li>
</ul>
</li>
<li>투표 상태를 <code>CLOSED</code>로 변경</li>
<li>투표 결과 집계
<ul>
<li>총 투표 수</li>
<li>옵션별 득표 수 및 비율</li>
<li>최다 득표 옵션</li>
</ul>
</li>
<li>공지사항 자동 생성
<ul>
<li>카테고리: <code>RESIDENT_VOTE</code></li>
<li>제목: <code>[투표 결과] {투표 제목}</code></li>
<li>내용: 투표 결과 상세 (200자 제한)</li>
</ul>
</li>
</ol>
<hr>
<h2>🧪 테스트</h2>
<h3>유닛 테스트</h3>
<ul>
<li>Service 레이어 함수 테스트</li>
<li>Controller 함수 테스트</li>
<li>비즈니스 로직 검증</li>
</ul>
<h3>통합 테스트 (E2E)</h3>
<ul>
<li>API 엔드포인트 테스트</li>
<li>실제 요청/응답 시나리오 검증</li>
<li>권한 체계 테스트</li>
<li>에러 케이스 테스트</li>
</ul>
<h3>테스트 도구</h3>
<ul>
<li>Jest (테스트 프레임워크)</li>
<li>Supertest (API 엔드포인트 테스트)</li>
</ul>
<hr>
<h2>🗄️ 데이터베이스 스키마</h2>
<h3>Poll 테이블</h3>
<pre><code class="language-typescript">{
  pollId: UUID (PK)
  boardId: UUID (FK)
  userId: UUID (FK)
  title: string
  content: string
  buildingPermission: number | null
  startDate: timestamp
  endDate: timestamp
  status: enum ('PENDING', 'IN_PROGRESS', 'CLOSED')
  createdAt: timestamp
  updatedAt: timestamp
}
</code></pre>
<h3>PollOption 테이블</h3>
<pre><code class="language-typescript">{
  id: UUID (PK)
  pollId: UUID (FK)
  title: string
  voteCount: number (default: 0)
}
</code></pre>
<h3>Vote 테이블</h3>
<pre><code class="language-typescript">{
  voteId: UUID (PK)
  userId: UUID (FK)
  pollId: UUID (FK)
  optionId: UUID (FK)
  createdAt: timestamp
}
</code></pre>
<hr>
<h2>📝 에러 응답</h2>
<h3>400 Bad Request</h3>
<pre><code class="language-json">{
  "message": "유효하지 않은 요청입니다.",
  "errors": []
}
</code></pre>
<h3>401 Unauthorized</h3>
<pre><code class="language-json">{
  "message": "인증이 필요합니다."
}
</code></pre>
<h3>403 Forbidden</h3>
<pre><code class="language-json">{
  "message": "권한이 없습니다."
}
</code></pre>
<h3>404 Not Found</h3>
<pre><code class="language-json">{
  "message": "리소스를 찾을 수 없습니다."
}
</code></pre>
<h3>409 Conflict</h3>
<pre><code class="language-json">{
  "message": "이미 투표에 참여하셨습니다."
}
</code></pre>
<hr>
<h2>📌 주요 비즈니스 규칙</h2>
<ol>
<li>
<p><strong>투표 생성</strong></p>
<ul>
<li>관리자만 가능</li>
<li>시작일은 현재보다 미래</li>
<li>종료일은 시작일보다 미래</li>
<li>최소 2개의 선택지 필요</li>
</ul>
</li>
<li>
<p><strong>투표 수정/삭제</strong></p>
<ul>
<li>투표 시작 전(PENDING)에만 가능</li>
<li>관리자만 가능</li>
</ul>
</li>
<li>
<p><strong>투표 참여</strong></p>
<ul>
<li>진행 중(IN_PROGRESS)인 투표만 가능</li>
<li>한 투표당 1회만 참여 가능</li>
<li>투표권자만 참여 가능 (동 제한)</li>
</ul>
</li>
<li>
<p><strong>투표 결과</strong></p>
<ul>
<li>마감 후(CLOSED)에만 공개</li>
<li>자동으로 공지사항 생성</li>
</ul>
</li>
<li>
<p><strong>권한 체계</strong></p>
<ul>
<li>관리자는 모든 기능 접근 가능</li>
<li>입주민은 제한적 접근</li>
</ul>
</li>
</ol>
<hr>
<h2>🔗 관련 문서</h2>
<ul>
<li><a href="https://claude.ai/README.md">프로젝트 README</a></li>
<li><a href="https://claude.ai/chat/database-schema.md">데이터베이스 설계</a></li>
<li><a href="https://claude.ai/chat/api-testing-guide.md">API 테스트 가이드</a></li>
</ul></body></html><!--EndFragment-->
</body>
</html># 주민 투표 API 명세서

## 📌 개요

주민 투표 시스템은 아파트 입주민들이 다양한 안건에 대해 투표를 진행하고 참여할 수 있는 기능을 제공합니다.

### 기술 스택
- **Backend**: Node.js + TypeScript + Express
- **Database**: TypeORM + PostgreSQL
- **Validation**: Zod
- **Style**: 함수형 프로그래밍
- **Test**: Jest + Supertest

---

## 🗂️ API 엔드포인트 목록

### 1️⃣ 투표 관련 (Polls)

| Method | Endpoint | 설명 | 권한 |
|--------|----------|------|------|
| POST | `/api/polls` | 투표 생성 | 관리자 |
| GET | `/api/polls` | 투표 목록 조회 | 전체 |
| GET | `/api/polls/:pollId` | 투표 상세 조회 | 전체 |
| PATCH | `/api/polls/:pollId` | 투표 수정 | 관리자 |
| DELETE | `/api/polls/:pollId` | 투표 삭제 | 관리자 |

### 2️⃣ 투표 참여 관련 (Votes)

| Method | Endpoint | 설명 | 권한 |
|--------|----------|------|------|
| POST | `/api/options/:optionId/vote` | 투표하기 | 전체 |
| DELETE | `/api/options/:optionId/vote` | 투표 취소 | 전체 |

### 3️⃣ 스케줄러 관련 (Poll Scheduler)

| Method | Endpoint | 설명 | 권한 |
|--------|----------|------|------|
| GET | `/api/poll-scheduler/ping` | 스케줄러 상태 확인 | 전체 |
| POST | `/api/poll-scheduler/run` | 스케줄러 수동 실행 | 관리자 |

---

## 📖 상세 API 명세

### 1. 투표 생성

**POST** `/api/polls`

투표를 생성합니다. 관리자만 가능합니다.

#### Request Body
```json
{
  "boardId": "string (UUID)",
  "title": "string",
  "content": "string",
  "buildingPermission": "number | undefined",
  "startDate": "string (ISO 8601)",
  "endDate": "string (ISO 8601)",
  "options": [
    {
      "title": "string"
    }
  ]
}
```

#### Response (201)
```json
{
  "pollId": "string (UUID)",
  "boardId": "string (UUID)",
  "userId": "string (UUID)",
  "title": "string",
  "content": "string",
  "buildingPermission": "number | null",
  "startDate": "string (ISO 8601)",
  "endDate": "string (ISO 8601)",
  "status": "PENDING | IN_PROGRESS | CLOSED",
  "createdAt": "string (ISO 8601)",
  "updatedAt": "string (ISO 8601)"
}
```

#### 제약 사항
- 관리자만 투표 생성 가능
- `startDate`는 현재 시간 이후여야 함
- `endDate`는 `startDate` 이후여야 함
- 최소 2개 이상의 옵션 필요

---

### 2. 투표 목록 조회

**GET** `/api/polls`

투표 목록을 페이지네이션하여 조회합니다.

#### Query Parameters
| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| page | number | 1 | 페이지 번호 |
| limit | number | 11 | 페이지당 개수 |
| status | string | - | 투표 상태 필터 (PENDING, IN_PROGRESS, CLOSED) |
| search | string | - | 제목 검색 |

#### Response (200)
```json
{
  "polls": [
    {
      "pollId": "string (UUID)",
      "userId": "string (UUID)",
      "title": "string",
      "writerName": "string",
      "buildingPermission": "number | null",
      "createdAt": "string (ISO 8601)",
      "updatedAt": "string (ISO 8601)",
      "startDate": "string (ISO 8601)",
      "endDate": "string (ISO 8601)",
      "status": "PENDING | IN_PROGRESS | CLOSED"
    }
  ],
  "totalCount": "number"
}
```

#### 권한별 조회 차이
- **관리자**: 모든 투표 조회 가능
- **입주민**: 자신이 투표권자로 설정된 투표만 조회 가능
  - 전체 입주민 대상 투표: 모두 조회
  - 특정 동 대상 투표: 해당 동 입주민만 조회

---

### 3. 투표 상세 조회

**GET** `/api/polls/:pollId`

특정 투표의 상세 정보를 조회합니다.

#### Path Parameters
| Parameter | Type | Description |
|-----------|------|-------------|
| pollId | string (UUID) | 투표 ID |

#### Response (200)
```json
{
  "pollId": "string (UUID)",
  "userId": "string (UUID)",
  "title": "string",
  "content": "string",
  "writerName": "string",
  "buildingPermission": "number | null",
  "createdAt": "string (ISO 8601)",
  "updatedAt": "string (ISO 8601)",
  "startDate": "string (ISO 8601)",
  "endDate": "string (ISO 8601)",
  "status": "PENDING | IN_PROGRESS | CLOSED",
  "options": [
    {
      "id": "string (UUID)",
      "title": "string",
      "voteCount": "number"
    }
  ]
}
```

#### 투표 결과 표시 조건
- **투표 마감 후 (CLOSED)**: 모든 사용자가 득표 수 확인 가능
- **진행 중 (IN_PROGRESS)**: 득표 수 숨김 (관리자는 확인 가능)
- **대기 중 (PENDING)**: 득표 수 숨김

---

### 4. 투표 수정

**PATCH** `/api/polls/:pollId`

투표 정보를 수정합니다. 관리자만 가능합니다.

#### Path Parameters
| Parameter | Type | Description |
|-----------|------|-------------|
| pollId | string (UUID) | 투표 ID |

#### Request Body
```json
{
  "title": "string",
  "content": "string",
  "buildingPermission": "number | undefined",
  "startDate": "string (ISO 8601)",
  "endDate": "string (ISO 8601)",
  "status": "PENDING | IN_PROGRESS | CLOSED",
  "options": [
    {
      "title": "string"
    }
  ]
}
```

#### Response (200)
```json
{
  "pollId": "string (UUID)",
  "title": "string",
  "content": "string",
  "buildingPermission": "number | null",
  "startDate": "string (ISO 8601)",
  "endDate": "string (ISO 8601)",
  "status": "PENDING | IN_PROGRESS | CLOSED",
  "updatedAt": "string (ISO 8601)"
}
```

#### 제약 사항
- 관리자만 수정 가능
- **투표 시작 전(PENDING 상태)에만 수정 가능**
- 투표가 이미 시작된 경우(IN_PROGRESS, CLOSED) 수정 불가

---

### 5. 투표 삭제

**DELETE** `/api/polls/:pollId`

투표를 삭제합니다. 관리자만 가능합니다.

#### Path Parameters
| Parameter | Type | Description |
|-----------|------|-------------|
| pollId | string (UUID) | 투표 ID |

#### Response (200)
```json
{
  "message": "투표가 성공적으로 삭제되었습니다."
}
```

#### 제약 사항
- 관리자만 삭제 가능
- **투표 시작 전(PENDING 상태)에만 삭제 가능**
- 투표가 이미 시작된 경우(IN_PROGRESS, CLOSED) 삭제 불가

---

### 6. 투표하기

**POST** `/api/options/:optionId/vote`

특정 옵션에 투표합니다.

#### Path Parameters
| Parameter | Type | Description |
|-----------|------|-------------|
| optionId | string (UUID) | 투표 옵션 ID |

#### Response (200)
```json
{
  "message": "투표가 성공적으로 등록되었습니다.",
  "updatedOption": {
    "id": "string (UUID)",
    "title": "string",
    "voteCount": "number"
  }
}
```

#### 제약 사항
- 로그인한 사용자만 가능
- **투표 기간 내(IN_PROGRESS 상태)에만 가능**
  - 현재 시간 >= startDate
  - 현재 시간 <= endDate
- 자신이 투표권자인 투표에만 참여 가능
  - 전체 입주민 대상: 모두 참여 가능
  - 특정 동 대상: 해당 동 입주민만 참여 가능 (관리자는 예외)
- 한 투표당 1회만 투표 가능 (중복 투표 방지)

---

### 7. 투표 취소

**DELETE** `/api/options/:optionId/vote`

자신이 한 투표를 취소합니다.

#### Path Parameters
| Parameter | Type | Description |
|-----------|------|-------------|
| optionId | string (UUID) | 투표 옵션 ID |

#### Response (200)
```json
{
  "message": "투표가 성공적으로 취소되었습니다.",
  "updatedOption": {
    "id": "string (UUID)",
    "title": "string",
    "voteCount": "number"
  }
}
```

#### 제약 사항
- 로그인한 사용자만 가능
- **투표 기간 내(IN_PROGRESS 상태)에만 가능**
- 자신이 실제로 투표한 옵션만 취소 가능
- 이미 마감된 투표는 취소 불가

---

### 8. 스케줄러 상태 확인

**GET** `/api/poll-scheduler/ping`

Poll Scheduler가 정상적으로 동작하는지 확인합니다.

#### Response (200)
```json
{
  "message": "Poll scheduler is running",
  "timestamp": "string (ISO 8601)"
}
```

---

### 9. 스케줄러 수동 실행

**POST** `/api/poll-scheduler/run`

Poll Scheduler를 수동으로 실행하여 마감된 투표를 처리합니다. 관리자만 가능합니다.

#### Response (200)
```json
{
  "message": "Scheduler executed successfully",
  "processedPolls": "number",
  "noticesCreated": "number"
}
```

#### 동작
1. 마감 시간이 지난 투표 검색 (`endDate < NOW()`, `status = 'IN_PROGRESS'`)
2. 투표 상태를 `CLOSED`로 변경
3. 투표 결과 집계
4. 공지사항 자동 생성 (`category: "RESIDENT_VOTE"`)

---

## 📊 투표 상태 (Status)

| Status | 설명 | 조건 |
|--------|------|------|
| PENDING | 대기 중 | 현재 시간 < startDate |
| IN_PROGRESS | 진행 중 | startDate <= 현재 시간 <= endDate |
| CLOSED | 마감 | 현재 시간 > endDate 또는 수동 마감 |

---

## 🔒 권한 체계

### 관리자 (ADMIN)
- ✅ 투표 생성, 수정, 삭제
- ✅ 모든 투표 조회
- ✅ 동 제한 없이 투표 참여 가능
- ✅ 진행 중인 투표의 득표 수 확인 가능
- ✅ 스케줄러 수동 실행

### 입주민 (USER)
- ✅ 자신이 투표권자인 투표만 조회
- ✅ 투표 참여 및 취소
- ✅ 마감된 투표의 결과 확인
- ❌ 투표 생성, 수정, 삭제 불가
- ❌ 진행 중인 투표의 득표 수 확인 불가

---

## 🔄 자동 스케줄러 (Poll Scheduler)

### 실행 주기
- **Cron 표현식**: `0 * * * *` (매 시간 정각)
- **서버 시작 시**: 자동 초기화 및 실행

### 처리 과정
1. 마감 시간이 지난 투표 검색
   - `endDate < NOW()`
   - `status = 'IN_PROGRESS'`
2. 투표 상태를 `CLOSED`로 변경
3. 투표 결과 집계
   - 총 투표 수
   - 옵션별 득표 수 및 비율
   - 최다 득표 옵션
4. 공지사항 자동 생성
   - 카테고리: `RESIDENT_VOTE`
   - 제목: `[투표 결과] {투표 제목}`
   - 내용: 투표 결과 상세 (200자 제한)

---

## 🧪 테스트

### 유닛 테스트
- Service 레이어 함수 테스트
- Controller 함수 테스트
- 비즈니스 로직 검증

### 통합 테스트 (E2E)
- API 엔드포인트 테스트
- 실제 요청/응답 시나리오 검증
- 권한 체계 테스트
- 에러 케이스 테스트

### 테스트 도구
- Jest (테스트 프레임워크)
- Supertest (API 엔드포인트 테스트)

---

## 🗄️ 데이터베이스 스키마

### Poll 테이블
```typescript
{
  pollId: UUID (PK)
  boardId: UUID (FK)
  userId: UUID (FK)
  title: string
  content: string
  buildingPermission: number | null
  startDate: timestamp
  endDate: timestamp
  status: enum ('PENDING', 'IN_PROGRESS', 'CLOSED')
  createdAt: timestamp
  updatedAt: timestamp
}
```

### PollOption 테이블
```typescript
{
  id: UUID (PK)
  pollId: UUID (FK)
  title: string
  voteCount: number (default: 0)
}
```

### Vote 테이블
```typescript
{
  voteId: UUID (PK)
  userId: UUID (FK)
  pollId: UUID (FK)
  optionId: UUID (FK)
  createdAt: timestamp
}
```

---

## 📝 에러 응답

### 400 Bad Request
```json
{
  "message": "유효하지 않은 요청입니다.",
  "errors": []
}
```

### 401 Unauthorized
```json
{
  "message": "인증이 필요합니다."
}
```

### 403 Forbidden
```json
{
  "message": "권한이 없습니다."
}
```

### 404 Not Found
```json
{
  "message": "리소스를 찾을 수 없습니다."
}
```

### 409 Conflict
```json
{
  "message": "이미 투표에 참여하셨습니다."
}
```

---

## 📌 주요 비즈니스 규칙

1. **투표 생성**
   - 관리자만 가능
   - 시작일은 현재보다 미래
   - 종료일은 시작일보다 미래
   - 최소 2개의 선택지 필요

2. **투표 수정/삭제**
   - 투표 시작 전(PENDING)에만 가능
   - 관리자만 가능

3. **투표 참여**
   - 진행 중(IN_PROGRESS)인 투표만 가능
   - 한 투표당 1회만 참여 가능
   - 투표권자만 참여 가능 (동 제한)

4. **투표 결과**
   - 마감 후(CLOSED)에만 공개
   - 자동으로 공지사항 생성

5. **권한 체계**
   - 관리자는 모든 기능 접근 가능
   - 입주민은 제한적 접근

---

