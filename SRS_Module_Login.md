# SRS – Module Đăng nhập (Login)

**Hệ thống:** Quản lý Đầu tư Quỹ (QLQ) – Bảo hiểm Xã hội Việt Nam
**Môi trường khảo sát:** `https://dev-qlq.ziz.vn`
**Ngày lập:** 30/12/2026
**Phiên bản:** 0.1 (bản nháp, chờ BA/PO xác nhận)

---

## 1. Giới thiệu

### 1.1. Mục đích
Đặc tả yêu cầu cho module đăng nhập và quản lý phiên của hệ thống QLQ, làm cơ sở để phát triển và kiểm thử.

### 1.2. Nguồn thông tin và độ tin cậy

Tài liệu được dựng ngược (reverse engineering) từ hệ thống đang chạy, **không** dựa trên tài liệu nghiệp vụ gốc. Vì vậy nó mô tả *hệ thống đang làm gì*, chưa chắc là *hệ thống phải làm gì*. Mỗi yêu cầu được gắn nhãn:

| Nhãn | Ý nghĩa |
|---|---|
| **[QS]** | Đã quan sát trực tiếp trên giao diện hoặc API |
| **[MN]** | Đọc từ mã nguồn frontend đã build, chưa chạy thử |
| **[ĐX]** | Đề xuất của người lập tài liệu, cần xác nhận |

### 1.3. Phạm vi

| Trong phạm vi | Ngoài phạm vi |
|---|---|
| Đăng nhập bằng tài khoản nội bộ, đăng xuất | Quản lý người dùng, nhóm quyền |
| Quên / đặt lại / đổi mật khẩu | Ký số, chứng thư số |
| Duy trì phiên, danh sách phiên đăng nhập | Phê duyệt, ủy quyền chức năng |
| Đăng nhập SSO BHXH và MFA (mức tổng quan) | API key ngân hàng, đối tác |

### 1.4. Thuật ngữ

| Thuật ngữ | Giải thích |
|---|---|
| Access token | JWT ký RS256, thời hạn 15 phút, dùng để gọi API |
| Refresh token | Token nằm trong cookie (JavaScript không đọc được), dùng để cấp access token mới |
| SSO | Đăng nhập một lần qua hệ thống BHXH |
| MFA / TOTP | Xác thực hai lớp bằng mã một lần trên ứng dụng điện thoại |

---

## 2. Mô tả tổng quan

### 2.1. Tác nhân

| Tác nhân | Mô tả |
|---|---|
| Khách (chưa đăng nhập) | Dùng được trang đăng nhập, quên mật khẩu, đặt lại mật khẩu |
| Người dùng | Đã đăng nhập, truy cập chức năng theo quyền được cấp |
| Quản trị viên (super admin) | Claim `super_admin = true`; vào được các chức năng chỉ dành cho super admin |

### 2.2. Danh sách màn hình

| Mã | Màn hình | Đường dẫn | Yêu cầu đăng nhập |
|---|---|---|---|
| SC01 | Đăng nhập | `/login` | Không |
| SC02 | Quên mật khẩu | `/forgot-password` | Không |
| SC03 | Đặt lại mật khẩu | `/reset-password?token=…` | Không |
| SC04 | Đổi mật khẩu bắt buộc | `/change-password` | Có |
| SC05 | Đổi mật khẩu | `/iam/security/change-password` | Có |
| SC06 | Phiên đăng nhập | `/iam/security/sessions` | Có |
| SC07 | Xác thực hai lớp | `/iam/security/mfa` | Có, kèm quyền MFA |
| SC08 | Không có quyền | `/forbidden` | Không |

### 2.3. Luồng tổng quát

```mermaid
flowchart TD
    A[Truy cập URL bảo vệ] --> B{Có phiên hợp lệ?}
    B -- Không --> C["/login?returnUrl=..."]
    C --> D[Nhập tên đăng nhập, mật khẩu]
    D --> E{Hợp lệ?}
    E -- Không --> F[Hiển thị lỗi, giữ ở trang login]
    F --> D
    E -- Có --> G{mustChangePassword?}
    G -- Có --> H["/change-password"]
    H --> I[Đổi xong: xóa phiên, về /login]
    G -- Không --> J["Điều hướng tới returnUrl, mặc định /"]
    B -- Có --> K{Đủ quyền?}
    K -- Có --> L[Hiển thị trang]
    K -- Không --> M["/forbidden"]
```

