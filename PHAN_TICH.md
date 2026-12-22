# Phân tích lỗi: gộp lịch chuyến hai nơi xuất phát

## 1. Chạy tay mã hiện tại

Dữ liệu đầu vào:

- `left = ["05:30", "07:00", "09:15", "13:00"]`
- `right = ["06:00", "07:00", "10:30", "22:00"]`

Ban đầu: `i = 0`, `j = 0`, `result = []`.

| Vòng | i | j | Cặp so sánh | Nhánh | result sau vòng |
|---|---:|---:|---|---|---|
| 1 | 0 | 0 | 05:30 và 06:00 | if | ['05:30'] |
| 2 | 1 | 0 | 07:00 và 06:00 | else | ['05:30', '06:00'] |
| 3 | 2 | 0 | 09:15 và 06:00 | else | ['05:30', '06:00', '06:00'] |
| 4 | 3 | 0 | 13:00 và 06:00 | else | ['05:30', '06:00', '06:00', '06:00'] |

Sau vòng 4: `i = 4`, `j = 0`. Điều kiện `while` không còn đúng nên vòng lặp kết thúc.

**Phần nối đuôi:**

Lệnh `result.extend(left[i:])` tương đương `result.extend(left[4:])`, không thêm phần tử nào vì list `left` đã hết.

List `right` vẫn còn nguyên nhưng không được nối vào kết quả.

## 2. Lỗi làm 06:00 lặp ba lần

Lỗi nằm ở dòng `i += 1` trong nhánh `else`.

Khi lấy phần tử từ `right`, chương trình phải tăng chỉ số `j`, nhưng code cũ lại tăng `i`.

Do đó, chương trình liên tục lấy `right[0]`, khiến giờ `06:00` xuất hiện ba lần.

Lỗi này vi phạm bước B4 của giải thuật: lấy phần tử bên nào thì chỉ tăng chỉ số của bên đó.

## 3. Lỗi làm mất chuyến 22:00

Lỗi nằm ở dòng:

`result.extend(left[i:])`

Chương trình chỉ nối phần còn lại của `left`, không nối phần còn lại của `right`.

Không thể mặc định `left` luôn hết trước `right`. Nếu bên phải còn phần tử sau khi bên trái hết, những phần tử đó sẽ bị mất.

Cách sửa là nối cả hai phần còn lại:

- `result.extend(left[i:])`
- `result.extend(right[j:])`

Lỗi này vi phạm bước B5 của giải thuật.

## 4. Vì sao lỗi lọt qua kiểm thử

Khi `right` rỗng, điều kiện `j < len(right)` sai ngay từ đầu nên vòng `while` không chạy.

Chương trình chỉ nối `left[i:]`, vì vậy kết quả vẫn đúng. Kiểm thử này không phát hiện lỗi tăng sai chỉ số trong nhánh `else`.

Nếu mọi chuyến của Quận 1 muộn hơn mọi chuyến của Miền Đông, ví dụ:

- `left = ['05:00', '06:00']`
- `right = ['10:00', '11:00']`

Code cũ cho kết quả:

`['05:00', '06:00']`

Kết quả bị mất toàn bộ chuyến của `right` vì chương trình không nối phần còn lại của bên phải.

## 5. Số phép so sánh sau khi sửa

Với dữ liệu của đề bài, hàm thực hiện **7 phép so sánh** giữa hai phần tử đầu của hai list chưa lấy hết.

Công thức số phép so sánh nhiều nhất với hai list có độ dài n và m:

`n + m - 1`

Công thức áp dụng khi cả hai list đều không rỗng. Nếu một list rỗng thì số phép so sánh bằng 0.

## 6. Hai chuyến cùng giờ

Hai chuyến `07:00` đều được giữ lại trong kết quả.

Chuyến `07:00` của Bến xe Miền Đông (`left`) đứng trước chuyến `07:00` của văn phòng Quận 1 (`right`).

Nguyên nhân là điều kiện:

`if left[i] <= right[j]:`

Dấu `<=` giúp ưu tiên lấy phần tử bên trái khi hai phần tử bằng nhau.

Nếu đổi thành `<`, khi hai giờ bằng nhau, chương trình sẽ chạy nhánh `else` và lấy chuyến bên phải trước.

## 7. Độ phức tạp

Gọi n là số phần tử của `left`, m là số phần tử của `right`.

- **Độ phức tạp thời gian:** O(n + m), vì mỗi phần tử được duyệt và đưa vào kết quả một lần.
- **Độ phức tạp bộ nhớ phụ:** O(n + m), vì hàm tạo list kết quả mới chứa toàn bộ phần tử của hai list đầu vào.

Hai list ban đầu không bị thay đổi.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `left = ['06:00']`, `right = []` | `['06:00']` | `['06:00']` |
| `left = []`, `right = []` | `[]` | `[]` |
| `left = ['05:00']`, `right = ['10:00', '11:00', '12:00']` | `['05:00', '10:00', '11:00', '12:00']` | `['05:00', '10:00', '11:00', '12:00']` |
| `left = ['06:00', '08:00']`, `right = ['06:00', '09:00']` | `['06:00', '06:00', '08:00', '09:00']` | `['06:00', '06:00', '08:00', '09:00']` |