# Mẫu: Một bước trong luồng duyệt

Mỗi bước duyệt yêu cầu một quyền duyệt theo tính năng, ghi trong cấu hình bước (không ghi tên người hay chức danh). Điền một bảng cho mỗi bước của mỗi luồng duyệt.

| Trường | Nội dung |
|---|---|
| Tên bước | (ví dụ: Duyệt văn bản nội bộ vào kho chung) |
| Thứ tự bước | (số thứ tự trong luồng) |
| Quyền duyệt yêu cầu | (quyền `<tinh_nang>.duyet`, ví dụ: `kho_tri_thuc.duyet`) |
| Quy tắc duyệt | `any` — bất kỳ một user nào có quyền duyệt thì duyệt xong (hoặc `all` — mọi user trong danh sách đều phải duyệt; chọn một, ghi rõ) |
| Ngưỡng áp dụng | (ghi "không có ngưỡng" nếu không áp dụng; với tờ trình thì ghi ngưỡng — ngưỡng là tham số cấu hình, không hardcode) |
| Điều kiện áp dụng | (đối tượng ở trạng thái nào thì bước này áp dụng, ví dụ: văn bản ở trạng thái "Chờ duyệt" trong khu vực chờ) |
| Người duyệt (tính lúc gửi) | Các user/nhóm đang giữ quyền duyệt yêu cầu, trừ người gửi (maker-checker theo user), trừ user bị khóa, trừ user có lệnh cấm duyệt |
| Nếu trống quyền | **Chặn gửi duyệt** — đối tượng ở lại trạng thái chờ, ghi chú "Chưa có người duyệt" (fail-closed). Không tự duyệt, không bỏ qua bước. |
| Leo thang | Sau một khoảng thời gian cấu hình được (ví dụ: 5 ngày làm việc — chưa chốt) chưa ai duyệt: nhắc user/nhóm có quyền duyệt; sau đó thông báo cho user/nhóm có quyền quản trị luồng. Leo thang là thông báo, không phải tự duyệt. |
| Ủy quyền duyệt | User có quyền duyệt được ủy quyền cho user khác trong thời hạn (ngày bắt đầu, ngày kết thúc); hết hạn thì hết hiệu lực; ủy quyền ghi audit. |
| Audit ghi gì | Người duyệt, thời gian, quyết định (duyệt/từ chối), lý do (bắt buộc khi từ chối), phiên bản đối tượng đã duyệt. |

Ví dụ điền sẵn (bước duyệt văn bản nội bộ vào kho chung): xem báo cáo phân quyền chi tiết §9.3.
