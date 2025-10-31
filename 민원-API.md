# 민원(Complaint) API

## 엔드포인트 요약

| 메서드 | 엔드포인트 | 권한 | 파라미터 | 쿼리 | 바디 |
|--------|------------|------|----------|------|------|
| POST | `/api/complaints` | USER | - | - | title, content, isPublic, boardId (optional), ho (optional) |
| GET | `/api/complaints` | USER | - | page, limit | - |
| GET | `/api/complaints/:complaintId` | USER | complaintId | - | - |
| PATCH | `/api/complaints/:complaintId` | USER | complaintId | - | title (optional), content (optional), isPublic (optional) |
| DELETE | `/api/complaints/:complaintId` | USER | complaintId | - | - |
| PATCH | `/api/complaints/:complaintId/status` | ADMIN | complaintId | - | status |



## 엔티티 구조 (`Complaint`)

| 컬럼 | 타입 | 설명 | 기본값 | 관계 |
|------|------|------|-------|------|
| complaintId | uuid | 민원 고유 ID | 자동 생성 | Primary Key |
| userId | uuid | 작성자 ID | - | ManyToOne → User |
| user | User | 작성자 정보 | - | ManyToOne |
| boardId | uuid | 게시판 ID | null | ManyToOne → ComplaintBoard |
| complaintBoard | ComplaintBoard | 게시판 정보 | null | ManyToOne |
| title | string | 민원 제목 | - | - |
| content | text | 민원 내용 | - | - |
| isPublic | boolean | 공개 여부 | true | - |
| status | enum (PENDING, IN_PROGRESS, RESOLVED) | 처리 상태 | PENDING | - |
| viewsCount | number | 조회수 | 0 | - |
| dong | string | 동 | null | - |
| ho | string | 호 | null | - |
| comments | Comment[] | 댓글 리스트 | [] | OneToMany → Comment |
| notifications | Notification[] | 알림 리스트 | [] | OneToMany → Notification |
| createdAt | Date | 생성일 | 현재 시간 | - |
| updatedAt | Date | 수정일 | 현재 시간 | - |


