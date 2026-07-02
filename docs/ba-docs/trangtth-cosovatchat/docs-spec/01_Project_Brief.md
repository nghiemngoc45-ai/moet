# Project Brief

**Module Cơ sở Vật chất (CSVC) — Tài liệu nền dự án**

| | |
|---|---|
| **Mã dự án** | Moet_CSVC |
| **Phiên bản** | v1.0 |
| **Ngày** | 23/06/2026 |
| **BA phụ trách** | Trangtth |
| **Người review** | *(chưa xác định)* |
| **Trạng thái review** | Chưa review |

> Tài liệu này thiết lập bức tranh tổng cho cả dự án: tại sao làm, phạm vi tới đâu, ai liên quan, luồng nghiệp vụ và ngưỡng phi chức năng nền. Các user story và AC lẻ (xem tài liệu *PTKT_Cơ sở vật chất*) ráp vào bức tranh này.

## Lịch sử thay đổi

| Version | Ngày | Người sửa | Nội dung thay đổi |
|---|---|---|---|
| v0.1 | 23/06/2026 | Trang | Khởi tạo Project Brief dựa trên tài liệu PTKT Cơ sở vật chất v1.0 |
| v0.2 | 01/07/2026 | Trang | Đồng bộ lại còn 3 stakeholder chính: gộp Admin CSVC + BGH thành 1 vai trò "Admin trường (BGH trường)" (đơn giản hóa, bỏ bước duyệt cấp cao riêng); bỏ Kế toán, Kỹ thuật viên sửa chữa khỏi bảng Stakeholders |
| v0.3 | 01/07/2026 | Trang | Thu hẹp phạm vi: hệ thống chỉ có 1 vai trò tài khoản là Admin trường. Giáo viên/Học sinh không còn là actor hệ thống — mọi yêu cầu của họ (đặt phòng, mượn/trả thiết bị, báo hỏng) được Admin trường tiếp nhận qua kênh ngoài hệ thống và nhập hộ vào hệ thống |

---

## 1. Bối cảnh & vấn đề

Trường học hiện quản lý phòng học, trang thiết bị, việc mượn/trả, sửa chữa bảo trì, mua sắm và thanh lý tài sản một cách thủ công hoặc rời rạc (sổ sách, excel, trao đổi trực tiếp). Điều này dẫn đến các vấn đề:

- Không có cái nhìn tổng quan real-time về tình trạng phòng học, tài sản và công việc cần xử lý (Admin trường phải tự tổng hợp thủ công).
- Việc đặt phòng dễ trùng lịch, không kiểm soát được phòng đặc biệt (Lab, Hội trường) cần phê duyệt.
- Thiết bị mượn/trả không được theo dõi hạn trả, dễ thất lạc hoặc hư hỏng không rõ trách nhiệm.
- Yêu cầu sửa chữa không được phân công và theo dõi tiến độ tập trung, đặc biệt các yêu cầu khẩn cấp có nguy cơ bị bỏ sót.
- Kiểm kê tài sản định kỳ, mua sắm và thanh lý thiếu quy trình chuẩn hóa, phê duyệt và ghi nhận rõ ràng, gây khó khăn khi đối chiếu sổ sách và phục vụ kiểm toán.
- Thiếu báo cáo thống kê (tài sản, sử dụng phòng, chi phí bảo trì) phục vụ ra quyết định và thanh tra.

Dự án **Moet_CSVC** ra đời nhằm số hóa toàn bộ vòng đời quản lý cơ sở vật chất — từ phòng học, tài sản, mượn/trả, bảo trì, mua sắm đến thanh lý — trên một hệ thống duy nhất, với dashboard tác nghiệp tập trung cho **Admin trường (BGH trường)** — vai trò duy nhất thao tác trên hệ thống. 

## 2. Mục tiêu & chỉ số thành công

| # | Mục tiêu | Chỉ số đo (metric) | Mục tiêu số |
|---|---|---|---|
| 1 | Số hóa toàn bộ quy trình quản lý phòng, tài sản, mượn/trả, bảo trì, mua sắm, thanh lý | % nghiệp vụ CSVC được xử lý qua hệ thống thay vì sổ sách/excel | 100% |
| 2 | Giảm thời gian tổng hợp thông tin, ra quyết định của Admin trường (BGH trường) | Thời gian trung bình để nắm được "việc cần làm hôm nay" từ khi đăng nhập | ≤ 1 phút (qua Dashboard) |
| 3 | Kiểm soát tình trạng mượn/trả thiết bị, giảm thất thoát | Tỷ lệ thiết bị mượn quá hạn > 3 ngày | Giảm về 0% (cảnh báo tự động nâng mức ưu tiên nổi bật trên Dashboard) |
| 4 | Đảm bảo yêu cầu sửa chữa khẩn cấp được xử lý kịp thời | % yêu cầu "Khẩn cấp" được phân công xử lý trong vòng 2 tiếng (SLA) | ≥ 95% |
| 5 | Minh bạch hóa kiểm kê, mua sắm, thanh lý tài sản qua phê duyệt số hóa | % đợt kiểm kê / kế hoạch mua sắm / đề xuất thanh lý có đầy đủ hồ sơ phê duyệt điện tử | 100% |