---

## 3. Đặc tả use case

### UC01 – Đăng nhập bằng tài khoản nội bộ

| Mục | Nội dung |
|---|---|
| Tác nhân | Khách |
| Tiền điều kiện | Tài khoản tồn tại, đang hoạt động; đăng nhập nội bộ được bật |
| Hậu điều kiện | Tạo một phiên mới; người dùng ở trang đích |

**Luồng chính**
1. Người dùng mở `/login`.
2. Hệ thống đọc cấu hình SSO và hiển thị form đăng nhập.
3. Người dùng nhập tên đăng nhập (hoặc email) và mật khẩu, bấm **Đăng nhập** hoặc nhấn Enter.
4. Hệ thống kiểm tra trường bắt buộc; trong lúc gửi, nút bị vô hiệu và hiện biểu tượng chờ.
5. Máy chủ xác thực, trả access token và đặt cookie refresh token.
6. Hệ thống chuyển tới `returnUrl`, nếu không có thì tới `/`.

**Luồng thay thế / ngoại lệ**

| Mã | Điều kiện | Kết quả |
|---|---|---|
| E1 | Bỏ trống trường | Báo lỗi dưới trường, không gọi API |
| E2 | Sai tên đăng nhập hoặc mật khẩu | "Tên đăng nhập hoặc mật khẩu không đúng." |
| E3 | Tài khoản bị khóa tạm | "Tài khoản đang tạm khóa. Vui lòng thử lại sau." **[MN]** |
| E4 | Đăng nhập nội bộ bị tắt | "Hệ thống đăng nhập qua SSO BHXH. Vui lòng dùng nút Đăng nhập bằng SSO BHXH." **[MN]** |
| E5 | HTTP 429 | "Hệ thống đang bận, vui lòng thử lại sau." **[MN]** |
| E6 | HTTP ≥ 500 | "Lỗi hệ thống. Mã tra cứu: {correlationId}" **[MN]** |
| E7 | Lỗi khác | Hiển thị `detail` từ máy chủ, nếu không có: "Đăng nhập không thành công." **[MN]** |
| A1 | `mustChangePassword = true` | Chuyển tới `/change-password` **[MN]** |

### UC02 – Đăng nhập SSO BHXH **[MN]**

Môi trường dev đang **tắt SSO** (`enabled=false`, `localLoginEnabled=true`) **[QS]**, nên luồng này chưa chạy thử.

- Khi SSO bật: hiện nút **Đăng nhập bằng SSO BHXH**; bấm nút chuyển tới `/api/iam/auth/sso/login?returnUrl=…`.
- Khi SSO bật và đăng nhập nội bộ tắt: ẩn form, chỉ hiện liên kết **Đăng nhập bằng tài khoản quản trị** để mở form.
- Lỗi trả về qua tham số `ssoError`, sau đó tham số bị xóa khỏi URL:

| `ssoError` | Thông báo |
|---|---|
| `state`, `ticket`, giá trị lạ | "Phiên đăng nhập SSO không hợp lệ hoặc đã hết hạn, vui lòng thử lại." |
| `account` | "Tài khoản SSO chưa được cấp quyền sử dụng QLQ." |
| `locked` | "Tài khoản đang tạm khóa. Vui lòng thử lại sau." |
| `unavailable` | "Không kết nối được máy chủ SSO. Vui lòng thử lại sau." |

### UC03 – Quên mật khẩu

1. Người dùng bấm **Quên mật khẩu?** tại SC01. **[QS]**
2. Nhập tên đăng nhập hoặc email, bấm **Gửi yêu cầu**. **[QS]**
3. Hệ thống luôn hiển thị: *"Nếu tài khoản tồn tại, hướng dẫn đặt lại mật khẩu đã được gửi."*, kể cả khi tài khoản không tồn tại **[QS]** hoặc API trả lỗi **[MN]**.
4. Người dùng bấm **Về đăng nhập** để quay lại.

Ngoại lệ: bỏ trống → "Vui lòng nhập tên đăng nhập hoặc email." **[QS]**

### UC04 – Đặt lại mật khẩu

1. Người dùng mở `/reset-password?token=…`; ô **Mã đặt lại** được điền sẵn từ URL, sửa được. **[QS]**
2. Nhập **Mật khẩu mới** và **Xác nhận mật khẩu mới**, bấm **Đặt lại mật khẩu**.
3. Thành công: thông báo "Đặt lại mật khẩu thành công. Vui lòng đăng nhập." và về `/login`. **[MN]**

