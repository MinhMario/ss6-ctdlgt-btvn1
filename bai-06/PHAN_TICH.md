# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Trước khi chèn `route.insert(1, "Chợ Lớn")`:
- `_size = 3`, `_capacity = 4`
- `_data = ["Đón khách", "Bến Thành", "Sân bay", None]`

| Vòng (`j`) | Lệnh gán | `_data` sau vòng |
|---|---|---|
| `j = 1` | `_data[2] = _data[1]` (`"Bến Thành"`) | `["Đón khách", "Bến Thành", "Bến Thành", None]` |
| `j = 2` | `_data[3] = _data[2]` (`"Bến Thành"`) | `["Đón khách", "Bến Thành", "Bến Thành", "Bến Thành"]` |
| Sau vòng lặp | `_data[1] = "Chợ Lớn"`, `_size = 4` | `["Đón khách", "Chợ Lớn", "Bến Thành", "Bến Thành"]` |

**Vòng làm mất "Sân bay":** Ngay ở **vòng đầu tiên (`j = 1`)**, lệnh `_data[2] = _data[1]` đã ghi đè `"Bến Thành"` lên `"Sân bay"` trước khi `"Sân bay"` kịp được dịch sang ô `3`.

## 2. Vòng dịch đúng chiều; chạy tay lại

Vòng dịch phải đi **từ cuối về đầu**:

```python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

Chạy tay lại `route.insert(1, "Chợ Lớn")` với `_size = 3`, `_data = ["Đón khách", "Bến Thành", "Sân bay", None]`:

| Vòng (`j`) | Lệnh gán | `_data` sau vòng |
|---|---|---|
| `j = 3` | `_data[3] = _data[2]` (`"Sân bay"`) | `["Đón khách", "Bến Thành", "Sân bay", "Sân bay"]` |
| `j = 2` | `_data[2] = _data[1]` (`"Bến Thành"`) | `["Đón khách", "Bến Thành", "Bến Thành", "Sân bay"]` |
| Sau vòng lặp | `_data[1] = "Chợ Lớn"`, `_size = 4` | `["Đón khách", "Chợ Lớn", "Bến Thành", "Sân bay"]` |

**Số lần dịch:** `3 - 1 = 2` tham chiếu (`moves = 2`).

## 3. Vì sao lần chèn thứ hai báo `IndexError`

- Sau lần chèn thứ nhất (`insert(1, "Chợ Lớn")`), mảng đã đầy: **`_size = 4`** và **`_capacity = 4`** (chỉ số hợp lệ của `_data` chỉ từ `0` đến `3`).
- Ở lần chèn thứ hai (`route.insert(-1, "Quận 3")`), hàm `insert` cũ **không kiểm tra `self._size == self._capacity` để gọi `_resize(2 * self._capacity)`**.
- Khi vòng dịch chạy tới `j = 3` (`self._size - 1`), lệnh `self._data[j + 1] = self._data[j]` truy cập vào **`_data[4]`**, vượt quá độ dài `4` của `_data` nên báo `IndexError: list assignment index out of range`.

## 4. Chỉ số âm

- **Mã hiện tại:** Không có xử lý cho `index < 0`. Với `index = -1` và `_size = 4`, vòng `range(-1, 4)` chạy từ `j = -1` đến `3`, vừa dịch sai phần tử ở cuối mảng sang vị trí `0`, vừa gây tràn mảng ở `j = 3`.
- **Theo đặc tả (giống `list.insert`):**
  - Với `index = -1` (khi `_size = 4`): `index = -1 + 4 = 3` (chèn ngay trước phần tử cuối cùng).
  - Với `index = -99` (nhỏ hơn `-_size`): `index = -99 + 4 = -95 < 0`, kẹp về **`0`** (chèn vào đầu lộ trình).

## 5. Số tham chiếu phải dịch; Big-O

Với lộ trình có `n = 6` điểm (`len = 6`), số tham chiếu phải dịch là `n - index`:

| Chèn vào (`index`) | Số tham chiếu dịch |
|---|---|
| `0` (đầu lộ trình) | `6` |
| `2` (giữa lộ trình) | `4` |
| `len` (`6`, cuối lộ trình) | `0` |

- **Big-O của `insert`:**
  - **Trường hợp xấu nhất:** `O(n)` (chèn vào đầu mảng `index = 0` phải dịch toàn bộ `n` phần tử, hoặc khi mảng đầy phải `_resize` chép `n` phần tử).
  - **Trường hợp tốt nhất:** `O(1)` (chèn vào cuối mảng `index = len` và mảng chưa đầy, không cần dịch phần tử nào).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng `[]`, `insert(0, "A")` | `["A"]` | `["A"]` (Đạt) |
| Chèn khi đầy `["A", "B"]` (`_size = _capacity = 2`), `insert(0, "X")`, `insert(0, "Y")` | `["Y", "X", "A", "B"]`, `len = 4` | `["Y", "X", "A", "B"]`, `len = 4` (Đạt) |
| Chỉ số âm `["A", "B", "C"]`, `insert(-1, "X")` rồi `insert(-99, "Y")` | `["Y", "A", "B", "X", "C"]` | `["Y", "A", "B", "X", "C"]` (Đạt) |
| Chỉ số vượt `["Y", "A", "B", "X", "C"]`, `insert(99, "Z")` | `["Y", "A", "B", "X", "C", "Z"]` | `["Y", "A", "B", "X", "C", "Z"]` (Đạt) |
