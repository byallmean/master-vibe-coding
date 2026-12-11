# Workflow 04b: Phân quyền (Permissions) — chuẩn chung cho mọi app

Responsible Agents: Solution Architect, Security Reviewer (hoặc agent đang làm phần phân quyền)

## Objective

Thiết kế, đặc tả, review và kiểm thử module phân quyền cho bất kỳ app nào theo một chuẩn chung duy nhất. Workflow này là phần thực thi của mục "Phân quyền" trong SKILL.md. Mọi app dùng chung workflow này — chỉ thay danh mục tính năng/quyền theo nghiệp vụ của app đó, không viết luật phân quyền riêng cho từng app.

## Khi nào gọi

- Thiết kế module phân quyền mới (phase 04, step 4).
- Thêm tính năng có quyền mới, sửa luồng duyệt, sửa danh mục dữ liệu cho AI.
- Review code PR chạm tới phân quyền (đọc, ghi, duyệt, cấp quyền, audit).
- Rà soát quyền định kỳ, audit quyền, xử lý user nghỉ việc.
- Bất cứ khi nào làm về phân quyền — không làm phân quyền ngoài workflow này.

## Input

- PRD / danh sách tính năng của app.
- SKILL.md, mục "Phân quyền".
- Báo cáo tham chiếu bắt buộc (đọc trước khi thiết kế, không làm từ trí nhớ):
  - `~/workspace/your_files/treasury-agriseco/bao-cao-phan-quyen-chi-tiet.md` (29.708 từ) — nguyên tắc tuyệt đối (§1), mô hình Synology (§2), mô hình Safin Core (§3), so sánh (§4), mô hình đề xuất gồm danh mục 53 quyền và 7 chức năng (§5), tính toán (§6), phản biện (§7), 8 ví dụ (§8), 4 mẫu biểu (§9), chú giải thuật ngữ (§11).
  - `~/workspace/your_files/treasury-agriseco/bao-cao-phan-quyen-larksuite.md` (25.746 từ) — mô hình LarkSuite (§2), so sánh 3 bên (§3), 10 gợi ý Đ-01–Đ-10 (§4), tính toán (§5), phản biện (§6), ví dụ áp dụng (§7).
- Templates: `templates/PERMISSION-MATRIX.md`, `templates/FUNCTION-DEFINITION.md`, `templates/APPROVAL-FLOW-STEP.md`, `templates/PERMISSION-GRANT-REQUEST.md`.

## Nguyên tắc — đọc trước, không bỏ qua

- **TUYỆT ĐỐI KHÔNG phân quyền theo title (chức danh).** Chức danh không có ý nghĩa gì. Phân quyền theo tính năng, theo user và theo nhóm user.
- **Phạm vi: mọi app được code bằng skill này, không chỉ TLB.** TLB-Treasury là app đầu tiên áp dụng và là ví dụ tham chiếu (53 quyền, 7 chức năng trong báo cáo chi tiết là danh mục của TLB, không phải danh mục chung).
- **Một chức năng là một nhóm quyền tính năng liên quan.** Gán nhóm quyền đó cho user/nhóm nào thì user/nhóm đó thực hiện chức năng đó. Không có đứa nào tên là hành chính cả. CEO bị bỏ quyền thì trên hệ thống cũng không hơn lao công.
- **Không hỏi "ai giữ chức danh nào", không ghi tên người hay chức danh vào luồng, quyền hay đặc tả.** Khi chưa biết ai làm một việc, đề xuất cách làm theo phân quyền (quyền nào, gán cho user/nhóm nào) thay vì hỏi.
- **Một tenant = một lần triển khai / một chủ sở hữu.** Công ty là phạm vi dữ liệu bên trong, không phải tenant riêng. Không làm đa tenant SaaS (quyết định 05/12/2026; nếu sau này đổi ý muốn thương mại hóa thì đó là một lần thay đổi kiến trúc riêng, không làm trước).

