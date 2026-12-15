# Room Search (Tìm phòng trống) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use `superpowers:subagent-driven-development` (recommended) or `superpowers:executing-plans` to implement this plan task-by-task on a copy of `starter-booking-app`. Steps use checkbox (`- [ ]`) syntax for tracking. **Do not commit unless explicitly requested by the user** (per `AGENTS.md`).

**Goal:** Cho phép lễ tân nhập ngày, giờ bắt đầu, giờ kết thúc và số người ở màn Phòng họp để lọc đúng các phòng đủ sức chứa, chưa bị trùng lịch chưa hủy, và điền sẵn thông tin đã tìm khi bấm `"Đặt phòng này"`.

**Architecture:** Mở rộng máy chủ Node HTTP + SQLite hiện có bằng một endpoint chỉ đọc `GET /api/rooms/available` dùng lại đúng công thức kiểm tra trùng giờ và loại lịch đã hủy của `POST /api/bookings`. Ở frontend React, thêm biểu mẫu tìm kiếm 4 ô ngay trên `Rooms.jsx`, gọi API lọc danh sách thẻ phòng (giữ nguyên hiển thị dạng thẻ), và nâng cấp luồng truyền dữ liệu từ `Rooms` qua `App` (`main.jsx`) sang `BookingForm.jsx` để điền sẵn `roomId`, `date`, `startTime`, `endTime`.

**Tech Stack:** Node.js 22 (`node:http`, `node:sqlite`), React 19, Vite 7, CSS thuần (`src/styles.css`).

**Spec:** [room-search.md](../specs/room-search.md)

## Global Constraints

- **Trong phạm vi spec:** chọn ngày, giờ bắt đầu, giờ kết thúc, số người; xem phòng nào trống và đủ chỗ; bấm `"Đặt phòng này"` điền sẵn phòng, ngày, giờ đã tìm.
- **Ngoài phạm vi spec (KHÔNG làm):** gợi ý giờ khác; tìm nhiều ngày; đặt tự động; lọc theo tầng hoặc thiết bị; làm lại giao diện ngoài phần biểu mẫu tìm kiếm.
- **Nhãn và thông báo bắt buộc đúng câu chữ spec:** nút `"Tìm phòng trống"`, trạng thái không có kết quả `"Không còn phòng phù hợp"`, nút chọn phòng `"Đặt phòng này"`.
- **Quy ước dự án (`AGENTS.md`):**
  - Chữ trên giao diện và lời báo lỗi bằng tiếng Việt; tên biến, hàm, file bằng tiếng Anh.
  - Nút chính màu `#b3121b`, bo góc `8px`.
  - Dữ liệu API và cơ sở dữ liệu giữ định dạng ngày `YYYY-MM-DD`.
  - Danh sách phòng trình bày bằng thẻ (`.room-card`), không dùng bảng (`<table>`).
  - Lịch đã hủy (`cancelled_at IS NOT NULL`) không hiện và không giữ chỗ.
  - Chưa được yêu cầu thì không `git commit`.

## Review Focus

1. **Lịch đã hủy vẫn bị tính là trùng giờ:** nếu truy vấn lọc bỏ sót `b.cancelled_at IS NULL`, phòng đã hủy lịch sẽ bị ẩn sai. -> Chốt bằng bước kiểm ở **Task 1**.
2. **Khung giờ chạm biên (`10:00–11:00` liền sau `09:00–10:00`) bị loại nhầm:** phải dùng bất đẳng thức chặt `b.start_time < endTime AND b.end_time > startTime`. -> Chốt bằng bước kiểm ở **Task 1** và **Task 3**.
3. **Đầu vào thiếu trường, sai định dạng hoặc `guests < 1` / không phải số nguyên:** API phải trả `400` kèm lỗi tiếng Việt thay vì lỗi `500` hay trả sai danh sách; UI phải chặn trước khi gửi. -> Chốt bằng bước kiểm ở **Task 1** và **Task 2**.
4. **Người dùng sửa ô giờ/ngày sau khi tìm nhưng chưa bấm `"Tìm phòng trống"` rồi bấm `"Đặt phòng này"`:** phải truyền tiêu chí của lần tìm đã áp dụng (`appliedSearch`), không lấy giá trị đang gõ dở chưa kiểm tra trống. -> Chốt bằng bước kiểm ở **Task 4**.
5. **Bấm `"Đặt phòng này"` khi chưa tìm kiếm, hoặc bấm tab `"Đặt phòng"` / nút từ `"Lịch của tôi"`:** `BookingForm` phải fallback an toàn về giá trị mặc định và không dính dữ liệu cũ từ lần tìm trước. -> Chốt bằng bước kiểm ở **Task 4**.

