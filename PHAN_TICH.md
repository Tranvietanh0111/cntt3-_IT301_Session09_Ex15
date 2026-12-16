# Phân tích lỗi: chồng phiếu xuất kho cài bằng chuỗi nút

## 1\. Chuỗi nút sau ba lần push; head sau lần pop đầu

Sau khi push PX01, PX02, PX03:

head -> \[PX03\] -> \[PX02\] -> \[PX01\] -> None

Ở mã cũ, pop() chỉ đọc self.head.value mà không chuyển head. Vì vậy head vẫn trỏ tới PX03, và lần pop() sau lại ra PX03.

## 2\. Sửa pop; thứ tự các dòng

value = self.head.value        

self.head = self.head.next    

self.\_size -= 1              

return value        

Phải đọc trước rồi mới chuyển head. Nếu đổi thứ tự, hàm trả về nhầm phiếu kế tiếp, hoặc báo AttributeError khi chồng chỉ còn 1 phiếu.

## 3\. Nút PX03 cũ sau khi sửa

Không còn gì tham chiếu tới nút này (nếu bên ngoài không giữ nó), nên CPython tự giải phóng ngay.

## 4\. peek trả None

Đặc tả yêu cầu báo IndexError("ngăn xếp rỗng"). None dễ bị hiểu nhầm là một phiếu.

Ví dụ: chồng đã hết nhưng màn hình quầy vẫn hiện "Phiếu trên cùng: None", nhân viên đi tìm một phiếu không tồn tại.

## 5\. Big-O; vì sao cần \_size

| Thao tác | SlipStack (chuỗi nút) | ArrayStack (list) |
| --- | --- | --- |
| push() | O(1) | O(1) khấu hao, O(n) khi nới list |
| pop() | O(1) | O(1) khấu hao |
| peek() | O(1) | O(1) |
| size() | O(1) nhờ \_size | O(1) nhờ len() |
| Bộ nhớ thêm | O(n): mỗi phiếu một nút | O(n): mỗi phiếu một tham chiếu, cộng chỗ dự phòng (ít hơn) |

Cần \_size vì nếu đếm nút thì size() phải duyệt cả chuỗi, tốn O(n).

## 6\. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| --- | --- | --- |
| Chồng 1 phiếu: push PX01, pop | Trả PX01; size() = 0 | Đạt |
| pop trên chồng rỗng | IndexError("ngăn xếp rỗng") | Đạt |
| Push sau khi pop hết: push PX01, pop, push PX02 | peek() = PX02; size() = 1 | Đạt |
| peek hai lần liên tiếp (chồng có PX01) | Cả hai lần ra PX01; size() = 1 | Đạt |

## 1\. Chuỗi nút sau ba lần push; head sau lần pop đầu

Sau khi push PX01, PX02, PX03:

head -> \[PX03\] -> \[PX02\] -> \[PX01\] -> None

Ở mã cũ, pop() chỉ đọc self.head.value mà không chuyển head. Vì vậy head vẫn trỏ tới PX03, và lần pop() sau lại ra PX03.

## 2\. Sửa pop; thứ tự các dòng

value = self.head.value        

self.head = self.head.next     

self.\_size -= 1                

return value                  

Phải đọc trước rồi mới chuyển head. Nếu đổi thứ tự, hàm trả về nhầm phiếu kế tiếp, hoặc báo AttributeError khi chồng chỉ còn 1 phiếu.

## 3\. Nút PX03 cũ sau khi sửa

Không còn gì tham chiếu tới nút này (nếu bên ngoài không giữ nó), nên CPython tự giải phóng ngay.

## 4\. peek trả None

Đặc tả yêu cầu báo IndexError("ngăn xếp rỗng"). None dễ bị hiểu nhầm là một phiếu.

Ví dụ: chồng đã hết nhưng màn hình quầy vẫn hiện "Phiếu trên cùng: None", nhân viên đi tìm một phiếu không tồn tại.

## 5\. Big-O; vì sao cần \_size

| Thao tác | SlipStack (chuỗi nút) | ArrayStack (list) |
| --- | --- | --- |
| push() | O(1) | O(1) khấu hao, O(n) khi nới list |
| pop() | O(1) | O(1) khấu hao |
| peek() | O(1) | O(1) |
| size() | O(1) nhờ \_size | O(1) nhờ len() |
| Bộ nhớ thêm | O(n): mỗi phiếu một nút | O(n): mỗi phiếu một tham chiếu, cộng chỗ dự phòng (ít hơn) |

Cần `_size` vì nếu đếm nút thì `size()` phải duyệt cả chuỗi, tốn O(n).

## 6\. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| --- | --- | --- |
| Chồng 1 phiếu: push PX01, pop | Trả PX01; size() = 0 | Đạt |
| pop trên chồng rỗng | IndexError("ngăn xếp rỗng") | Đạt |
| Push sau khi pop hết: push PX01, pop, push PX02 | peek() = PX02; size() = 1 | Đạt |
| peek hai lần liên tiếp (chồng có PX01) | Cả hai lần ra PX01; size() = 1 | Đạt |