| Điều kiện | Thông báo | Nhãn |
|---|---|---|
| Thiếu mã | "Vui lòng nhập mã đặt lại." | [MN] |
| Mật khẩu yếu | "Mật khẩu mới phải có ít nhất 8 ký tự, gồm cả chữ và số." | [QS] |
| Xác nhận không khớp | "Mật khẩu xác nhận không khớp." | [QS] |
| Mã sai hoặc hết hạn | "Liên kết đặt lại đã hết hạn hoặc không hợp lệ. Vui lòng yêu cầu lại." | [QS] |

### UC05 – Đổi mật khẩu bắt buộc **[MN]**

- Khi `mustChangePassword = true`, mọi trang trong ứng dụng đều chuyển về `/change-password`.
- Trường: Mật khẩu hiện tại, Mật khẩu mới, Xác nhận mật khẩu mới.
- Thành công: xóa phiên phía client, về `/login` để đăng nhập lại.
- Sai mật khẩu hiện tại: "Mật khẩu hiện tại không đúng."
- Vi phạm chính sách: "Mật khẩu mới không đạt yêu cầu bảo mật."

### UC06 – Đổi mật khẩu chủ động **[MN]**

- Mở từ menu người dùng → **Đổi mật khẩu**.
- Thành công: "Đổi mật khẩu thành công.", xóa form. Theo dòng mô tả của màn hình (đọc trong mã), phiên hiện tại được giữ, các phiên khác bị thu hồi.
- Vi phạm chính sách: "Mật khẩu mới phải có ít nhất 8 ký tự, gồm cả chữ và số."

### UC07 – Đăng xuất

1. Người dùng mở menu người dùng → **Đăng xuất**. **[QS]**
2. Máy chủ thu hồi phiên (`revokedCount = 1`), client xóa token và dữ liệu `localStorage`, về `/login`. **[QS]**
3. Bấm Back sau đăng xuất → bị chuyển về `/login?returnUrl=…`. **[QS]**

Ngoại lệ: API đăng xuất lỗi → client vẫn xóa phiên và cảnh báo "Đăng xuất chưa hoàn tất trên máy chủ. Vui lòng đóng trình duyệt để đảm bảo an toàn." **[MN]**

Nếu phiên SSO trả `ssoLogoutUrl`, trình duyệt chuyển tới URL đó. **[MN]**

### UC08 – Duy trì phiên

| Quy tắc | Nhãn |
|---|---|
| Khi tải lại trang, hệ thống gọi `/auth/refresh` để khôi phục phiên | [QS] |
| Access token chỉ giữ trong bộ nhớ, không lưu `localStorage` | [QS] |
| Khi người dùng thao tác (chuột, phím, cuộn) và token đã quá 5 phút thì tự làm mới | [MN] |
| API trả 401 → làm mới token và gọi lại một lần; vẫn lỗi thì về `/login` | [MN] |

### UC09 – Quản lý phiên đăng nhập

- Hiển thị danh sách phiên có thiết bị, IP, cột thao tác; phân trang 20 dòng. **[QS]**
- Nút **Đăng xuất các phiên khác**; có thể thu hồi từng phiên. **[MN]**

### UC10 – Thiết lập xác thực hai lớp

- Màn hình cho phép thiết lập TOTP bằng nút **Thiết lập xác thực 2 lớp**. **[QS]** Chưa thực hiện thiết lập.
- Form đăng nhập **không có bước nhập mã OTP**. **[MN]** Xem câu hỏi Q1.

---

## 4. Đặc tả giao diện

### 4.1. SC01 – Đăng nhập

Thành phần: logo và tên hệ thống; tiêu đề "Đăng nhập hệ thống QLQ"; phụ đề "Vui lòng đăng nhập để tiếp tục."

