# PHÂN TÍCH VÀ THIẾT KẾ - MB BANK STATEMENT CLI

## 1. Phân tích Input / Output

### Chức năng 1: Xem sao kê gần nhất

**Input:** Số giao dịch `k` cần xem.

**Output:** Tối đa `k` giao dịch mới nhất, in theo thứ tự mới nhất trước với định dạng:

`<mã> | <nội dung> | <+/-tiền>`

**Trường hợp thường:** Với `k = 3`, chương trình hiển thị MB005, MB004, MB003.

**Trường hợp biên:**
- Nếu `k` lớn hơn số giao dịch đang có, hiển thị toàn bộ lịch sử theo thứ tự mới nhất trước.
- Nếu lịch sử rỗng, không có dòng giao dịch nào được in.
- Nếu `k` không phải số nguyên dương, in `Lỗi: Số giao dịch phải là số nguyên dương`.

Hàm `latest_first` không thay đổi danh sách lịch sử ban đầu.

### Chức năng 2: Ghi giao dịch

**Input:** Nội dung giao dịch và số tiền dạng chuỗi. Số tiền nhận dấu `+` hoặc `-`, phải là số nguyên khác 0.

**Output khi thành công:** Tạo mã MB tiếp theo, thêm giao dịch vào cuối danh sách và in `Đã ghi <mã>: <số tiền>.`.

**Các trường hợp lỗi:**
- Nội dung rỗng hoặc chỉ có khoảng trắng: `Lỗi: Nội dung không được để trống`.
- Số tiền bằng 0, `-0`, là chữ, số thập phân, chuỗi rỗng hoặc chỉ có dấu: `Lỗi: Số tiền phải là số nguyên khác 0 (âm là tiền ra)`.

Khi dữ liệu không hợp lệ, lịch sử giao dịch không bị thay đổi.

### Chức năng 3: Quan sát dung lượng list

**Input:** Số phần tử `n`, từ 1 đến 100.

**Output:** Bảng gồm số phần tử và kết quả `sys.getsizeof` tại thời điểm bắt đầu và mỗi khi dung lượng list thay đổi.

Nếu `n` không phải số nguyên trong khoảng 1–100, in `Lỗi: Số phần tử phải là số nguyên từ 1 đến 100`.

### Chức năng 4: Đo bản cũ và bản mới

**Input:** Không cần nhập. Chương trình đo với các kích thước 20.000, 40.000 và 80.000 giao dịch.

**Output:** Bảng thời gian chạy của `statement_slow` và `latest_first`, đơn vị mili giây.

### Chức năng 5: Thoát

**Input:** Lựa chọn 5.

**Output:** In `Cảm ơn quý khách đã sử dụng MB Bank!` và kết thúc vòng lặp.

Nếu lựa chọn menu chính không thuộc 1–5, in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi tiếp tục hiển thị menu.

---

## 2. Luồng hoạt động của chương trình

1. Gọi `make_txs()` để tạo bản sao lịch sử giao dịch mẫu.
2. Hiển thị menu và nhận lựa chọn.
3. Nếu chọn 1, nhận `k`, gọi `latest_first`, định dạng số tiền bằng `money` và in từng giao dịch.
4. Nếu chọn 2, nhận nội dung và số tiền, gọi `add_tx`; bắt `ValueError` để in thông báo mà không làm dừng chương trình.
5. Nếu chọn 3, nhận `n`, kiểm tra miền giá trị, gọi `capacity_steps` và in các mốc dung lượng.
6. Nếu chọn 4, gọi `benchmark` với ba kích thước yêu cầu và in bảng kết quả.
7. Nếu chọn 5, in lời cảm ơn và thoát.
8. Với lựa chọn hoặc dữ liệu không hợp lệ, hiển thị thông báo tương ứng và quay lại menu.

---

## 3. Phân tích số lần dịch phần tử và độ phức tạp

### Hàm `statement_slow`

Hàm cũ duyệt từ giao dịch đầu đến cuối và gọi `insert(0, tx)` cho từng giao dịch. Mỗi lần chèn ở đầu list, các phần tử đã có phải dịch sang phải một vị trí.

Với `n` giao dịch, tổng số phần tử bị dịch là:

