# User Stories

**Moet_CSVC — Module Cơ sở Vật chất (CSVC)**

| | |
|---|---|
| **Mã dự án** | Moet_CSVC |
| **Phiên bản** | v1.0 |
| **Ngày** | 23/06/2026 |
| **BA phụ trách** | Trangtth |
| **Người review** | *(chưa xác định)* |
| **Trạng thái review** | Chưa review |

> Định dạng user story: "Là [vai trò], tôi muốn [mục tiêu] để có thể [lợi ích]." — mỗi story phải đạt cả 6 tiêu chí INVEST (xem checklist cuối tài liệu). Nội dung dưới đây được ráp từ tài liệu *PTKT_Cơ sở vật chất v1.0* và *01_Project_Brief*.

## Lịch sử thay đổi

| Version | Ngày | Người sửa | Nội dung thay đổi |
|---|---|---|---|
| v0.1 | 23/06/2026 | Trang | Khởi tạo User Stories từ tài liệu PTKT Cơ sở vật chất v1.0 |
| v0.2 | 01/07/2026 | Trang | Đồng bộ theo 01_Project_Brief v0.2: gộp Admin CSVC + BGH thành 1 vai trò "Admin trường (BGH trường)"; gộp Epic 0.2 (Dashboard BGH) vào Epic 0.1; bỏ bước duyệt cấp cao riêng trong các US liên quan đặt phòng đặc biệt, kiểm kê, mua sắm, thanh lý; bỏ Kế toán khỏi Stakeholder của US báo cáo |
| v0.3 | 01/07/2026 | Trang | Đồng bộ theo 01_Project_Brief v0.3: hệ thống chỉ còn 1 vai trò tài khoản — Admin trường (BGH trường). Bỏ Epic 0.3 (Dashboard Giáo viên). Viết lại các US đặt phòng, mượn/trả thiết bị, báo hỏng theo mô hình Admin trường nhập hộ (proxy) yêu cầu của Giáo viên/Học sinh nhận qua kênh ngoài hệ thống |
| v0.4 | 01/07/2026 | Trang | Dọn dẹp trùng lặp: xóa hẳn Epic 0.2 (Dashboard BGH) và Epic 0.3 (Dashboard Giáo viên) — 2 stub đã đánh dấu deprecated/out-of-scope, không còn nội dung riêng để giữ. Gộp US 0.1.5 (kéo-thả widget) vào US 0.4.1 (đổi tên Epic 0.4 thành "1.2" cho liền mạch số thứ tự, giữ nguyên ID Epic 0.4/US 0.4.1 để không phá vỡ tham chiếu với 03_Acceptance_Criteria_and_Specs.md) |
| v0.5 | 01/07/2026 | Trang | Dọn dẹp trùng lặp tiếp: rút gọn mô tả cấp Epic ở 7 epic (0.4, 1.2, 2.2, 4.1, 4.2, 5.1, 5.2, 6.1) vì đang lặp lại gần như nguyên văn nội dung của US con duy nhất/đầu tiên bên dưới — nội dung chi tiết (Priority, Estimate, Dependency, BR...) vẫn giữ nguyên ở cấp US, không đổi ID nào |
| v0.6 | 01/07/2026 | Trang | Bỏ hẳn Epic 0.4 (Cấu hình Dashboard) và US 0.4.1 theo yêu cầu — tính năng tùy chỉnh/kéo-thả widget không còn trong phạm vi tài liệu này. Đã đồng bộ xóa mục tương ứng ở 03_Acceptance_Criteria_and_Specs.md v0.3 |

---

## 1. Theme 0: Dashboard — Trang tổng quan

*Theme = nhóm chức năng lớn. Epic = một năng lực con. Story = một lát cắt giao được trong 1 sprint.*

### 1.1. Epic 0.1: Dashboard Admin trường (BGH trường)

Là Admin trường (BGH trường), tôi muốn thấy toàn bộ tình trạng CSVC, danh sách việc cần làm hôm nay và số liệu vĩ mô để ra quyết định ngay khi vào hệ thống — đây là dashboard duy nhất trong hệ thống vì chỉ có 1 vai trò tài khoản.

#### 1.1.1. User stories

