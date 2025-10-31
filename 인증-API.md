## 엔드포인트

### 회원가입
| 메서드 | 엔드포인트 | 권한 | 파라미터 | 쿼리 | 바디 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| POST | auth/signup | NONE | - | - | username<br>password<br>contact<br>name<br>email<br>role<br>apartmentName<br>apartmentDong<br>apartmentHo |
| POST | auth/signup/admin | NONE | - | - | username<br>password<br>contact<br>name<br>email<br>role<br>description<br>startComplexNumber<br>endComplexNumber<br>startDongNumber<br>endDongNumber<br>startFloorNumber<br>endFloorNumber<br>startHoNumber<br>endHoNumber<br>apartmentName<br>apartmentAddress<br>apartmentManagementNumber |
| POST | auth/signup/super-admin | NONE | - | - | username<br>password<br>contact<br>name<br>email<br>role<br>joinStatus<br> |

### 로그인/로그아웃
| 메서드 | 엔드포인트 | 권한 | 파라미터 | 쿼리 | 바디 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| POST | auth/login | NONE | - | - | username<br>password |
| POST | auth/logout | USER | - | - | - |