`0 + 1 + 2 + ... + (n - 1) = n * (n - 1) / 2`

Ví dụ với 5 giao dịch, số phần tử bị dịch lần lượt là 0, 1, 2, 3, 4; tổng cộng 10 lần dịch.

- Thời gian: `O(n²)`.
- Bộ nhớ phụ: `O(n)` cho list kết quả.

### Hàm `latest_first`

Hàm mới bắt đầu tại chỉ số cuối cùng, giảm chỉ số sau mỗi bước và `append` giao dịch vào list kết quả. Không chèn vào đầu, không đảo ngược list và không thay đổi lịch sử gốc.

- Thời gian: `O(min(k, n))`, với `n` là số giao dịch và `k` là số giao dịch cần xem. Khi lấy toàn bộ lịch sử, độ phức tạp là `O(n)`.
- Bộ nhớ phụ: `O(min(k, n))` cho list kết quả.

### Kết quả đo trên môi trường thực thi

Môi trường đo: Python 3.13.5. Hàm `benchmark` dùng `timeit`, đo 3 lần cho mỗi kích thước và lấy thời gian trung bình. Kết quả ghi nhận:

| n | insert(0) (ms) | đọc từ cuối (ms) | Tỉ lệ khi n gấp đôi: bản cũ | Tỉ lệ khi n gấp đôi: bản mới |
|---:|---:|---:|---:|---:|
| 20.000 | 38.158 | 0.900 | — | — |
| 40.000 | 161.053 | 2.543 | 4,22 lần | 2,83 lần |
| 80.000 | 668.366 | 3.741 | 4,15 lần | 1,47 lần |

Bản cũ tăng xấp xỉ 4 lần khi số giao dịch tăng gấp đôi, phù hợp với độ phức tạp bậc hai. Bản mới có độ phức tạp tuyến tính; tỉ lệ số đo thực tế có thể dao động do bộ nhớ đệm, bộ cấp phát bộ nhớ và tải của hệ thống tại thời điểm đo.

---

## 4. Phân tích các mốc dung lượng list

Hàm `capacity_steps(40)` bắt đầu với list rỗng, lưu mốc ban đầu rồi append từng phần tử. Sau mỗi lần append, hàm gọi `sys.getsizeof`; chỉ lưu mốc mới khi kích thước thay đổi.

Kết quả đo trên Python 3.13.5:

| Số phần tử | getsizeof (byte) | Mức tăng so với mốc trước (byte) |
|---:|---:|---:|
| 0 | 56 | — |
| 1 | 88 | 32 |
| 5 | 120 | 32 |
| 9 | 184 | 64 |
| 17 | 248 | 64 |
| 25 | 312 | 64 |
| 33 | 376 | 64 |

Các mốc trên phụ thuộc phiên bản Python và môi trường chạy. Vì vậy cần lấy số đo thực tế trên máy kiểm tra, không hard-code các con số trong đề.

Python cấp phát dư một phần dung lượng cho list. Nhiều lần `append` có thể dùng các ô đã được cấp phát sẵn nên không cần cấp phát lại. Khi vùng nhớ hiện tại không còn đủ chỗ, Python mới mở rộng vùng chứa và có thể phải sao chép các tham chiếu sang vùng mới. Những lần mở rộng này tốn chi phí cao hơn, nhưng xảy ra không thường xuyên. Tổng chi phí của nhiều lần append được phân bổ trên toàn bộ thao tác, vì vậy `append` có độ phức tạp trung bình khấu hao `O(1)`.

---

## 5. Kiểm tra dữ liệu lớn và dữ liệu sai

- Với 300.000 giao dịch, `latest_first` chỉ đọc các chỉ số từ cuối về đầu và append vào kết quả; bài kiểm tra giới hạn 1 giây đạt.
- `k` lớn hơn số giao dịch trả về toàn bộ lịch sử; lịch sử rỗng trả về list rỗng.
- Nội dung trống và số tiền không hợp lệ tạo `ValueError` với đúng thông báo; giao dịch không hợp lệ không được thêm vào lịch sử.
- `n` nằm ngoài 1–100 hoặc không phải số nguyên được báo lỗi và chương trình tiếp tục chạy.
- Lựa chọn menu sai được thông báo và menu được hiển thị lại.
