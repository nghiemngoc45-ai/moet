# Acceptance Criteria & Specifications

**Moet_CSVC — Module Cơ sở Vật chất (CSVC)**

| | |
|---|---|
| **Mã dự án** | Moet_CSVC |
| **Phiên bản** | v0.1 |
| **Ngày** | 01/07/2026 |
| **BA phụ trách** | Trangtth |
| **Người review** | *(chưa xác định)* |
| **Trạng thái review** | Chưa review |

Tài liệu tổ chức theo từng user story (tham chiếu *02_User_Stories.md* v0.3). Mỗi story luôn có block (b) Acceptance Criteria. Các block còn lại (a, c, d, e, f, g) chỉ thêm khi bị kích hoạt.



## Lịch sử thay đổi

| Version | Ngày | Người sửa | Nội dung thay đổi |
|---|---|---|---|
| v0.1 | 01/07/2026 | Trangtth | Khởi tạo AC & Specs cho toàn bộ 27 user story đang hoạt động trong 02_User_Stories.md v0.3 (mô hình 1 vai trò Admin trường/BGH trường, đặt phòng/mượn trả/báo hỏng theo cơ chế nhập hộ) |
| v0.2 | 01/07/2026 | Trangtth | Đồng bộ theo 02_User_Stories.md v0.4: xóa AC stub của Epic 0.2/US 0.2.1 và Epic 0.3/US 0.3.1 (đã xóa hẳn khỏi User Stories, không còn tồn tại để viết AC); gộp AC của US 0.1.5 (kéo-thả widget) vào US 0.4.1; đổi số thứ tự Epic 0.4 thành mục 1.2 |
| v0.3 | 01/07/2026 | Trangtth | Đồng bộ theo 02_User_Stories.md v0.6: xóa mục 1.2 Epic 0.4/US 0.4.1 (Tùy chỉnh hiển thị & sắp xếp widget) — tính năng không còn trong phạm vi tài liệu |

## Hướng dẫn block theo story

| Block | Bắt buộc? | Thêm khi… |
|---|---|---|
| a. BPMN / Process Flow | Khi cần | Luồng nhiều bước / nhiều bước chuyển giao / nhánh rẽ |
| b. Acceptance Criteria | Luôn | — |
| c. Mockup / Field Spec | Khi cần | Có UI mới hoặc form nhập liệu |
| d. Business Rules | Khi cần | Có logic / tính toán / điều kiện phức tạp |
| e. State Transitions | Khi cần | Thực thể có vòng đời nhiều trạng thái |
| f. Interface / API | Khi cần | Có tích hợp hệ thống ngoài — *(không xuất hiện trong tài liệu này)* |
| g. NFR (feature) | Khi cần | Ràng buộc phi chức năng khác với NFR nền ở Project Brief |

---

## 1. Theme 0: Dashboard — Trang tổng quan

### 1.1. Epic 0.1: Dashboard Admin trường (BGH trường)

#### 1.1.1. US 0.1.1 — Xem KPI tổng quan CSVC

*Là Admin trường (BGH trường), tôi muốn xem các chỉ số KPI tổng quan khi vào Dashboard, để có thể nắm nhanh tình trạng cơ sở vật chất toàn trường mà không cần vào từng màn hình.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Đã đăng nhập, có dữ liệu phòng/tài sản/công việc | Mở trang Dashboard | Hiển thị đủ thẻ KPI: Phòng theo trạng thái, Tài sản theo trạng thái, Công việc cần làm, Lịch đặt phòng hôm nay — tính tại thời điểm mở trang, không dùng cache cũ |
| AC2 | Hôm nay là T7/CN hoặc ngày nghỉ lễ trong danh mục | Hệ thống tính các chỉ số theo "ngày học" | Ngày hiện tại bị loại trừ khỏi phép tính liên quan ngày học |
| AC3 | Thẻ KPI nhóm "Công việc" có giá trị > 0 | Dashboard render | Thẻ hiển thị màu cảnh báo thay vì màu mặc định |
| AC4 | Trường mới khởi tạo, chưa có dữ liệu ở một module | Mở Dashboard | Thẻ KPI tương ứng hiển thị "0", không lỗi trắng trang |
| AC5 | Đang xem Dashboard | Bấm "Làm mới" | Toàn bộ KPI được truy vấn lại real-time (không phục vụ từ cache) |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Thẻ KPI "Phòng" | display card | — | Không | — | Số phòng theo trạng thái; click sang danh sách phòng đã lọc |
| 2 | Thẻ KPI "Tài sản" | display card | — | Không | — | Số tài sản theo trạng thái; click sang danh sách tài sản |
| 3 | Thẻ KPI "Công việc cần làm" | display card + badge màu | — | Không | — | > 0 → màu cảnh báo (xem BR2) |
| 4 | Thẻ KPI "Lịch đặt phòng hôm nay" | display card | — | Không | — | Số lịch đã xác nhận trong ngày |
| 5 | Nút "Làm mới" | button | — | — | — | Reload toàn bộ KPI, bỏ qua cache |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Ngày hiện tại ∈ {T7, CN, ngày lễ trong danh mục} | Không tính vào "ngày học" khi tính KPI/SLA theo ngày học | Cần danh mục lịch nghỉ lễ (xem Giả định ở Project Brief) |
| BR2 | Giá trị thẻ KPI "Công việc" > 0 | Hiển thị màu cảnh báo | Ngưỡng phân mức cam/đỏ cần xác nhận thêm với Admin trường thực tế |

---

#### 1.1.2. US 0.1.2 — Widget: Việc cần làm hôm nay

