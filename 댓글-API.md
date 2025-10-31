# 댓글(Comment) API

## 엔드포인트 요약

| 메서드 | 엔드포인트 | 권한 | 파라미터 | 쿼리 | 바디 |
|--------|------------|------|----------|------|------|
| POST | `/api/comments` | USER | - | - | content, boardId, boardType |
| GET | `/api/comments` | USER | - | boardId, boardType | - |
| PATCH | `/api/comments/:commentId` | USER | commentId | - | content |
| DELETE | `/api/comments/:commentId` | USER | commentId | - | - |


## 엔티티 구조 (`Comment`)

| 컬럼 | 타입 | 설명 | 기본값 | 관계 |
|------|------|------|-------|------|
| commentId | uuid | 댓글 고유 ID | 자동 생성 | Primary Key |
| content | text | 댓글 내용 | - | - |
| userId | uuid | 작성자 ID | - | ManyToOne → User |
| user | User | 작성자 정보 | - | ManyToOne |
| writerName | text | 작성자 이름 | - | - |
| complaintId | uuid | 민원 ID | null | ManyToOne → Complaint |
| complaint | Complaint | 민원 정보 | null | ManyToOne |
| noticeId | uuid | 공지사항 ID | null | ManyToOne → Notice |
| notice | Notice | 공지사항 정보 | null | ManyToOne |
| createdAt | Date | 생성일 | 현재 시간 | - |
| updatedAt | Date | 수정일 | 현재 시간 | - |
