# Phân tích lỗi: danh sách phát Zing MP3

## 1. Danh sách sau từng lệnh add_last (mã hiện tại)

| Sau lệnh | Các node từ head | tail đang trỏ tới |
|---|---|---|
| add_last("ZM001") | ZM001 -> None | ZM001 |
| add_last("ZM002") | ZM001 -> ZM002 -> None | ZM001 |
| add_last("ZM003") | ZM001 -> ZM003 -> None | ZM001 |

Sau lệnh thứ hai, tail vẫn trỏ tới ZM001, không phải node cuối ZM002.

## 2. Vì sao ZM002 biến mất?

Khi thêm ZM003, mã lỗi gán tail.next = node. Do tail vẫn ở ZM001, liên kết ZM001.next bị đổi từ ZM002 sang ZM003. Không còn node nào trong danh sách trỏ tới ZM002; duyệt từ head không thể tới node này.

## 3. Dòng lệnh cần thêm trong add_last, và thêm ở nhánh nào

Trong nhánh danh sách đã có node, sau self.tail.next = node, thêm self.tail = node. Việc cập nhật này đảm bảo tail luôn chỉ tới node cuối để lần thêm sau nối đúng vị trí.

## 4. head và tail của morning sau add_first("ZM010")

Mã lỗi đặt head tới node ZM010 nhưng để tail là None. Khi add_last("ZM011") thấy danh sách không rỗng, nó truy cập self.tail.next và gây AttributeError.

## 5. Vì sao self.tail.next = node báo AttributeError?

self.tail vẫn là None sau khi gọi add_first trên danh sách rỗng; None không có thuộc tính next. Phải xử lý trường hợp thêm node đầu tiên để cả head và tail cùng trỏ tới node mới.

## 6. add_first cần làm thêm gì khi danh sách đang rỗng?

Nếu danh sách rỗng trước khi chèn, gán self.tail = node cùng với việc cập nhật head. Phương thức cũng phải tăng size thêm 1 sau mỗi lần thêm.

## 7. Vì sao số bài là 3? Phương thức nào quên tăng size?

Ba lệnh add_last tăng size ba lần, nhưng add_first của mã lỗi không tăng size; vì thế số bài vẫn là 3 dù có bốn node. Bản sửa tăng size trong cả hai phương thức thêm.

## 8. Sau khi sửa, hai thao tác còn là O(1) không? Vì sao?

Có. add_first và add_last chỉ tạo một node, cập nhật một số liên kết/con trỏ head, tail, rồi tăng size. Không cần duyệt danh sách nên mỗi thao tác là O(1).