## Execution Steps

### 1. Đọc tài liệu tham chiếu trước

Đọc SKILL.md mục Phân quyền, báo cáo phân quyền chi tiết §1 + §5 và báo cáo LarkSuite §4 (Đ-01–Đ-10). Không thiết kế từ trí nhớ. Ghi rõ app đang làm có những tính năng nào cần phân quyền (lấy từ PRD).

### 2. Lập danh mục quyền theo tính năng

- Mỗi tính năng có một tập quyền riêng, đặt tên theo quy tắc `<tinh_nang>.<hanh_dong>`, chữ thường không dấu.
- Sáu hành động chuẩn dùng cho mọi tính năng: `xem` (đọc), `tao` (tạo mới), `sua` (cập nhật), `xoa` (xóa — nghĩa là chuyển trạng thái lưu trữ hoặc ẩn, có ghi audit, không xóa cứng), `duyet` (phê duyệt/từ chối ở một bước duyệt), `quan_tri` (đổi cấu hình, quản lý danh mục của tính năng đó).
- Không có quyền chung chung "được dùng hệ thống".
- Ghi danh mục vào `templates/PERMISSION-MATRIX.md` (hàng = tính năng, cột = quyền, ô = user/nhóm được gán). Ô trống nghĩa là chưa gán cho ai.

### 3. Gom quyền thành chức năng (function bundles)

- Chức năng là cách gom quyền để gán một lần cho tiện. Mỗi chức năng gồm một tập quyền; gán chức năng cho user/nhóm nghĩa là gán toàn bộ quyền trong tập đó.
- Định nghĩa từng chức năng vào `templates/FUNCTION-DEFINITION.md` (tên, mã, gồm quyền gì, gán cho user/nhóm nào, ngày hiệu lực).
- Tạo/sửa/xóa một chức năng đều qua phiếu đề nghị + phê duyệt (hai người khác nhau), ghi audit. Không ai tự tạo chức năng rồi tự gán cho mình.
- Ví dụ tham chiếu (của TLB, không phải mẫu chung): hành chính, kiểm soát/duyệt, duyệt cấp 2, quản trị hệ thống, người dùng Trợ lý AI, người dùng cơ bản, CEO — CEO chỉ là một nhãn gom quyền, không tự có quyền nào nếu không được gán.

### 4. Thiết kế cách gán và thu hồi quyền

- **Ưu tiên gán qua nhóm user; hạn chế gán trực tiếp cho user.** Gán trực tiếp chỉ dùng khi có lý do ghi rõ (quyền tạm thời, quyền cá biệt).
- Quyền gán trực tiếp cho user phải có thời hạn (mặc định là tham số cấu hình).
- Thu hồi có hiệu lực ngay: gỡ user khỏi nhóm, gỡ quyền khỏi nhóm, hoặc gỡ quyền gán trực tiếp. Quyền kiểm tra ở mỗi lần gọi API, không cache quyền trong phiên quá một khoảng thời gian cấu hình được.
- **Lệnh cấm tường minh thắng mọi cho phép** (học Synology): muốn chặn gấp một user mà không cần gỡ khỏi nhóm thì gán lệnh cấm cho user đó trên quyền đó.
- Khi user nghỉ việc: khóa tài khoản ngay trong ngày + gỡ khỏi mọi nhóm + thu hồi quyền gán trực tiếp và token/key ngay trong ngày (học Lark Đ-10: đình chỉ trước, xóa sau, chuyển giao có người nhận mặc định).

### 5. Thiết kế luồng duyệt (approval flow)

