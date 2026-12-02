# Phân tích và thiết kế: sổ quỹ Circle K

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả khi hợp lệ | Bẫy / lỗi |
|---|---|---|---|
| 1. Xem sổ | `1` xem hết; `2`, rồi `k` nguyên dương | Xem hết kèm số dư từng dòng; hoặc `k` giao dịch mới nhất trước | `k` không phải số nguyên dương: `Lỗi: Số giao dịch phải là số nguyên dương`; chọn sai menu phụ: `Lựa chọn không hợp lệ.` |
| 2. Ghi giao dịch | Loại THU/CHI, số tiền nguyên dương | Thêm giao dịch kế tiếp và in mã cùng số dư; chi đúng bằng số dư được chấp nhận | Loại sai: `Lỗi: Loại giao dịch phải là THU hoặc CHI`; tiền `0`, `-5`, `1.5`, chữ: `Lỗi: Số tiền phải là số nguyên dương`; chi vượt quỹ: `Lỗi: Không đủ tiền trong quỹ: số dư <tiền>`; sổ không đổi |
| 3. Báo cáo | `1` tổng thu/chi/số dư; `2` top 3 | In tổng và số dư; hoặc tối đa 3 khoản chi lớn nhất, giữ thứ tự sổ nếu bằng nhau | Không có khoản chi: `Chưa có khoản chi nào.`; chọn sai menu phụ: `Lựa chọn không hợp lệ.` |
| 4. Đo hiệu năng | Không có | In thời gian tính số dư và `getsizeof` cho 20.000, 40.000, 80.000 giao dịch | — |
| 5. Thoát | `5` | In số dư chốt ca và lời chào | — |
| Menu chính | Số từ `1` đến `5` | Chuyển tới chức năng tương ứng | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Tạo sổ mẫu bằng `make_book()`.
2. In menu và đọc lựa chọn; nếu sai thì báo lỗi và hỏi lại.
3. Gọi chức năng được chọn. Các hàm nghiệp vụ trả kết quả hoặc `ValueError`; menu bắt lỗi và tiếp tục chạy.
4. Khi chọn 5, in số dư cuối rồi kết thúc.

## 3. Hai cách tính số dư từng dòng

| Cách | Số phép cộng/trừ với n giao dịch | Big-O | Ước tính với 40.000 |
|---|---:|---|---|
| Cộng lại từ đầu cho mỗi dòng | `n(n+1)/2` = 800.020.000 | O(n²) | Khoảng 47 giây, ước tính theo tốc độ một lượt đo được và cùng chi phí mỗi giao dịch |
| Một lượt duyệt | `n` = 40.000 | O(n) | Khoảng 2,35 ms theo đo bên dưới |

## 4. Số đo trên máy của bạn

Windows, Python 3.14.6:

| n | Tính số dư (ms) | getsizeof list sổ (byte) |
|---|---|---|
| 20.000 | 1,04 | 173.016 |
| 40.000 | 2,35 (x2,3) | 351.064 |
| 80.000 | 4,38 (x1,9) | 711.960 |

Nhận xét: thời gian tăng lần lượt khoảng x2,26 và x1,87 khi `n` gấp đôi; kích thước list tăng khoảng x2,03 mỗi lần. `sys.getsizeof(book)` chỉ đo list ngoài, không tính kích thước các list giao dịch con và phần tử bên trong.