## 3. Phạm vi (Scope)

### 3.1. Trong phạm vi (In scope)

- **Nhóm 0 — Dashboard & Tổng quan**: Dashboard duy nhất cho Admin trường (BGH trường) với KPI, widget việc cần làm, lịch phòng hôm nay, cảnh báo & nhắc nhở, tùy chỉnh widget.
- **Nhóm 1 — Quản lý Phòng / Không gian**: Danh mục phòng (CRUD, tìm kiếm, lọc), lịch sử dụng phòng, đặt phòng (Admin trường nhập hộ yêu cầu từ Giáo viên nhận qua kênh ngoài hệ thống), duyệt/từ chối đặt phòng đặc biệt, hủy/sửa lịch.
- **Nhóm 2 — Quản lý Tài sản / Trang thiết bị**: Danh mục tài sản (CRUD, xuất Excel, lịch sử thay đổi), kiểm kê tài sản định kỳ (tạo đợt, phân công, nhập kết quả, báo cáo chênh lệch, phê duyệt).
- **Nhóm 3 — Quản lý Mượn / Trả Thiết bị**: Tạo phiếu mượn (Admin trường nhập hộ yêu cầu từ Giáo viên/Học sinh), xác nhận cấp thiết bị, ghi nhận trả (kèm tình trạng), tự động tạo phiếu sửa chữa khi thiết bị hỏng, lịch sử mượn trả.
- **Nhóm 4 — Bảo trì / Sửa chữa**: Tạo yêu cầu sửa chữa (Admin trường ghi nhận theo báo hỏng từ Giáo viên/Học sinh qua kênh ngoài hệ thống, hoặc tự phát hiện), mức ưu tiên, đính kèm ảnh, phân công kỹ thuật viên, cập nhật tiến độ, ghi nhận chi phí, đánh giá sao, bảo trì định kỳ theo tần suất cấu hình.
- **Nhóm 5 — Mua sắm / Nhập kho**: Đề xuất mua sắm từ bộ phận, lập kế hoạch, duyệt (toàn bộ/một phần/từ chối), nhập kho liên kết kế hoạch đã duyệt, tự động tạo tài sản mới.
- **Nhóm 6 — Thanh lý Tài sản**: Đề xuất thanh lý, duyệt/từ chối, ghi nhận kết quả (bán/tiêu hủy/chuyển giao), tra cứu lịch sử thanh lý.
- **Nhóm 7 — Báo cáo & Thống kê**: Báo cáo tổng hợp tài sản, báo cáo sử dụng phòng, báo cáo bảo trì — xuất Excel/PDF.

### 3.2. Ngoài phạm vi (Out of scope)

- Tích hợp với hệ thống kế toán / ERP để hạch toán khấu hao tài sản chính thức (hệ thống chỉ tính khấu hao ước tính để hiển thị, không thay thế sổ sách kế toán).
- Quản lý mua sắm đấu thầu / quy trình đấu thầu công khai theo quy định nhà nước (chỉ hỗ trợ quy trình nội bộ: đề xuất → duyệt → nhập kho).
- Thanh toán / quản lý công nợ với nhà cung cấp.
- Tài khoản/đăng nhập riêng và ứng dụng di động (mobile app) cho Giáo viên/Học sinh — hai đối tượng này không thao tác trực tiếp trên hệ thống; mọi yêu cầu được Admin trường (BGH trường) tiếp nhận qua kênh ngoài hệ thống và nhập hộ.
- Quản lý phòng ký túc xá, an ninh, camera giám sát (không thuộc phạm vi CSVC theo tài liệu PTKT hiện tại).

## 4. Stakeholders

| Bên / Người | Phòng ban | Vai trò (RACI) | Mối quan tâm chính |
|---|---|---|---|
| Admin trường (BGH trường) | Ban giám hiệu / Phòng Cơ sở vật chất | Responsible & Accountable (vai trò duy nhất vận hành và phê duyệt trên hệ thống) | Quản lý phòng, tài sản, mượn/trả, bảo trì, mua sắm, thanh lý; tiếp nhận và nhập hộ yêu cầu từ Giáo viên/Học sinh; không bỏ sót việc cần xử lý |


