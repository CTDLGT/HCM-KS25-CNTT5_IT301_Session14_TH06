# Bản tham khảo có hỗ trợ AI

Đề quy định AI-0. Hãy tự làm theo quy định của giảng viên; bản này dùng để đối chiếu khi học.

# Phân tích và thiết kế giỏ hàng Hasaki

## 1. Input và output

| Chức năng | Đầu vào | Kết quả và lỗi |
|---|---|---|
| Xem | Giỏ hiện tại | In SKU và số lượng theo thứ tự thêm. |
| Thêm | Dòng SKU xSỐ | Chuẩn hóa SKU, cộng số lượng; dòng sai báo sai dạng, tổng vượt 50 báo giới hạn. |
| Bỏ | SKU | Trả số lượng đã bỏ; không có thì báo Giỏ không có <SKU>. |
| Dán | Các dòng cách bằng dấu chấm phẩy | Trả số dòng; nếu bất kỳ dòng sai hoặc tổng vượt 50 thì giữ nguyên giỏ. |
| Đo | 1000, 10000, 100000 | In byte của vùng chứa list, set và dict. |
| Thoát | 6 | In thông báo kết thúc. Menu sai được yêu cầu nhập lại. |

SKU gồm 4 đến 10 chữ cái hoặc chữ số. Số lượng phải là số nguyên từ 1 đến 50. Thiếu x, ký tự lạ, SKU ngắn, số 0, 51, số thập phân và dòng rỗng báo Dòng sản phẩm sai dạng: <dòng>.

## 2. Luồng chương trình

1. Tạo dict giỏ mẫu, đọc menu.
2. Phân tích dòng, chuẩn hóa SKU và kiểm tra số lượng.
3. Thêm bằng get, kiểm tra tổng trước khi ghi. Khóa cũ giữ vị trí.
4. Khi dán, dùng bản sao để kiểm tra và cộng từng dòng. Chỉ cập nhật giỏ gốc khi tất cả hợp lệ.
5. Khi đo, tạo các SKU khác nhau, đo từng vùng chứa bằng sys.getsizeof. Bắt lỗi ở menu và tiếp tục.

## 3. Số đo trên máy

Python 3.12.9, kết quả gọi memory_report((1000, 10000, 100000)). Chỉ tính vùng chứa, không tính chuỗi.

| n | list (byte) | set (byte) | dict (byte) | set/list | dict/list |
|---:|---:|---:|---:|---:|---:|
| 1000 | 8856 | 32984 | 26032 | 3,72 | 2,94 |
| 10000 | 85176 | 524504 | 207616 | 6,16 | 2,44 |
| 100000 | 800984 | 4194520 | 3844864 | 5,24 | 4,80 |

## 4. Dict so với list

Dict tra và cập nhật trung bình O(1), giữ thứ tự thêm khóa. List các cặp cần tìm tuyến tính O(n) cho mỗi lần thêm sản phẩm trùng. Bản sao khi dán tốn O(n) bộ nhớ và thời gian khởi tạo.

## 5. Đánh đổi

Dict dùng nhiều bộ nhớ hơn list trong các phép đo. Với giỏ lớn và nhiều lần thêm, tra cứu nhanh và giữ thứ tự khiến chi phí bộ nhớ hợp lý. List đơn thuần tiết kiệm bộ nhớ khi chỉ lưu tuần tự.

## Kiểm tra đã chạy

Lệnh `python -X utf8 kiem_tra.py` cho kết quả 5/5 mục đạt trên Python 3.12.9. Bộ kiểm tra giảng viên gồm kiểm tra hàm, dữ liệu sai, hiệu năng và chạy menu với chuỗi nhập mẫu. Cần bật UTF-8 trên Windows khi in tiếng Việt.

### Đối chiếu dữ liệu mẫu

- Thêm srm0101 x3 vào giỏ có 2, mong đợi SRM0101 x5, thực tế 5 và vẫn đứng đầu.
- Dán KEM001 x2; x hoặc KEM001 x2; SRM0101 x46 đều bị từ chối, giỏ giữ nguyên như mong đợi.
- Dán KEM001 x2;kem001 x3 cho một khóa KEM001 với 5 cái. SKU sai và lượng 0, 51 đều bị từ chối.
