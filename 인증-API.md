## Auth API
인증과 관련된 API들이 구현되어 있습니다.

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

### 갱신
| 메서드 | 엔드포인트 | 권한 | 파라미터 | 쿼리 | 바디 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| POST | auth/refresh | USER | - | - | - |

### 승인/거절
| 메서드 | 엔드포인트 | 권한 | 파라미터 | 쿼리 | 바디 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| PATCH | auth/admins/:id/status | SUPER_ADMIN | id | - | status |
| PATCH | auth/admins/status | SUPER_ADMIN | - | - | status |
| PATCH | auth/residents/:id/status | ADMIN | id | - | status |
| PATCH | auth/residents/status | ADMIN | - | - | status |

### 관리자 업데이트/삭제
| 메서드 | 엔드포인트 | 권한 | 파라미터 | 쿼리 | 바디 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| PATCH | auth/admins/:id| SUPER_ADMIN | id | - | contact<br>email<br>description<br>apartmentName<br>apartmentAddress<br>apartmentManageNumber<br> |
| DELETE | auth/admins/:id | SUPER_ADMIN | id | - | - |

### 거절된 계정(관리자/거주자) 정리
| 메서드 | 엔드포인트 | 권한 | 파라미터 | 쿼리 | 바디 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| POST | auth/cleanup| ADMIN | - | - | - |

## 관련 미들웨어

### allow.middleware.ts
```typescript
import { Request, Response, NextFunction } from 'express';
import { ForbiddenError, UnauthorizedError } from '../types/error.type';
import { isUser, isUserAdmin, isUserSuperAdmin, setUser } from '../utils/user.util';
import { getAccessToken, verifyAccessToken } from '../utils/token.util';

export enum AllowedRole {
  USER = 'USER',
  ADMIN = 'ADMIN',
  SUPER_ADMIN = 'SUPER_ADMIN',
  NONE = 'NONE',
}

export const allow = (role: AllowedRole) => {
  return async (req: Request, _res: Response, next: NextFunction) => {
    const accessToken = getAccessToken(req);

    if (accessToken === undefined) {
      if (role === 'NONE') {
        return next();
      }
      throw new UnauthorizedError();
    }

    const payload = verifyAccessToken(accessToken);

    setUser(req, payload);

    if (isUserSuperAdmin(payload)) return next();

    if (role === 'ADMIN' && isUserAdmin(payload)) return next();

    if (role === 'USER' && (isUser(payload) || isUserAdmin(payload))) return next();

    if (role === 'NONE' && (isUser(payload) || isUserAdmin(payload) || isUserSuperAdmin(payload))) return next();

    throw new ForbiddenError();
  };
};

```

## 관련 유틸

### user.util.ts
```typescript
import { Request } from 'express';
import { Payload } from '../types/payload.type';
import { UnauthorizedError } from '../types/error.type';
import { UserRole } from '../entities/user.entity';

export const getUser = (req: Request): Payload => {
  const user = req.user;
  if (user !== undefined) {
    return user;
  }
  throw new UnauthorizedError();
};
export const setUser = (req: Request, user: Payload): Payload => (req.user = user);
export const isUser = (user: Payload): boolean => user.role === UserRole.USER;
export const isUserAdmin = (user: Payload): boolean => user.role === UserRole.ADMIN;
export const isUserSuperAdmin = (user: Payload): boolean => user.role === UserRole.SUPER_ADMIN;

```

### password.util.ts
```typescript
import bcrypt from 'bcrypt';

const SALT_OR_ROUND = 10;

// 비밀번호 암호화
export const hashPassword = async (password: string): Promise<string> => await bcrypt.hash(password, SALT_OR_ROUND);

// 비밀번호 비교
export const comparePassword = async (raw: string, hashed: string): Promise<Boolean> =>
  await bcrypt.compare(raw, hashed);

```

### token.util.ts
```typescript
import { Request, Response } from 'express';
import jwt from 'jsonwebtoken';
import { Payload } from '../types/payload.type';
import { InternalServerError } from '../types/error.type';
import env from '../config/env';

// ACCESS_TOKEN 생성
export const generateAccessToken = (payload: Payload): string => {
  const expiresIn = env.JWT_ACCESS_EXPIRATION;
  return jwt.sign(payload, env.JWT_ACCESS_SECRET, { expiresIn });
};

// REFRESH_TOKEN 생성
export const generateRefreshToken = (payload: Payload): string => {
  const expiresIn = env.JWT_REFRESH_EXPIRATION;
  return jwt.sign(payload, env.JWT_REFRESH_SECRET, { expiresIn });
};

// ACCESS_TOKEN 검증
export const verifyAccessToken = (token: string): Payload => {
  return jwt.verify(token, env.JWT_ACCESS_SECRET) as Payload;
};

// REFRESH_TOKEN 검증
export const verifyRefreshToken = (token: string): Payload => {
  return jwt.verify(token, env.JWT_REFRESH_SECRET) as Payload;
};

// [!] 배포 시 secure: true로 변경 필요(https에서만 쿠키 전송)
export const setAccessToken = (res: Response, token: string) => {
  res.cookie('access_token', token, {
    httpOnly: true,
    secure: false,
    sameSite: 'strict',
    maxAge: env.JWT_ACCESS_EXPIRATION,
  });
};

export const getAccessToken = (req: Request): string | undefined => {
  return req.cookies?.['access_token'];
};

export const deleteAccessToken = (res: Response) => {
  res.clearCookie('access_token');
};

// [!] 배포 시 secure: true로 변경 필요(https에서만 쿠키 전송)
export const setRefreshToken = (res: Response, token: string) => {
  res.cookie('refresh_token', token, {
    httpOnly: true,
    secure: false,
    sameSite: 'strict',
    maxAge: env.JWT_REFRESH_EXPIRATION,
  });
};

export const getRefreshToken = (req: Request): string | undefined => {
  return req.cookies?.['refresh_token'];
};

export const deleteRefreshToken = (res: Response) => {
  res.clearCookie('refresh_token');
};

// 남은 토큰 기간 확인
export const getTokenRemainSeconds = (token: string): number => {
  const decoded = jwt.decode(token) as jwt.JwtPayload | null;
  if (!decoded) {
    throw new InternalServerError('invalid token: decode failed');
  }

  const { exp } = decoded;
  if (typeof exp !== 'number') {
    throw new InternalServerError('invalid token: missing exp');
  }

  const nowInSeconds = Math.floor(Date.now() / 1000);
  return exp - nowInSeconds;
};

```