---

## File Structure

- Modify `server/index.js` — thêm route `GET /api/rooms/available` với kiểm tra đầu vào và truy vấn SQLite lọc theo `capacity` và lịch chưa hủy không trùng giờ.
- Modify `src/Rooms.jsx` — thêm biểu mẫu 4 ô + nút `"Tìm phòng trống"`, kiểm tra đầu vào phía client, gọi `GET /api/rooms/available`, hiển thị `"Không còn phòng phù hợp"` khi kết quả rỗng, và truyền `{ roomId, date, startTime, endTime }` khi bấm `"Đặt phòng này"`.
- Modify `src/styles.css` — thêm CSS bố cục cho thanh biểu mẫu tìm kiếm (`.room-search-form`) đồng bộ hệ thống style hiện có (`#b3121b`, bo góc `8px`).
- Modify `src/main.jsx` — đổi state `selectedRoomId` thành `bookingDraft` (`{ roomId, date, startTime, endTime } | null`) để chuyển dữ liệu từ `Rooms` sang `BookingForm` và xóa nháp khi mở tab `Đặt phòng` trực tiếp hoặc từ `MyBookings`.
- Modify `src/BookingForm.jsx` — nhận prop `initialBooking` và điền sẵn `roomId`, `date`, `startTime`, `endTime` (fallback về `empty` cho trường không truyền).

## Bảng tóm tắt task (đối chiếu nhanh theo Spec)

| Task | Hành vi / Tiêu chí spec | File sẽ sửa | Kết quả mong đợi | Cách kiểm |
|---|---|---|---|---|
| Task 1: API `GET /api/rooms/available` | Hành vi 2; Tiêu chí 1, 2, 3, 4 (backend); lịch hủy không giữ chỗ | `server/index.js` | API lọc đúng phòng đủ sức chứa, không trùng lịch chưa hủy; trả `400` khi `endTime <= startTime` hoặc tham số sai | Chạy `npm run server` trên dữ liệu mẫu ban đầu và gọi 6 request cụ thể (`curl.exe -i`) kiểm tra từng TC1–TC4, mảng rỗng, và lịch đã hủy |
| Task 2: Biểu mẫu 4 ô và kiểm tra giờ ở màn Phòng họp | Hành vi 1; Tiêu chí 4 (frontend) | `src/Rooms.jsx`, `src/styles.css` | Màn Phòng họp có đủ 4 ô (Ngày, Giờ bắt đầu, Giờ kết thúc, Số người), nút `"Tìm phòng trống"` màu `#b3121b` bo góc `8px`; báo lỗi tiếng Việt khi giờ kết thúc `<=` giờ bắt đầu hoặc thiếu/sai số người | Mở `http://localhost:5190`, kiểm tra đủ 4 ô + nút; thử nhập `10:00–10:00`, `11:00–10:00`, `0 người` -> hiện đúng thông báo lỗi và không gửi request sai |
| Task 3: Kết nối kết quả tìm phòng và trạng thái rỗng | Hành vi 2, 3; Tiêu chí 1, 2, 3 (UI end-to-end) | `src/Rooms.jsx` | Hiển thị đúng thẻ phòng trống theo kết quả API; hiện chính xác `"Không còn phòng phù hợp"` khi không có phòng đạt | Chạy đủ 4 kịch bản trên trình duyệt tại `http://localhost:5190`: TC1 (14/12 09:00–10:00 4 người), TC2 (10:00–11:00 4 người), TC3 (8 người), và 25 người -> đối chiếu danh sách thẻ và thông báo rỗng |
| Task 4: Điền sẵn phòng, ngày, giờ sang form đặt phòng | Hành vi 4 | `src/Rooms.jsx`, `src/main.jsx`, `src/BookingForm.jsx` | Bấm `"Đặt phòng này"` ở kết quả tìm thì mở form đặt phòng có sẵn đúng phòng, ngày, giờ của lần tìm gần nhất; không hỏng luồng mở tab trực tiếp | Tìm `14/12`, `09:00–10:00`, `4 người` -> bấm `"Đặt phòng này"` ở Phòng Trúc -> xác nhận 4 ô form đúng; kiểm thêm trường hợp sửa ô chưa bấm Tìm và mở tab `Đặt phòng` trực tiếp; chạy `npm run build` xác nhận không lỗi biên dịch |

