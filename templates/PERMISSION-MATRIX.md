# Mẫu: Ma trận phân quyền

Dùng mẫu này để ghi lại toàn bộ phân quyền của hệ thống trong một bảng duy nhất. Hàng = tính năng, cột = quyền, ô = user/nhóm được gán. Mỗi lần cấp/thu hồi quyền thì cập nhật bảng này — bảng này là tài liệu vận hành, phản ánh cấu hình thật trong hệ thống, không phải tài liệu riêng rẽ. Mỗi lần rà soát quý thì đối chiếu bảng này với cấu hình thật — hai bên phải khớp nhau.

Quy tắc điền:
- Mỗi ô ghi tên user/nhóm được gán quyền đó. Ô để trống hoặc ghi "—" nghĩa là chưa gán cho ai.
- Không ghi tên người hay chức danh vào ô — chỉ ghi user id hoặc tên nhóm user.
- Quyền đặt tên theo quy tắc `<tinh_nang>.<hanh_dong>` (xem, tạo, sửa, xóa, duyệt, quản trị).
- Cột "Xóa" ghi "— (không xóa cứng; chỉ ẩn/gỡ, có ghi audit)" khi tính năng không xóa vật lý.

| Tính năng | Xem | Tạo | Sửa | Xóa | Duyệt | Quản trị |
|---|---|---|---|---|---|---|
| (tên tính năng 1) | (user/nhóm) | (user/nhóm) | (user/nhóm) | — | (user/nhóm) | (user/nhóm) |
| (tên tính năng 2) | | | | | | |
| (thêm hàng cho mỗi tính năng của app) | | | | | | |
| Quản trị hệ thống | Xem audit: (user/nhóm) | — | — | — | Phê duyệt phiếu cấp quyền: (user/nhóm) | (user/nhóm) |

Ví dụ điền sẵn (của TLB-Treasury, app đầu tiên — app khác thay bằng tính năng của mình): xem báo cáo phân quyền chi tiết §9.1.
