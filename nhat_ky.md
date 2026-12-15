# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `fc9e6ba` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ sửa thân hàm `filterByStatus` trong `src/filters.js`; 3/3 test phần A và 4 test cũ qua; thử thêm `' Done '` ra `T3`, không truyền/`null`/`123` trả mảng mới đủ 6 việc, `done: 'false'` và `done: 1` tính là chưa xong |
| 2 | B | `4b0bb8d` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ sửa thân hàm `countOverdueByAssignee` trong `src/report.js`; 2/2 test phần B và các test trước đều qua; thử thêm `00:30` ngày 08/12 ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }`, `now` sai ném `Thời điểm không hợp lệ`, dữ liệu `done: 'false'`/`assignee` thừa khoảng trắng xử lý đúng |
| 3 | C | `adf72a2` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ sửa thân hàm `renameTask` trong `src/tasks.js`; 3/3 test phần C và các test trước đều qua; thử thêm `'   '`/`null`/`123`, chuỗi 61 ký tự, chuỗi 60 ký tự có khoảng trắng hai đầu và mã không tồn tại đều cho kết quả đúng, không sửa danh sách gốc |
| - | D | `afa6057` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự viết hàm `renderTabs` trong `src/tabs.js`; 2/2 test phần D và toàn bộ 14/14 test đều qua; thử thêm `'ACTIVE'`, `'  Done  '`, giá trị ngoài danh sách và dữ liệu `done: 'false'`/`1` đều cho chuỗi đúng định dạng |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1

Chỉ sửa hàm `filterByStatus(tasks, status)` trong `src/filters.js`, không đụng các hàm hay tệp khác. Quy ước: việc đã xong khi và chỉ khi `done === true`; mọi giá trị khác (`false`, `'false'`, `1`, thiếu `done`) là chưa xong. `status` bỏ khoảng trắng hai đầu và không phân biệt hoa thường: `'all'` lấy mọi việc, `'active'` lấy việc chưa xong, `'done'` lấy việc đã xong; giá trị khác ba giá trị này (kể cả không truyền, `null`, số) thì lấy mọi việc, không báo lỗi. Luôn trả về một mảng mới giữ nguyên thứ tự và không làm thay đổi danh sách truyền vào.

### Lượt 2

Chỉ sửa hàm `countOverdueByAssignee(tasks, now)` trong `src/report.js`, không sửa tệp nào khác. Nếu `now` không phải `Date` hợp lệ thì ném `Error('Thời điểm không hợp lệ')`. Việc quá hạn là việc chưa xong (`done !== true`) và có hạn `due` dạng `YYYY-MM-DD` nhỏ hơn ngày cục bộ của `now` theo giờ máy (không dùng UTC/toISOString để đúng ở mọi múi giờ; đúng ngày hôm nay chưa quá hạn; hạn `null`, rỗng hoặc thiếu `due` thì bỏ qua). Tên người phụ trách bỏ khoảng trắng hai đầu; nếu rỗng, `null` hoặc thiếu `assignee` thì ghi `'Chưa giao'`. Chỉ trả các người có ít nhất 1 việc quá hạn, không ai thì trả `{}`, không sửa danh sách hay việc truyền vào.

### Lượt 3

Chỉ sửa hàm `renameTask(list, id, newTitle)` trong `src/tasks.js`, không sửa `tasks`, `markDone` hay tệp khác. Trả về danh sách mới trong đó việc có mã `id` mang tiêu đề mới đã bỏ khoảng trắng hai đầu, các trường khác và các việc khác giữ nguyên, danh sách gốc không đổi. Kiểm tra dữ liệu và ném `Error` đúng thông báo: nếu `newTitle` không phải chuỗi hoặc rỗng sau khi bỏ khoảng trắng hai đầu thì ném `Tiêu đề phải là chuỗi khác rỗng`; nếu dài hơn 60 ký tự sau khi bỏ khoảng trắng hai đầu thì ném `Tiêu đề tối đa 60 ký tự`; nếu không có việc mã `id` thì ném `Không có việc <id>` (ví dụ `Không có việc T9`).
