# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
len(orders) = 4, nên len(orders) - 1 = 3 điều kiện i < 3 chỉ cho phép i nhận các giá trị 0, 1, 2 đến giá trị i = 3 thì đơn đó sex không được xét tới

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|------|---|---------|--------------|---|
| 1    | 0 |    1    |DH0901        |Kiểm tra đơn hàng không phải là đã hủy checked tăng lên 1, không đúng mã cần tìm tăng i lên 1|
| 2    | 1 |    1    |DH0902        |Kiểm tra đơn gặp trạng thái đã hủy, continue qua lần đó không cộng thêm checked hay i |
| 3    | 1 |    1    |DH0902        |Kiểm tra i vẫn là 1 vẫn kiểm tra đơn đã hủy và vẫn bỏ qua không công thêm checked hay i|
Vì sao vòng lặp không dừng:
Từ lượt thứ 2 thì giá trị i không đổi, vòng lặp không bao giờ dừng vì sau lượt xét 2 gặp đúng đơn hủy lập tức continue bỏ qua lần đó không cập nhật i hay checked mà i < 2 theo đề bai luôn đúng nên vòng lặp luôn chạy vô tận

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
câu lệnh continue trong khối lệnh if orders[i]["status"] == "Đã hủy": chính nó đã bỏ qua dòng lệnh i+=1
 
viết lại 
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1

## 4. Đơn đã hủy có được cộng vào checked không
theo đề bài đã hủy vẫn được tính cả vào với checked, nhưng trong code thì có continue nên sẽ không cộng vào checked  

## 5. Tra mã DH0902 phải trả về gì
tra mã DH0902 phải trả về (None, 3)
đơn hủy coi như không có nên để none 3 là đơn đã được chuyệt qua 

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
số đơn đã xét trong trường hợp tốt nhất là khi mã đơn cần tìm ở ngay đầu và không phải ở trạng thái đã hủy 
trường hợp xấu nhất là khi đơn cần tìm ở cuối danh sách, không có mã hoặc mã ở trạng thái đã hủy 
## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có |fruits = [{"Quả": "Cam, "Trạng thái": "Hết hàng"}{"Quả": "Táo, "Trạng thái": "Còn hàng"}], Quả="Táo"|(1, 2)|(1, 2)|
| Mã không có |fruits = [{"Quả": "Cam, "Trạng thái": "Hết hàng"}{"Quả": "Táo, "Trạng thái": "Còn hàng"}], Quả="Cam"|(None, 2)|(None, 2)|
| Danh sách rỗng |fruits = [], Quả="Táo"|(None, 0)|(None, 0)|
