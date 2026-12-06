# Phân tích và thiết kế: Thẻ thành viên Highlands Coffee

## 1. Input / Output

Dữ liệu của một hội viên là danh sách số tiền hóa đơn, lưu theo thứ tự cũ trước, mới sau. Khi khởi động, chương trình dùng `[45000, 120000, 59000, 35000, 210000, 65000]`.

| Chức năng | Input | Output khi hợp lệ | Trường hợp đặc biệt |
|---|---|---|---|
| 1. Xem lịch sử | Danh sách hóa đơn hiện tại | In mỗi hóa đơn kèm STT, sau đó tổng điểm và hạng | Danh sách rỗng: `Chưa có hóa đơn nào.`; hóa đơn dưới 10.000đ được 0 điểm |
| 2. Thêm hóa đơn | Chuỗi số tiền do người dùng nhập | Nối hóa đơn vào cuối, in số tiền và điểm mới | Số tiền không phải số nguyên hoặc ngoài 1.000–5.000.000: `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000`; giữ nguyên danh sách |
| 3. Đếm hóa đơn lớn | Chuỗi ngưỡng do người dùng nhập | In số hóa đơn lớn hơn **hoặc bằng** ngưỡng | Ngưỡng không phải số nguyên dương: `Lỗi: Ngưỡng phải là số nguyên dương`; danh sách rỗng thì kết quả 0 |
| 4. Hóa đơn lớn nhất | Danh sách hóa đơn | In hóa đơn có giá trị lớn nhất | Danh sách rỗng: `Chưa có hóa đơn nào.`; một hóa đơn thì chính nó là lớn nhất |
| 5. Thoát | Chọn số 5 | `Cảm ơn quý khách. Hẹn gặp lại!` | Kết thúc chương trình |
| Menu sai | Lựa chọn khác 1 đến 5 | In thông báo không hợp lệ và hiện lại menu | Không làm mất dữ liệu |

Điểm mỗi hóa đơn tính bằng `số_tiền // 10000`. Tổng điểm dưới 50 là **Thành viên**, từ 50 là **Bạc**, từ 100 là **Vàng**, từ 200 là **Kim cương**. Ví dụ hóa đơn 9.999đ được 0 điểm, còn 10.000đ được 1 điểm.

## 2. Luồng chương trình

1. Tạo bản sao của danh sách hóa đơn mẫu.
2. Hiển thị menu và nhập lựa chọn.
3. Nếu chọn 1, in danh sách theo số thứ tự; nếu có hóa đơn thì gọi `total_points`, rồi `tier`.
4. Nếu chọn 2, đọc số tiền, kiểm tra bằng `add_bill`. Số hợp lệ thì thêm vào cuối và tính điểm mới; số sai thì in lỗi và không thêm.
5. Nếu chọn 3, kiểm tra ngưỡng là số nguyên dương, rồi gọi `count_big` và in kết quả.
6. Nếu chọn 4, gọi `largest`; nếu nhận `None` thì thông báo chưa có hóa đơn.
7. Nếu chọn 5, in lời chào và dừng. Còn nếu chọn sai thì thông báo lỗi. Các thao tác 1–4 xong đều quay lại bước 2.

## 3. Ba hàm đệ quy

Đệ quy nghĩa là hàm gọi lại chính nó, lần sau xử lý danh sách ngắn hơn lần trước.

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao chắc chắn dừng |
|---|---|---|---|
| `total_points(bills)` | List rỗng: trả 0 | Lấy `bills[0] // 10000` cộng với `total_points(bills[1:])` | Mỗi lần bỏ phần tử đầu nên số hóa đơn giảm 1, cuối cùng list rỗng |
| `count_big(bills, threshold)` | List rỗng: trả 0 | Nếu phần tử đầu >= ngưỡng thì cộng 1, không thì cộng 0, rồi gọi lại trên phần còn lại | Mỗi lần danh sách ngắn đi 1 phần tử |
| `largest(bills)` | List rỗng: trả `None` | Gọi `largest` cho phần còn lại, so với phần tử đầu để lấy số lớn hơn | Bớt 1 hóa đơn ở mỗi lần gọi, đến list rỗng thì dừng |

**Chuỗi lời gọi `total_points([45000, 120000, 59000])`:**

```text
total_points([45000, 120000, 59000])
= 45000 // 10000 + total_points([120000, 59000])
= 4 + (120000 // 10000 + total_points([59000]))
= 4 + (12 + (59000 // 10000 + total_points([])))
= 4 + (12 + (5 + 0))
= 21 điểm
```

Cả ba hàm đều chỉ đọc dữ liệu, không xóa hoặc đổi phần tử của danh sách gốc. `add_bill` là hàm riêng để thay đổi danh sách khi thêm hóa đơn hợp lệ.

## 4. Hội viên có 5.000 hóa đơn

Khi có 5.000 hóa đơn, ba hàm trên sẽ phải gọi đệ quy sâu khoảng 5.000 lần. Python thường giới hạn độ sâu đệ quy khoảng 1.000 lần (phụ thuộc phiên bản và cấu hình), nên chương trình có thể gặp lỗi `RecursionError` trước khi xử lý xong.

Ngoài ra, mỗi lần dùng `bills[1:]` lại tạo một list mới. Vì thế tổng lượng dữ liệu được sao chép tăng khá nhanh khi danh sách dài, khoảng O(n²). Đây là cách dễ hiểu để luyện đệ quy, nhưng chưa phù hợp nếu triển khai thật cho lịch sử quá lớn. Khi được phép tối ưu, có thể dùng vòng lặp hoặc cách xử lý tránh sao chép list và tránh đệ quy quá sâu. Trong bài này vẫn giữ nguyên đệ quy theo yêu cầu đề.