---

### Task 1: Thêm API `GET /api/rooms/available`

**Files:**
- Modify: `server/index.js:22-35` (thêm nhánh xử lý `GET /api/rooms/available` trước hoặc ngay sau `GET /api/rooms`)

**Interfaces:**
- Consumes: bảng `rooms(id, name, capacity)` và `bookings(id, room_id, date, start_time, end_time, cancelled_at)` từ `server/db.js`.
- Produces:
  - Endpoint: `GET /api/rooms/available?date=YYYY-MM-DD&startTime=HH:MM&endTime=HH:MM&guests=N`
  - Response `200`: `Array<{ id: number, name: string, capacity: number }>` sắp theo `id ASC`
  - Response `400`: `{ error: "Giờ kết thúc phải sau giờ bắt đầu" }` (khi `endTime <= startTime`) hoặc `{ error: "Thông tin tìm kiếm chưa hợp lệ" }` (khi thiếu tham số, sai định dạng ngày `YYYY-MM-DD` / giờ `HH:MM`, hoặc `guests` không phải số nguyên dương `>= 1`).

- [ ] **Step 1: Chuẩn bị môi trường dữ liệu sạch để kiểm chứng baseline**

  Đảm bảo dữ liệu mẫu ban đầu của `server/db.js` (xóa `server/data.db` nếu đã tồn tại), chạy `npm run server`, xác nhận `GET http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=09:00&endTime=10:00&guests=4` hiện đang trả `404` `{ "error": "Không tìm thấy" }`.

- [ ] **Step 2: Bổ sung route `GET /api/rooms/available` trong `server/index.js`**

  - Tách hàm kiểm tra đầu vào nhỏ `parseRoomSearchParams(searchParams)` (trả `{ ok: true, date, startTime, endTime, guests }` hoặc `{ ok: false, error }`):
    - Kiểm tra đủ 4 tham số `date`, `startTime`, `endTime`, `guests`.
    - Kiểm tra `date` khớp `/^\d{4}-\d{2}-\d{2}$/`, `startTime` và `endTime` khớp `/^\d{2}:\d{2}$/`.
    - Kiểm tra `guests` là chuỗi số nguyên dương (`/^[1-9]\d*$/`) chuyển sang `Number`.
    - Kiểm tra `endTime > startTime`; nếu `endTime <= startTime`, trả lỗi `"Giờ kết thúc phải sau giờ bắt đầu"`.
  - Truy vấn SQLite:
    - Lấy `id, name, capacity` từ `rooms r` với điều kiện `r.capacity >= ?` và `NOT EXISTS (SELECT 1 FROM bookings b WHERE b.room_id = r.id AND b.date = ? AND b.cancelled_at IS NULL AND b.start_time < ? AND b.end_time > ?)` theo thứ tự `ORDER BY r.id ASC`.
  - Trả `send(response, 200, rows)`.

- [ ] **Step 3: Kiểm tra đủ 6 kịch bản API bằng dữ liệu mẫu trong `server/db.js`**

  Khởi động lại `npm run server` trên `server/data.db` sạch (gồm Phòng Sen 6 chỗ có lịch `2026-12-14 09:00–10:00`, Phòng Trúc 10 chỗ có lịch `2026-12-14 13:30–14:30`, Phòng Mai 20 chỗ có lịch `2026-12-15 14:00–15:30`), dùng `curl.exe -i` (để xem trực tiếp cả HTTP status lẫn JSON body, kể cả phản hồi `400`) lần lượt gọi và kiểm tra:
  1. **TC1 (trùng lịch):** `GET /api/rooms/available?date=2026-12-14&startTime=09:00&endTime=10:00&guests=4` -> `200`, đúng 2 phòng `[Phòng Trúc, Phòng Mai]` (không có `Phòng Sen`).
  2. **TC2 (giờ liền kề không trùng):** `GET /api/rooms/available?date=2026-12-14&startTime=10:00&endTime=11:00&guests=4` -> `200`, đủ 3 phòng `[Phòng Sen, Phòng Trúc, Phòng Mai]`.
  3. **TC3 (lọc sức chứa):** `GET /api/rooms/available?date=2026-12-14&startTime=10:00&endTime=11:00&guests=8` -> `200`, đúng 2 phòng `[Phòng Trúc, Phòng Mai]` (không có `Phòng Sen`).
  4. **TC4 (giờ không hợp lệ):**
     - `startTime=10:00&endTime=10:00` -> `400`, `{ "error": "Giờ kết thúc phải sau giờ bắt đầu" }`.
     - `startTime=11:00&endTime=10:00` -> `400`, `{ "error": "Giờ kết thúc phải sau giờ bắt đầu" }`.
     - `guests=0` hoặc thiếu `date` -> `400`, `{ "error": "Thông tin tìm kiếm chưa hợp lệ" }`.
  5. **Không phòng nào đạt:** `date=2026-12-14&startTime=10:00&endTime=11:00&guests=25` -> `200`, `[]`.
  6. **Lịch đã hủy không giữ chỗ:** gọi `PATCH /api/bookings/1/cancel` -> `200`, sau đó gọi lại kịch bản 1 (`2026-12-14`, `09:00–10:00`, `4 người`) -> `200`, có đủ 3 phòng (đã hiện lại `Phòng Sen`). Sau khi kiểm xong, tắt server và xóa `server/data.db` để đưa dữ liệu về mặc định.

