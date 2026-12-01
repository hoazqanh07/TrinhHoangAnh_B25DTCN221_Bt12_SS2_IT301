# Phân tích và thiết kế: ước lượng thời gian chạy báo cáo đêm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `normalize(complexity)` | `complexity`: `str` | 1 trong 5 chuỗi chuẩn của `SUPPORTED` | Thừa dấu cách, sai hoa/thường, có `2` vẫn ra chuỗi chuẩn; loại không hỗ trợ trả về `None`. |
| `estimate_steps(complexity, n)` | `complexity`: `str`, `n`: `int` | Số bước (`int`, tối thiểu `1`) | Loại lạ hoặc `n <= 0` trả về `None`; `n = 1` với `O(log n)` hay `O(n log n)` trả về `1`. |
| `growth_ratio(complexity, n1, n2)` | `complexity`: `str`, `n1, n2`: `int` | Tỉ lệ bước `n2 / n1` (`float`, tròn 1 chữ số) | Một trong hai đầu vào ra `None` thì trả về `None`. |
| `fits_window(complexity, n, steps_per_second, seconds)` | `complexity`: `str`, `n, steps_per_second, seconds`: `int` | Chuỗi báo `"Kịp: ..."` hoặc `"Không kịp: ..."` | Loại lạ báo không hỗ trợ (giữ nguyên tên gốc); `n <= 0` báo dữ liệu phải lớn hơn `0`. |

## 2. Các bước chuẩn hóa

| Cách viết | Sau bước 1 (bỏ khoảng trắng) | Sau bước 2 (đổi `²` thành `^2`) | Sau bước 3 (chữ thường) | Kết quả |
|---|---|---|---|---|
| `" o(log N) "` | `"o(logN)"` | `"o(logN)"` | `"o(logn)"` | `"O(log n)"` |
| `"O( n log n )"` | `"O(nlogn)"` | `"O(nlogn)"` | `"o(nlogn)"` | `"O(n log n)"` |
| `"O(n²)"` | `"O(n²)"` | `"O(n^2)"` | `"o(n^2)"` | `"O(n^2)"` |

## 3. Mã giả của estimate_steps; vì sao dùng halvings
Hàm estimate_steps(complexity, n):
    norm = normalize(complexity)
    Nếu norm là None hoặc n <= 0:
        Trả về None

    Nếu norm == "O(1)":
        steps = 1
    Ngược lại nếu norm == "O(log n)":
        steps = halvings(n)
    Ngược lại nếu norm == "O(n)":
        steps = n
    Ngược lại nếu norm == "O(n log n)":
        steps = n * halvings(n)
    Ngược lại nếu norm == "O(n^2)":
        steps = n * n

    Trả về max(1, steps)
Hàm halvings(n) dùng phép chia nguyên // 2 nên cho kết quả số nguyên chính xác với mọi n rất lớn, tránh sai số số thực của math.log.
## 4. growth_ratio của O(n) và O(log n)
Với O(n): Số bước bằng đúng n, nên tỉ số bước khi tăng từ n1 lên n2 luôn bằng n2 / n1.
Với O(log n): Khi n tăng gấp nhiều lần, số lần chia đôi chỉ cộng thêm một số bước rất nhỏ, nên tỉ số giữa hai lần chia đôi xấp xỉ nhau và luôn gần 1.
## 5. Độ phức tạp

| Hàm | Thời gian | Lý do |
|---|---|---|
| `halvings` |O(log n) |Mỗi vòng lặp chia đôi n cho đến khi còn 1.|
| `estimate_steps` |O(log n) |Tốn nhiều nhất O(log n) khi gọi halvings(n), các phép nhân số nguyên còn lại chỉ mất O(1). |
