# IN421109 - Phát triển phần mềm hướng đối tượng — Chương 5: Authentication & Security (JWT + QR Check-in)

Sinh viên: **Bùi Trung Tín**

Cấu trúc 4 lớp (`EduHub.Domain`, `EduHub.Application`, `EduHub.Infrastructure`, `EduHub.API`) cùng bộ kiểm thử `EduHub.Tests` (22 unit tests).

## Nội dung đã hoàn thiện

1. **Argon2id Password Hashing**: 64 MB, 4 vòng lặp, 2 luồng, salt 16 byte; tích hợp vào ASP.NET Core Identity qua `IdentityArgon2Hasher`.
2. **JWT Access Token + Refresh Token Rotation**:
   - Access token JWT (HS256, `MapInboundClaims = false`, `RoleClaimType = "role"`, `ClockSkew = TimeSpan.Zero`).
   - Refresh token 32 byte ngẫu nhiên, lưu SHA-256 trong PostgreSQL, xoay vòng mỗi lần refresh và thu hồi toàn bộ chuỗi khi phát hiện tái sử dụng token đã bị thu hồi.
3. **ASP.NET Core Identity, Role, Claim & Authorization Policies**:
   - `AdminOnly` (vai trò `Admin`).
   - `CanIssueQr` (`Admin` hoặc claim `permission = qr.issue`).
4. **QR Check-in bảo mật**:
   - Payload `base64url(json{eventId,issuedAt}).base64url(HMAC-SHA256)`, hạn 15 phút, kiểm tra chữ ký, thời hạn, khớp `eventId`, đã đăng ký và chống check-in trùng.
5. **CORS, HTTPS/HSTS, Rate Limiting & User Secrets**:
   - Secret >= 32 byte đọc từ `dotnet user-secrets` hoặc biến môi trường `JwtSettings__Secret` (không commit secret thật).
   - Rate limiting 10 req/phút cho `/api/auth` và 20 req/phút cho `/checkin`.
6. **Unit Tests (`EduHub.Tests`)**: 22 test cho Argon2id, Login, Refresh Token rotation/reuse detection, QR Token và Check-in service.

## Cách chạy

### 1. Khởi chạy PostgreSQL 16 (`eduhub`, user `postgres`, password `secret`)

Dùng Docker:
```bash
docker compose up -d postgres
```
Hoặc dùng PostgreSQL cài cục bộ trên cổng `5432` với database `eduhub`.

### 2. Cấu hình JWT Secret (chỉ cần chạy 1 lần)

```bash
dotnet user-secrets set "JwtSettings:Secret" "chuoi-ngau-nhien-it-nhat-32-ky-tu-eduhub-ch05-buitrungtin-2026" --project EduHub.API
```

### 3. Build, chạy test và chạy API

```bash
dotnet build
dotnet test
dotnet run --project EduHub.API
```

Mở Swagger UI tại `http://localhost:5050/swagger`.

### 4. Tài khoản mẫu (tự động seed khi chạy lần đầu)

| Email | Mật khẩu | Vai trò / Quyền |
|---|---|---|
| `admin@eduhub.local` | `Admin@123` | `Admin` |
| `member@eduhub.local` | `Member@123` | `Member` |
| `organizer@eduhub.local` | `Organizer@123` | `Member` + claim `permission = qr.issue` |

## Danh sách Endpoint

| Method | URL | Quyền |
|---|---|---|
| `POST` | `/api/auth/register` | Công khai (Identity kiểm tra mật khẩu) |
| `POST` | `/api/auth/login` | Công khai -> `{accessToken, refreshToken, expiresIn, tokenType}` |
| `POST` | `/api/auth/refresh` | Công khai (cần refreshToken) -> xoay vòng cặp token mới |
| `POST` | `/api/auth/logout` | Thu hồi refresh token (`204`) |
| `GET` | `/api/auth/me` | Đăng nhập |
| `GET` | `/api/clubs`, `/api/events` | Đăng nhập (`401` nếu thiếu token) |
| `POST`/`DELETE` | `/api/clubs`, `DELETE /api/events/{id}` | Policy `AdminOnly` (`403` với Member) |
| `POST` | `/api/events/{id}/register` | Đăng nhập |
| `POST` | `/api/events/{id}/generate-qr` | Policy `CanIssueQr` -> `{qrPayload, expiresAt}` (15 phút) |
| `POST` | `/api/events/{id}/checkin` | Đăng nhập (`400` QR sai/hết hạn, `403` chưa đăng ký, `409` trùng) |
