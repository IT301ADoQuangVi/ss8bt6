# Phân tích lỗi: tính năng "Phát ngay"

## 1. Vì sao số bài thành 5 sau lần gọi đầu? Thiếu dòng lệnh nào?

Sau khi gỡ node `ZM003`, hàm gọi `playlist.add_first(code)`. Phương thức `add_first` luôn tăng `size` thêm 1, nên số bài từ 4 thành 5 dù thực tế chỉ chuyển vị trí một node. Cần giảm `size` ngay sau khi gỡ node: `playlist.size -= 1`.

## 2. Lần gọi thứ hai: tail trỏ tới node nào sau khi gỡ? Lệnh cần thêm

Khi gỡ `ZM004` ở cuối, `prev.next` được đặt thành `None` nhưng `tail` vẫn trỏ tới node `ZM004` vừa bị tách khỏi danh sách. Ngay sau lệnh nối lại `prev.next`, cần cập nhật `playlist.tail = prev` nếu node bị gỡ chính là `tail`.

## 3. Lần gọi thứ ba: vì sao có hai bài ZM004?

Vòng lặp kiểm tra `prev.next.value`, nên chỉ xét các node đứng sau `head`, không xét chính node `head`. Khi `ZM004` đã ở đầu, vòng lặp không tìm thấy nó và lệnh `add_first(code)` tạo thêm một node `ZM004` mới. Cần kiểm tra `head` trước khi duyệt; nếu đã đúng bài thì trả về `True` và không thay đổi danh sách.

## 4. Lần gọi với ZM999: vì sao bài vẫn được thêm và hàm trả True?

Khi không tìm thấy, vòng lặp kết thúc vì `prev.next` là `None`. Mã cũ không kiểm tra kết quả tìm kiếm mà vẫn gọi `add_first(code)` rồi trả về `True`. Cần kiểm tra `current is None`, trả về `False` ngay và không sửa danh sách.

## 5. Vì sao ZM005 không xuất hiện?

Do `tail` vẫn trỏ tới node `ZM004` đã bị gỡ. `add_last` nối `ZM005` vào `tail.next` của node cũ, nhưng node đó không còn đi tới được từ `head`. Vì vậy khi duyệt từ `head`, `ZM005` không xuất hiện. Cập nhật `tail` về node đứng trước khi gỡ node cuối sẽ khắc phục lỗi này.

## 6. Vì sao danh sách rỗng báo AttributeError?

Danh sách rỗng có `head = None`, nên `prev = playlist.head` cũng là `None`. Điều kiện `prev.next` cố truy cập thuộc tính `next` của `None`, gây `AttributeError`. Cần kiểm tra `playlist.head is None` trước khi duyệt và trả về `False`.

## 7. Các trường hợp play_now phải kiểm tra và giá trị trả về

| Trường hợp | Việc cần làm | Trả về |
|---|---|---|
| Danh sách rỗng | Không duyệt, không thay đổi danh sách | `False` |
| Bài đã ở đầu | Giữ nguyên danh sách | `True` |
| Bài ở giữa | Gỡ node, giảm `size`, nối node đó lên đầu | `True` |
| Bài ở cuối | Gỡ node, cập nhật `tail` về node trước, giảm `size`, nối node đó lên đầu | `True` |
| Không có bài | Giữ nguyên danh sách | `False` |

## 8. Big-O thời gian của play_now và lý do

Thời gian là **O(n)** trong trường hợp xấu nhất vì hàm phải duyệt danh sách để tìm node cần phát. Các thao tác cập nhật `next`, `head`, `tail` và `size` sau khi tìm thấy đều là **O(1)**. Bộ nhớ phụ là **O(1)**.