**US 0.1.1 — Xem KPI tổng quan CSVC**
Là Admin trường (BGH trường), tôi muốn xem các chỉ số KPI tổng quan khi vào Dashboard, để có thể nắm nhanh tình trạng cơ sở vật chất toàn trường mà không cần vào từng màn hình.

| | |
|---|---|
| **Priority (MoSCoW)** | Must |
| **Estimate** | 8 SP |
| **Dependency** | Phụ thuộc dữ liệu tổng hợp từ US 1.1.1 (danh sách phòng), US 2.1.1 (danh sách tài sản), US 4.1.1 (yêu cầu SC), US 1.2.2 (đặt phòng chờ duyệt), US 3.1.1 (mượn thiết bị) |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: KPI tính theo ngày học (loại trừ T7/CN/lễ); BR2: thẻ KPI nhóm "Công việc" > 0 phải hiển thị màu cảnh báo; BR3: bao gồm cả số liệu vĩ mô phục vụ ra quyết định (trước đây là US 0.2.1 riêng cho BGH) |

**US 0.1.2 — Widget: Việc cần làm hôm nay**
Là Admin trường (BGH trường), tôi muốn thấy danh sách công việc cần xử lý hôm nay ngay trên Dashboard, để có thể không bỏ sót việc quan trọng.

| | |
|---|---|
| **Priority (MoSCoW)** | Must |
| **Estimate** | 5 SP |
| **Dependency** | Phụ thuộc US 1.2.3 (đặt phòng chờ xác nhận), US 4.1.1 (yêu cầu SC chưa phân công/khẩn cấp), US 4.2.1 (bảo trì định kỳ đến hạn), US 3.1.1 (thiết bị quá hạn mượn), US 6.1.1 (đề xuất thanh lý), US 5.1.1 (kế hoạch mua sắm), US 2.2.1 (kết quả kiểm kê chờ xác nhận) |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: tối đa 10 mục hiển thị, có "Xem thêm"; BR2: mục tự biến mất khi xử lý xong (real-time); BR3: gộp luôn các mục "chờ phê duyệt" (đặt phòng đặc biệt, kiểm kê, mua sắm, thanh lý) vào cùng danh sách này vì không còn bước chuyển giao cho vai trò khác; BR4: bao gồm cả các yêu cầu chưa nhập hộ (đặt phòng/mượn thiết bị/báo hỏng tiếp nhận qua kênh ngoài hệ thống nhưng chưa nhập vào hệ thống) nếu được ghi nhận nháp |

**US 0.1.3 — Widget: Lịch sử dụng phòng hôm nay**
Là Admin trường (BGH trường), tôi muốn thấy lịch sử dụng phòng trong ngày ngay trên Dashboard, để có thể biết phòng nào đang bận, phòng nào đang trống mà không cần vào màn hình lịch.

| | |
|---|---|
| **Priority (MoSCoW)** | Should |
| **Estimate** | 5 SP |
| **Dependency** | Phụ thuộc US 1.2.1 (xem lịch sử dụng phòng) |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | Timeline 7:00–18:00, có đường kẻ chỉ giờ hiện tại và link "Xem lịch đầy đủ" |

**US 0.1.4 — Widget: Cảnh báo & Nhắc nhở**
Là Admin trường (BGH trường), tôi muốn nhận cảnh báo sớm về các vấn đề tiềm ẩn, để có thể xử lý trước khi ảnh hưởng đến hoạt động dạy học.

| | |
|---|---|
| **Priority (MoSCoW)** | Should |
| **Estimate** | 8 SP |
| **Dependency** | Phụ thuộc US 3.1.1 (mượn quá hạn), US 4.1.1 (yêu cầu SC khẩn cấp), US 2.2.1 (kiểm kê quá hạn), US 4.2.1 (bảo trì định kỳ quá hạn), US 2.1.2 (khấu hao tài sản) |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: cảnh báo Đỏ không thể dismiss; BR2: badge số lượng cảnh báo trên menu CSVC |

---

## 2. Theme I: Quản lý Phòng / Không gian

### 2.1. Epic 1.1: Danh mục Phòng

Là Admin trường (BGH trường), tôi muốn quản lý thông tin các phòng trong trường để theo dõi và điều phối sử dụng hiệu quả.

