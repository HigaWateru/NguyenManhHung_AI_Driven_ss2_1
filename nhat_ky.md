# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `fc9e6ba` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ sửa thân hàm `filterByStatus` trong `src/filters.js`; 3/3 test phần A và 4 test cũ qua; thử thêm `' Done '` ra `T3`, không truyền/`null`/`123` trả mảng mới đủ 6 việc, `done: 'false'` và `done: 1` tính là chưa xong |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Chỉ sửa hàm `filterByStatus(tasks, status)` trong `src/filters.js`, không đụng các hàm hay tệp khác. Quy ước: việc đã xong khi và chỉ khi `done === true`; mọi giá trị khác (`false`, `'false'`, `1`, thiếu `done`) là chưa xong. `status` bỏ khoảng trắng hai đầu và không phân biệt hoa thường: `'all'` lấy mọi việc, `'active'` lấy việc chưa xong, `'done'` lấy việc đã xong; giá trị khác ba giá trị này (kể cả không truyền, `null`, số) thì lấy mọi việc, không báo lỗi. Luôn trả về một mảng mới giữ nguyên thứ tự và không làm thay đổi danh sách truyền vào.