- Mỗi bước duyệt yêu cầu một quyền duyệt theo tính năng, ghi trong cấu hình bước (không ghi tên người hay chức danh).
- Khi gửi duyệt: hệ thống tìm các user/nhóm đang giữ quyền duyệt đó, **loại người gửi ra** (maker-checker theo user — người tạo khác người kiểm tra, tính theo user chứ không tính theo chức năng hay nhóm), loại user bị khóa và user có lệnh cấm duyệt.
- **Fail-closed (chặn khi trống quyền):** nếu danh sách người duyệt trống thì chặn gửi duyệt, đối tượng ở lại trạng thái chờ kèm ghi chú "Chưa có người duyệt". Không tự duyệt, không bỏ qua bước. Ngoại lệ duy nhất: người gửi là lãnh đạo duy nhất của công ty (ghi rõ trong cấu hình luồng) thì bước được coi là đã duyệt, kèm ghi chú.
- Quy tắc duyệt của bước là tham số cấu hình: `any` (bất kỳ một người nào duyệt thì xong) hoặc `all` (mọi người đều phải duyệt).
- Ủy quyền duyệt: user có quyền duyệt được ủy quyền cho user khác trong một thời hạn (ngày bắt đầu, ngày kết thúc); hết hạn thì hết hiệu lực; ủy quyền ghi audit.
- Leo thang là thông báo (nhắc người có quyền duyệt, sau đó thông báo cho quản trị viên luồng), không phải tự duyệt.
- Đặc tả từng bước vào `templates/APPROVAL-FLOW-STEP.md`.

### 6. Tách hai tầng quản trị (học Lark, Đ-02)

- **Tầng 1 — Admin Console (quản trị hệ thống/tenant):** quản lý user/nhóm, gán/thu hồi quyền, cài đặt hệ thống, xem nhật ký audit hệ thống (quyền `he_thong.*`).
- **Tầng 2 — Quản trị từng ứng dụng/luồng (quản trị viên luồng / process administrator):** quản lý một luồng hoặc module cụ thể và dữ liệu của luồng đó (quyền `<tinh_nang>.quan_tri`).
- Hai tầng tách hẳn: quản trị viên hệ thống KHÔNG tự động xem được dữ liệu nghiệp vụ (tờ trình, giao dịch, hợp đồng, lương, góp ý ẩn danh, nhật ký AI) nếu không có quyền xem dữ liệu đó; quản trị viên luồng KHÔNG quản lý được user/nhóm/quyền/cài đặt hệ thống.
- Mỗi luồng duyệt có quản trị viên luồng riêng (user/nhóm được gán quyền quản trị luồng đó).
- Tùy chọn khóa (học Lark): một luồng có thể khóa để quản trị viên hệ thống cũng không quản lý được luồng và dữ liệu của nó — chỉ quản trị viên luồng mới được.

### 7. Phạm vi dữ liệu và danh mục dữ liệu cho AI

- **Phạm vi là quyền xem trên từng nhóm dữ liệu, gán cho user/nhóm.** Không có phạm vi nào suy ra từ title. Học Lark Đ-03 (quyền theo bảng → bản ghi → trường, quyền bảng làm trần) cho dữ liệu dạng bảng: quyền bản ghi "chỉ bản ghi của chính mình" / "mọi bản ghi" / "bản ghi khớp điều kiện"; quyền trường ẩn cột nhạy cảm.
- **Danh mục dữ liệu cho AI là bộ lọc duy nhất cho mọi đường dữ liệu ra AI** (học Safin Core): bộ lọc = quyền user ∩ phạm vi token/key ∩ danh mục đã tích ∩ ứng dụng được phép ∩ công tắc ngắt khẩn cấp. Bộ lọc chạy sau kiểm quyền. Tài liệu mức Mật và hồ sơ riêng (căn cước, mã số thuế cá nhân, BHXH, địa chỉ, tài khoản ngân hàng) bị khóa, luôn tắt. Kết quả AI đi qua danh sách trắng theo trường.
- Mọi lần đổi danh mục dữ liệu ghi audit (ai, khi nào, trước/sau). Công tắc ngắt khẩn cấp: quản trị ngắt thì mọi kết nối AI dừng ngay.

