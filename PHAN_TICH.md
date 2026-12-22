# Phân tích lỗi: gộp lịch chuyến hai nơi xuất phát

Trace dưới đây áp dụng cho **mã legacy bị lỗi trong đề bài**, trước khi sửa `merge`.

## 1. Chạy tay mã hiện tại

Với `left = ["05:30", "07:00", "09:15", "13:00"]` và
`right = ["06:00", "07:00", "10:30", "22:00"]`:

| Vòng | i đầu vòng | j đầu vòng | Cặp so sánh | Nhánh | result sau vòng |
|---|---:|---:|---|---|---|
| 1 | 0 | 0 | `"05:30"` và `"06:00"` | `if` | `["05:30"]` |
| 2 | 1 | 0 | `"07:00"` và `"06:00"` | `else` | `["05:30", "06:00"]` |
| 3 | 2 | 0 | `"09:15"` và `"06:00"` | `else` | `["05:30", "06:00", "06:00"]` |
| 4 | 3 | 0 | `"13:00"` và `"06:00"` | `else` | `["05:30", "06:00", "06:00", "06:00"]` |

Sau vòng 4, `i == len(left)` nên vòng lặp dừng. Phần nối đuôi của legacy chỉ
thực hiện `result.extend(left[i:])`; `left[i:]` rỗng, còn `right[j:]` vẫn là
`["06:00", "07:00", "10:30", "22:00"]` nhưng không được nối. Kết quả legacy
vì vậy là `["05:30", "06:00", "06:00", "06:00"]`.

## 2. Vì sao 06:00 bị lặp và các chuyến Miền Đông bị bỏ qua

Trong nhánh `else`, legacy thêm `right[j]` nhưng lại tăng `i` (`i += 1`) thay vì
tăng `j`. Vì `j` luôn bằng 0, cùng chuyến `"06:00"` được thêm ba lần; trong khi
chỉ số Miền Đông tiến lên, bỏ qua `"07:00"`, `"09:15"` và `"13:00"`. Điều này
vi phạm bước B4: phải dịch chỉ số của list vừa lấy phần tử.

## 3. Vì sao mất chuyến 22:00

Legacy chỉ nối phần đuôi của `left`, không nối phần đuôi của `right`. Vòng lặp
dừng khi **một trong hai** list hết, nên phần tử còn lại có thể ở bên trái hoặc
bên phải. Cần nối cả `left[i:]` lẫn `right[j:]`; một lệnh `extend` không thể
bảo đảm giữ lại phần đuôi của cả hai phía. Ở trace trên, `"22:00"` nằm trong
phần đuôi `right[j:]` nên bị mất.

Nếu `right` rỗng, vòng lặp không chạy và `left[i:]` chính là toàn bộ `left`,
nên legacy vẫn trả về đúng list bên trái. Tình huống này không đi vào nhánh
`else`, vì thế không bộc lộ lỗi tăng sai chỉ số. Nếu mọi giờ bên phải muộn hơn
bên trái, ví dụ `left = ["05:00", "06:00"]`, `right = ["07:00", "08:00"]`, legacy
chỉ trả `["05:00", "06:00"]`; phần đuôi bên phải bị bỏ qua.

## 4. Số phép so sánh và thứ tự khi trùng giờ

Với dữ liệu chính, hàm đã sửa so sánh lần lượt:
`05:30`/`06:00`, `07:00`/`06:00`, `07:00`/`07:00`,
`09:15`/`07:00`, `09:15`/`10:30`, `13:00`/`10:30`,
`13:00`/`22:00`: tổng cộng **7 phép so sánh**.

Với hai list dài `n` và `m`, số phép so sánh nhiều nhất là `n + m - 1` khi cả
hai list đều không rỗng; nếu có list rỗng thì là 0. Khi bằng nhau, điều kiện
`left[i] <= right[j]` chọn phần tử bên trái trước, nên chuyến Miền Đông 07:00
đứng trước chuyến Quận 1 07:00. Đổi thành `<` sẽ chọn phần tử bên phải trước
khi bằng nhau, trái với đặc tả thứ tự khi trùng giờ.

## 5. Độ phức tạp

Thời gian là **O(n + m)**: mỗi phần tử được lấy và nối vào kết quả một lần.
Bộ nhớ phụ là **O(n + m)** cho list kết quả và các phần đuôi được tạo bởi phép
cắt list.

## 6. Bộ dữ liệu thử

Các trường hợp dưới đây đã chạy với `merge` sau khi sửa:

| Dữ liệu | Kết quả mong đợi | Kết quả thực tế |
|---|---|---|
| `left=[]`, `right=["06:00", "08:00"]` | `["06:00", "08:00"]` | `["06:00", "08:00"]` |
| `left=[]`, `right=[]` | `[]` | `[]` |
| `left=["05:00"]`, `right=["06:00", "07:00", "08:00"]` | `["05:00", "06:00", "07:00", "08:00"]` | `["05:00", "06:00", "07:00", "08:00"]` |
| `left=["07:00"]`, `right=["07:00"]` | `["07:00", "07:00"]` (left trước) | `["07:00", "07:00"]` |