#### 2.1.1. User stories

**US 1.1.1 — Xem danh sách phòng**
Là Admin trường (BGH trường), tôi muốn xem danh sách tất cả các phòng, để có thể nắm tổng quan tình trạng phòng trong trường.

| | |
|---|---|
| **Priority (MoSCoW)** | Must |
| **Estimate** | 3 SP |
| **Dependency** | Không (nền tảng của Epic 1.1) |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: màu trạng thái Hoạt động = xanh lá, Bảo trì = cam, Đóng cửa = đỏ |

**US 1.1.2 — Thêm mới phòng**
Là Admin trường (BGH trường), tôi muốn thêm mới phòng vào hệ thống, để có thể cập nhật khi có phòng mới.

| | |
|---|---|
| **Priority (MoSCoW)** | Must |
| **Estimate** | 5 SP |
| **Dependency** | US 1.1.1 |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: mã phòng duy nhất toàn hệ thống; BR2: loại phòng (Lab, Hội trường) ảnh hưởng quy trình xác nhận đặt phòng sau này (Epic 1.2) |

**US 1.1.3 — Cập nhật thông tin phòng**
Là Admin trường (BGH trường), tôi muốn chỉnh sửa thông tin phòng, để có thể dữ liệu luôn phản ánh đúng thực tế.

| | |
|---|---|
| **Priority (MoSCoW)** | Must |
| **Estimate** | 3 SP |
| **Dependency** | US 1.1.1, US 1.1.2 |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: không đổi trạng thái "Đóng cửa" nếu còn lịch đặt chưa hủy; BR2: mọi thay đổi trạng thái phải ghi log |

**US 1.1.4 — Xóa / Vô hiệu hóa phòng**
Là Admin trường (BGH trường), tôi muốn vô hiệu hóa phòng không còn dùng, để có thể danh sách không bị rác dữ liệu.

| | |
|---|---|
| **Priority (MoSCoW)** | Should |
| **Estimate** | 3 SP |
| **Dependency** | US 1.1.1 |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: không xóa vật lý phòng đã có lịch sử — chỉ soft delete (đổi trạng thái "Đóng cửa") |

### 2.2. Epic 1.2: Đặt phòng / Lịch sử dụng

Là Admin trường (BGH trường), tôi muốn quản lý toàn bộ vòng đời đặt phòng — xem lịch, nhập hộ yêu cầu, xác nhận/từ chối và hủy lịch — theo yêu cầu của Giáo viên (nhận qua kênh ngoài hệ thống: gặp trực tiếp, điện thoại...), để tổ chức hoạt động mà không bị trùng lịch.

#### 2.2.1. User stories

**US 1.2.1 — Xem lịch sử dụng phòng**
Là Admin trường (BGH trường), tôi muốn xem lịch sử dụng phòng, để có thể biết phòng nào đang trống và tư vấn/xác nhận nhanh khi Giáo viên yêu cầu đặt phòng.

| | |
|---|---|
| **Priority (MoSCoW)** | Must |
| **Estimate** | 5 SP |
| **Dependency** | US 1.1.1 (danh mục phòng) |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | Dạng calendar tuần/tháng, màu slot theo trạng thái Đã đặt/Trống/Bảo trì |

**US 1.2.2 — Tạo yêu cầu đặt phòng**
Là Admin trường (BGH trường), tôi muốn nhập hộ yêu cầu đặt phòng cho buổi học/họp của Giáo viên (nhận qua kênh ngoài hệ thống), để có thể đảm bảo có chỗ và không trùng lịch.

| | |
|---|---|
| **Priority (MoSCoW)** | Must |
| **Estimate** | 8 SP |
| **Dependency** | US 1.2.1 |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: tối đa 5 lịch "Chờ xác nhận" cùng lúc/giáo viên (ghi nhận theo tên người yêu cầu); BR2: hủy trước giờ sử dụng ≥ 2 tiếng; BR3: Admin trường (BGH trường) là người duy nhất thao tác nên có thể sửa/hủy bất kỳ lịch nào trực tiếp |

