# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
- vì i < 3 nên khi chạy  vòng lặp i chỉ chạy từ 0,1,2 và dừng nên vị trí thứ 4 ko bao h dc xét

## 2. Bảng chạy tay lần tra DH0903


| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

Vì sao vòng lặp không dừng: vì đơn đầu tiên là đơn hủy nên vòng lặp chạy vào continue, mà continue bỏ qua + 1 nên nó luôn = 1 < 2 vì thế nó lặp vô hạn và k dừng 

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp 
- while i < len(orders):
    checked += 1
    if orders[i]["status"] != "da huy" and orders[i]["code"] == code:
        return i, checked
    i += 1

## 4. Đơn đã hủy có được cộng vào checked không
- vì continue nằm trc checked +1 là sai , nên đổi ngược lại vị trí cho checked + 1 lên trc r mới đến continue

## 5. Tra mã DH0902 phải trả về gì
- trả về (none, 3) mã dh0902 đã nằm đúng ở vtri 1 nhưng đơn này đã bị hủy nên -> k có, số 3 vì hàm dọc hết 3 đơn mới kết luận k có

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
- tốt nhất: khi xét 1 đơn và đơn cần tìm đứng đầu danh sách
- xấu nhát: khi xét n đơn và đơn cần tìm đúng cuối, ko có mã

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | danh sách today| DH1004|3, 4 |
| Mã không có | danh sách today|DH9999 | None, 4|
| Danh sách rỗng |[] | DH1001| None, 0|