## 5. Giả định & ràng buộc

### 5.1. Giả định (Assumptions)

- Hệ thống chỉ có 1 vai trò tài khoản: Admin trường (BGH trường), lấy từ hệ thống quản lý người dùng chung của trường (không thuộc phạm vi CSVC). Giáo viên/Học sinh không có tài khoản đăng nhập trong phạm vi hệ thống này.
- Danh mục dùng chung (Tòa nhà, Nhà cung cấp, danh mục kỹ thuật viên) đã hoặc sẽ được cấu hình sẵn trước khi vận hành các nghiệp vụ liên quan.
- "Ngày học" dùng để tính KPI loại trừ thứ 7, Chủ nhật và ngày nghỉ lễ — cần có danh mục lịch nghỉ lễ của trường.
- Người dùng thao tác trên nền web, có kết nối mạng ổn định trong khuôn viên trường.

### 5.2. Ràng buộc (Constraints)

- Dữ liệu KPI Dashboard phải hiển thị real-time tại thời điểm mở trang, không dùng cache cũ (theo nguyên tắc thiết kế Dashboard trong PTKT).
- Cảnh báo Đỏ (nguy hiểm) không được phép dismiss thủ công — chỉ biến mất khi vấn đề được xử lý thực sự.
- Mọi thay đổi trạng thái tài sản/phòng phải được ghi log đầy đủ (ai, khi nào, thay đổi gì) để phục vụ truy vết và kiểm toán.
- Hệ thống không xóa vật lý (hard delete) phòng hoặc tài sản đã có lịch sử sử dụng — chỉ soft delete (đổi trạng thái).
- Phiếu nhập kho bắt buộc liên kết với kế hoạch mua sắm đã được Admin trường (BGH trường) phê duyệt; đề xuất thanh lý bắt buộc có biên bản đính kèm trước khi đóng.

## 6. Rủi ro chính

| # | Rủi ro | Mức (Cao/TB/Thấp) | Biện pháp giảm thiểu |
|---|---|---|---|
| 1 | Admin trường phải nhập hộ toàn bộ yêu cầu của Giáo viên/Học sinh (đặt phòng, mượn thiết bị, báo hỏng) qua kênh ngoài hệ thống (điện thoại, gặp trực tiếp, sổ tay) — có thể chậm trễ, sai sót ghi nhận hoặc quá tải khi khối lượng yêu cầu lớn | Cao | Thiết kế form nhập nhanh (tối thiểu số bước) cho mỗi loại yêu cầu, template cho yêu cầu thường gặp; cân nhắc kênh tiếp nhận nội bộ (VD: form giấy/Google Form) để Admin trường xử lý theo lô thay vì từng yêu cầu rời rạc |
| 2 | Logic tính khấu hao, chênh lệch kiểm kê, SLA sửa chữa là nghiệp vụ đặc thù, dễ hiểu sai giữa BA/Dev/QA | TB | Thống nhất công thức tính toán cụ thể trong Glossary (mục 9) và review kỹ với Admin trường (BGH trường) thực tế |
| 3 | Widget "Việc cần làm hôm nay" tổng hợp từ nhiều module (đặt phòng, sửa chữa, bảo trì, mượn/trả) — rủi ro hiệu năng khi dữ liệu lớn | TB | Thiết kế query tổng hợp tối ưu, giới hạn tối đa 10 mục hiển thị (đã có trong AC), cân nhắc caching ngắn hạn có kiểm soát |
| 4 | Admin trường (BGH trường) vừa vận hành vừa tự phê duyệt nhiều nghiệp vụ (đặt phòng đặc biệt, kiểm kê, mua sắm, thanh lý) cùng lúc, có thể bị quá tải và xử lý chậm | Thấp | Cơ chế nhắc hạn tự động (>24h chưa xử lý → cảnh báo nổi bật trên Dashboard) đã có trong thiết kế |

## 7. Quy trình nghiệp vụ (As-Is / To-Be)

### 7.1. Hiện trạng (As-Is)

Quản lý CSVC hiện thực hiện thủ công/rời rạc: đặt phòng qua trao đổi trực tiếp hoặc sổ ghi tay dễ trùng lịch; tài sản theo dõi bằng Excel không có lịch sử thay đổi; mượn/trả thiết bị không có nhắc hạn tự động; báo hỏng qua lời nói hoặc tin nhắn không có trạng thái theo dõi; kiểm kê, mua sắm, thanh lý xử lý giấy tờ thủ công, thời gian tổng hợp và trình duyệt lâu.