### 8. Thứ tự ưu tiên khi quyền xung đột (học Synology)

- Cấm tường minh thắng mọi cho phép.
- Cho phép nhiều thắng cho phép ít (ở tầng dữ liệu: mức cao nhất thắng — học Lark Đ-09).
- Mặc định từ chối khi không được gán quyền nào.
- Thu hồi quyền bằng lệnh cấm là chắc chắn nhất.

### 9. Chống tự cấp quyền và chống permission creep

- User có quyền quản lý phân quyền không được gán thêm quyền cho chính mình và không được sửa quyền của nhóm quản trị hệ thống — hệ thống chặn ở lớp kiểm tra quyền (trả 403), không chỉ giấu nút trên giao diện.
- Cấp quyền quản trị hệ thống cho một user phải qua phiếu đề nghị cấp quyền (`templates/PERMISSION-GRANT-REQUEST.md`) và được một user khác đã có quyền đó phê duyệt. Không có chuyện tự cấp.
- Quyền nhạy cảm (mọi quyền `*.quan_tri`, mọi quyền `*.duyet`, `he_thong.xem_audit`, `setting_ai.quan_tri`) chỉ cấp/thu hồi khi có phiếu.
- Rà soát toàn bộ quyền hiệu lực mỗi quý (đối chiếu ma trận phân quyền với cấu hình thật — hai bên phải khớp). Quyền gán trực tiếp hết hạn tự động, không cần người thu hồi.
- Mọi chia sẻ (link, lời mời cộng tác viên, quyền tạm thời) đều có thời hạn hết hạn; không có chia sẻ sống vĩnh viễn (học Lark Đ-04). Thời hạn là tham số cấu hình.

### 10. Một lớp kiểm tra quyền duy nhất + màn hình quyền hiệu lực + audit

- Một lớp phân quyền duy nhất cho mọi đường truy cập (UI/API/MCP) — học Safin Core. Không kiểm quyền riêng rẽ ở từng nơi.
- Màn hình quản trị phải cho xem **quyền hiệu lực** của bất kỳ user nào trên bất kỳ tính năng nào, đã tính cả gán trực tiếp + gán qua nhóm + lệnh cấm + thứ tự ưu tiên. Trả lời được ba câu hỏi trong một lần xem: user này có quyền X không (vì sao); quyền này đang gán cho những user/nhóm nào; nhóm này có những quyền gì và những user nào thuộc nhóm.
- Audit append-only (chỉ ghi thêm, không sửa/xóa): ai, khi nào, làm gì, trước/sau. Mọi lần cấp/thu hồi quyền, đổi cấu hình, đổi Setting AI, đổi danh mục dữ liệu đều ghi audit.

### 11. Kiểm thử bắt buộc (test-before-code)

- Viết test trước khi code module phân quyền, chạy trong CI trước mỗi lần merge. Tối thiểu 12 kịch bản T1–T12 (báo cáo chi tiết §5.9):
  - T1: không có quyền xem thì 404 (không lộ sự tồn tại). T2: có quyền xem nhưng không có quyền duyệt gọi duyệt thì 403. T3: tự duyệt việc của mình thì 403 (maker-checker). T4: gửi duyệt khi trống quyền thì bị chặn, đối tượng ở lại khu vực chờ. T5: bị cấm thì 403 dù thuộc nhóm có quyền (cấm thắng cho phép). T6: AI từ chối trả lời phần dữ liệu không có quyền xem. T7: quản trị hệ thống không có quyền xem dữ liệu nghiệp vụ thì 404. T8: tự cấp quyền cho mình thì 403. T9: tài khoản bị khóa dùng phiên cũ thì 401. T10: góp ý ẩn danh — không dòng nào trong bảng/audit/thông báo chứa id người gửi. T11: đổi Setting AI không có quyền thì 403. T12: bị gỡ khỏi nhóm thì mất quyền ngay (403).