---

### Task 2: Thêm biểu mẫu 4 ô và nút `"Tìm phòng trống"` kèm kiểm tra giờ ở màn Phòng họp

**Files:**
- Modify: `src/Rooms.jsx:1-70`
- Modify: `src/styles.css:221-262`

**Interfaces:**
- Consumes: danh sách phòng mặc định từ `GET /api/rooms` và style nút `.btn-primary` (`#b3121b`, bo góc `8px`) từ `src/styles.css`.
- Produces (nội bộ trong `src/Rooms.jsx` cho Task 3 và Task 4):
  - State biểu mẫu `searchForm`: `{ date: string, startTime: string, endTime: string, guests: string }` (ví dụ khởi tạo `date: '2026-12-14'`, `startTime: '09:00'`, `endTime: '10:00'`, `guests: '4'`).
  - Hàm `validateSearchForm(form) -> string` trả chuỗi rỗng `''` nếu hợp lệ, trả `"Giờ kết thúc phải sau giờ bắt đầu"` nếu `form.endTime <= form.startTime`, hoặc trả `"Vui lòng nhập đầy đủ ngày, giờ và số người hợp lệ"` nếu thiếu trường hoặc số người không phải số nguyên `>= 1`.
  - State `appliedSearch: { date: string, startTime: string, endTime: string, guests: number } | null` và `searchError: string`.

- [ ] **Step 1: Thêm biểu mẫu 4 ô và kiểm tra đầu vào trong `src/Rooms.jsx`**

  - Phía trên `.room-grid`, thêm `<form className="room-search-form" onSubmit={handleSearch} noValidate>` gồm đúng 4 trường:
    1. `Ngày` (`<input type="date" ... />`)
    2. `Giờ bắt đầu` (`<input type="time" ... />`)
    3. `Giờ kết thúc` (`<input type="time" ... />`)
    4. `Số người` (`<input type="number" min="1" step="1" ... />`)
    và 1 nút submit `<button type="submit" className="btn-primary">Tìm phòng trống</button>`.
  - Hiển thị `searchError` bằng `<p className="error-text" role="alert">` ngay dưới biểu mẫu khi có lỗi.
  - Khi `handleSearch` chạy: gọi `validateSearchForm(searchForm)`; nếu có lỗi thì `setSearchError(err)` và dừng ngay (không gọi API).

- [ ] **Step 2: Thêm bố cục gọn cho `.room-search-form` trong `src/styles.css`**

  - Căn 4 ô nhập liệu và nút `"Tìm phòng trống"` theo lưới responsive (không dùng bảng, giữ nền trắng, viền `--border`, bo góc `12px` khớp phong cách `form` hiện có; nút dùng `.btn-primary` màu `#b3121b`, bo góc `8px`).

- [ ] **Step 3: Kiểm tra giao diện và validation trên trình duyệt**

  Chạy `npm run server` và `npm run dev`, mở `http://localhost:5190` ở màn `Phòng họp`:
  1. Xác nhận có đủ 4 ô (`Ngày`, `Giờ bắt đầu`, `Giờ kết thúc`, `Số người`) và đúng nút `"Tìm phòng trống"` màu `#b3121b`, bo góc `8px`.
  2. Nhập `2026-12-14`, `10:00`, `10:00`, `4` -> bấm `"Tìm phòng trống"` -> hiện `"Giờ kết thúc phải sau giờ bắt đầu"`, tab Network không gửi request `/api/rooms/available`.
  3. Đổi giờ thành `11:00`–`10:00` -> bấm `"Tìm phòng trống"` -> hiện `"Giờ kết thúc phải sau giờ bắt đầu"`.
  4. Nhập số người `0` hoặc để trống ô Ngày -> bấm `"Tìm phòng trống"` -> hiện lỗi tiếng Việt, không gửi request.