### 7.2. Mong muốn (To-Be)

Toàn bộ nghiệp vụ được số hóa trên hệ thống Moet_CSVC với luồng end-to-end theo từng nhóm:

| ID# | Bước | Mô tả | Người thực hiện | Ghi chú |
|---|---|---|---|---|
| 1 | Đăng nhập & xem Dashboard | Hệ thống hiển thị KPI, việc cần làm, cảnh báo | Admin trường (BGH trường) | Real-time, action-oriented |
| 2 | Đặt phòng | Giáo viên yêu cầu đặt phòng qua kênh ngoài hệ thống (gặp trực tiếp/điện thoại) → Admin trường nhập hộ lịch; phòng thường tự xác nhận, phòng đặc biệt Admin trường tự duyệt | Admin trường (BGH trường), nhập hộ theo yêu cầu của Giáo viên | Ref US 1.2.1–1.2.4 |
| 3 | Quản lý tài sản | Admin trường (BGH trường) thêm/cập nhật tài sản, theo dõi vị trí, trạng thái, giá trị còn lại | Admin trường (BGH trường) | Ref US 2.1.1–2.1.3 |
| 4 | Kiểm kê định kỳ | Tạo đợt kiểm kê → phân công → nhập kết quả thực tế → báo cáo chênh lệch → xác nhận hoàn tất | Admin trường (BGH trường) | Ref US 2.2.1 |
| 5 | Mượn/trả thiết bị | Giáo viên/Học sinh yêu cầu mượn qua kênh ngoài hệ thống → Admin trường nhập phiếu mượn, xác nhận cấp → sử dụng → ghi nhận trả | Admin trường (BGH trường), nhập hộ theo yêu cầu của Giáo viên/Học sinh | Ref US 3.1.1–3.1.2 |
| 6 | Báo hỏng & sửa chữa | Giáo viên/Học sinh báo hỏng qua kênh ngoài hệ thống → Admin trường tạo yêu cầu → phân công kỹ thuật viên → cập nhật tiến độ → xác nhận hoàn thành → đánh giá | Admin trường (BGH trường) → Kỹ thuật viên (phân công nội bộ) | Ref US 4.1.1–4.1.2 |
| 7 | Bảo trì định kỳ | Lập lịch theo tần suất → hệ thống nhắc hạn → ghi nhận kết quả thực hiện | Admin trường (BGH trường) | Ref US 4.2.1 |
| 8 | Mua sắm & nhập kho | Bộ phận đề xuất → Admin trường (BGH trường) tổng hợp kế hoạch và tự phê duyệt → nhập kho → tự tạo tài sản mới | Các bộ phận → Admin trường (BGH trường) | Ref US 5.1.1, 5.2.1 |
| 9 | Thanh lý tài sản | Admin trường (BGH trường) đề xuất và tự phê duyệt → thực hiện thanh lý thực tế → ghi nhận kết quả | Admin trường (BGH trường) | Ref US 6.1.1 |
| 10 | Báo cáo & thống kê | Xem/xuất báo cáo tài sản, sử dụng phòng, bảo trì theo kỳ | Admin trường (BGH trường) | Ref US 7.1.1–7.1.3 |

## 8. Yêu cầu phi chức năng nền (NFR)

| Loại | Yêu cầu / Ngưỡng đo được |
|---|---|
| Hiệu năng (Performance) | Dashboard và danh sách (phòng/tài sản) tải và cập nhật KPI trong ≤ 2s khi 100 user đồng thời; timeline lịch phòng render ≤ 1s |
| Khả dụng (Availability) | Uptime ≥ 99.5% / tháng trong giờ hành chính (7:00–18:00 các ngày học) |
| Bảo mật (Security) | Chỉ 1 vai trò tài khoản (Admin trường/BGH trường); audit log cho mọi thao tác thay đổi trạng thái phòng/tài sản, phê duyệt, thanh lý và mọi lượt nhập hộ yêu cầu (ghi rõ người yêu cầu gốc — Giáo viên/Học sinh nào — nếu có) |
| Mở rộng (Scalability) | Hệ thống chịu được tăng trưởng số lượng phòng/tài sản/thiết bị lên đến 3x trong 3 năm học tới mà không suy giảm hiệu năng |
| Trải nghiệm (Usability) | Các tác vụ chính (đặt phòng, báo hỏng, tạo phiếu mượn) hoàn thành trong ≤ 3 bước từ Dashboard (đã thiết kế "Lối tắt nhanh") |
| Tuân thủ (Compliance) | Lưu trữ đầy đủ chứng từ (hóa đơn, biên bản kiểm kê, biên bản thanh lý) phục vụ kiểm toán nội bộ và thanh tra giáo dục |

