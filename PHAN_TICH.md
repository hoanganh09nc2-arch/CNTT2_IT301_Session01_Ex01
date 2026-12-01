# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

`i` chạy 0, 1, 2. Đơn vị trí 3 (DH1004) không bao giờ được xét.

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 0 | 1 | DH0901 | i tăng lên 1 |
| 2 | 1 | 1 | DH0902 (Đã hủy) | continue, i vẫn là 1 |
| 3 | 1 | 1 | DH0902 (Đã hủy) | lặp lại lượt 2 |

Vì sao vòng lặp không dừng: từ lượt 2, `continue` bỏ qua `i += 1` nên `i` luôn bằng 1.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

Dòng `continue`. Viết lại:

```python
checked += 1
if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
    return i, checked
i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

Không, vì `continue` chạy trước `checked += 1`.

## 5. Tra mã DH0902 phải trả về gì

`(None, 3)`. Đơn đã hủy coi như không có nên không trả về vị trí 1.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Tốt nhất: 1 (đơn cần tìm đứng đầu). Xấu nhất: n (đơn đứng cuối hoặc mã không có).

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `today`, tra DH1004 | (3, 4) | (3, 4) |
| Mã không có | `today`, tra DH9999 | (None, 4) | (None, 4) |
| Danh sách rỗng | `[]`, tra DH1001 | (None, 0) | (None, 0) |