---

### Task 3: Kết nối kết quả tìm phòng trống và trạng thái rỗng `"Không còn phòng phù hợp"`

**Files:**
- Modify: `src/Rooms.jsx`

**Interfaces:**
- Consumes:
  - `GET /api/rooms/available?date=...&startTime=...&endTime=...&guests=...` từ Task 1.
  - `validateSearchForm`, `searchForm`, `searchError`, `appliedSearch` từ Task 2.
- Produces:
  - State `hasSearched: boolean` và `searching: boolean` trong `src/Rooms.jsx`.
  - Cập nhật `rooms` và `appliedSearch` chỉ khi gọi `GET /api/rooms/available` thành công (`response.ok`).

- [ ] **Step 1: Nối `handleSearch` trong `src/Rooms.jsx` với `GET /api/rooms/available`**

  - Sau khi `validateSearchForm(searchForm)` trả về `''`, bật `searching = true`, xóa `searchError`, gọi `fetch('/api/rooms/available?...')` bằng `URLSearchParams`.
  - Nếu `!response.ok`: đọc `result.error` và hiển thị qua `searchError`, không ghi đè `appliedSearch`.
  - Nếu `response.ok`: cập nhật `setRooms(data)`, `setHasSearched(true)`, `setAppliedSearch({ date, startTime, endTime, guests: Number(guests) })`.
  - Vô hiệu hóa nút `"Tìm phòng trống"` trong lúc `searching === true`.

- [ ] **Step 2: Phân biệt trạng thái rỗng khi tìm kiếm trong `src/Rooms.jsx`**

  - Giữ biểu mẫu tìm kiếm luôn hiển thị kể cả khi `rooms.length === 0` (không thay toàn bộ màn hình bằng `.empty-state` làm mất form tìm lại).
  - Khi `rooms.length === 0`:
    - Nếu `hasSearched === true`: hiển thị chính xác `"Không còn phòng phù hợp"` trong `.empty-state`.
    - Nếu `hasSearched === false`: giữ nguyên `"Chưa có phòng họp nào."`.

- [ ] **Step 3: Kiểm tra 4 kịch bản end-to-end trên trình duyệt**

  Đảm bảo `server/data.db` ở trạng thái dữ liệu mẫu ban đầu, mở `http://localhost:5190`:
  1. **TC1:** Nhập `2026-12-14`, `09:00`, `10:00`, `4` -> bấm `"Tìm phòng trống"` -> chỉ hiện 2 thẻ `Phòng Trúc` (10 người) và `Phòng Mai` (20 người); không có `Phòng Sen`.
  2. **TC2:** Đổi giờ thành `10:00`, `11:00`, giữ `2026-12-14` và `4` -> bấm `"Tìm phòng trống"` -> hiện đủ 3 thẻ `Phòng Sen`, `Phòng Trúc`, `Phòng Mai`.
  3. **TC3:** Đổi số người thành `8`, giữ `2026-12-14`, `10:00`, `11:00` -> bấm `"Tìm phòng trống"` -> chỉ hiện `Phòng Trúc` và `Phòng Mai`; không có `Phòng Sen`.
  4. **Hành vi 3 (rỗng):** Đổi số người thành `25` -> bấm `"Tìm phòng trống"` -> hiện đúng dòng `"Không còn phòng phù hợp"` và biểu mẫu tìm kiếm vẫn hiển thị phía trên để đổi điều kiện tìm lại.

---

### Task 4: Điền sẵn phòng, ngày, giờ vào form đặt phòng khi bấm `"Đặt phòng này"`

**Files:**
- Modify: `src/Rooms.jsx` (nút `"Đặt phòng này"` truyền payload từ `appliedSearch`)
- Modify: `src/main.jsx:14-56` (đổi `selectedRoomId` sang `bookingDraft`)
- Modify: `src/BookingForm.jsx:1-15` (nhận `initialBooking` và khởi tạo đầy đủ `roomId`, `date`, `startTime`, `endTime`)