## 9. Thuật ngữ & từ điển nghiệp vụ (Glossary)

| Thuật ngữ | Định nghĩa |
|---|---|
| CSVC | Cơ sở vật chất — module quản lý phòng, tài sản, thiết bị của trường |
| KPI | Chỉ số hiệu suất tổng quan hiển thị trên Dashboard (số phòng, tài sản, công việc...) |
| Phòng đặc biệt | Phòng loại Lab hoặc Hội trường — yêu cầu duyệt của Admin trường (BGH trường) khi đặt lịch, khác với phòng học thường (tự xác nhận) |
| Đợt kiểm kê | Một chu kỳ kiểm đếm tài sản thực tế đối chiếu với sổ sách, có thể theo phạm vi toàn trường hoặc theo phòng |
| SLA (Service Level Agreement) | Ngưỡng thời gian cam kết xử lý, ví dụ: yêu cầu sửa chữa "Khẩn cấp" phải phân công trong vòng 2 tiếng |
| Soft delete | Cơ chế chuyển trạng thái (VD: "Đóng cửa", "Đã thanh lý") thay vì xóa vật lý dữ liệu đã có lịch sử |
| Escalate | Tự động nâng mức ưu tiên/cảnh báo nổi bật trên Dashboard của Admin trường (BGH trường) khi một ngưỡng thời gian xử lý bị vượt quá |
| Giá trị còn lại | Nguyên giá tài sản trừ đi khấu hao lũy kế tính theo thời gian khấu hao đã cấu hình |
| Đề xuất mua sắm | Yêu cầu mua tài sản/thiết bị mới do một bộ phận gửi lên, được Admin trường (BGH trường) tổng hợp thành kế hoạch và tự phê duyệt |
| Đề xuất thanh lý | Yêu cầu loại bỏ tài sản hết khấu hao hoặc hỏng không sửa được, cần Admin trường (BGH trường) phê duyệt trước khi thực hiện |
| Nhập hộ (Proxy entry) | Admin trường (BGH trường) — vai trò duy nhất có tài khoản — thực hiện thao tác trên hệ thống thay cho Giáo viên/Học sinh, dựa trên yêu cầu tiếp nhận qua kênh ngoài hệ thống (gặp trực tiếp, điện thoại, sổ tay...) |

## 10. Câu hỏi mở / cần làm rõ

| # | Câu hỏi | Người trả lời | Trạng thái |
|---|---|---|---|
| 1 | ~~Học sinh "mượn thiết bị có giới hạn" — giới hạn cụ thể là gì?~~ | Admin trường (BGH trường) | Đã giải quyết (v0.3): Học sinh không phải actor hệ thống — mọi yêu cầu mượn thiết bị (Giáo viên lẫn Học sinh) đều do Admin trường nhập hộ theo cùng 1 luồng; giới hạn cụ thể do Admin trường tự áp dụng ngoài hệ thống khi tiếp nhận yêu cầu |
| 2 | Công thức tính khấu hao tài sản (đường thẳng theo năm hay theo tháng?) và cách xử lý khi tài sản được chuyển phòng giữa kỳ khấu hao? | Admin trường (BGH trường) | Mở |
| 3 | Danh mục "Tòa nhà", "Nhà cung cấp", "Kỹ thuật viên xử lý" được quản lý ở module nào — có sẵn trong hệ thống chung hay cần xây mới trong CSVC? | Admin trường (BGH trường) / Đội kỹ thuật hệ thống | Mở |
| 4 | Việc "phân công kỹ thuật viên xử lý" trong US 4.1.1 chỉ ghi nhận thông tin hay có tài khoản/portal riêng cho kỹ thuật viên để tự cập nhật tiến độ? | Admin trường (BGH trường) | Mở |
| 5 | Ngưỡng NFR (hiệu năng, uptime) ở mục 8 là ước tính dựa trên quy mô trường học điển hình — cần xác nhận số liệu thực tế (số user đồng thời, số phòng/tài sản dự kiến) | BA / Khách hàng | Mở |

---

*Nguồn tham chiếu: Tài liệu Phân tích Thiết kế "PTKT_Cơ sở vật chất" — Dự án Moet_CSVC, phiên bản 1.0, ngày 23/06/2026.*