**US 1.2.3 — Xác nhận / Từ chối yêu cầu đặt phòng đặc biệt**
Là Admin trường (BGH trường), tôi muốn xác nhận hoặc từ chối yêu cầu đặt phòng đặc biệt (Lab, Hội trường) trước khi báo lại cho Giáo viên, để có thể kiểm soát việc sử dụng phòng quan trọng.

| | |
|---|---|
| **Priority (MoSCoW)** | Must |
| **Estimate** | 5 SP |
| **Dependency** | US 1.2.2 |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: từ chối bắt buộc có lý do, lưu lịch sử; BR2: SLA nhắc xử lý nếu để "Chờ xác nhận" quá 24h (tự nhắc trong nội bộ, không phải chuyển giao cho vai trò khác) |

**US 1.2.4 — Hủy lịch đặt phòng**
Là Admin trường (BGH trường), tôi muốn hủy lịch đặt phòng (theo yêu cầu của Giáo viên hoặc chủ động), để có thể trả lại slot cho người khác sử dụng.

| | |
|---|---|
| **Priority (MoSCoW)** | Should |
| **Estimate** | 3 SP |
| **Dependency** | US 1.2.2 |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: khi hủy theo yêu cầu của Giáo viên phải ghi nhận lý do; hủy chủ động (VD: phòng phát sinh sự cố) không giới hạn thời gian |

---

## 3. Theme II: Quản lý Tài sản / Trang thiết bị

### 3.1. Epic 2.1: Danh mục Tài sản

Là Admin trường (BGH trường), tôi muốn quản lý toàn bộ tài sản, thiết bị của trường để theo dõi vòng đời và giá trị.

#### 3.1.1. User stories

**US 2.1.1 — Xem danh sách tài sản**
Là Admin trường (BGH trường), tôi muốn xem danh sách tài sản, để có thể nắm tổng quan số lượng và tình trạng thiết bị.

| | |
|---|---|
| **Priority (MoSCoW)** | Must |
| **Estimate** | 3 SP |
| **Dependency** | Không (nền tảng của Epic 2.1) |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | Hỗ trợ lọc loại/phòng/trạng thái và xuất Excel theo bộ lọc hiện tại |

**US 2.1.2 — Thêm mới tài sản**
Là Admin trường (BGH trường), tôi muốn nhập tài sản mới vào hệ thống, để có thể theo dõi từ lúc mua về.

| | |
|---|---|
| **Priority (MoSCoW)** | Must |
| **Estimate** | 5 SP |
| **Dependency** | US 2.1.1, US 1.1.1 (chọn vị trí đặt = phòng) |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: mã tài sản duy nhất; BR2: Giá trị còn lại = Nguyên giá khi tạo mới, tự tính khấu hao theo thời gian. Liên quan US 5.2.1 (tự động tạo khi nhập kho) |

**US 2.1.3 — Cập nhật thông tin tài sản**
Là Admin trường (BGH trường), tôi muốn cập nhật thông tin tài sản, để có thể đảm bảo dữ liệu chính xác theo thực tế.

| | |
|---|---|
| **Priority (MoSCoW)** | Must |
| **Estimate** | 5 SP |
| **Dependency** | US 2.1.1, US 2.1.2 |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | Luồng trạng thái: Đang dùng → Hỏng → Đang sửa → Đang dùng / Thanh lý. BR1: mã tài sản không sửa sau khi tạo; BR2: ghi log đầy đủ mọi thay đổi trạng thái |

### 3.2. Epic 2.2: Kiểm kê Tài sản

Đối chiếu định kỳ số liệu sổ sách với thực tế thông qua các đợt kiểm kê (chi tiết ở US 2.2.1 bên dưới).

#### 3.2.1. User stories

**US 2.2.1 — Tạo đợt kiểm kê**
Là Admin trường (BGH trường), tôi muốn tạo đợt kiểm kê, để có thể bắt đầu quy trình đếm và đối chiếu tài sản thực tế.

| | |
|---|---|
| **Priority (MoSCoW)** | Should |
| **Estimate** | 13 SP |
| **Dependency** | US 2.1.1 (danh mục tài sản) |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: tài sản trong phạm vi kiểm kê không được thanh lý trong thời gian kiểm kê; BR2: kết quả do Admin trường (BGH trường) tự xác nhận để có hiệu lực chính thức (không qua bước duyệt cấp trên riêng). Bao gồm cả bước phân công, nhập kết quả, xuất biên bản Excel |