| # | Thành phần | Loại | Bắt buộc | Ràng buộc / hành vi | Thông báo lỗi |
|---|---|---|---|---|---|
| 1 | Tên đăng nhập | Textbox | Có | `autocomplete=username`; không giới hạn độ dài phía client | "Vui lòng nhập tên đăng nhập." |
| 2 | Mật khẩu | Password | Có | `autocomplete=current-password`; không giới hạn độ dài phía client | "Vui lòng nhập mật khẩu." |
| 3 | Hiện/Ẩn mật khẩu | Icon button | – | Đổi kiểu `password` ↔ `text`; `aria-label` "Hiện mật khẩu" / "Ẩn mật khẩu" | – |
| 4 | Đăng nhập | Button submit | – | Vô hiệu khi đang gửi | – |
| 5 | Quên mật khẩu? | Link | – | Tới `/forgot-password` | – |

---

## 5. Yêu cầu chức năng

| Mã | Yêu cầu | Nhãn |
|---|---|---|
| FR01 | Cho phép đăng nhập bằng tên đăng nhập **hoặc email** kèm mật khẩu | [QS] |
| FR02 | Tên đăng nhập không phân biệt hoa thường | [QS] |
| FR03 | Bỏ khoảng trắng đầu, cuối của tên đăng nhập | [QS] |
| FR04 | Kiểm tra trường bắt buộc trước khi gọi API | [QS] |
| FR05 | Dùng chung một thông báo cho "sai tên đăng nhập" và "sai mật khẩu" | [QS] |
| FR06 | Sau đăng nhập, quay lại trang người dùng định truy cập (`returnUrl`) | [QS] |
| FR07 | Chặn truy cập trang bảo vệ khi chưa đăng nhập, chuyển về `/login?returnUrl=…` | [QS] |
| FR08 | Chặn trang không đủ quyền, chuyển tới `/forbidden` | [MN] |
| FR09 | Buộc đổi mật khẩu khi máy chủ yêu cầu | [MN] |
| FR10 | Đăng xuất thu hồi phiên trên máy chủ và xóa dữ liệu phiên phía client | [QS] |
| FR11 | Khôi phục phiên khi tải lại trang | [QS] |
| FR12 | Yêu cầu quên mật khẩu không tiết lộ tài khoản có tồn tại hay không | [QS] |
| FR13 | Cho phép đặt lại mật khẩu bằng mã có thời hạn | [MN] |
| FR14 | Cho phép xem và thu hồi phiên đăng nhập | [MN] |
| FR15 | Hỗ trợ SSO BHXH, cấu hình bật/tắt độc lập với đăng nhập nội bộ | [MN] |

## 6. Quy tắc nghiệp vụ

| Mã | Quy tắc | Nhãn |
|---|---|---|
| BR01 | Mật khẩu mới: 8–100 ký tự, có ít nhất một chữ cái (A–Z, a–z) và một chữ số (`^(?=.*[A-Za-z])(?=.*\d).{8,100}$`) | [MN] |
| BR02 | Access token hết hạn sau 900 giây | [QS] |
| BR03 | Một tài khoản được mở nhiều phiên đồng thời, không thấy giới hạn | [QS] |
| BR04 | Tài khoản có thể bị tạm khóa (`AUTH_USER_LOCKED`); ngưỡng và thời gian khóa **chưa xác định** | [MN] |
| BR05 | Thời hạn refresh token, thời hạn mã đặt lại mật khẩu: **chưa xác định** | – |

Trang **Cấu hình hệ thống** trên dev đang trống, nên không lấy được tham số khóa tài khoản hay thời hạn phiên. **[QS]**

---

## 7. Giao diện API

Tiền tố: `/api/iam`. Định dạng thành công `{ data, meta: { correlationId, generatedAt } }`; lỗi theo `application/problem+json` (`type`, `title`, `status`, `detail`, `errorCode`, `correlationId`, `traceId`).

| Phương thức | Endpoint | Body | Mô tả | Nhãn |
|---|---|---|---|---|
| GET | `/auth/sso/config` | – | `{ enabled, localLoginEnabled }` | [QS] |
| POST | `/auth/login` | `{ login, password }` | Đăng nhập | [QS] |
| POST | `/auth/refresh` | `{}` + cookie | Cấp access token mới; 401 nếu không có phiên | [QS] |
| POST | `/auth/logout` | `{}` + Bearer | `{ revokedCount, ssoLogoutUrl }` | [QS] |
| POST | `/auth/password-reset/request` | `{ login }` | Yêu cầu đặt lại | [QS] qua giao diện |
| POST | `/auth/password-reset/confirm` | `{ token, newPassword }` | Xác nhận đặt lại | [QS] qua giao diện, mã giả |
| POST | `/auth/change-password` | `{ currentPassword, newPassword }` | Đổi mật khẩu | [MN] |
| GET | `/auth/sessions?page&pageSize` | – | Danh sách phiên | [QS] |
| DELETE | `/auth/sessions/{id}` | – | Thu hồi một phiên | [MN] |
| DELETE | `/auth/sessions?exceptCurrent=true` | – | Thu hồi các phiên khác | [MN] |
| GET | `/auth/sso/login?returnUrl=` | – | Bắt đầu SSO | [MN] |
| GET | `/mfa/status` | – | `{ enabled, methodType, verifiedAt }` | [QS] |
| POST | `/mfa/totp/setup`, `/mfa/totp/verify` | – | Thiết lập TOTP | [MN] |

