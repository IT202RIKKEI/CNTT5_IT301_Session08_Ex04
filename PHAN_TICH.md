# Phân tích và thiết kế: Lịch sử xem Galaxy Play

## 1. Input / Output & Luồng chương trình

### Bảng Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| `1. Xem lịch sử` | Chọn `"1"` (`str`), sau đó chọn thứ tự `"1"` hoặc `"2"` (`str`) | - Chọn `"1"`: chuỗi duyệt ngược `to_text_backward()` (mới nhất trước) và dòng `"<size> mục"`<br>- Chọn `"2"`: chuỗi duyệt xuôi `to_text()` (cũ nhất trước) và dòng `"<size> mục"` | Nhập thứ tự khác `"1"` và `"2"` in `"Lựa chọn không hợp lệ."` |
| `2. Xem một phim` | Chọn `"2"`, tên phim (`str`, độ dài 1–40 ký tự sau `.strip()`) | `"Đã ghi <tên> vào lịch sử."`; nếu vượt `MAX_ITEMS = 6` in thêm `"Đã bỏ mục cũ nhất: <tên_cũ>."` | Tên rỗng, toàn khoảng trắng hoặc > 40 ký tự in `"Lỗi: Tên phim phải có từ 1 đến 40 ký tự"` |
| `3. Xóa mục vừa xem` | Chọn `"3"` (`str`) | `"Đã xóa <tên_ở_tail> khỏi lịch sử."` | Lịch sử rỗng (`size == 0`) in `"Lỗi: Lịch sử xem đang trống"` |
| `4. Nhập mục cũ từ thiết bị khác` | Chọn `"4"`, tên phim cũ (`str`, độ dài 1–40 ký tự sau `.strip()`) | `"Đã nhập <tên> vào đầu lịch sử."` (chèn vào `head`) | Tên sai quy tắc in `"Lỗi: Tên phim phải có từ 1 đến 40 ký tự"`; danh sách đã đủ 6 mục in `"Lỗi: Lịch sử đã đủ 6 mục, không nhập thêm mục cũ"` |
| `5. Thoát` | Chọn `"5"` (`str`) | `"Hẹn gặp lại trên Galaxy Play!"` và kết thúc chương trình | Nhập ký tự/số ngoài `1–5` in `"Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."` |

### Luồng chương trình (Các bước thực thi)

1. **Khởi tạo:** `main()` gọi `make_history()` tạo một đối tượng `WatchHistory` quản lý đồng thời `head` (mục cũ nhất), `tail` (mục mới nhất) và `size = 4` với 4 phim mẫu xếp từ cũ đến mới.
2. **Vòng lặp chính:** Chạy `while True`, gọi `show_menu()` in 5 lựa chọn và đọc chuỗi nhập từ bàn phím.
3. **Điều phối và xử lý ngoại lệ (`try...except ValueError`):**
   * **Chọn `1`:** Đọc lựa chọn phụ (`1` hoặc `2`). Gọi `to_text_backward()` (duyệt theo con trỏ `prev` từ `tail`) hoặc `to_text()` (duyệt theo con trỏ `next` từ `head`), sau đó in tổng số `history.size`.
   * **Chọn `2` (`watch`):** Chuẩn hóa và kiểm tra tên qua `check_title(text)`. Nếu `history.size >= 6`, gọi `history.remove_first()` để loại bỏ node cũ nhất ở `head`, sau đó gọi `history.add_last(title)` để ghi phim vừa xem vào `tail`.
   * **Chọn `3` (`undo_last`):** Kiểm tra `history.size == 0`; nếu có phần tử thì gọi `history.remove_last()` để xóa node ở `tail`.
   * **Chọn `4` (`import_old`):** Kiểm tra tên qua `check_title(text)` trước, sau đó kiểm tra nếu `history.size >= 6` thì ném `ValueError`; ngược lại gọi `history.add_first(title)` để chèn vào đầu danh sách (`head`).
   * **Chọn `5`:** In lời chào tạm biệt và dùng `break` thoát khỏi vòng lặp.

---

## 2. Sơ đồ `prev`, `next`, `head`, `tail`

### Trường hợp A: Danh sách có 3 node (`A <-> B <-> C`)

* **Trạng thái ban đầu (`size = 3`):**
  ```text
  None <─ [prev | head: A | next] <─> [prev | B | next] <─> [prev | tail: C | next] ─> None
  ```

* **Sau khi gọi `remove_first()` (xóa `A`, `size = 2`):**
  1. Lưu giá trị `"A"`, dời `head = head.next` (sang `B`).
  2. Gán `head.prev = None` để ngắt liên kết ngược về node cũ `A`.
  ```text
  None <─ [prev | head: B | next] <─> [prev | tail: C | next] ─> None
  ```

* **Sau khi gọi tiếp `remove_last()` (xóa `C`, `size = 1`):**
  1. Lưu giá trị `"C"`, dời `tail = tail.prev` (lùi về `B`).
  2. Gán `tail.next = None` để ngắt liên kết xuôi tới node cũ `C`.
  ```text
  None <─ [prev | head / tail: B | next] ─> None
  ```

### Trường hợp B: Danh sách có 1 node duy nhất (`A`)

* **Trạng thái ban đầu (`size = 1`):**
  ```text
  None <─ [prev | head / tail: A | next] ─> None
  ```

* **Sau khi gọi `remove_first()` hoặc `remove_last()` (`size = 0`):**
  1. Nhận diện `head is tail`, đưa đồng thời cả hai con trỏ đầu và cuối về `None`.
  2. Giảm `size` từ `1` về `0`.
  ```text
  head = None
  tail = None
  ```

---

## 3. So sánh Danh sách liên kết đơn và Danh sách liên kết đôi

| Tiêu chí so sánh | Danh sách liên kết đơn (`head`, `tail`) | Danh sách liên kết đôi (`head`, `tail`, `prev`, `next`) | Giải thích kỹ thuật |
|---|---|---|---|
| `add_first(value)` | $O(1)$ | $O(1)$ | Chỉ tạo node mới, cập nhật tham chiếu đầu và tăng `size`. |
| `add_last(value)` | $O(1)$ | $O(1)$ | Nhờ giữ sẵn con trỏ `tail`, nối trực tiếp vào cuối mà không cần duyệt. |
| `remove_first()` | $O(1)$ | $O(1)$ | Dời `head = head.next` (ở danh sách đôi cập nhật thêm `head.prev = None`). |
| `remove_last()` | **$O(n)$** | **$O(1)$** | Danh sách đơn không có con trỏ ngược nên phải duyệt từ `head` để tìm node đứng ngay trước `tail`; danh sách đôi truy cập thẳng `tail.prev` trong $O(1)$. |
| In mới nhất trước (duyệt ngược) | **$O(n)$** (tốn thêm bộ nhớ phụ hoặc phải đảo list) | **$O(n)$** (duyệt trực tiếp, không tốn thêm mảng phụ/đệ quy) | Danh sách đôi đi thẳng từ `tail` ngược về `head` bằng con trỏ `prev` tương tự như duyệt xuôi. |
| Bộ nhớ thêm mỗi node | 1 con trỏ (`next`) — tốn ít hơn ~8 byte/node (trên kiến trúc 64-bit) | 2 con trỏ (`prev` và `next`) — tốn thêm 1 tham chiếu `prev` cho mỗi node | Đánh đổi thêm 1 trường tham chiếu `prev` trên mỗi `DNode` để đổi lấy tốc độ $O(1)$ khi xóa cuối và khả năng duyệt hai chiều linh hoạt. |