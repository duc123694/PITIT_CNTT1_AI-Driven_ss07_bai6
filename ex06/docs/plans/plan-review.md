# Duyệt Plan: Tìm phòng trống (Ex06)

- **Spec đã duyệt:** [room-search.md](./specs/room-search.md)
- **Plan mới (đã sửa theo Superpowers `writing-plans`, ghi đè trực tiếp):** [room-search.md](./plans/room-search.md)
- **Dự án tham chiếu:** `starter-booking-app` (không sửa mã nguồn)

---

## 1. Bảng đối chiếu hành vi trong spec với task trong plan cũ

*(Plan cũ gồm 3 dòng: `1. Làm toàn bộ phần máy chủ và giao diện | server, src | có chức năng tìm phòng | chạy build`; `2. Thêm bộ lọc theo tầng và thiết bị | server, src | lọc được nhiều hơn | chạy build`; `3. Làm đẹp giao diện | src/styles.css | đẹp hơn | xem thấy ổn`.)*

| Điều trong spec | Task làm việc đó | Cách kiểm hiện tại | Vấn đề |
|---|---|---|---|
| **Hành vi 1:** Ở màn Phòng họp có 4 ô (ngày, giờ bắt đầu, giờ kết thúc, số người) và nút `"Tìm phòng trống"` | Gộp chung vào Task 1 (`Làm toàn bộ phần máy chủ và giao diện`) | `chạy build` | Task quá to, không chỉ rõ file `src/Rooms.jsx` hay tên 4 ô và nhãn nút; `chạy build` không kiểm tra được UI có đủ 4 ô và đúng nút tiếng Việt hay không. |
| **Hành vi 2 & Tiêu chí 1, 2, 3:** Kết quả chỉ gồm phòng đủ sức chứa và không có lịch chưa hủy trùng giờ (`14/12 09:00-10:00 4 người` không thấy Phòng Sen; `14/12 10:00-11:00 4 người` thấy cả 3 phòng; `8 người` không thấy Phòng Sen; lịch đã hủy không giữ chỗ) | Gộp chung vào Task 1 | `chạy build` | Không nêu rõ endpoint API hay file `server/index.js`; `vite build` không hề chạy server hay truy vấn SQLite nên sai công thức trùng giờ, quên lọc `cancelled_at IS NULL` hoặc sai lọc sức chứa đều lọt qua. |
| **Hành vi 3:** Không phòng nào đạt thì hiện `"Không còn phòng phù hợp"` | Không có task nào nêu rõ (ẩn trong Task 1) | `chạy build` | Dễ bị bỏ sót hoặc viết sai câu chữ tiếng Việt; không có kịch bản kiểm trạng thái rỗng (ví dụ tìm với 25 người). |
| **Hành vi 4:** Bấm `"Đặt phòng này"` ở kết quả thì form có sẵn phòng, ngày, giờ đã tìm | Không có task nào nêu rõ (ẩn trong Task 1) | `chạy build` | Code gốc trong `src/main.jsx` và `src/BookingForm.jsx` hiện mới chỉ truyền `initialRoomId`, chưa truyền `date`, `startTime`, `endTime`. Plan cũ không nhắc tới 2 file này và không có bước kiểm tra điền sẵn form. |
| **Tiêu chí 4:** Giờ kết thúc không sau giờ bắt đầu thì báo lỗi | Không có task nào nêu rõ (ẩn trong Task 1) | `chạy build` | Thiếu ràng buộc kiểm tra đầu vào ở cả backend (HTTP 400) lẫn frontend (hiện thông báo lỗi); `chạy build` không thử dữ liệu sai. |
| **Ngoài spec (Scope creep):** Không có trong spec (và bảng `rooms` trong `server/db.js` không có cột tầng hay thiết bị) | Task 2 (`Thêm bộ lọc theo tầng và thiết bị`) | `chạy build` | Làm thừa ngoài phạm vi spec, tự ý đụng schema cơ sở dữ liệu và tăng rủi ro hỏng chức năng chính. |
| **Ngoài spec / Mơ hồ:** Không có trong spec (chỉ cần tuân thủ quy ước thẻ và nút `#b3121b` bo góc `8px` trong `AGENTS.md` khi thêm form) | Task 3 (`Làm đẹp giao diện`) | `xem thấy ổn` | Mục tiêu chủ quan (`đẹp hơn`), cách kiểm cảm tính (`xem thấy ổn`), không gắn với hành vi nghiệp vụ nào. |

---

## 2. Trả lời bốn câu duyệt plan (Lesson 04)