**Phản hồi đăng nhập thành công (`data`):** `accessToken`, `expiresAt`, `mustChangePassword`, `user`, `permissions`, `policyVersion`. `user` gồm `id`, `username`, `email`, `fullName`, `currentUnitId`, `isSuperAdmin`. **[QS]**

**Claim trong access token:** `sub`, `sid`, `jti`, `iss`, `aud`, `iat`, `nbf`, `exp`, `policy_version`, `perm_z`, `super_admin`, `scope_unit`, `scope_fund`. **[QS]**

**Mã lỗi:** `AUTH_INVALID_CREDENTIALS` [QS], `AUTH_USER_LOCKED`, `AUTH_LOCAL_LOGIN_DISABLED`, `AUTH_RESET_TOKEN_EXPIRED`, `AUTH_PASSWORD_POLICY_VIOLATION` [MN].

**Lưu trữ phía client:** `localStorage["qlq.iam.profile"]` chứa `profile` và `mustChangePassword`; bị xóa khi đăng xuất. **[QS]**

---

## 8. Yêu cầu phi chức năng

| Mã | Yêu cầu | Hiện trạng |
|---|---|---|
| NFR01 | Refresh token nằm trong cookie HttpOnly | Đạt: JavaScript không đọc được cookie [QS]. Cờ `Secure`, `SameSite` chưa kiểm tra |
| NFR02 | Phản hồi xác thực không được cache | Đạt: `no-cache,no-store` [QS] |
| NFR03 | Có `correlationId` để tra cứu lỗi | Đạt [QS] |
| NFR04 | Giao diện tiếng Việt | Đạt [QS] |
| NFR05 | Thời gian phản hồi đăng nhập ≤ 2 giây [ĐX] | Đo một vài lần với thông tin sai: khoảng 0,9 giây [QS]; chưa kiểm thử tải |
| NFR06 | Có header `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options` [ĐX] | **Chưa đạt**: không thấy ở phản hồi `/login` [QS] |
| NFR07 | Chống dò mật khẩu (khóa tài khoản, giới hạn tần suất) [ĐX] | Chưa kiểm thử |

---

## 9. Vấn đề phát hiện khi khảo sát

| Mã | Mức độ đề xuất | Mô tả | Cách tái hiện | Kỳ vọng |
|---|---|---|---|---|
| BUG01 | Cao | **Access token vẫn dùng được sau khi đăng xuất** | Đăng nhập → gọi `/auth/logout` → gọi `GET /me/profile` bằng token cũ → trả **200** (refresh trả 401 đúng) | Token bị từ chối (401). Nếu chấp nhận thiết kế JWT stateless thì cần ghi rõ: token còn hiệu lực tối đa 15 phút |
| BUG02 | Trung bình | **`returnUrl` là địa chỉ ngoài làm kẹt ở trang login** | Mở `/login?returnUrl=https:%2F%2Fexample.com` → đăng nhập đúng → API trả 200 nhưng màn hình không chuyển, không có thông báo; console báo `NG04002` | Bỏ qua `returnUrl` không hợp lệ và về `/`. (Không bị chuyển hướng ra ngoài.) |
| OBS01 | Trung bình | IP trong danh sách phiên là địa chỉ nội bộ (`::ffff:172.18.0.2`, `::1`) | Mở **Phiên đăng nhập** | Ghi IP thật của người dùng qua header proxy; cần kiểm tra lại trên production |
| OBS02 | Thấp | Đã đăng nhập mà mở `/login` vẫn hiện form | Đăng nhập → nhập URL `/login` | Chuyển về trang chủ [ĐX] |
| OBS03 | Thấp | API đăng nhập thiếu hoặc rỗng trường trả 401 thay vì lỗi dữ liệu | `POST /auth/login` với `{}` | 400 kèm lỗi theo trường [ĐX] |
| OBS04 | Thấp | Ô nhập không giới hạn độ dài; API nhận chuỗi 1000 ký tự và trả 401 | Gửi `login`, `password` dài 1000 ký tự | Giới hạn độ dài ở client và server [ĐX] |
| OBS05 | Thấp | Thông báo vi phạm chính sách mật khẩu không thống nhất giữa SC04 và SC03/SC05 | So sánh mã thông báo [MN] | Dùng chung một thông báo |

