# Phân tích và thiết kế: sổ tài xế

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| is_valid_code | code: str (đã chuẩn hóa) | True (bool) khi có dạng "TX" + 4 hoặc 5 chữ số | False (bool) với chuỗi rỗng, "TX", "TX123", "TX123456", "TX12A4", "AB1234" |
| register | code: str, name: str | "Đã đăng ký <MÃ>: <tên>" (str), trạng thái mặc định "Nghỉ" | "Mã không hợp lệ: <MÃ>" (mã sai dạng); "Mã đã tồn tại: <MÃ>" (mã trùng, kể cả viết khác kiểu) |
| set_status | code: str, status: str | "<MÃ>: <trạng thái>" (str) và cập nhật bộ đếm nếu đổi từ/sang "Sẵn sàng" | "Trạng thái không hợp lệ: <status>" (kiểm tra trước mã); "Không có tài xế <MÃ>" (mã không tồn tại) |
| lookup | code: str | "<MÃ> | <tên> | <trạng thái>" (str) | "Không có tài xế <MÃ>" (str) |
| count_available | Không có tham số | int (số lượng tài xế đang "Sẵn sàng") | Không bị ảnh hưởng bởi lệnh lỗi hay gọi set_status("Sẵn sàng") lặp lại |

## 2. Chạy tay set_status của kịch bản

| Lệnh | Trạng thái TX1001 | Trạng thái TX1002 | Bộ đếm |
|---|---|---|---|
| *(Trước khi gọi set_status)* | Nghỉ | Nghỉ | 0 |
| set_status("TX1001", "Sẵn sàng") | Sẵn sàng | Nghỉ | 1 |
| set_status("tx1002", "Sẵn sàng") | Sẵn sàng | Sẵn sàng | 2 |
| set_status("TX1002", "Đang chở khách") | Sẵn sàng | Đang chở khách | 1 |
| set_status("TX1001", "Sẵn sàng") | Sẵn sàng | Đang chở khách | 1 |
| set_status("TX9999", "Nghỉ") | Sẵn sàng | Đang chở khách | 1 |
| set_status("TX1001", "Bay") | Sẵn sàng | Đang chở khách | 1 |

## 3. Giá trị lưu trong HashTable

Mỗi khóa là mã tài xế đã chuẩn hóa (str), giá trị tương ứng là một list 2 phần tử [name, status]:
- Dùng list (kiểu mutable) để khi set_status gọi info = self._table.get(norm_code), ta có thể sửa trực tiếp info[1] = status ngay trên vùng nhớ đang lưu trong bucket mà không phải gọi lại put() (tránh băm lại và duyệt lại bucket).

Minh họa một ô (bucket) trong HashTable sau khi đăng ký TX1001 và TX1002 (ví dụ minh họa cặp [key, value]):
- Bucket lưu: [["TX1001", ["Nguyễn Văn An", "Nghỉ"]]]
- Bucket lưu: [["TX1002", ["Trần Thị Bình", "Nghỉ"]]]

*(Thực tế với capacity = 8, vị trí ô cụ thể phụ thuộc vào h % 8 của hàm _index(key).)*

## 4. Vì sao count_available là O(1)

count_available() phải trả lời mỗi giây trên màn hình điều phối. Do đó, lớp DriverRegistry duy trì biến self._available_count:
- Tăng 1 khi một tài xế chuyển từ trạng thái khác sang "Sẵn sàng".
- Giảm 1 khi một tài xế chuyển từ "Sẵn sàng" sang trạng thái khác.
- Không đổi khi gán lại "Sẵn sàng" cho người đang "Sẵn sàng" hoặc khi lệnh bị từ chối.

Khi gọi count_available(), chương trình chỉ trả về self._available_count nên tốn $O(1)$. Nếu duyệt toàn bộ bảng HashTable với $n = 100.000$ tài xế, mỗi lần gọi tốn khoảng $100.000$ phép kiểm tra; gọi $100.000$ lần sẽ tốn $100.000 \times 100.000 = 10^{10}$ phép so sánh (quá giới hạn 3 giây).

## 5. Kiểm tra mã đã tồn tại

- Trong register, ta chuẩn hóa mã bằng normalize(code) trước, sau đó kiểm tra self._table.get(norm_code) is not None. Nhờ cơ chế băm và hệ số tải $\le 0,75$ của HashTable, thao tác get() có chi phí trung bình là $O(1)$.
- Phải chuẩn hóa trước khi kiểm tra để " tx1002 ", "Tx1002", "TX1002" đều đưa về cùng một khóa "TX1002", tránh việc đăng ký trùng một tài xế dưới nhiều cách viết và giúp câu thông báo luôn in đúng mã chuẩn.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| register(" tx1002 ", "Bình") rồi lookup("Tx1002") *(Bẫy 1)* | "Đã đăng ký TX1002: Bình" và "TX1002 \| Bình \| Nghỉ" | "Đã đăng ký TX1002: Bình" và "TX1002 \| Bình \| Nghỉ" |
| register("TX1001", "An") rồi register("tx1001", "Cường") *(Bẫy 2)* | "Mã đã tồn tại: TX1001", tên vẫn là "An" | "Mã đã tồn tại: TX1001", tên vẫn là "An" |
| register(bad, "X") với bad trong ("", "TX", "TX123", "TX123456", "TX12a4", "AB1234") *(Bẫy 3)* | "Mã không hợp lệ: " + bad.strip().upper() | "Mã không hợp lệ: " + bad.strip().upper() |
| set_status("TX1001", "Sẵn sàng") gọi 2 lần liên tiếp *(Bẫy 4)* | count_available() == 1 | count_available() == 1 |
| set_status("TX1001", "Bay") và set_status("TX9999", "Bay") *(Bẫy 4 & ưu tiên kiểm tra)* | "Trạng thái không hợp lệ: Bay", bộ đếm không đổi | "Trạng thái không hợp lệ: Bay", bộ đếm không đổi |
| Đăng ký 100.000 tài xế, đổi trạng thái 50.000 người, gọi count_available() 100.000 lần *(Bẫy 5)* | Hoàn thành < 3 giây, count_available() == 50000, tổng == 5000000000 | Pass trong pytest -q |

## 7. Độ phức tạp

*(Với $n$ là số tài xế đã lưu trong HashTable, độ dài mã tài xế tối đa 7 ký tự là hằng số $O(1)$.)*

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| is_valid_code | $O(1)$ (mã kiểm tra chỉ 6–7 ký tự) | $O(1)$ |
| register | Trung bình $O(1)$ (khấu hao khi _resize gấp đôi bảng), xấu nhất $O(n)$ khi resize hoặc toàn bộ khóa va chạm | $O(1)$ cho mỗi lần thêm mới (khấu hao khi resize là $O(n)$) |
| set_status | Trung bình $O(1)$ (kiểm tra status trong tuple 3 phần tử + get + sửa tại chỗ), xấu nhất $O(n)$ nếu va chạm hết vào một bucket | $O(1)$ |
| lookup | Trung bình $O(1)$ (nhờ HashTable.get), xấu nhất $O(n)$ | $O(1)$ |
| count_available | $O(1)$ (trả về biến đếm có sẵn) | $O(1)$ |