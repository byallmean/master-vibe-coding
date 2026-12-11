# Mẫu: Phiếu đề nghị cấp/thu hồi quyền

Không có phiếu thì không cấp/thu hồi quyền nhạy cảm. Quyền nhạy cảm gồm: mọi quyền `*.quan_tri`, mọi quyền `*.duyet`, quyền `he_thong.xem_audit`, quyền `setting_ai.quan_tri`. Quyền không nhạy cảm (ví dụ: quyền đưa tri thức lên cho mọi user) không cần phiếu.

| Trường | Nội dung |
|---|---|
| Mã phiếu | `PQ-{số}` (dãy số riêng cho phiếu quyền, ví dụ: PQ-0001) |
| Loại phiếu | Cấp quyền / Thu hồi quyền / Đổi quyền (chọn một) |
| Người đề nghị | (user id của người đề nghị) |
| Cấp/thu hồi quyền gì | (tên quyền, ví dụ: `kho_tri_thuc.duyet`, hoặc tên chức năng, ví dụ: `kiem_soat`) |
| Cho user/nhóm nào | (user id hoặc tên nhóm) |
| Lý do | (lý do cụ thể, ví dụ: user này sẽ phụ trách duyệt văn bản trong quý tới) |
| Thời hạn | Từ ngày … đến ngày … (để trống ngày kết thúc = quyền không có hạn; quyền gán trực tiếp cho user nên có ngày kết thúc) |
| Người phê duyệt | (user id của người phê duyệt — **khác người đề nghị**; với quyền quản trị hệ thống thì người phê duyệt phải là user khác đã có quyền quản trị) |
| Trạng thái phiếu | Chờ phê duyệt → Đã phê duyệt → Đã thực hiện / Từ chối (lý do từ chối bắt buộc) |
| Ngày thực hiện | (ngày quyền có hiệu lực / bị thu hồi) |
| Audit | Mọi lần tạo phiếu, phê duyệt, thực hiện đều ghi audit (ai, khi nào, trước/sau) |

Ví dụ điền sẵn: xem báo cáo phân quyền chi tiết §9.4.