---

## 4. Theme III: Quản lý Mượn / Trả Thiết bị

### 4.1. Epic 3.1: Phiếu Mượn / Trả

Là Admin trường (BGH trường), tôi muốn ghi nhận việc mượn thiết bị theo yêu cầu của Giáo viên/Học sinh (nhận qua kênh ngoài hệ thống) để phục vụ dạy học và đảm bảo trả lại đúng hạn.

#### 4.1.1. User stories

**US 3.1.1 — Tạo phiếu mượn thiết bị**
Là Admin trường (BGH trường), tôi muốn tạo phiếu mượn thiết bị (máy chiếu, dụng cụ thí nghiệm...) theo yêu cầu của Giáo viên/Học sinh, để có thể phục vụ hoạt động giảng dạy.

| | |
|---|---|
| **Priority (MoSCoW)** | Must |
| **Estimate** | 8 SP |
| **Dependency** | US 2.1.1 (danh mục tài sản/thiết bị sẵn có) |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: tối đa 3 phiếu mượn đang mở/người yêu cầu (ghi nhận theo tên Giáo viên/Học sinh); BR2: quá hạn > 3 ngày tự động nâng mức cảnh báo nổi bật trên Dashboard Admin trường (BGH trường); Học sinh mượn thiết bị áp dụng cùng luồng, giới hạn cụ thể do Admin trường tự áp dụng ngoài hệ thống khi tiếp nhận yêu cầu (xem câu hỏi mở #1 đã giải quyết ở Project Brief) |

**US 3.1.2 — Ghi nhận trả thiết bị**
Là Admin trường (BGH trường), tôi muốn ghi nhận khi thiết bị được trả lại, để có thể cập nhật trạng thái và đóng phiếu mượn.

| | |
|---|---|
| **Priority (MoSCoW)** | Must |
| **Estimate** | 5 SP |
| **Dependency** | US 3.1.1; liên kết US 4.1.1 (tự động tạo phiếu SC khi thiết bị hỏng) |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | Trả về bị hỏng → tự tạo phiếu yêu cầu sửa chữa; Báo mất → chuyển trạng thái "Mất", ghi log xử lý bồi thường |

---

## 5. Theme IV: Bảo trì / Sửa chữa

### 5.1. Epic 4.1: Yêu cầu Sửa chữa

Là Admin trường (BGH trường), tôi muốn tiếp nhận báo hỏng thiết bị/phòng (từ Giáo viên/Học sinh qua kênh ngoài hệ thống, hoặc tự phát hiện) và theo dõi việc xử lý đến khi hoàn tất, để đảm bảo dạy học không bị gián đoạn kéo dài.

#### 5.1.1. User stories

**US 4.1.1 — Tạo yêu cầu sửa chữa**
Là Admin trường (BGH trường), tôi muốn tạo yêu cầu sửa chữa khi nhận được báo hỏng thiết bị hoặc phòng (từ Giáo viên/Học sinh qua kênh ngoài hệ thống, hoặc tự phát hiện), để có thể được xử lý kịp thời trước khi ảnh hưởng đến dạy học.

| | |
|---|---|
| **Priority (MoSCoW)** | Must |
| **Estimate** | 13 SP |
| **Dependency** | US 1.1.1 (chọn phòng), US 2.1.1 (chọn thiết bị) |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: mức "Khẩn cấp" phải phân công xử lý trong vòng 2 tiếng; BR2: không xử lý sau 3 ngày → tự động nâng mức cảnh báo khẩn cấp trên Dashboard Admin trường (BGH trường). Bao gồm cả bước phân công KTV, cập nhật tiến độ, ghi chi phí, đóng yêu cầu |

**US 4.1.2 — Theo dõi tiến độ yêu cầu sửa chữa**
Là Admin trường (BGH trường), tôi muốn theo dõi tiến độ xử lý yêu cầu sửa chữa, để có thể thông báo lại (qua kênh ngoài hệ thống) cho Giáo viên/Học sinh khi phòng/thiết bị sẵn sàng trở lại.

| | |
|---|---|
| **Priority (MoSCoW)** | Should |
| **Estimate** | 3 SP |
| **Dependency** | US 4.1.1 |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | Có đánh giá 1–5 sao và ghi chú phản hồi do Admin trường nhập hộ sau khi trao đổi với Giáo viên/Học sinh (tùy chọn) |

### 5.2. Epic 4.2: Bảo trì Định kỳ

Chủ động phòng ngừa hỏng hóc cho thiết bị/phòng thông qua lịch bảo trì định kỳ (chi tiết ở US 4.2.1 bên dưới).

#### 5.2.1. User stories

**US 4.2.1 — Lập lịch bảo trì định kỳ**
Là Admin trường (BGH trường), tôi muốn tạo lịch bảo trì định kỳ cho thiết bị / phòng, để có thể chủ động phòng ngừa hỏng hóc.

| | |
|---|---|
| **Priority (MoSCoW)** | Should |
| **Estimate** | 5 SP |
| **Dependency** | US 1.1.1, US 2.1.1 |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | Tần suất: Tháng/Quý/6 tháng/Năm; nhắc trước 7 ngày; kết quả lưu vào lịch sử bảo trì của tài sản |

---

## 6. Theme V: Mua sắm / Nhập kho

### 6.1. Epic 5.1: Kế hoạch Mua sắm

Đảm bảo ngân sách và đúng nhu cầu thực tế khi mua sắm đầu năm học (chi tiết ở US 5.1.1 bên dưới).

#### 6.1.1. User stories

**US 5.1.1 — Lập kế hoạch mua sắm đầu năm học**
Là Admin trường (BGH trường), tôi muốn tổng hợp nhu cầu mua sắm từ các bộ phận, để có thể lập kế hoạch và tự phê duyệt.

| | |
|---|---|
| **Priority (MoSCoW)** | Should |
| **Estimate** | 13 SP |
| **Dependency** | Không trực tiếp; đầu vào cho US 5.2.1 |
| **Nguồn / Stakeholder** | Admin trường (BGH trường), các bộ phận đề xuất |
| **Ghi chú** | Admin trường (BGH trường) có thể duyệt toàn bộ / một phần / từ chối kèm lý do; xuất PDF kế hoạch đã duyệt |

### 6.2. Epic 5.2: Nhập kho

Cập nhật tài sản vào hệ thống kịp thời và chính xác mỗi khi nhận hàng (chi tiết ở US 5.2.1 bên dưới).

#### 6.2.1. User stories

**US 5.2.1 — Tạo phiếu nhập kho**
Là Admin trường (BGH trường), tôi muốn tạo phiếu nhập kho khi nhận hàng, để có thể cập nhật tài sản vào hệ thống kịp thời.

| | |
|---|---|
| **Priority (MoSCoW)** | Should |
| **Estimate** | 8 SP |
| **Dependency** | US 5.1.1 (kế hoạch mua sắm đã duyệt); liên kết US 2.1.2 (tự động tạo tài sản mới) |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: phiếu nhập kho bắt buộc liên kết kế hoạch đã được Admin trường (BGH trường) duyệt; BR2: chứng từ hóa đơn phải lưu trữ phục vụ kiểm toán |

---

## 7. Theme VI: Thanh lý Tài sản

### 7.1. Epic 6.1: Quy trình Thanh lý

Loại bỏ đúng quy định những tài sản hết khấu hao hoặc hỏng không sửa được (chi tiết ở US 6.1.1 bên dưới).

#### 7.1.1. User stories

**US 6.1.1 — Đề xuất thanh lý tài sản**
Là Admin trường (BGH trường), tôi muốn đề xuất và tự phê duyệt thanh lý tài sản, để có thể loại bỏ khỏi hệ thống những tài sản hết khấu hao hoặc hỏng không sửa được.

| | |
|---|---|
| **Priority (MoSCoW)** | Should |
| **Estimate** | 8 SP |
| **Dependency** | US 2.1.1, US 2.1.3 (trạng thái/giá trị còn lại tài sản) |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | BR1: tài sản đang mượn không thể đề xuất thanh lý; BR2: biên bản thanh lý bắt buộc đính kèm trước khi đóng đề xuất |

---

## 8. Theme VII: Báo cáo & Thống kê

### 8.1. Epic 7.1: Báo cáo CSVC

Là Admin trường (BGH trường), tôi muốn xem các báo cáo để ra quyết định quản lý và chuẩn bị thanh tra.

#### 8.1.1. User stories

**US 7.1.1 — Báo cáo tổng hợp tài sản**
Là Admin trường (BGH trường), tôi muốn xem báo cáo tổng hợp tài sản, để có thể nắm giá trị tài sản toàn trường và phục vụ kiểm toán.

| | |
|---|---|
| **Priority (MoSCoW)** | Should |
| **Estimate** | 5 SP |
| **Dependency** | US 2.1.1, US 2.1.3 |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | Xuất Excel & PDF (có thể đóng dấu); lọc theo Tháng/Quý/Năm học |

**US 7.1.2 — Báo cáo sử dụng phòng**
Là Admin trường (BGH trường), tôi muốn xem tỷ lệ sử dụng phòng, để có thể đánh giá hiệu quả và lên kế hoạch CSVC cho năm học tới.

| | |
|---|---|
| **Priority (MoSCoW)** | Should |
| **Estimate** | 5 SP |
| **Dependency** | US 1.2.1 (lịch sử dụng phòng) |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | Tỷ lệ lấp đầy, Top 5 phòng, so sánh theo loại phòng; lọc tuần/tháng/học kỳ |

**US 7.1.3 — Báo cáo bảo trì / sửa chữa**
Là Admin trường (BGH trường), tôi muốn xem chi phí và tần suất bảo trì, để có thể lên kế hoạch ngân sách bảo trì năm tới.

| | |
|---|---|
| **Priority (MoSCoW)** | Should |
| **Estimate** | 5 SP |
| **Dependency** | US 4.1.1, US 4.2.1 |
| **Nguồn / Stakeholder** | Admin trường (BGH trường) |
| **Ghi chú** | Bao gồm % SLA xử lý đúng hạn; danh sách tài sản hỏng nhiều nhất → gợi ý thay mới; xuất Excel |

---

## Phụ lục A — Checklist tự kiểm INVEST

*BA tự kiểm trước khi đưa story vào review. Mỗi story nên tích đủ 6 ô.*

| Tiêu chí | Câu hỏi tự kiểm | Đạt? |
|---|---|---|
| Independent | Story có làm được độc lập, không bị khóa cứng vào story khác? | ☐ |
| Negotiable | Còn không gian trao đổi về cách làm, chưa chốt cứng giải pháp? | ☐ |
| Valuable | Giá trị cho người dùng/nghiệp vụ có rõ ràng? | ☐ |
| Estimable | Team có đủ thông tin để ước lượng? | ☐ |
| Small | Đủ nhỏ để xong trong 1 sprint? | ☐ |
| Testable | Có thể viết acceptance criteria kiểm chứng được? | ☐ |

> **Lưu ý riêng cho bộ story này:** US 2.2.1, US 4.1.1, US 5.1.1, US 6.1.1 có estimate lớn (8–13 SP) vì gộp nhiều bước quy trình (tạo → phân công → xử lý → phê duyệt) trong 1 story — khi refine nên cân nhắc tách nhỏ thêm theo tiêu chí **Small** trước khi đưa vào sprint.

## Phụ lục B — Definition of Ready

- Story đạt INVEST.
- Đã có AC đầy đủ (tài liệu 03 — Acceptance Criteria, tham chiếu PTKT_Cơ sở vật chất).
- Các block điều kiện cần thiết đã có.
- Dependency rõ; câu hỏi mở đã giải đáp (xem mục 10, *01_Project_Brief.md*). Câu hỏi #1 (Học sinh mượn thiết bị có giới hạn) đã giải quyết ở v0.3: Học sinh không phải actor hệ thống, mọi yêu cầu mượn thiết bị đều do Admin trường nhập hộ theo cùng 1 luồng (US 3.1.1).

---

*Nguồn tham chiếu: Tài liệu Phân tích Thiết kế "PTKT_Cơ sở vật chất" — Dự án Moet_CSVC, phiên bản 1.0, ngày 23/06/2026; và 01_Project_Brief.md.*
