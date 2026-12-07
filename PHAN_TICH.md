
# Phân tích lỗi: hàng chờ đặt xe tại sân bay

## 1. Chạy tay kịch bản với mã hiện tại

| Thao tác | Nội dung hàng sau thao tác | Kết quả trả về |
|---|---|---|
| join YC01..YC04 | [YC01, YC02, YC03, YC04] | None |
| serve() | [YC01, YC02, YC03] | YC04 |
| serve() | [YC01, YC02] | YC03 |
| position("YC04") | [YC01, YC02] | ValueError |

Thao tác làm sai thứ tự: pop() lấy phần tử cuối,
vi phạm nguyên tắc FIFO (vào trước, ra trước).

## 2. serve đúng; Big-O; hàng 300 và 200.000 người

def serve(self):
    if not self._items:
        return None
    return self._items.pop(0)
Độ phức tạp: O(n).

 300 người: dịch chuyển 299 tham chiếu.
 200.000 người: dịch chuyển 199.999 tham chiếu.

Hàng càng lớn, chi phí xử lý càng cao.
Có thể dùng deque với popleft() để đạt O(1).

## 3. position: vì sao nhỏ hơn một; mã không có
index() đếm từ 0, còn vị trí thực tế đếm từ 1.
Mã không tồn tại sẽ gây ValueError.
def position(self, code):
    try:
        return self._items.index(code) + 1
    except ValueError:
        return None
## 4. cancel
remove() gây ValueError khi mã không tồn tại.
Dùng try/except để trả về False thay vì báo lỗi.
def cancel(self, code):
    try:
        self._items.remove(code)
        return True
    except ValueError:
        return False
## 5. Số phần tử phải xét trong trường hợp xấu nhất
| Phương thức | Số phần tử tối đa | Big-O |
|---|---|---|
| position() | n | O(n) |
| cancel() | n | O(n) |
Cả hai phải duyệt tối đa n phần tử.
cancel() còn phải dịch chuyển phần tử sau khi xóa.
## 6. Bộ dữ liệu thử
| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| []; serve() | None | None |
| [YC01, YC02]; cancel("YC09") | False | False |
| [YC01, YC02]; position("YC01") | 1 | 1 |
| [YC01, YC02]; position("YC02") | 2 | 2 |