- Mỗi acceptance criteria của module phân quyền phải có ít nhất một test trong bảng trên. Không có test thì không coi là xong.

### 12. Review checklist trước khi chốt (gate)

- [ ] Không có quyền nào gán theo title; không có tên người/chức danh trong luồng, quyền hay đặc tả.
- [ ] Không hardcode ngưỡng, hạn mức, model, thời hạn — mọi số là tham số cấu hình.
- [ ] Ma trận phân quyền đã điền đầy đủ, khớp với cấu hình thật.
- [ ] Mọi bước duyệt có quyền duyệt yêu cầu, fail-closed, maker-checker theo user.
- [ ] Hai tầng quản trị tách hẳn; quản trị hệ thống không xem được dữ liệu nghiệp vụ khi chưa được gán quyền.
- [ ] Danh mục dữ liệu cho AI đã khai báo; Mật + hồ sơ riêng bị khóa.
- [ ] T1–T12 PASS trong CI.
- [ ] Màn hình quyền hiệu lực trả lời được 3 câu hỏi (§10).

## Điểm học từ Lark — tra nhanh (Đ-01–Đ-10, chi tiết trong báo cáo LarkSuite §4)

- Đ-01: chức năng = nhóm quyền (đổi tên "vai trò" của Lark thành nhóm quyền cho hợp nguyên tắc).
- Đ-02: tách hai tầng quản trị (đã là step 6).
- Đ-03: quyền theo bảng → bản ghi → trường (đã là step 7).
- Đ-04: mọi chia sẻ đều có hạn (đã là step 9).
- Đ-05: quyền theo không gian/trang, mặc định ẩn khi chưa duyệt.
- Đ-06: quản lý quyền hàng loạt + chế độ Verify Only (kiểm tra trước khi áp dụng).
- Đ-07: khách ngoài chỉ xem, có hạn, không quản trị.
- Đ-08: scope API tách đọc/ghi; token ứng dụng tách khỏi token user.
- Đ-09: quy tắc trần + mức cao nhất thắng ở tầng dữ liệu (đã là step 8).
- Đ-10: thu hồi quyền khi nghỉ việc — đình chỉ trước, xóa sau, chuyển giao có người nhận mặc định (đã là step 4).

## Deliverables

- Ma trận phân quyền đã điền (`templates/PERMISSION-MATRIX.md`).
- Định nghĩa chức năng (`templates/FUNCTION-DEFINITION.md`).
- Đặc tả từng bước duyệt (`templates/APPROVAL-FLOW-STEP.md`).
- Phiếu đề nghị cấp/thu hồi quyền cho mọi quyền nhạy cảm (`templates/PERMISSION-GRANT-REQUEST.md`).
- Danh mục dữ liệu cho AI (dòng nào bật/tắt/khóa).
- Test plan T1–T12 + kết quả chạy trong CI.
- Ghi vào DECISIONS.md: danh mục tính năng/quyền của app, các chức năng đã định nghĩa, mọi điểm chưa chốt (dạng đề xuất, không hỏi "ai").

## Quality Gate

Chỉ chuyển giai đoạn khi: checklist step 12 đủ dấu tick; T1–T12 PASS trong CI; không còn quyền nào gán theo title; không còn số hardcode. Nếu app có yêu cầu phân quyền mâu thuẫn nguyên tắc tuyệt đối thì ghi rõ mâu thuẫn và xin quyết định từ Product Owner — không tự nới nguyên tắc.

## Failure Handling

- Tính năng cần quyền mà chưa có trong danh mục: thêm quyền theo quy tắc đặt tên, cập nhật ma trận, không dùng quyền chung chung.
- Hai phương án phân quyền đều có rủi ro lớn: ghi rõ trade-off và xin quyết định từ Product Owner.

## Next Workflow

05-ui-ux.md (sau khi kiến trúc chốt) hoặc quay lại 04-architecture.md.