**Interfaces:**
- Consumes: `appliedSearch` từ Task 2 & Task 3.
- Produces:
  - `Rooms({ onBookRoom })`: gọi `onBookRoom({ roomId: room.id, date: appliedSearch.date, startTime: appliedSearch.startTime, endTime: appliedSearch.endTime })` nếu `appliedSearch !== null`, ngược lại gọi `onBookRoom({ roomId: room.id })`.
  - `App` (`src/main.jsx`): state `bookingDraft` kiểu `{ roomId?: number, date?: string, startTime?: string, endTime?: string } | null`, truyền `<BookingForm initialBooking={bookingDraft} />`.
  - `BookingForm({ initialBooking })`: khởi tạo state `form` với `roomId`, `date`, `startTime`, `endTime` lấy từ `initialBooking` (fallback từng trường sang `empty`).

- [ ] **Step 1: Cập nhật payload khi bấm `"Đặt phòng này"` trong `src/Rooms.jsx`**

  - Sửa `onClick` của nút `"Đặt phòng này"` để truyền `{ roomId: room.id }` khi `appliedSearch === null`, hoặc `{ roomId: room.id, date: appliedSearch.date, startTime: appliedSearch.startTime, endTime: appliedSearch.endTime }` khi đã có `appliedSearch`.

- [ ] **Step 2: Cập nhật luồng state trong `src/main.jsx` và `src/BookingForm.jsx`**

  - Trong `src/main.jsx`:
    - Thay `selectedRoomId` bằng `bookingDraft` (khởi tạo `null`).
    - `handleBookRoom(draft)` nhận object `{ roomId, date?, startTime?, endTime? }` (hoặc `null` khi không truyền) -> `setBookingDraft(draft ?? null)` và `setScreen('book')`.
    - Khi bấm nút điều hướng `"Đặt phòng"` trên header: `setBookingDraft(null)` trước khi `setScreen('book')` để không dính dữ liệu cũ của lần tìm trước.
    - Truyền `<BookingForm initialBooking={bookingDraft} />`; ở `MyBookings` giữ `onBookRoom={() => handleBookRoom(null)}`.
  - Trong `src/BookingForm.jsx`:
    - Đổi prop từ `{ initialRoomId }` sang `{ initialBooking }`.
    - Khởi tạo `form` từ `empty`, ghi đè `roomId: initialBooking?.roomId ? String(initialBooking.roomId) : empty.roomId`, `date: initialBooking?.date || empty.date`, `startTime: initialBooking?.startTime || empty.startTime`, `endTime: initialBooking?.endTime || empty.endTime`.
    - Đồng bộ lại `form` bằng `useEffect` khi `initialBooking` thay đổi (hoặc dùng `key` trên `<BookingForm>` nếu cần tái khởi tạo sạch).

- [ ] **Step 3: Kiểm tra luồng điền sẵn và không hồi quy**

  Mở `http://localhost:5190` với `server/data.db` sạch:
  1. Ở màn `Phòng họp`, tìm `2026-12-14`, `09:00`–`10:00`, `4` người -> bấm `"Đặt phòng này"` trên thẻ `Phòng Trúc` -> xác nhận màn `Đặt phòng họp` mở ra với: Phòng = `Phòng Trúc`, Ngày = `2026-12-14`, Từ = `09:00`, Đến = `10:00`.
  2. Quay lại `Phòng họp`, tìm `2026-12-14`, `10:00`–`11:00`, `4` người -> đổi ô `Giờ bắt đầu` thành `13:00` nhưng **không** bấm `"Tìm phòng trống"` -> bấm `"Đặt phòng này"` trên thẻ `Phòng Sen` -> xác nhận form nhận đúng `10:00`–`11:00` (giờ của lần tìm gần nhất, không lấy `13:00` chưa kiểm tra).
  3. Tải lại trang (chưa bấm `"Tìm phòng trống"`), bấm `"Đặt phòng này"` trên `Phòng Mai` -> xác nhận form chọn `Phòng Mai` và giữ ngày/giờ mặc định (`2026-12-16`, `09:00`–`10:00`).
  4. Bấm thẳng tab `"Đặt phòng"` trên header -> xác nhận form trở về giá trị mặc định sạch, không dính ngày/giờ cũ.
  5. Chạy `npm run build` trong thư mục bản sao dự án -> xác nhận đóng gói thành công (`dist/` tạo ra không lỗi cú pháp hay lỗi import).
