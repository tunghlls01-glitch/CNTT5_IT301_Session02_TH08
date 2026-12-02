# Phân tích và thiết kế: kiểm tra voucher Lazada

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lô | Cách xem `1` hoặc `2` (`str`). Cách `2` đọc thêm `k` rồi đổi sang `int`. | Cách `1` in từng voucher theo thứ tự phát và dòng tổng. Cách `2` in tối đa `k` voucher, mới nhất trước. | Lô rỗng in `Lô voucher đang trống.` Khi `k` sai, in `Lỗi: Số voucher phải là số nguyên dương`. Chọn sai in `Lựa chọn không hợp lệ.` |
| 2. Phát voucher | Mã và giá trị người dùng nhập (`str`). | Thêm `[mã, giá trị]` vào cuối lô rồi in mã, giá trị và số voucher hiện có. Mã đã có vẫn được phát. | Mã sai in `Lỗi: Mã voucher phải có 8 ký tự chữ hoặc số, bắt đầu bằng LZ`. Giá trị sai in `Lỗi: Giá trị phải là 10, 20, 50 hoặc 100 (nghìn đồng)`. |
| 3. Kiểm tra mã trùng | Lô hiện tại (`list`) và lựa chọn giải pháp (`str`). | In mỗi mã trùng một lần, kèm số lần xuất hiện, theo thứ tự mã tăng dần. | Lô rỗng, lô có một voucher hoặc mọi mã đều khác nhau in `Không có mã trùng.` Chọn sai in `Lựa chọn không hợp lệ.` |
| 4. Đo tốc độ | Các kích thước 1000, 2000, 4000 và lô giả lập tương ứng. | In thời gian của hai cách theo ms. Từ dòng thứ hai, in thêm tỉ lệ so với dòng trước. | Dòng đầu chỉ có thời gian đo. |
| 5. Thoát | Lựa chọn `5` (`str`). | In `Đã khóa lô voucher. Tạm biệt!` rồi kết thúc. | Nếu chọn sai ở menu chính, in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hiện lại menu. |

## 2. Luồng chương trình

1. Tạo lô mẫu một lần bằng `make_vouchers()`.
2. Hiện menu và đọc lựa chọn. Mục 1 xem lô, mục 2 phát thêm, mục 3 tìm mã trùng và mục 4 đo tốc độ.
3. Sau mỗi thao tác hoặc thông báo lỗi, hiện lại menu. Chọn 5 thì thoát.

## 3. Hai giải pháp tìm mã trùng

### Giải pháp 1

Dò cả lô cho từng mã chưa đếm. `checked` lưu các mã đã xử lý để mỗi mã chỉ xuất hiện một lần trong kết quả.

```text
Với mỗi mã trong lô:
    Nếu đã đếm mã này thì bỏ qua
    Ghi mã vào danh sách đã đếm
    Dò cả lô và đếm những voucher có cùng mã
    Nếu số lần từ 2 trở lên, lưu (mã, số lần)
Sắp xếp kết quả theo mã rồi trả về
```

Minh họa lượt dò trên lô mẫu.

```text
LZ8K2Q1A → vị trí 1, 3, 7 → 3 lần
LZ3M9P0B → vị trí 2, 5    → 2 lần
```

### Giải pháp 2

Tạo một danh sách mã đã sắp xếp. Các mã bằng nhau đứng cạnh nhau, còn lô gốc giữ thứ tự phát.

```text
Sắp xếp danh sách mã và trả về [] nếu danh sách rỗng
Bắt đầu nhóm đầu tiên với số đếm 1
Duyệt từ mã thứ hai:
    Nếu mã bằng mã của nhóm, tăng số đếm
    Nếu khác, lưu nhóm cũ khi số đếm từ 2 trở lên rồi bắt đầu nhóm mới
Xử lý nhóm cuối và trả về kết quả
```

Các nhóm trong lô mẫu sau khi sắp xếp.

```text
[LZ1X5W6D] [LZ3M9P0B × 2] [LZ7T4R2C] [LZ8K2Q1A × 3]
Kết quả     LZ3M9P0B (2 lần), LZ8K2Q1A (3 lần)
```

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (Big-O, số đo) | `O(n²)` trong trường hợp xấu nhất. Đo được 368,1 ms ở mốc 4.000. | `O(n log n)` để sắp xếp và `O(n)` để đếm. Đo được 0,3 ms ở mốc 4.000. |
| Bộ nhớ phụ | `O(n)` cho danh sách mã đã đếm trong trường hợp xấu nhất. | `O(n)` cho danh sách mã đã sắp xếp. |
| Độ dễ đọc | Hai vòng lặp thể hiện rõ mã nào đang được đếm. | Cần theo dõi mã hiện tại và số lần xuất hiện của nhóm. |
| Dễ bảo trì | Chỗ dễ sai là bỏ qua mã đã đếm. | Chỗ dễ sai là quên xử lý nhóm cuối. |
| Phù hợp lô 200.000 mã | Việc dò cả lô nhiều lần tăng nhanh khi số mã khác nhau tăng. | Sau khi sắp xếp, chỉ cần duyệt một lượt để đếm các nhóm. |

Đo bằng Python 3.14.4 trên Windows x64. Tỉ lệ dùng số đo trước khi làm tròn.

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 1.000 | 21,2 | 0,1 |
| 2.000 | 91,7 (x4,3) | 0,2 (x2,5) |
| 4.000 | 368,1 (x4,0) | 0,3 (x1,3) |

Với lô 200.000 voucher, chọn giải pháp 2 vì thời gian tăng chậm hơn cách dò từng mã. Ba lần chạy với lô giả lập 200.000 voucher mất 0,036–0,042 giây mỗi lần, dưới giới hạn 2 giây.