1. **Mỗi hành vi trong spec có task nào làm không?**
   **Chưa đạt.** Cả 4 hành vi và 4 tiêu chí nghiệm thu bị gộp mơ hồ vào một dòng duy nhất là Task 1 (`Làm toàn bộ phần máy chủ và giao diện`). Các chi tiết bắt buộc như hiện đúng `"Không còn phòng phù hợp"`, truyền sẵn phòng/ngày/giờ sang `BookingForm`, và báo lỗi khi giờ kết thúc không sau giờ bắt đầu không hề được gọi tên nên rất dễ bị bỏ sót.

2. **Có task nào làm điều spec không yêu cầu không?**
   **Có.** Task 2 (`Thêm bộ lọc theo tầng và thiết bị`) hoàn toàn ngoài spec (và dữ liệu `rooms` hiện không có tầng hay thiết bị). Task 3 (`Làm đẹp giao diện`) cũng ngoài phạm vi spec và mơ hồ.

3. **Task nào quá to để kiểm trong vài phút?**
   **Task 1** quá to vì gộp cả backend (`server`) lẫn toàn bộ frontend (`src`): API, truy vấn SQLite, kiểm tra đầu vào, biểu mẫu 4 ô, hiển thị danh sách/trạng thái rỗng và luồng chuyển dữ liệu sang `BookingForm`. Nếu hỏng, rất khó khoanh vùng lỗi ở server hay giao diện. (Task 2 cũng ôm cả `server, src` ngoài việc bị thừa phạm vi.)

4. **Cách kiểm có thật là kiểm được, hay chỉ ghi "chạy build"?**
   **Không kiểm được hành vi.** Task 1 và Task 2 chỉ ghi `chạy build` (`vite build`), chỉ kiểm tra đóng gói frontend không lỗi cú pháp, không chạy server, không truy vấn SQLite, không kiểm chứng bất kỳ tiêu chí nghiệm thu nào. Task 3 ghi `xem thấy ổn` mang tính cảm tính, không tái lập hay đo lường được.

---

## 3. Lập lại plan theo kiến trúc `starter-booking-app` (dùng Superpowers `writing-plans`)

Đã lập lại plan mới tại [ex06/docs/plans/room-search.md](./plans/room-search.md) dựa trên cấu trúc thực tế của `starter-booking-app` (không viết code), gồm **4 task nhỏ, độc lập, đúng 100% phạm vi spec** (loại bỏ hoàn toàn Task 2 và Task 3 thừa):
1. **Task 1:** Thêm API `GET /api/rooms/available` trong `server/index.js`.
2. **Task 2:** Thêm biểu mẫu 4 ô, nút `"Tìm phòng trống"` và kiểm tra giờ ở màn Phòng họp (`src/Rooms.jsx`, `src/styles.css`).
3. **Task 3:** Kết nối kết quả tìm phòng trống và trạng thái rỗng `"Không còn phòng phù hợp"` (`src/Rooms.jsx`).
4. **Task 4:** Điền sẵn phòng, ngày, giờ vào form đặt phòng khi bấm `"Đặt phòng này"` (`src/Rooms.jsx`, `src/main.jsx`, `src/BookingForm.jsx`).

---

## 4. Tự làm thử mục "Cách kiểm" của một task trong plan mới (không viết code)

**Task được chọn:** **Task 1 — Thêm API `GET /api/rooms/available`** (trong [room-search.md](./plans/room-search.md)).

### Dữ liệu nền (đọc trực tiếp từ `starter-booking-app/server/db.js`)
- Bảng `rooms`:
  - `id=1`: `Phòng Sen`, sức chứa `6`
  - `id=2`: `Phòng Trúc`, sức chứa `10`
  - `id=3`: `Phòng Mai`, sức chứa `20`
- Bảng `bookings` (đều có `cancelled_at = NULL`):
  - `id=1`: `Phòng Sen` (`room_id=1`), `2026-12-14`, `09:00–10:00` (`Nam` — `Họp nhóm tuần`)
  - `id=2`: `Phòng Mai` (`room_id=3`), `2026-12-15`, `14:00–15:30` (`Nam` — `Demo cho khách`)
  - `id=3`: `Phòng Trúc` (`room_id=2`), `2026-12-14`, `13:30–14:30` (`Hà` — `Phỏng vấn`)

### Các bước thực hiện và dữ liệu kiểm chứng

1. **Bước 0 — Đưa dữ liệu về mặc định và khởi động API:**
   - Trên bản sao `starter-booking-app`, xóa `server/data.db` (nếu đã có) rồi chạy `npm run server`.
   - Xác nhận terminal in `API: http://localhost:5191` và `npm run show:bookings` hiện đúng 3 lịch mẫu ở trên.

