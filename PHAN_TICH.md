# Phân tích và thiết kế: tổng đài Mobifone

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không cần nhập | In từng cuộc gọi kèm số thứ tự và dòng `Đang chờ: <n> cuộc gọi` | Hàng chờ rỗng in: `Không có cuộc gọi đang chờ.` và `Đang chờ: 0 cuộc gọi` |
| 2 | Số điện thoại (str, 10 chữ số bắt đầu bằng 0) | `Đã xếp <MÃ> (<số>), vị trí <n>.` (mã mới tăng dần, không dùng lại) | `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0` hoặc `Lỗi: Số <số> đang trong hàng chờ` (hàng chờ giữ nguyên) |
| 3 | Không cần nhập | `Đang nghe <MÃ> (<số>).` | Hàng chờ rỗng in: `Lỗi: Không có cuộc gọi đang chờ` |
| 4 | Không cần nhập | `Tiếp theo: <MÃ> (<số>)` (không lấy ra khỏi hàng chờ) | Hàng chờ rỗng in: `Không có cuộc gọi đang chờ.` |
| Menu | Lựa chọn 1-5 (str) | Chạy đúng chức năng; chọn 5 in `Tổng đài kết thúc ca trực. Tạm biệt!` rồi dừng | Nhập sai (chữ, số ngoài 1-5, Enter trống) in: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại |

## 2. Luồng chương trình

1. Khởi tạo hàng chờ mẫu gồm 3 cuộc gọi (`CG001`, `CG002`, `CG003`) bằng `make_queue()`.
2. Chạy vòng lặp `while True`:
   - In menu chính 1-5 và đọc lựa chọn của người dùng.
   - Chọn 1: lấy danh sách từ `waiting(queue)` để in từng cuộc gọi và số lượng `queue.size()`.
   - Chọn 2: nhập số điện thoại, gọi `incoming(queue, phone_text)`. Nếu hợp lệ thì cấp mã mới, `enqueue` vào cuối và in vị trí; sai báo `ValueError` thì in `Lỗi: <thông báo>`.
   - Chọn 3: gọi `answer(queue)` lấy cuộc gọi ở đầu bằng `dequeue()`; hàng trống thì bắt `ValueError` và in `Lỗi: Không có cuộc gọi đang chờ`.
   - Chọn 4: nếu hàng rỗng thì báo không có cuộc gọi, ngược lại gọi `queue.peek()` in cuộc gọi tiếp theo (không lấy ra).
   - Chọn 5: in lời chào rồi `break` thoát chương trình.
   - Nhập khác 1-5: báo lựa chọn không hợp lệ rồi quay lại menu.

## 3. Sơ đồ head, tail

Ví dụ hàng chờ đang có 2 cuộc gọi `CG001`, `CG002`, nhận đến khi hết rồi có cuộc gọi mới `CG003`:

1. Ban đầu (`_size = 2`):
```text
head                  tail
 |                     |
[CG001] -> [CG002] -> None
```

2. Sau `dequeue()` nhận `CG001` (`_size = 1`):
```text
head, tail
    |
 [CG002] -> None
```

3. Sau `dequeue()` nhận `CG002` — lấy phần tử cuối cùng (`_size = 0`):
```text
head = None, tail = None
```
(Phải đặt `self.tail = None` khi `self.head` thành `None`; nếu quên, `tail` vẫn trỏ tới node `CG002` cũ nên lần `enqueue` sau sẽ nối sai và để `head` vẫn là `None`.)

4. Sau `enqueue(CG003)` khi hàng đang rỗng (`_size = 1`):
```text
head, tail
    |
 [CG003] -> None
```

## 4. Big-O và so với list

Vì sao hàng đợi cần cả `head` và `tail`:
- `dequeue()` và `peek()` lấy/xem ở đầu hàng nên chỉ cần `head` là làm được trong O(1).
- `enqueue()` thêm vào cuối hàng: nhờ có `tail`, ta nối thẳng vào `self.tail.next` trong O(1). Nếu chỉ có `head` mà không có `tail`, mỗi lần `enqueue()` phải duyệt từ đầu tới cuối danh sách mất O(n).

Big-O thời gian các phương thức của `LinkedQueue`:
- `enqueue`: O(1)
- `dequeue`: O(1)
- `peek`: O(1)
- `is_empty`: O(1)
- `size`: O(1) (nhờ lưu sẵn biến `_size`, không duyệt)
(Riêng hàm nghiệp vụ `incoming` cần duyệt hàng chờ để kiểm tra trùng số điện thoại nên tốn O(n), còn `answer` tốn O(1).)

Vì sao `list.pop(0)` không phù hợp khi hàng chờ dài:
- Với `list` Python, `pop(0)` xóa phần tử ở chỉ số 0 nên phải dịch toàn bộ `n - 1` tham chiếu còn lại sang trái một ô, tốn O(n) cho mỗi lần nhận cuộc gọi.
- Khi hàng chờ dài ở giờ cao điểm, nhận `n` cuộc gọi sẽ tốn tổng cộng O(n^2) thao tác dịch, làm hệ thống chậm dần. Dùng `LinkedQueue` giúp cả `enqueue` và `dequeue` đều giữ ổn định ở O(1).