*Là Admin trường (BGH trường), tôi muốn thấy danh sách công việc cần xử lý hôm nay ngay trên Dashboard, để có thể không bỏ sót việc quan trọng.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Có ≤ 10 việc cần làm (đặt phòng chờ xác nhận, SC khẩn cấp, bảo trì đến hạn, mượn quá hạn, thanh lý/mua sắm/kiểm kê chờ xử lý) | Mở widget | Hiển thị đủ danh sách, sắp xếp theo mức ưu tiên/hạn xử lý |
| AC2 | Có > 10 việc cần làm | Mở widget | Hiển thị tối đa 10 mục + link "Xem thêm" dẫn tới danh sách đầy đủ |
| AC3 | Một việc trong danh sách vừa được xử lý xong (VD: xác nhận đặt phòng) | Không cần reload trang | Mục đó tự biến mất khỏi widget (real-time) |
| AC4 | Không có việc cần làm nào | Mở widget | Hiển thị trạng thái rỗng ("Không có việc cần xử lý hôm nay"), không lỗi |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Danh sách việc cần làm | list | tối đa 10 dòng | Không | — | Mỗi dòng: loại việc, mô tả ngắn, hạn xử lý, link tới màn hình xử lý |
| 2 | Link "Xem thêm" | link | hiện khi > 10 mục | — | — | Dẫn tới danh sách đầy đủ, có phân trang |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Số việc cần làm > 10 | Chỉ hiển thị 10 mục ưu tiên cao nhất + "Xem thêm" | Giới hạn hiệu năng, xem thêm 01_Project_Brief mục 6 (rủi ro #3) |
| BR2 | Một việc được xử lý xong | Loại khỏi danh sách ngay (real-time), không cần refresh thủ công | |

---

#### 1.1.3. US 0.1.3 — Widget: Lịch sử dụng phòng hôm nay

*Là Admin trường (BGH trường), tôi muốn thấy lịch sử dụng phòng trong ngày ngay trên Dashboard, để có thể biết phòng nào đang bận, phòng nào đang trống mà không cần vào màn hình lịch.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Có lịch đặt phòng trong ngày | Mở widget | Hiển thị timeline 7:00–18:00 với các slot đã đặt, có đường kẻ chỉ giờ hiện tại |
| AC2 | Không có lịch đặt phòng nào hôm nay | Mở widget | Timeline hiển thị toàn bộ slot ở trạng thái Trống |
| AC3 | Đang xem timeline | Bấm "Xem lịch đầy đủ" | Chuyển sang màn hình lịch sử dụng phòng (US 1.2.1) |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Timeline 7:00–18:00 | timeline | — | Không | — | Slot màu theo trạng thái Đã đặt/Trống/Bảo trì |
| 2 | Đường kẻ giờ hiện tại | indicator | — | — | — | Cập nhật theo thời gian thực |
| 3 | Link "Xem lịch đầy đủ" | link | — | — | — | Sang US 1.2.1 |

---

#### 1.1.4. US 0.1.4 — Widget: Cảnh báo & Nhắc nhở

*Là Admin trường (BGH trường), tôi muốn nhận cảnh báo sớm về các vấn đề tiềm ẩn, để có thể xử lý trước khi ảnh hưởng đến hoạt động dạy học.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Có thiết bị mượn quá hạn, SC khẩn cấp, kiểm kê/bảo trì quá hạn, hoặc tài sản gần hết khấu hao | Mở widget | Hiển thị đủ cảnh báo, phân loại theo mức độ (Đỏ/Cam/Vàng) |
| AC2 | Có cảnh báo mức Đỏ | Bấm nút đóng/dismiss trên cảnh báo đó | Hệ thống từ chối, cảnh báo Đỏ chỉ biến mất khi vấn đề được xử lý thực sự |
| AC3 | Có cảnh báo đang hiển thị | Mở menu CSVC ở bất kỳ màn hình nào | Badge số lượng cảnh báo hiển thị trên menu |
| AC4 | Không có cảnh báo nào | Mở widget | Hiển thị trạng thái rỗng, badge trên menu không hiển thị |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Cảnh báo ở mức Đỏ | Không cho phép dismiss thủ công | Ràng buộc nền, xem 01_Project_Brief mục 5.2 |
| BR2 | Có ≥ 1 cảnh báo đang mở | Hiển thị badge số lượng trên menu CSVC | Badge hiển thị ngay cả khi chưa vào Dashboard |

---

## 2. Theme I: Quản lý Phòng / Không gian

### 2.1. Epic 1.1: Danh mục Phòng

#### 2.1.1. US 1.1.1 — Xem danh sách phòng

*Là Admin trường (BGH trường), tôi muốn xem danh sách tất cả các phòng, để có thể nắm tổng quan tình trạng phòng trong trường.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Có danh sách phòng trong hệ thống | Mở màn hình danh sách phòng | Hiển thị đủ phòng, mỗi dòng có mã, tên, loại, sức chứa, trạng thái (màu tương ứng) |
| AC2 | Muốn tìm phòng theo tên/mã | Nhập từ khóa vào ô tìm kiếm | Danh sách lọc theo từ khóa (không phân biệt hoa/thường) |
| AC3 | Muốn xem phòng đang Bảo trì | Lọc theo trạng thái = Bảo trì | Chỉ hiển thị phòng có trạng thái Bảo trì |
| AC4 | Không có phòng nào khớp bộ lọc | Áp dụng bộ lọc | Hiển thị trạng thái rỗng, không lỗi |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Ô tìm kiếm | text input | — | Có | Không | Tìm theo mã/tên phòng |
| 2 | Bộ lọc loại phòng | dropdown | — | Có | Không | Thường / Lab / Hội trường |
| 3 | Bộ lọc trạng thái | dropdown | — | Có | Không | Hoạt động / Bảo trì / Đóng cửa |
| 4 | Bảng danh sách phòng | table | — | Không | — | Mã, tên, loại, sức chứa, trạng thái (màu), nút Sửa/Vô hiệu hóa |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Trạng thái phòng = Hoạt động / Bảo trì / Đóng cửa | Hiển thị màu tương ứng xanh lá / cam / đỏ | |

---

#### 2.1.2. US 1.1.2 — Thêm mới phòng

*Là Admin trường (BGH trường), tôi muốn thêm mới phòng vào hệ thống, để có thể cập nhật khi có phòng mới.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Nhập đầy đủ thông tin hợp lệ (mã, tên, loại, sức chứa) | Bấm Lưu | Phòng mới được tạo với trạng thái mặc định "Hoạt động", xuất hiện trong danh sách |
| AC2 | Nhập mã phòng đã tồn tại | Bấm Lưu | Hệ thống báo lỗi "Mã phòng đã tồn tại", không tạo bản ghi mới |
| AC3 | Bỏ trống trường bắt buộc (mã/tên/loại) | Bấm Lưu | Hệ thống báo lỗi validation tại từng trường, không cho submit |
| AC4 | Chọn loại phòng = Lab hoặc Hội trường | Lưu phòng | Phòng được đánh dấu "phòng đặc biệt", áp dụng luồng xác nhận riêng khi đặt lịch (Epic 1.2) |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Mã phòng | text | unique, không trống | Có | Có | Không sửa được sau khi tạo |
| 2 | Tên phòng | text | không trống, ≤ 100 ký tự | Có | Có | |
| 3 | Loại phòng | dropdown | — | Có | Có | Thường / Lab / Hội trường |
| 4 | Sức chứa | number | > 0 | Có | Có | Số người tối đa |
| 5 | Tòa nhà | dropdown | từ danh mục dùng chung | Có | Không | Xem câu hỏi mở #3 ở Project Brief |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Mã phòng đã tồn tại trong hệ thống | Từ chối tạo mới, báo lỗi | Mã phòng duy nhất toàn hệ thống |
| BR2 | Loại phòng = Lab hoặc Hội trường | Đánh dấu là "phòng đặc biệt" | Ảnh hưởng US 1.2.3 |

**e. State Transitions**

| Từ trạng thái | Sự kiện / Hành động | Đến trạng thái | Guard (điều kiện) |
|---|---|---|---|
| *(mới tạo)* | Lưu phòng mới | Hoạt động | Mã phòng hợp lệ, không trùng |

---

#### 2.1.3. US 1.1.3 — Cập nhật thông tin phòng

*Là Admin trường (BGH trường), tôi muốn chỉnh sửa thông tin phòng, để có thể dữ liệu luôn phản ánh đúng thực tế.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Phòng đang ở trạng thái Hoạt động | Sửa tên/sức chứa và Lưu | Thông tin được cập nhật, log ghi lại người sửa + thời điểm |
| AC2 | Phòng còn lịch đặt chưa hủy | Thử đổi trạng thái sang "Đóng cửa" | Hệ thống từ chối, báo còn lịch đặt chưa xử lý |
| AC3 | Phòng đổi từ Hoạt động sang Bảo trì | Lưu | Trạng thái đổi thành Bảo trì, ghi log |
| AC4 | Thử sửa mã phòng | Nhập mã mới | Trường mã phòng bị khóa (read-only), không cho sửa |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Mã phòng | text | — | Không | — | Read-only |
| 2 | Tên phòng, sức chứa, loại phòng | text/number/dropdown | như US 1.1.2 | Có | Có | |
| 3 | Trạng thái | dropdown | xem BR1 | Có | Có | Hoạt động / Bảo trì / Đóng cửa |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Phòng còn lịch đặt chưa hủy | Không cho đổi trạng thái sang "Đóng cửa" | |
| BR2 | Bất kỳ thay đổi trạng thái nào | Ghi log đầy đủ (ai, khi nào, từ trạng thái nào sang trạng thái nào) | Ràng buộc nền, Project Brief mục 5.2 |

**e. State Transitions**

| Từ trạng thái | Sự kiện / Hành động | Đến trạng thái | Guard (điều kiện) |
|---|---|---|---|
| Hoạt động | Đưa vào bảo trì | Bảo trì | — |
| Bảo trì | Hoàn tất bảo trì | Hoạt động | — |
| Hoạt động / Bảo trì | Đóng phòng | Đóng cửa | Không còn lịch đặt chưa hủy |
| Đóng cửa | Mở lại phòng | Hoạt động | — |

---

#### 2.1.4. US 1.1.4 — Xóa / Vô hiệu hóa phòng

*Là Admin trường (BGH trường), tôi muốn vô hiệu hóa phòng không còn dùng, để có thể danh sách không bị rác dữ liệu.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Phòng chưa từng có lịch sử sử dụng | Bấm "Vô hiệu hóa" | Phòng chuyển trạng thái "Đóng cửa" (soft delete), không xóa vật lý |
| AC2 | Phòng đã có lịch sử sử dụng | Bấm "Vô hiệu hóa" | Hệ thống chuyển trạng thái "Đóng cửa", vẫn giữ toàn bộ lịch sử để tra cứu |
| AC3 | Phòng đã "Đóng cửa" | Xem danh sách phòng | Phòng vẫn hiển thị (có thể lọc ẩn) nhưng không thể đặt lịch mới |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Phòng đã có lịch sử sử dụng | Không xóa vật lý — chỉ soft delete (đổi trạng thái "Đóng cửa") | Ràng buộc nền |

**e. State Transitions**

| Từ trạng thái | Sự kiện / Hành động | Đến trạng thái | Guard (điều kiện) |
|---|---|---|---|
| Hoạt động / Bảo trì | Vô hiệu hóa | Đóng cửa | Không còn lịch đặt chưa hủy (xem US 1.1.3 BR1) |

---

### 2.2. Epic 1.2: Đặt phòng / Lịch sử dụng

#### 2.2.1. US 1.2.1 — Xem lịch sử dụng phòng

*Là Admin trường (BGH trường), tôi muốn xem lịch sử dụng phòng, để có thể biết phòng nào đang trống và tư vấn/xác nhận nhanh khi Giáo viên yêu cầu đặt phòng.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Có lịch đặt trong tuần/tháng | Mở màn hình lịch, chọn chế độ Tuần/Tháng | Hiển thị calendar với slot màu theo trạng thái Đã đặt/Trống/Bảo trì |
| AC2 | Muốn xem lịch của 1 phòng cụ thể | Lọc theo phòng | Chỉ hiển thị slot của phòng đó |
| AC3 | Phòng đang Bảo trì trong khoảng thời gian nào đó | Xem lịch | Slot tương ứng hiển thị trạng thái Bảo trì, không cho đặt |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Chuyển chế độ Tuần/Tháng | toggle | — | Có | — | |
| 2 | Bộ lọc phòng | dropdown | — | Có | Không | |
| 3 | Calendar | calendar view | — | Không | — | Màu slot: Đã đặt (xanh dương), Trống (trắng), Bảo trì (cam) |

---

#### 2.2.2. US 1.2.2 — Tạo yêu cầu đặt phòng

*Là Admin trường (BGH trường), tôi muốn nhập hộ yêu cầu đặt phòng cho buổi học/họp của Giáo viên (nhận qua kênh ngoài hệ thống), để có thể đảm bảo có chỗ và không trùng lịch.*

**a. BPMN / Process Flow**

*Mô tả bằng bảng bước (chưa có file sơ đồ đính kèm):*

| ID# | Bước | Mô tả | Người thực hiện | Ghi chú |
|---|---|---|---|---|
| 1 | Tiếp nhận yêu cầu | Giáo viên báo nhu cầu đặt phòng qua điện thoại/gặp trực tiếp | *(ngoài hệ thống)* | Không ghi log hệ thống ở bước này |
| 2 | Kiểm tra lịch trống | Tra cứu US 1.2.1 để xem phòng còn trống ở khung giờ yêu cầu | Admin trường (BGH trường) | |
| 3 | Nhập yêu cầu đặt phòng | Nhập tên người yêu cầu, phòng, khung giờ | Admin trường (BGH trường) | |
| 4a | Xác nhận tự động (phòng thường) | Hệ thống tự chuyển trạng thái "Đã xác nhận" | Hệ thống | Không cần thêm thao tác |
| 4b | Chờ xác nhận (phòng đặc biệt) | Chuyển sang US 1.2.3 để Admin trường tự xác nhận/từ chối | Admin trường (BGH trường) | Lab/Hội trường |
| 5 | Báo lại kết quả | Thông báo kết quả cho Giáo viên | Admin trường (BGH trường) | Ngoài hệ thống |

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Phòng thường, còn trống ở khung giờ yêu cầu | Nhập và lưu yêu cầu đặt phòng | Lịch được tạo với trạng thái "Đã xác nhận" ngay lập tức |
| AC2 | Phòng đặc biệt (Lab/Hội trường) | Nhập và lưu yêu cầu đặt phòng | Lịch được tạo với trạng thái "Chờ xác nhận", chuyển sang US 1.2.3 |
| AC3 | Khung giờ yêu cầu trùng với lịch đã đặt của phòng đó | Lưu yêu cầu | Hệ thống báo lỗi trùng lịch, không cho tạo |
| AC4 | Giáo viên (theo tên) đã có 5 lịch "Chờ xác nhận" | Nhập thêm 1 yêu cầu mới cho cùng giáo viên đó | Hệ thống cảnh báo vượt giới hạn 5 yêu cầu đang chờ/giáo viên |
| AC5 | Yêu cầu đặt phòng đã tạo, chưa tới giờ sử dụng | Muốn hủy trước giờ sử dụng < 2 tiếng | Hệ thống cảnh báo không đủ điều kiện hủy theo BR2 (xem US 1.2.4) |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Người yêu cầu (Giáo viên) | text | không trống | Có | Có | Ghi tên để tra cứu và giới hạn BR1 |
| 2 | Phòng | dropdown/search | chỉ phòng Hoạt động | Có | Có | |
| 3 | Ngày, khung giờ | date/time picker | không trùng lịch | Có | Có | |
| 4 | Mục đích sử dụng | text | ≤ 200 ký tự | Có | Không | |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Một giáo viên đã có 5 lịch "Chờ xác nhận" | Cảnh báo trước khi tạo thêm | Tối đa 5 yêu cầu chờ/giáo viên |
| BR2 | Hủy lịch trước giờ sử dụng < 2 tiếng | Không cho hủy qua luồng thông thường (xem US 1.2.4) | |
| BR3 | Admin trường sửa/hủy lịch trực tiếp | Luôn được phép, không giới hạn thời gian | Là người duy nhất thao tác trên hệ thống |

**e. State Transitions**

| Từ trạng thái | Sự kiện / Hành động | Đến trạng thái | Guard (điều kiện) |
|---|---|---|---|
| *(mới tạo)* | Tạo yêu cầu — phòng thường | Đã xác nhận | Không trùng lịch |
| *(mới tạo)* | Tạo yêu cầu — phòng đặc biệt | Chờ xác nhận | Không trùng lịch |
| Chờ xác nhận | Xác nhận (US 1.2.3) | Đã xác nhận | |
| Chờ xác nhận | Từ chối (US 1.2.3) | Từ chối | Bắt buộc nhập lý do |
| Đã xác nhận | Hủy lịch (US 1.2.4) | Đã hủy | |

---

#### 2.2.3. US 1.2.3 — Xác nhận / Từ chối yêu cầu đặt phòng đặc biệt

*Là Admin trường (BGH trường), tôi muốn xác nhận hoặc từ chối yêu cầu đặt phòng đặc biệt (Lab, Hội trường) trước khi báo lại cho Giáo viên, để có thể kiểm soát việc sử dụng phòng quan trọng.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Có yêu cầu đặt phòng đặc biệt ở trạng thái "Chờ xác nhận" | Bấm "Xác nhận" | Lịch chuyển sang "Đã xác nhận", xuất hiện trong lịch sử dụng phòng |
| AC2 | Có yêu cầu đang "Chờ xác nhận" | Bấm "Từ chối" mà không nhập lý do | Hệ thống báo lỗi, bắt buộc nhập lý do trước khi lưu |
| AC3 | Từ chối kèm lý do hợp lệ | Bấm Lưu | Lịch chuyển sang "Từ chối", lý do được lưu vào lịch sử |
| AC4 | Yêu cầu để ở trạng thái "Chờ xác nhận" quá 24h | Không có hành động nào từ Admin trường | Hệ thống hiển thị cảnh báo nhắc xử lý trên widget Việc cần làm (US 0.1.2) |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Từ chối yêu cầu | Bắt buộc nhập lý do, lưu vào lịch sử | |
| BR2 | Yêu cầu "Chờ xác nhận" quá 24h chưa xử lý | Cảnh báo nội bộ trên Dashboard | Không phải chuyển giao cho vai trò khác — chỉ là nhắc hạn |

**e. State Transitions**

*(xem bảng đầy đủ tại US 1.2.2)*

---

#### 2.2.4. US 1.2.4 — Hủy lịch đặt phòng

*Là Admin trường (BGH trường), tôi muốn hủy lịch đặt phòng (theo yêu cầu của Giáo viên hoặc chủ động), để có thể trả lại slot cho người khác sử dụng.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Lịch đã xác nhận, còn ≥ 2 tiếng tới giờ sử dụng, Giáo viên yêu cầu hủy | Nhập lý do và bấm Hủy | Lịch chuyển "Đã hủy", slot được trả về Trống |
| AC2 | Lịch đã xác nhận, còn < 2 tiếng tới giờ sử dụng | Bấm Hủy theo yêu cầu Giáo viên | Hệ thống cảnh báo không đủ điều kiện hủy thông thường; Admin trường vẫn có thể hủy chủ động (AC3) |
| AC3 | Phòng phát sinh sự cố cần hủy gấp (chủ động, không phải theo yêu cầu Giáo viên) | Bấm Hủy chủ động | Hệ thống cho hủy không giới hạn thời gian, ghi rõ lý do "chủ động" trong log |
| AC4 | Không nhập lý do hủy | Bấm Hủy | Hệ thống từ chối, bắt buộc nhập lý do |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Hủy theo yêu cầu Giáo viên | Bắt buộc ghi nhận lý do | |
| BR2 | Hủy chủ động của Admin trường (VD sự cố phòng) | Không giới hạn thời gian trước giờ sử dụng | |

**e. State Transitions**

| Từ trạng thái | Sự kiện / Hành động | Đến trạng thái | Guard (điều kiện) |
|---|---|---|---|
| Đã xác nhận | Hủy theo yêu cầu Giáo viên | Đã hủy | Còn ≥ 2 tiếng tới giờ sử dụng + có lý do |
| Đã xác nhận | Hủy chủ động | Đã hủy | Có lý do, không giới hạn thời gian |

---

## 3. Theme II: Quản lý Tài sản / Trang thiết bị

### 3.1. Epic 2.1: Danh mục Tài sản

#### 3.1.1. US 2.1.1 — Xem danh sách tài sản

*Là Admin trường (BGH trường), tôi muốn xem danh sách tài sản, để có thể nắm tổng quan số lượng và tình trạng thiết bị.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Có tài sản trong hệ thống | Mở danh sách tài sản | Hiển thị đủ tài sản: mã, tên, loại, phòng đặt, trạng thái, giá trị còn lại |
| AC2 | Muốn lọc theo loại/phòng/trạng thái | Áp dụng bộ lọc | Danh sách cập nhật theo bộ lọc |
| AC3 | Đã áp dụng bộ lọc | Bấm "Xuất Excel" | File Excel xuất ra đúng theo bộ lọc hiện tại, không phải toàn bộ dữ liệu |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Bộ lọc loại/phòng/trạng thái | dropdown | — | Có | Không | |
| 2 | Bảng danh sách tài sản | table | — | Không | — | Mã, tên, loại, phòng, trạng thái, giá trị còn lại |
| 3 | Nút "Xuất Excel" | button | — | — | — | Xuất theo bộ lọc hiện tại |

---

#### 3.1.2. US 2.1.2 — Thêm mới tài sản

*Là Admin trường (BGH trường), tôi muốn nhập tài sản mới vào hệ thống, để có thể theo dõi từ lúc mua về.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Nhập đầy đủ thông tin hợp lệ (mã, tên, nguyên giá, phòng đặt, ngày khấu hao) | Bấm Lưu | Tài sản mới tạo với trạng thái "Đang dùng", Giá trị còn lại = Nguyên giá |
| AC2 | Nhập mã tài sản đã tồn tại | Bấm Lưu | Hệ thống báo lỗi, không tạo bản ghi |
| AC3 | Tài sản đã tồn tại một thời gian | Xem chi tiết tài sản | Giá trị còn lại tự tính theo khấu hao đã cấu hình (giảm dần theo thời gian) |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Mã tài sản | text | unique | Có | Có | Không sửa được sau khi tạo (xem US 2.1.3) |
| 2 | Tên, loại tài sản | text/dropdown | không trống | Có | Có | |
| 3 | Nguyên giá | number | > 0 | Có | Có | |
| 4 | Phòng đặt | dropdown | từ US 1.1.1 | Có | Có | |
| 5 | Ngày bắt đầu khấu hao | date | — | Có | Có | Dùng để tính Giá trị còn lại |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Mã tài sản đã tồn tại | Từ chối tạo mới | Mã tài sản duy nhất toàn hệ thống |
| BR2 | Tài sản mới tạo | Giá trị còn lại = Nguyên giá, sau đó tự tính khấu hao theo thời gian | Công thức khấu hao cụ thể — xem câu hỏi mở #2 ở Project Brief |

**e. State Transitions**

| Từ trạng thái | Sự kiện / Hành động | Đến trạng thái | Guard (điều kiện) |
|---|---|---|---|
| *(mới tạo, hoặc tự động từ US 5.2.1)* | Lưu tài sản mới | Đang dùng | Mã tài sản hợp lệ, không trùng |

---

#### 3.1.3. US 2.1.3 — Cập nhật thông tin tài sản

*Là Admin trường (BGH trường), tôi muốn cập nhật thông tin tài sản, để có thể đảm bảo dữ liệu chính xác theo thực tế.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Tài sản "Đang dùng" bị phát hiện hỏng | Đổi trạng thái sang "Hỏng" | Trạng thái cập nhật, ghi log |
| AC2 | Tài sản "Hỏng" đang được xử lý (từ US 4.1.1) | Đổi trạng thái sang "Đang sửa" | Trạng thái cập nhật |
| AC3 | Tài sản "Đang sửa" hoàn tất sửa chữa | Đổi trạng thái sang "Đang dùng" | Trạng thái cập nhật |
| AC4 | Thử sửa mã tài sản đã tạo | Nhập mã mới | Trường mã bị khóa, không cho sửa |
| AC5 | Bất kỳ thay đổi trạng thái nào | Lưu | Ghi log đầy đủ (ai, khi nào, chuyển từ đâu sang đâu) |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Mã tài sản | text | — | Không | — | Read-only |
| 2 | Tên, loại, phòng đặt | text/dropdown | như US 2.1.2 | Có | Có | |
| 3 | Trạng thái | dropdown | theo BR/state | Có | Có | |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Mã tài sản đã tạo | Không cho sửa | |
| BR2 | Mọi thay đổi trạng thái | Ghi log đầy đủ | Ràng buộc nền |

**e. State Transitions**

| Từ trạng thái | Sự kiện / Hành động | Đến trạng thái | Guard (điều kiện) |
|---|---|---|---|
| Đang dùng | Phát hiện hỏng (thủ công, hoặc tự động từ US 3.1.2 khi trả về hỏng) | Hỏng | |
| Hỏng | Bắt đầu sửa (US 4.1.1 phân công) | Đang sửa | |
| Đang sửa | Sửa xong | Đang dùng | |
| Đang dùng / Hỏng | Duyệt thanh lý (US 6.1.1) | Đã thanh lý | Không đang trong phiếu mượn nào (US 3.1.1 BR) |

---

### 3.2. Epic 2.2: Kiểm kê Tài sản

#### 3.2.1. US 2.2.1 — Tạo đợt kiểm kê

*Là Admin trường (BGH trường), tôi muốn tạo đợt kiểm kê, để có thể bắt đầu quy trình đếm và đối chiếu tài sản thực tế.*

**a. BPMN / Process Flow**

| ID# | Bước | Mô tả | Người thực hiện | Ghi chú |
|---|---|---|---|---|
| 1 | Tạo đợt kiểm kê | Chọn phạm vi (toàn trường/theo phòng), thời gian thực hiện | Admin trường (BGH trường) | |
| 2 | Phân công | Ghi nhận người phụ trách kiểm đếm thực tế cho từng phòng/khu vực | Admin trường (BGH trường) | Nội bộ, không cần tài khoản riêng |
| 3 | Nhập kết quả | Nhập số lượng/tình trạng thực tế đếm được | Admin trường (BGH trường) | |
| 4 | Báo cáo chênh lệch | Hệ thống tự so sánh sổ sách vs thực tế | Hệ thống | |
| 5 | Xác nhận hoàn tất | Admin trường xác nhận để đợt kiểm kê có hiệu lực chính thức | Admin trường (BGH trường) | Không qua bước duyệt cấp trên riêng |
| 6 | Xuất biên bản | Xuất Excel biên bản kiểm kê | Admin trường (BGH trường) | |

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Chọn phạm vi và thời gian hợp lệ | Tạo đợt kiểm kê | Đợt kiểm kê mới ở trạng thái "Đang thực hiện", tài sản trong phạm vi bị khóa không cho thanh lý |
| AC2 | Đợt kiểm kê đang "Đang thực hiện" | Thử đề xuất thanh lý một tài sản thuộc phạm vi | Hệ thống từ chối, báo tài sản đang trong đợt kiểm kê |
| AC3 | Đã nhập đủ kết quả kiểm đếm | Bấm "Tạo báo cáo chênh lệch" | Hệ thống tự so sánh số liệu sổ sách và thực tế, liệt kê chênh lệch (nếu có) |
| AC4 | Có báo cáo chênh lệch | Admin trường bấm "Xác nhận hoàn tất" | Đợt kiểm kê chuyển "Đã xác nhận", có hiệu lực chính thức, có thể xuất biên bản Excel |
| AC5 | Đợt kiểm kê "Đã xác nhận" | Thử sửa lại kết quả đã nhập | Hệ thống từ chối, chỉ cho xem lại (đã đóng) |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Phạm vi kiểm kê | dropdown/multiselect | — | Có | Có | Toàn trường / theo phòng |
| 2 | Thời gian thực hiện | date range | ngày kết thúc ≥ bắt đầu | Có | Có | |
| 3 | Bảng nhập kết quả | table (inline edit) | số lượng ≥ 0 | Có | Có | Theo từng tài sản trong phạm vi |
| 4 | Bảng báo cáo chênh lệch | table | — | Không | — | Sổ sách vs thực tế, đánh dấu dòng lệch |
| 5 | Nút "Xác nhận hoàn tất" | button | chỉ hiện khi đã nhập đủ kết quả | — | — | |
| 6 | Nút "Xuất biên bản Excel" | button | chỉ hiện sau khi Đã xác nhận | — | — | |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Tài sản thuộc phạm vi kiểm kê đang "Đang thực hiện" | Không cho đề xuất thanh lý tài sản đó | |
| BR2 | Đợt kiểm kê được Admin trường xác nhận hoàn tất | Có hiệu lực chính thức | Không qua bước duyệt cấp trên riêng |

**e. State Transitions**

| Từ trạng thái | Sự kiện / Hành động | Đến trạng thái | Guard (điều kiện) |
|---|---|---|---|
| *(mới tạo)* | Tạo đợt kiểm kê | Đang thực hiện | Phạm vi + thời gian hợp lệ |
| Đang thực hiện | Nhập đủ kết quả + tạo báo cáo chênh lệch | Chờ xác nhận | Đã nhập kết quả cho toàn bộ phạm vi |
| Chờ xác nhận | Admin trường xác nhận hoàn tất | Đã xác nhận | |

---

## 4. Theme III: Quản lý Mượn / Trả Thiết bị

### 4.1. Epic 3.1: Phiếu Mượn / Trả

#### 4.1.1. US 3.1.1 — Tạo phiếu mượn thiết bị

*Là Admin trường (BGH trường), tôi muốn tạo phiếu mượn thiết bị (máy chiếu, dụng cụ thí nghiệm...) theo yêu cầu của Giáo viên/Học sinh, để có thể phục vụ hoạt động giảng dạy.*

**a. BPMN / Process Flow**

| ID# | Bước | Mô tả | Người thực hiện | Ghi chú |
|---|---|---|---|---|
| 1 | Tiếp nhận yêu cầu mượn | Giáo viên/Học sinh báo nhu cầu mượn thiết bị | *(ngoài hệ thống)* | |
| 2 | Kiểm tra thiết bị sẵn có | Tra cứu US 2.1.1 xem thiết bị còn sẵn | Admin trường (BGH trường) | |
| 3 | Tạo phiếu mượn | Nhập người mượn, thiết bị, ngày mượn/hẹn trả | Admin trường (BGH trường) | |
| 4 | Xác nhận cấp thiết bị | Đánh dấu đã giao thiết bị | Admin trường (BGH trường) | Phiếu chuyển "Đang mượn" |

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Thiết bị đang sẵn có (trạng thái "Đang dùng", chưa có phiếu mượn mở) | Tạo phiếu mượn và xác nhận cấp | Phiếu chuyển "Đang mượn", thiết bị không thể được mượn thêm bởi phiếu khác |
| AC2 | Người yêu cầu (Giáo viên/Học sinh, theo tên) đã có 3 phiếu mượn đang mở | Tạo thêm phiếu mượn mới cho cùng người đó | Hệ thống cảnh báo vượt giới hạn 3 phiếu đang mở/người |
| AC3 | Phiếu mượn đang mở quá 3 ngày chưa trả | Không có hành động nào | Widget Cảnh báo & Nhắc nhở (US 0.1.4) hiển thị mức ưu tiên cao/nổi bật |
| AC4 | Thiết bị đang có phiếu mượn mở (đã cấp cho người khác) | Thử tạo phiếu mượn mới cho cùng thiết bị | Hệ thống từ chối, báo thiết bị đang được mượn |
| AC5 | Người yêu cầu là Học sinh | Tạo phiếu mượn | Hệ thống cho phép tạo giống Giáo viên; giới hạn cụ thể theo quy định nội bộ do Admin trường tự áp dụng khi tiếp nhận yêu cầu (không có ràng buộc hệ thống riêng cho Học sinh) |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Người mượn (Giáo viên/Học sinh) | text | không trống | Có | Có | Ghi tên để tra cứu và giới hạn BR1 |
| 2 | Thiết bị | dropdown/search | chỉ thiết bị sẵn có | Có | Có | |
| 3 | Ngày mượn, ngày hẹn trả | date | hẹn trả ≥ ngày mượn | Có | Có | |
| 4 | Nút "Xác nhận cấp" | button | — | — | — | Chuyển phiếu sang "Đang mượn" |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Người mượn đã có 3 phiếu đang mở | Cảnh báo trước khi tạo thêm | Tối đa 3 phiếu mượn đang mở/người |
| BR2 | Phiếu mượn quá hạn > 3 ngày | Tự động nâng mức cảnh báo nổi bật trên Dashboard | Không escalate cho vai trò khác — chỉ 1 vai trò |

**e. State Transitions**

| Từ trạng thái | Sự kiện / Hành động | Đến trạng thái | Guard (điều kiện) |
|---|---|---|---|
| *(mới tạo)* | Tạo phiếu mượn | Chờ cấp | Thiết bị sẵn có |
| Chờ cấp | Xác nhận cấp thiết bị | Đang mượn | |
| Đang mượn | Ghi nhận trả (US 3.1.2) | Đã trả / Mất | |

---

#### 4.1.2. US 3.1.2 — Ghi nhận trả thiết bị

*Là Admin trường (BGH trường), tôi muốn ghi nhận khi thiết bị được trả lại, để có thể cập nhật trạng thái và đóng phiếu mượn.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Phiếu "Đang mượn", thiết bị trả về nguyên vẹn | Ghi nhận trả, chọn tình trạng "Bình thường" | Phiếu chuyển "Đã trả", thiết bị trở lại trạng thái sẵn có |
| AC2 | Phiếu "Đang mượn", thiết bị trả về bị hỏng | Ghi nhận trả, chọn tình trạng "Hỏng" | Phiếu chuyển "Đã trả", tự động tạo yêu cầu sửa chữa (US 4.1.1) liên kết tới thiết bị |
| AC3 | Thiết bị không được trả, báo mất | Ghi nhận "Báo mất" | Phiếu chuyển "Mất", ghi log để xử lý bồi thường (ngoài hệ thống) |
| AC4 | Phiếu đã ở trạng thái "Đã trả"/"Mất" | Thử ghi nhận trả lần nữa | Hệ thống từ chối, phiếu đã đóng |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Tình trạng khi trả | radio | Bình thường / Hỏng / Mất | Có | Có | |
| 2 | Ghi chú | text | ≤ 200 ký tự | Có | Không | |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Trả về với tình trạng "Hỏng" | Tự động tạo yêu cầu sửa chữa (US 4.1.1) | |
| BR2 | Báo mất | Chuyển trạng thái "Mất", ghi log xử lý bồi thường | Xử lý bồi thường thực hiện ngoài hệ thống |

**e. State Transitions**

*(xem bảng đầy đủ tại US 3.1.1)*

---

## 5. Theme IV: Bảo trì / Sửa chữa

### 5.1. Epic 4.1: Yêu cầu Sửa chữa

#### 5.1.1. US 4.1.1 — Tạo yêu cầu sửa chữa

*Là Admin trường (BGH trường), tôi muốn tạo yêu cầu sửa chữa khi nhận được báo hỏng thiết bị hoặc phòng (từ Giáo viên/Học sinh qua kênh ngoài hệ thống, hoặc tự phát hiện), để có thể được xử lý kịp thời trước khi ảnh hưởng đến dạy học.*

**a. BPMN / Process Flow**

| ID# | Bước | Mô tả | Người thực hiện | Ghi chú |
|---|---|---|---|---|
| 1 | Tiếp nhận báo hỏng | Giáo viên/Học sinh báo hỏng qua điện thoại/gặp trực tiếp, hoặc Admin trường tự phát hiện | Admin trường (BGH trường) | |
| 2 | Tạo yêu cầu sửa chữa | Chọn phòng/thiết bị, mức ưu tiên, đính kèm ảnh (nếu có) | Admin trường (BGH trường) | |
| 3 | Phân công kỹ thuật viên | Ghi nhận kỹ thuật viên xử lý (nội bộ/ngoài) | Admin trường (BGH trường) → Kỹ thuật viên | Không có tài khoản riêng cho KTV |
| 4 | Cập nhật tiến độ | Ghi nhận tiến độ xử lý theo thời gian | Admin trường (BGH trường) | |
| 5 | Xác nhận hoàn thành | Đánh dấu hoàn thành, ghi nhận chi phí | Admin trường (BGH trường) | |
| 6 | Đánh giá | Nhập đánh giá sao (tùy chọn, có thể nhập hộ theo phản hồi Giáo viên/Học sinh) | Admin trường (BGH trường) | |

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Chọn mức ưu tiên "Khẩn cấp" | Tạo yêu cầu sửa chữa | Yêu cầu phải được phân công kỹ thuật viên trong vòng 2 tiếng; nếu chưa phân công, hiển thị cảnh báo đếm ngược trên Dashboard |
| AC2 | Yêu cầu đã tạo, chưa phân công | Quá 3 ngày không xử lý | Hệ thống tự động nâng mức cảnh báo khẩn cấp trên Dashboard (US 0.1.4) |
| AC3 | Yêu cầu đã phân công kỹ thuật viên | Cập nhật tiến độ (VD: "Đang xử lý") | Trạng thái yêu cầu cập nhật, hiển thị trong US 4.1.2 |
| AC4 | Yêu cầu đã "Hoàn thành" | Ghi nhận chi phí sửa chữa | Chi phí được lưu, dùng cho báo cáo US 7.1.3 |
| AC5 | Yêu cầu liên quan tài sản (không phải phòng) | Tạo yêu cầu | Tài sản liên quan tự chuyển trạng thái "Đang sửa" (US 2.1.3) khi bắt đầu xử lý |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Đối tượng báo hỏng | radio | Phòng / Thiết bị | Có | Có | |
| 2 | Chọn phòng hoặc thiết bị | dropdown/search | từ US 1.1.1 / US 2.1.1 | Có | Có | |
| 3 | Mức ưu tiên | dropdown | Bình thường / Khẩn cấp | Có | Có | Khẩn cấp kích hoạt SLA 2 tiếng |
| 4 | Đính kèm ảnh | file upload | ≤ 5 ảnh, ≤ 5MB/ảnh | Có | Không | |
| 5 | Kỹ thuật viên phân công | text/dropdown | từ danh mục KTV | Có | Có | Xem câu hỏi mở #3–4 ở Project Brief |
| 6 | Chi phí sửa chữa | number | ≥ 0 | Có | Không | Nhập khi hoàn thành |
| 7 | Đánh giá sao | rating (1–5) | — | Có | Không | Nhập hộ sau khi trao đổi với người báo hỏng |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Mức "Khẩn cấp" | Phải phân công xử lý trong vòng 2 tiếng | SLA |
| BR2 | Không xử lý sau 3 ngày | Tự động nâng mức cảnh báo khẩn cấp trên Dashboard | |

**e. State Transitions**

| Từ trạng thái | Sự kiện / Hành động | Đến trạng thái | Guard (điều kiện) |
|---|---|---|---|
| *(mới tạo)* | Tạo yêu cầu | Mới | |
| Mới | Phân công kỹ thuật viên | Đã phân công | Khẩn cấp: trong vòng 2 tiếng |
| Đã phân công | Bắt đầu xử lý | Đang xử lý | Tài sản liên quan (nếu có) chuyển "Đang sửa" |
| Đang xử lý | Xác nhận hoàn thành | Hoàn thành | Đã ghi nhận chi phí |
| Hoàn thành | Nhập đánh giá (tùy chọn) | Đã đánh giá (đóng) | |

---

#### 5.1.2. US 4.1.2 — Theo dõi tiến độ yêu cầu sửa chữa

*Là Admin trường (BGH trường), tôi muốn theo dõi tiến độ xử lý yêu cầu sửa chữa, để có thể thông báo lại (qua kênh ngoài hệ thống) cho Giáo viên/Học sinh khi phòng/thiết bị sẵn sàng trở lại.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Yêu cầu sửa chữa đang ở bất kỳ trạng thái nào | Mở chi tiết yêu cầu | Hiển thị trạng thái hiện tại, lịch sử cập nhật tiến độ theo thời gian |
| AC2 | Yêu cầu chuyển sang "Hoàn thành" | Xem chi tiết | Hiển thị nút nhập đánh giá 1–5 sao và ghi chú phản hồi (tùy chọn) |
| AC3 | Yêu cầu chưa hoàn thành | Xem chi tiết | Không hiển thị mục đánh giá |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Timeline tiến độ | timeline | — | Không | — | Mới → Đã phân công → Đang xử lý → Hoàn thành |
| 2 | Khối đánh giá sao + ghi chú | rating + text | 1–5 sao | Có | Không | Chỉ hiện khi Hoàn thành |

---

### 5.2. Epic 4.2: Bảo trì Định kỳ

#### 5.2.1. US 4.2.1 — Lập lịch bảo trì định kỳ

*Là Admin trường (BGH trường), tôi muốn tạo lịch bảo trì định kỳ cho thiết bị / phòng, để có thể chủ động phòng ngừa hỏng hóc.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Chọn tần suất (Tháng/Quý/6 tháng/Năm) cho một phòng/thiết bị | Lưu lịch bảo trì | Lịch được tạo, hệ thống tự tính lần bảo trì tiếp theo |
| AC2 | Còn 7 ngày tới lần bảo trì kế tiếp | Hệ thống chạy job nhắc hạn | Cảnh báo xuất hiện trên widget Cảnh báo & Nhắc nhở (US 0.1.4) |
| AC3 | Đã thực hiện xong một lần bảo trì | Ghi nhận kết quả | Kết quả lưu vào lịch sử bảo trì của tài sản/phòng, hệ thống tự tính lần kế tiếp theo tần suất |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Đối tượng bảo trì | dropdown/search | từ US 1.1.1 / US 2.1.1 | Có | Có | |
| 2 | Tần suất | dropdown | Tháng/Quý/6 tháng/Năm | Có | Có | |
| 3 | Ghi nhận kết quả thực hiện | form | — | Có | Có | Ngày thực hiện, người thực hiện, ghi chú |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Còn 7 ngày tới lần bảo trì kế tiếp | Hiển thị nhắc hạn | |
| BR2 | Ghi nhận kết quả thực hiện | Lưu vào lịch sử bảo trì của tài sản | |

---

## 6. Theme V: Mua sắm / Nhập kho

### 6.1. Epic 5.1: Kế hoạch Mua sắm

#### 6.1.1. US 5.1.1 — Lập kế hoạch mua sắm đầu năm học

*Là Admin trường (BGH trường), tôi muốn tổng hợp nhu cầu mua sắm từ các bộ phận, để có thể lập kế hoạch và tự phê duyệt.*

**a. BPMN / Process Flow**

| ID# | Bước | Mô tả | Người thực hiện | Ghi chú |
|---|---|---|---|---|
| 1 | Tiếp nhận đề xuất | Các bộ phận gửi nhu cầu mua sắm (danh mục, số lượng, lý do) | Các bộ phận đề xuất → Admin trường (BGH trường) | Có thể ngoài hệ thống hoặc form nội bộ |
| 2 | Tổng hợp kế hoạch | Gộp các đề xuất thành 1 kế hoạch mua sắm | Admin trường (BGH trường) | |
| 3 | Tự phê duyệt | Duyệt toàn bộ / một phần / từ chối từng hạng mục kèm lý do | Admin trường (BGH trường) | Không qua BGH riêng |
| 4 | Xuất PDF | Xuất kế hoạch đã duyệt | Admin trường (BGH trường) | |

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Đã nhập đủ các hạng mục đề xuất | Bấm "Tạo kế hoạch" | Kế hoạch ở trạng thái "Chờ duyệt" |
| AC2 | Kế hoạch "Chờ duyệt" | Duyệt toàn bộ | Kế hoạch chuyển "Đã duyệt", sẵn sàng làm đầu vào cho US 5.2.1 |
| AC3 | Kế hoạch "Chờ duyệt" | Duyệt một phần (chọn từng hạng mục) | Chỉ các hạng mục được chọn chuyển "Đã duyệt", phần còn lại "Từ chối" kèm lý do |
| AC4 | Duyệt một phần hoặc từ chối | Không nhập lý do cho hạng mục bị từ chối | Hệ thống bắt buộc nhập lý do trước khi lưu |
| AC5 | Kế hoạch đã "Đã duyệt" (toàn bộ/một phần) | Bấm "Xuất PDF" | File PDF kế hoạch đã duyệt được xuất |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Danh sách hạng mục đề xuất | table (multi-row) | không trống | Có | Có | Bộ phận, tên hàng, số lượng, lý do |
| 2 | Checkbox duyệt từng hạng mục | checkbox | — | Có | — | Cho phép duyệt một phần |
| 3 | Lý do từ chối | text | bắt buộc nếu từ chối | Có | Có (khi từ chối) | |
| 4 | Nút "Xuất PDF" | button | chỉ hiện khi đã duyệt | — | — | |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Admin trường duyệt kế hoạch | Có thể duyệt toàn bộ / một phần / từ chối kèm lý do | Không qua bước duyệt cấp trên riêng |

**e. State Transitions**

| Từ trạng thái | Sự kiện / Hành động | Đến trạng thái | Guard (điều kiện) |
|---|---|---|---|
| *(mới tạo)* | Tổng hợp đề xuất | Chờ duyệt | |
| Chờ duyệt | Duyệt toàn bộ/một phần | Đã duyệt | |
| Chờ duyệt | Từ chối | Từ chối | Có lý do |

---

### 6.2. Epic 5.2: Nhập kho

#### 6.2.1. US 5.2.1 — Tạo phiếu nhập kho

*Là Admin trường (BGH trường), tôi muốn tạo phiếu nhập kho khi nhận hàng, để có thể cập nhật tài sản vào hệ thống kịp thời.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Có kế hoạch mua sắm ở trạng thái "Đã duyệt" | Tạo phiếu nhập kho liên kết kế hoạch đó | Phiếu nhập kho được tạo, tự động tạo tài sản mới tương ứng (US 2.1.2) |
| AC2 | Chưa có kế hoạch mua sắm nào "Đã duyệt" | Thử tạo phiếu nhập kho không liên kết kế hoạch | Hệ thống từ chối, bắt buộc chọn kế hoạch đã duyệt |
| AC3 | Tạo phiếu nhập kho | Đính kèm chứng từ hóa đơn | Chứng từ được lưu trữ, tra cứu được phục vụ kiểm toán |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Kế hoạch mua sắm liên kết | dropdown | chỉ kế hoạch "Đã duyệt" | Có | Có | |
| 2 | Danh sách hàng nhập | table | số lượng > 0 | Có | Có | |
| 3 | Đính kèm hóa đơn | file upload | ≤ 10MB | Có | Có | |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Phiếu nhập kho | Bắt buộc liên kết kế hoạch mua sắm đã được Admin trường (BGH trường) duyệt | |
| BR2 | Phiếu nhập kho | Chứng từ hóa đơn bắt buộc lưu trữ | Phục vụ kiểm toán |

**e. State Transitions**

| Từ trạng thái | Sự kiện / Hành động | Đến trạng thái | Guard (điều kiện) |
|---|---|---|---|
| *(mới tạo)* | Tạo phiếu nhập kho | Đã nhập kho (đóng) | Liên kết kế hoạch đã duyệt; tự động tạo tài sản mới (US 2.1.2) |

---

## 7. Theme VI: Thanh lý Tài sản

### 7.1. Epic 6.1: Quy trình Thanh lý

#### 7.1.1. US 6.1.1 — Đề xuất thanh lý tài sản

*Là Admin trường (BGH trường), tôi muốn đề xuất và tự phê duyệt thanh lý tài sản, để có thể loại bỏ khỏi hệ thống những tài sản hết khấu hao hoặc hỏng không sửa được.*

**a. BPMN / Process Flow**

| ID# | Bước | Mô tả | Người thực hiện | Ghi chú |
|---|---|---|---|---|
| 1 | Đề xuất thanh lý | Chọn tài sản, lý do thanh lý | Admin trường (BGH trường) | |
| 2 | Tự phê duyệt | Duyệt hoặc từ chối đề xuất | Admin trường (BGH trường) | Không qua BGH riêng |
| 3 | Thực hiện thanh lý thực tế | Bán / tiêu hủy / chuyển giao | Admin trường (BGH trường) | Ngoài hệ thống |
| 4 | Ghi nhận kết quả | Đính kèm biên bản thanh lý | Admin trường (BGH trường) | Bắt buộc trước khi đóng |

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Tài sản không đang trong phiếu mượn nào | Đề xuất thanh lý | Đề xuất tạo ở trạng thái "Chờ duyệt" |
| AC2 | Tài sản đang có phiếu mượn "Đang mượn" | Thử đề xuất thanh lý | Hệ thống từ chối, báo tài sản đang được mượn |
| AC3 | Đề xuất "Chờ duyệt" | Admin trường duyệt | Đề xuất chuyển "Đã duyệt" |
| AC4 | Đề xuất "Đã duyệt", đã thực hiện thanh lý thực tế | Ghi nhận kết quả mà không đính kèm biên bản | Hệ thống từ chối đóng đề xuất, bắt buộc đính kèm biên bản |
| AC5 | Đề xuất đã đóng (có biên bản) | Ghi nhận kết quả (bán/tiêu hủy/chuyển giao) | Tài sản chuyển trạng thái "Đã thanh lý" (US 2.1.3) |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Tài sản đề xuất thanh lý | dropdown/search | không đang mượn | Có | Có | |
| 2 | Lý do thanh lý | text | không trống | Có | Có | Hết khấu hao / hỏng không sửa được |
| 3 | Hình thức kết quả | radio | Bán / Tiêu hủy / Chuyển giao | Có | Có | |
| 4 | Đính kèm biên bản thanh lý | file upload | bắt buộc trước khi đóng | Có | Có | |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Tài sản đang mượn | Không thể đề xuất thanh lý | |
| BR2 | Đóng đề xuất thanh lý | Bắt buộc đính kèm biên bản trước khi đóng | |

**e. State Transitions**

| Từ trạng thái | Sự kiện / Hành động | Đến trạng thái | Guard (điều kiện) |
|---|---|---|---|
| *(mới tạo)* | Đề xuất thanh lý | Chờ duyệt | Tài sản không đang mượn |
| Chờ duyệt | Duyệt | Đã duyệt | |
| Chờ duyệt | Từ chối | Từ chối | |
| Đã duyệt | Ghi nhận kết quả thực hiện | Đã thanh lý (đóng) | Có biên bản đính kèm |

---

## 8. Theme VII: Báo cáo & Thống kê

### 8.1. Epic 7.1: Báo cáo CSVC

#### 8.1.1. US 7.1.1 — Báo cáo tổng hợp tài sản

*Là Admin trường (BGH trường), tôi muốn xem báo cáo tổng hợp tài sản, để có thể nắm giá trị tài sản toàn trường và phục vụ kiểm toán.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Có dữ liệu tài sản trong kỳ được chọn | Chọn kỳ (Tháng/Quý/Năm học) và xem báo cáo | Hiển thị tổng số tài sản, giá trị nguyên giá, giá trị còn lại, phân theo loại/trạng thái |
| AC2 | Đang xem báo cáo | Bấm "Xuất Excel" hoặc "Xuất PDF" | File xuất ra đúng dữ liệu theo kỳ đã chọn |
| AC3 | Xuất PDF | Bấm "Đóng dấu" (nếu cấu hình) | PDF có đóng dấu/watermark phục vụ kiểm toán |
| AC4 | Kỳ chọn không có dữ liệu | Xem báo cáo | Hiển thị trạng thái rỗng, không lỗi |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Bộ lọc kỳ báo cáo | dropdown | — | Có | Có | Tháng/Quý/Năm học |
| 2 | Bảng/biểu đồ tổng hợp | table + chart | — | Không | — | Theo loại, trạng thái, giá trị |
| 3 | Nút "Xuất Excel/PDF" | button | — | — | — | |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Xuất PDF phục vụ kiểm toán | Có tùy chọn đóng dấu | |

**g. NFR (feature)**

| Loại NFR | Yêu cầu / Ngưỡng đo được |
|---|---|
| Hiệu năng | Xuất Excel/PDF cho tối đa 5.000 dòng tài sản hoàn tất trong ≤ 5 giây |

---

#### 8.1.2. US 7.1.2 — Báo cáo sử dụng phòng

*Là Admin trường (BGH trường), tôi muốn xem tỷ lệ sử dụng phòng, để có thể đánh giá hiệu quả và lên kế hoạch CSVC cho năm học tới.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Có dữ liệu lịch đặt phòng trong kỳ (tuần/tháng/học kỳ) | Chọn kỳ và xem báo cáo | Hiển thị tỷ lệ lấp đầy, Top 5 phòng dùng nhiều nhất, so sánh theo loại phòng |
| AC2 | Đang xem báo cáo | Bấm "Xuất Excel" | File xuất đúng dữ liệu theo kỳ đã chọn |
| AC3 | Kỳ chọn không có lịch đặt phòng nào | Xem báo cáo | Hiển thị trạng thái rỗng, không lỗi |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Bộ lọc kỳ | dropdown | — | Có | Có | Tuần/Tháng/Học kỳ |
| 2 | Biểu đồ tỷ lệ lấp đầy | chart | — | Không | — | |
| 3 | Bảng Top 5 phòng | table | — | Không | — | |

---

#### 8.1.3. US 7.1.3 — Báo cáo bảo trì / sửa chữa

*Là Admin trường (BGH trường), tôi muốn xem chi phí và tần suất bảo trì, để có thể lên kế hoạch ngân sách bảo trì năm tới.*

**b. Acceptance Criteria**

| AC# | Given (bối cảnh) | When (hành động) | Then (kết quả mong đợi) |
|---|---|---|---|
| AC1 | Có dữ liệu yêu cầu sửa chữa/bảo trì trong kỳ | Xem báo cáo | Hiển thị tổng chi phí, % SLA xử lý đúng hạn, danh sách tài sản hỏng nhiều nhất |
| AC2 | Một tài sản có số lần hỏng vượt ngưỡng | Xem báo cáo | Tài sản đó xuất hiện trong danh sách "gợi ý thay mới" |
| AC3 | Đang xem báo cáo | Bấm "Xuất Excel" | File xuất đúng dữ liệu theo kỳ |

**c. Mockup / Field Spec**

| ID# | Component | Type | Validation | Editable | Required | Description |
|---|---|---|---|---|---|---|
| 1 | Bộ lọc kỳ | dropdown | — | Có | Có | |
| 2 | Chỉ số % SLA đúng hạn | display card | — | Không | — | |
| 3 | Bảng "Tài sản hỏng nhiều nhất" | table | — | Không | — | Gợi ý thay mới |

**d. Business Rules**

| Rule# | Điều kiện (IF) | Hành động / Kết quả (THEN) | Ghi chú |
|---|---|---|---|
| BR1 | Tài sản có số lần yêu cầu sửa chữa vượt ngưỡng trong kỳ | Gợi ý thay mới trong báo cáo | Ngưỡng cụ thể cần xác nhận với Admin trường thực tế |

---

*Nguồn tham chiếu: 01_Project_Brief.md v0.3, 02_User_Stories.md v0.3 — Dự án Moet_CSVC.*