2. **Bước 1 — Kiểm tra TC1 (trùng giờ với lịch chưa hủy):**
   - Lệnh / Dữ liệu vào: `curl.exe -i "http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=09:00&endTime=10:00&guests=4"`
   - Kết quả mong đợi: HTTP `200`, JSON trả về đúng 2 phòng:
     `[{"id":2,"name":"Phòng Trúc","capacity":10},{"id":3,"name":"Phòng Mai","capacity":20}]`
   - Đối chiếu spec: Không thấy `Phòng Sen` (vì trùng lịch `id=1` từ `09:00` đến `10:00` ngày `2026-12-14`).

3. **Bước 2 — Kiểm tra TC2 (khung giờ liền kề không trùng):**
   - Lệnh / Dữ liệu vào: `curl.exe -i "http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=11:00&guests=4"`
   - Kết quả mong đợi: HTTP `200`, JSON trả về đủ cả 3 phòng (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`).
   - Đối chiếu spec: Xác nhận mốc `10:00` chạm biên kết thúc của lịch `09:00–10:00` không bị tính là trùng.

4. **Bước 3 — Kiểm tra TC3 (lọc theo sức chứa):**
   - Lệnh / Dữ liệu vào: `curl.exe -i "http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=11:00&guests=8"`
   - Kết quả mong đợi: HTTP `200`, JSON trả về `[Phòng Trúc, Phòng Mai]`.
   - Đối chiếu spec: Không thấy `Phòng Sen` vì sức chứa `6 < 8`.

5. **Bước 4 — Kiểm tra TC4 (giờ kết thúc không sau giờ bắt đầu và tham số sai):**
   - Dữ liệu 4a (giờ bằng nhau): `curl.exe -i "http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=10:00&guests=4"`
     -> Kỳ vọng: HTTP `400`, `{"error":"Giờ kết thúc phải sau giờ bắt đầu"}`.
   - Dữ liệu 4b (giờ kết thúc trước giờ bắt đầu): `curl.exe -i "http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=11:00&endTime=10:00&guests=4"`
     -> Kỳ vọng: HTTP `400`, `{"error":"Giờ kết thúc phải sau giờ bắt đầu"}`.
   - Dữ liệu 4c (số người không hợp lệ): `curl.exe -i "http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=11:00&guests=0"`
     -> Kỳ vọng: HTTP `400`, `{"error":"Thông tin tìm kiếm chưa hợp lệ"}`.

6. **Bước 5 — Kiểm tra trường hợp không phòng nào đạt:**
   - Lệnh / Dữ liệu vào: `curl.exe -i "http://localhost:5191/api/rooms/available?date=2026-12-14&startTime=10:00&endTime=11:00&guests=25"`
   - Kết quả mong đợi: HTTP `200`, JSON `[]` (vì phòng lớn nhất là Phòng Mai chỉ 20 chỗ).

7. **Bước 6 — Kiểm tra lịch đã hủy không giữ chỗ (Hành vi 2 & `AGENTS.md`):**
   - Hủy lịch `id=1` của Phòng Sen: `curl.exe -i -X PATCH "http://localhost:5191/api/bookings/1/cancel"` -> Kỳ vọng HTTP `200`, `{"ok":true}`.
   - Gọi lại Bước 1 (`date=2026-12-14&startTime=09:00&endTime=10:00&guests=4`) -> Kỳ vọng HTTP `200`, JSON có đủ cả 3 phòng (gồm lại `Phòng Sen`).
   - Dọn dữ liệu: tắt server và xóa `server/data.db` để trả dữ liệu về trạng thái ban đầu.

### Đánh giá: Mục "Cách kiểm" có làm được không?
- **Có — làm được hoàn toàn, rõ ràng và đo được kết quả trong khoảng 2–3 phút.**
- Mỗi bước đều có dữ liệu đầu vào cụ thể khớp 100% dữ liệu khởi tạo của `server/db.js`, có HTTP status và nội dung JSON mong đợi cụ thể nên chỉ cần nhìn là biết đạt hay trượt, không mơ hồ như `chạy build`.
- **Điểm nhỏ đã phát hiện và cập nhật lại vào plan khi tự đi qua các bước:** Khi kiểm trên Windows PowerShell 5.1, nếu dùng `Invoke-RestMethod` cho Bước 4 (phản hồi `400`), PowerShell sẽ ném ngoại lệ và ẩn body JSON; đổi hướng dẫn sang dùng `curl.exe -i` giúp nhìn trực tiếp cả mã HTTP lẫn nội dung `{"error": ...}` ngay lập tức.
