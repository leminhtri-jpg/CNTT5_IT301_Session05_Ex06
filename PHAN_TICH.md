# Phân tích lỗi chèn điểm dừng vào lộ trình GrabCar

## 1. Chạy tay lần chèn “Chợ Lớn” của mã hiện tại

Sau khi thêm ba điểm, `_size = 3`, `_capacity = 4`. Ô số 3 đang dự phòng. Gọi `insert(1, "Chợ Lớn")` thì vòng lặp cũ chạy với `j = 1`, sau đó `j = 2`.

| Bước | Lệnh gán | `_data` sau bước |
|---|---|---|
| Ban đầu | | `["Đón khách", "Bến Thành", "Sân bay", None]` |
| `j = 1` | `_data[2] = _data[1]` | `["Đón khách", "Bến Thành", "Bến Thành", None]` |
| `j = 2` | `_data[3] = _data[2]` | `["Đón khách", "Bến Thành", "Bến Thành", "Bến Thành"]` |
| Ghi điểm mới | `_data[1] = "Chợ Lớn"` | `["Đón khách", "Chợ Lớn", "Bến Thành", "Bến Thành"]` |

“Sân bay” mất ngay tại `j = 1`. Ô số 2 bị ghi đè trước khi “Sân bay” được chuyển sang ô số 3. Vì thế ở lượt `j = 2`, giá trị đọc từ ô số 2 đã là “Bến Thành”.

## 2. Vòng dịch đúng chiều và số lần dịch

Dùng `for j in range(n, index, -1)` và gán `_data[j] = _data[j - 1]`. Với `n = 3`, `index = 1`, vòng lặp chạy như sau:

| Bước | Lệnh gán | `_data` sau bước |
|---|---|---|
| Ban đầu | | `["Đón khách", "Bến Thành", "Sân bay", None]` |
| `j = 3` | `_data[3] = _data[2]` | `["Đón khách", "Bến Thành", "Sân bay", "Sân bay"]` |
| `j = 2` | `_data[2] = _data[1]` | `["Đón khách", "Bến Thành", "Bến Thành", "Sân bay"]` |
| Ghi điểm mới | `_data[1] = "Chợ Lớn"` | `["Đón khách", "Chợ Lớn", "Bến Thành", "Sân bay"]` |

Tổng số tham chiếu đã dịch là `3 - 1 = 2`. Lệnh ghi “Chợ Lớn” vào vị trí chèn không được tính vào `moves`.

## 3. Vì sao lần chèn thứ hai báo IndexError?

Sau lần chèn thứ nhất, `_size = 4` và `_capacity = 4`. Vùng lưu trữ chỉ có các ô từ 0 đến 3.

Ở lần chèn thứ hai, mã cũ chưa mở rộng mảng. Khi `j = 3`, lệnh `_data[j + 1] = _data[j]` cố ghi vào `_data[4]`, nên phát sinh `IndexError`.

Bản sửa gọi `_resize(8)` trước khi dịch. Bốn tham chiếu được chép sang vùng mới và được tính vào `copies`. Sau đó việc dịch điểm dừng để chèn mới được tính vào `moves`.

## 4. Xử lý chỉ số âm

Mã cũ chỉ kiểm tra `index > _size`, nên giữ nguyên `index = -1`. Vòng lặp bắt đầu ở `j = -1` và thực hiện `_data[0] = _data[-1]`, làm sai cả điểm đầu.

Theo đặc tả, với `n = 4`:

- `index = -1` trở thành `4 + (-1) = 3`, tức là chèn trước điểm cuối.
- `index = -99` cho `4 - 99 = -95`, nên lấy vị trí 0 để chèn đầu. Nếu giữ nguyên `-99`, mã cũ sẽ truy cập ngoài vùng lưu trữ.
- `index = 99` lớn hơn 4 nên lấy vị trí 4 để chèn cuối.

## 5. Số tham chiếu phải dịch và Big-O

Gọi `n` là số điểm trước khi chèn và `i` là chỉ số sau khi chuẩn hóa. Số tham chiếu phải dịch là `n - i`.

| Vị trí chèn với 6 điểm | Số tham chiếu dịch |
|---|---:|
| Chỉ số 0 | `6 - 0 = 6` |
| Chỉ số 2 | `6 - 2 = 4` |
| Chỉ số `len(route) = 6` | `6 - 6 = 0` |

Trường hợp tốt nhất là **O(1)** khi chèn cuối và còn ô dự phòng. Trường hợp xấu nhất là **O(n)** khi chèn đầu hoặc phải mở rộng vùng lưu trữ. Chèn cuối lúc mảng đầy vẫn có `moves = 0`, nhưng `_resize` phải chép `n` tham chiếu.

## 6. Bốn bộ dữ liệu thử

Mỗi dòng bắt đầu bằng một lộ trình mới. Số lượt dịch và chép ghi ở đây là phần tăng thêm do thao tác chèn.

| Trường hợp | Dữ liệu và thao tác | Kết quả mong đợi | Kết quả chạy bản sửa |
|---|---|---|---|
| Lộ trình rỗng | `[]`, gọi `insert(0, "A")` | `["A"]`, dịch 0 | Đúng, có 1 điểm |
| Chèn khi đầy | `["A", "B"]`, capacity 2, gọi `insert(0, "X")` | `["X", "A", "B"]`, capacity lên 4 | Đúng, chép 2 và dịch 2 |
| Chỉ số âm | `["A", "B", "C"]`, chèn `"X"` ở `-1`, sau đó chèn `"Y"` ở `-99` | Lần đầu `["A", "B", "X", "C"]`, lần sau `["Y", "A", "B", "X", "C"]` | Đúng, lần lượt dịch 1 và 4 |
| Chỉ số vượt | `["A", "B", "C", "D"]`, gọi `insert(99, "E")` | `["A", "B", "C", "D", "E"]`, dịch 0 | Đúng, chép 4 khi mở rộng và dịch 0 |