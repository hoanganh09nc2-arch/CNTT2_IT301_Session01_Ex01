# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

Danh sách 4 đơn có `len(orders) = 4`, nên điều kiện là `i < 3`. Biến `i` chỉ chạy các giá trị **0, 1, 2**. Khi `i = 3` điều kiện sai và vòng lặp kết thúc.

Đơn ở vị trí 3 (`DH1004`, đơn cuối danh sách) **không bao giờ được xét**. Đây là lỗi lệch một (off-by-one): điều kiện đúng phải là `i < len(orders)`.

## 2. Bảng chạy tay lần tra DH0903

Danh sách tuần trước có 3 đơn, điều kiện `i < 2`. Bắt đầu `i = 0`, `checked = 0`.

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 0 | 1 | DH0901 (Đã giao) | Không trùng mã, chạy `i += 1` nên `i` thành 1 |
| 2 | 1 | 1 | DH0902 (Đã hủy) | Gặp `continue`, bỏ qua `checked += 1` và `i += 1`; `i` vẫn là 1 |
| 3 | 1 | 1 | DH0902 (Đã hủy) | Y hệt lượt 2, lặp lại mãi mãi |

Từ **lượt 2** trở đi, `i` không còn thay đổi (luôn bằng 1), `checked` cũng đứng yên ở 1.

Vì sao vòng lặp không dừng: điều kiện `i < 2` chỉ sai khi `i` tăng đến 2, nhưng đơn đã hủy làm `continue` chạy trước `i += 1`, nên `i` kẹt ở 1, điều kiện luôn đúng và trạng thái không đổi sau mỗi lượt. Biến điều khiển không tiến dần tới điều kiện dừng nên thuật toán không dừng.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

Dòng lệnh gây lỗi là `continue` trong khối `if orders[i]["status"] == "Đã hủy":`. Nó nhảy thẳng về đầu vòng lặp, bỏ qua `i += 1` ở cuối thân.

Viết lại để `i` tăng ở mọi lượt (không dùng `continue`):

```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
return None, checked
```

Chỉ có một lối thoát khỏi thân vòng lặp ngoài `return`, và lối đó luôn đi qua `i += 1`.

## 4. Đơn đã hủy có được cộng vào checked không

**Không.** Trong mã hiện tại `continue` chạy trước `checked += 1`, nên đơn đã hủy không được cộng. Điều này trái với quy ước "đọc đơn nào cũng tính 1, kể cả đơn bị bỏ qua". Mã sau khi sửa đặt `checked += 1` ngay đầu thân vòng lặp nên đơn đã hủy được tính.

## 5. Tra mã DH0902 phải trả về gì

Phải trả về `(None, 3)`: không có vị trí, và đã xét cả 3 đơn (DH0901, DH0902, DH0903).

Không được trả về vị trí 1 vì quy tắc nghiệp vụ coi đơn "Đã hủy" như **không có**. Trả về vị trí 1 sẽ khiến nhân viên tưởng đơn còn hiệu lực và tư vấn sai cho khách.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Với khách có n đơn:

- **Tốt nhất: 1 đơn.** Xảy ra khi đơn cần tìm (chưa hủy) đứng đầu danh sách.
- **Xấu nhất: n đơn.** Xảy ra khi đơn cần tìm đứng cuối danh sách, hoặc mã không có trong danh sách, hoặc mã trùng với một đơn đã hủy (vì phải duyệt hết mới kết luận không tìm thấy).
- Danh sách rỗng: 0 đơn.

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | Danh sách `today` (4 đơn), tra `DH1004` (đơn cuối) | `(3, 4)` | `(3, 4)` |
| Mã không có | Danh sách `today` (4 đơn), tra `DH9999` | `(None, 4)` | `(None, 4)` |
| Danh sách rỗng | `[]`, tra `DH1001` | `(None, 0)` | `(None, 0)` |

Bổ sung (kiểm tra đơn đã hủy và tính dừng): danh sách `week`, tra `DH0903` mong đợi `(2, 3)`, tra `DH0902` mong đợi `(None, 3)`; sau khi sửa cả hai đều khớp và chương trình dừng ngay.