Mức độ là đề xuất, cần đội dự án đánh giá lại.

---

## 10. Tiêu chí chấp nhận (gợi ý kịch bản kiểm thử)

| Mã | Kịch bản | Kết quả mong đợi | Yêu cầu | Đã chạy khi khảo sát |
|---|---|---|---|---|
| TC01 | Đăng nhập đúng | Vào hệ thống, hiện tên người dùng | FR01 | Đạt |
| TC02 | Bỏ trống cả hai trường | Hai thông báo lỗi dưới trường | FR04 | Đạt |
| TC03 | Tên đăng nhập không tồn tại | Thông báo lỗi chung | FR05 | Đạt |
| TC04 | Đúng tên đăng nhập, sai mật khẩu | Thông báo giống TC03 | FR05 | Đạt |
| TC05 | Tên đăng nhập viết hoa | Đăng nhập được | FR02 | Đạt (API) |
| TC06 | Tên đăng nhập có khoảng trắng hai đầu | Đăng nhập được | FR03 | Đạt (API) |
| TC07 | Đăng nhập bằng email | Đăng nhập được | FR01 | Đạt (API) |
| TC08 | Mở `/iam/users` khi chưa đăng nhập rồi đăng nhập | Quay lại `/iam/users` | FR06, FR07 | Đạt |
| TC09 | `returnUrl` là địa chỉ ngoài | Về `/` | FR06 | **Lỗi** (BUG02) |
| TC10 | Đăng xuất rồi bấm Back | Về trang đăng nhập | FR10 | Đạt |
| TC11 | Dùng token cũ sau đăng xuất | 401 | FR10 | **Lỗi** (BUG01) |
| TC12 | Quên mật khẩu với tài khoản không tồn tại | Thông báo trung tính | FR12 | Đạt |
| TC13 | Đặt lại mật khẩu với mã giả | Báo mã không hợp lệ | FR13 | Đạt |
| TC14 | Mật khẩu mới 7 ký tự / chỉ chữ / chỉ số | Bị từ chối | BR01 | Chưa chạy đủ (mới thử `abc`) |
| TC15 | Mật khẩu mới 8, 100, 101 ký tự | 8 và 100 hợp lệ, 101 bị từ chối | BR01 | Chưa chạy |
| TC16 | Sai mật khẩu liên tiếp nhiều lần | Tài khoản bị tạm khóa | BR04 | Chưa chạy (tránh khóa tài khoản dùng chung) |
| TC17 | Người dùng bị buộc đổi mật khẩu | Luôn bị đưa về `/change-password` | FR09 | Chưa chạy (cần tài khoản riêng) |
| TC18 | Người dùng thường mở trang không có quyền | `/forbidden` | FR08 | Chưa chạy (cần tài khoản riêng) |

---

## 11. Câu hỏi cần làm rõ

| Mã | Câu hỏi |
|---|---|
| Q1 | Người dùng đã bật MFA sẽ nhập mã OTP ở bước nào khi đăng nhập? Form hiện không có ô OTP. |
| Q2 | Khóa tài khoản sau bao nhiêu lần sai, khóa trong bao lâu, ai mở khóa? |
| Q3 | Thời hạn refresh token là bao lâu? Có tự đăng xuất khi không thao tác không? |
| Q4 | Mã đặt lại mật khẩu có hiệu lực bao lâu, dùng được mấy lần, gửi qua kênh nào? |
| Q5 | Mật khẩu có cần ký tự đặc biệt, chữ hoa, đổi định kỳ, cấm dùng lại mật khẩu cũ không? |
| Q6 | Có giới hạn số phiên đồng thời của một tài khoản không? |
| Q7 | Việc token còn hiệu lực sau đăng xuất là chủ đích thiết kế hay lỗi? |
