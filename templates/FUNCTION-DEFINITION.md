# Mẫu: Định nghĩa một chức năng (nhóm quyền)

Chức năng là cách gom quyền để gán một lần cho tiện. Gán chức năng cho user/nhóm nghĩa là gán toàn bộ quyền trong tập đó. **Chức năng không phải người, không phải chức danh, không phải vị trí trong sơ đồ tổ chức.** Gán chức năng hành chính cho user nào thì user đó thực hiện chức năng hành chính; thu hồi thì thôi thực hiện.

Quy tắc: tạo/sửa/xóa một chức năng đều phải qua phiếu đề nghị + phê duyệt (hai người khác nhau) và ghi audit. Không ai tự tạo chức năng rồi tự gán cho mình.

| Trường | Nội dung |
|---|---|
| Tên chức năng | (ví dụ: Hành chính) |
| Mã chức năng | (chữ thường không dấu, ví dụ: `hanh_chinh`) |
| Mô tả | (chức năng này dùng để làm gì) |
| Gồm những quyền gì | (liệt kê đầy đủ các quyền `<tinh_nang>.<hanh_dong>`, ví dụ: `kho_tri_thuc.tai_len_noi_bo`, `kho_tri_thuc.cap_nhat_phap_luat`) |
| Gán cho user/nhóm nào | (tên nhóm user hoặc user id — ghi tên thật khi cấu hình) |
| Ngày hiệu lực | (ngày bắt đầu — tham số cấu hình) |
| Ngày hết hiệu lực (nếu có) | (để trống = không có hạn; ghi ngày nếu là chức năng tạm thời) |
| Người đề nghị tạo chức năng | (user id của người đề nghị) |
| Người phê duyệt | (user id của người phê duyệt — khác người đề nghị) |
| Ghi chú | (lý do tạo chức năng, tài liệu tham chiếu) |

Ví dụ điền sẵn (của TLB-Treasury, app đầu tiên — 7 chức năng): xem báo cáo phân quyền chi tiết §5.2 và §9.2.
