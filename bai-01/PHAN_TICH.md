# Phân tích và thiết kế: tra cứu kho trang sức PNJ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem kho | Chọn `1` | `0. PNJ1003 | ...` đến `6. PNJ1030 | ...` | Kho rỗng: không in dòng nào |
| 2. Tra mã | `code` (`str`, không phân biệt hoa/thường) | `Tìm thấy <mã> | <tên> ở vị trí <i> (<k> lần xét)` | Không có: `Không có <mã> (<k> lần xét)`; sai mã: `Lỗi: Mã sản phẩm phải có dạng PNJ và 4 chữ số` |
| 3. Thêm sản phẩm | `code`, `name` (`str`) | `Đã thêm <mã> ở vị trí <i>` | Trùng: `Lỗi: Mã sản phẩm đã có: <mã>`; tên sai: `Lỗi: Tên sản phẩm phải có từ 1 đến 30 ký tự` |
| 4. Thoát | Chọn `4` | `Kho có <n> sản phẩm. Tạm biệt!` | Sai menu: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

1. Khởi tạo `items = make_stock()`.
2. Vòng lặp menu `1..4`:
   - `1`: duyệt in từng phần tử kèm chỉ số từ 0.
   - `2`: chuẩn hóa bằng `check_code`, gọi `find_item`, in kết quả và số lần xét.
   - `3`: gọi `add_item` để kiểm tra mã/tên/trùng và chèn đúng vị trí.
   - `4`: in tổng số sản phẩm và thoát.

## 3. Tìm kiếm nhị phân: giải thuật, lưu đồ, chạy tay

- B1: Khởi tạo `lo = 0`, `hi = len(items) - 1`, `steps = 0`.
- B2: Khi `lo <= hi`, tính `mid = (lo + hi) // 2`, tăng `steps += 1`.
- B3: Nếu `items[mid][0] == target`, trả `(mid, steps)`.
- B4: Nếu `items[mid][0] < target`, đặt `lo = mid + 1`; ngược lại đặt `hi = mid - 1`.
- B5: Hết vòng lặp, trả `(None, steps)`.

Lưu đồ tóm tắt:
`[Bắt đầu] -> [lo <= hi?] --No--> [Trả (None, steps)]`
`       |Yes`
`       v`
`[mid = (lo+hi)//2; steps += 1]`
`       |--> [== target?] --Yes--> [Trả (mid, steps)]`
`       |No`
`       v`
`[< target?] --Yes--> [lo = mid + 1] --+`
`       |No                            |`
`       +--> [hi = mid - 1] ----------+`

Chạy tay trên danh sách 7 phần tử (chỉ số 0..6):
- `PNJ1003`: `(lo=0, hi=6, mid=3)` -> `(0, 2, mid=1)` -> `(0, 0, mid=0)` -> khớp tại `0` (3 lần xét).
- `PNJ1030`: `(0, 6, mid=3)` -> `(4, 6, mid=5)` -> `(6, 6, mid=6)` -> khớp tại `6` (3 lần xét).
- `PNJ1020`: `(0, 6, mid=3)` -> `(4, 6, mid=5)` -> `(4, 4, mid=4)` -> `hi=3 < lo=4` -> `(None, 3)`.

## 4. Vì sao `lo <= hi`; vì sao vòng lặp dừng

- Nếu dùng `lo < hi`, khi đoạn thu hẹp còn đúng 1 phần tử (`lo == hi == 0` với `PNJ1003` hoặc `lo == hi == 6` với `PNJ1030`), vòng lặp thoát trước khi xét `items[mid]`, làm mã đầu và mã cuối bị báo không có.
- Mỗi bước độ dài đoạn `[lo, hi]` giảm chặt (hoặc `lo` tăng, `hi` giảm), nên sau hữu hạn bước `lo > hi` và vòng lặp luôn dừng.

## 5. Số lần xét nhiều nhất và Big-O

- Với $n$ phần tử, số lần xét tối đa là $\lfloor \log_2 n \rfloor + 1$ (với $n = 9000$, tối đa 14 lần xét).
- Tra cứu `find_item`: thời gian $O(\log n)$, bộ nhớ phụ $O(1)$.
- Thêm sản phẩm `add_item`: tìm vị trí $O(\log n)$, `list.insert` dịch chuyển phần tử $O(n)$ -> tổng thời gian $O(n)$.
