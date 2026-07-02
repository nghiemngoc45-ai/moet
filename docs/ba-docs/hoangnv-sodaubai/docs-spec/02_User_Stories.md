# User Stories

**[Moetadmin] — [Sổ đầu bài]**

| Trường | Giá trị |
|---|---|
| Mã dự án | [MÃDA] |
| Phiên bản | v0.1 |
| Ngày | [2/7/2026] |
| BA phụ trách | Hoangnv |
| Người review | |
| Trạng thái review | [Chưa review] |

## 1. Theme 1: Nghiệp vụ Sổ đầu bài và Giảng dạy

Nhóm các chức năng cốt lõi dành cho giáo viên để ghi nhận việc dạy và học hằng ngày.

### 1.1. Epic 1.1: Nghiệp vụ Ký và Chốt sổ đầu bài (Gồm: Ký sổ đầu bài, Ký chốt sổ đầu bài)

Là **Giáo viên / Giáo viên chủ nhiệm**, tôi muốn **thực hiện các nghiệp vụ ghi nhận nội dung tiết học, ký và chốt sổ đầu bài điện tử** để có thể **hoàn thành quy định hồ sơ giảng dạy và lưu trữ minh chứng công việc hợp lệ**.

#### US 1.1.1

Là Giáo viên, tôi muốn xem danh sách các tiết học tại tab "Ký chính" để có thể thực hiện ký sổ đầu bài cho các lớp mà tôi trực tiếp giảng dạy.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 2 story points |
| Dependency | Không |
| Nguồn / Stakeholder | Giáo viên bộ môn |
| Ghi chú | Đây là màn hình mặc định hiển thị khi người dùng truy cập vào chức năng Ký sổ đầu bài. |

#### US 1.1.2

Là Giáo viên, tôi muốn xem danh sách các tiết học tại tab "Ký thay" để có thể thực hiện ký sổ giúp đồng nghiệp trong những trường hợp tôi được phân công/ủy quyền.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 2 story points |
| Dependency | Phụ thuộc dữ liệu từ module "Phân công ký thay". |
| Nguồn / Stakeholder | Giáo viên bộ môn |
| Ghi chú | Chỉ hiển thị danh sách nếu người dùng đang đăng nhập có quyết định/phân công ký thay hợp lệ. |

#### US 1.1.3

Là Giáo viên, tôi muốn sử dụng tiêu chí lọc "Chọn tuần" để có thể dễ dàng tìm kiếm các tiết học cần ký hoặc xem lại lịch sử ký sổ của một tuần cụ thể.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 1 story point |
| Dependency | Yêu cầu hệ thống đã được cấu hình dữ liệu tuần học (Thời gian bắt đầu/kết thúc). |
| Nguồn / Stakeholder | Giáo viên bộ môn / Ban giám hiệu |
| Ghi chú | Mặc định khi vào màn hình sẽ chọn tuần hiện tại. |

#### US 1.1.4

Là Giáo viên chủ nhiệm (hoặc Quản lý), tôi muốn xem bảng danh sách thống kê tình trạng ký sổ của các lớp (tổng số tiết, số lượng giáo viên đã ký, xếp loại...) để có thể nắm bắt tổng quan tiến độ hoàn thành sổ đầu bài trước khi chốt.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 3 story points |
| Dependency | Phụ thuộc vào dữ liệu được sinh ra từ chức năng "Ký sổ đầu bài" của GV bộ môn. |
| Nguồn / Stakeholder | Giáo viên chủ nhiệm / Giáo vụ |
| Ghi chú | Bảng cần hiển thị rõ các ngày trong tuần và số liệu tổng hợp tương ứng. |

#### US 1.1.5

Là Giáo viên chủ nhiệm (hoặc Quản lý), tôi muốn sử dụng bộ lọc chọn "Tuần" để có thể xem dữ liệu thống kê và thực hiện chốt sổ cho đúng tuần học đó.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 1 story point |
| Dependency | US 1.1.4 |
| Nguồn / Stakeholder | Giáo viên chủ nhiệm |
| Ghi chú | Mặc định hiển thị tuần hiện tại. Kèm theo hiển thị rõ từ ngày... đến ngày... của tuần đó. |

#### US 1.1.6

Là Giáo viên chủ nhiệm (hoặc Quản lý), tôi muốn sử dụng bộ lọc "Chọn khối" để có thể thu hẹp phạm vi hiển thị, giúp nhanh chóng tìm thấy các lớp thuộc khối học mà tôi quản lý.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Should |
| Estimate | 1 story point |
| Dependency | US 1.1.4 |
| Nguồn / Stakeholder | Ban giám hiệu / Giáo vụ |
| Ghi chú | Dành cho người dùng có quyền quản lý nhiều khối lớp. |

#### US 1.1.7

Là Giáo viên chủ nhiệm (hoặc Quản lý), tôi muốn nhập từ khóa vào ô tìm kiếm "Tên lớp" để có thể tra cứu nhanh chóng và chính xác dữ liệu của một lớp học cụ thể.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Should |
| Estimate | 1 story point |
| Dependency | US 1.1.4 |
| Nguồn / Stakeholder | Ban giám hiệu / Giáo vụ |
| Ghi chú | Tìm kiếm theo dạng tương đối (chứa từ khóa). |

#### US 1.1.8

Là Giáo viên chủ nhiệm (hoặc Quản lý), tôi muốn sử dụng nút "Tải lại" để có thể cập nhật số liệu ký sổ mới nhất từ giáo viên bộ môn mà không cần phải F5 (tải lại) toàn bộ trang web.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Could |
| Estimate | 1 story point |
| Dependency | US 1.1.4 |
| Nguồn / Stakeholder | Trải nghiệm người dùng (UX) |
| Ghi chú | Load lại API lấy dữ liệu bảng mà không reload trang. |

#### US 1.1.9

Là Giáo viên chủ nhiệm (hoặc Quản lý), tôi muốn nhấn vào biểu tượng "Xem chi tiết" (Hành động) trên từng dòng để có thể kiểm tra kỹ nội dung từng tiết học của lớp đó trước khi quyết định ký chốt sổ cuối tuần.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 2 story points |
| Dependency | US 1.1.4 |
| Nguồn / Stakeholder | Giáo viên chủ nhiệm |
| Ghi chú | Click vào sẽ mở ra popup hoặc điều hướng sang trang chi tiết sổ đầu bài của lớp được chọn. |

### 1.2. Epic 1.2: Quản lý Lịch dạy bù (Gồm: Lịch dạy bù)

Là **Giáo viên/admin**, tôi muốn **theo dõi và cập nhật thông tin trên lịch dạy bù** để có thể **chủ động lên kế hoạch giảng dạy, ký sổ bổ sung và đảm bảo tiến độ chương trình học**.

#### US 1.2.1

Là Giáo viên hoặc Quản trị viên, tôi muốn xem danh sách dữ liệu tại tab "Tiết dạy bù" để có thể theo dõi thông tin chi tiết về các tiết học bù (lớp, thời gian chính, thời gian bù, giáo viên, trạng thái).

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 3 story points |
| Dependency | Không |
| Nguồn / Stakeholder | Giáo viên / Quản trị viên |
| Ghi chú | Hiển thị mặc định khi truy cập tính năng. Danh sách hiển thị theo phân quyền (Giáo viên chỉ thấy lịch của mình, Admin thấy toàn trường). |

#### US 1.2.2

Là Giáo viên hoặc Quản trị viên, tôi muốn chuyển sang tab "Ngày dạy bù" để có thể theo dõi thông tin lịch dạy bù được tổ chức theo quy mô trọn ngày.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 2 story points |
| Dependency | Không |
| Nguồn / Stakeholder | Giáo viên / Quản trị viên |
| Ghi chú | Tab này giúp tách biệt việc dạy bù theo từng tiết riêng lẻ và dạy bù cả ngày học. |

#### US 1.2.3

Là Giáo viên, tôi muốn sử dụng nút "Thêm mới" để có thể tạo yêu cầu đăng ký lịch dạy bù cho các tiết học bị lỡ của mình.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 3 story points |
| Dependency | Yêu cầu phải có dữ liệu thời khóa biểu gốc. |
| Nguồn / Stakeholder | Giáo viên bộ môn |
| Ghi chú | Lịch do Giáo viên thêm sẽ có trạng thái mặc định là "Chờ duyệt". |

#### US 1.2.4

Là Quản trị viên, tôi muốn sử dụng nút "Thêm mới" để có thể chủ động sắp xếp và tạo lịch dạy bù cho giáo viên.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 2 story points |
| Dependency | US 1.2.3 (Tái sử dụng form thêm mới) |
| Nguồn / Stakeholder | Ban giám hiệu / Giáo vụ |
| Ghi chú | Lịch do Admin thêm sẽ được tự động chuyển sang trạng thái "Đã duyệt" mà không cần qua bước chờ duyệt. |

#### US 1.2.5

Là Quản trị viên, tôi muốn phê duyệt hoặc từ chối các lịch dạy bù (ở cột Hành động) để có thể kiểm soát và chính thức hóa lịch học bù do giáo viên đề xuất.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 2 story points |
| Dependency | US 1.2.3 |
| Nguồn / Stakeholder | Ban giám hiệu / Giáo vụ |
| Ghi chú | Khi Admin duyệt, trạng thái chuyển từ "Chờ duyệt" sang "Đã duyệt". Có thể yêu cầu nhập lý do nếu "Từ chối". |

#### US 1.2.6

Là Người dùng, tôi muốn sử dụng bộ lọc "Chọn lớp" để có thể tra cứu nhanh danh sách các tiết dạy bù của riêng một lớp học cụ thể.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Should |
| Estimate | 1 story point |
| Dependency | US 1.2.1 |
| Nguồn / Stakeholder | Giáo viên / Quản trị viên |
| Ghi chú | Nguồn dữ liệu dropdown lấy từ danh sách lớp học của trường. |

#### US 1.2.7

Là Người dùng, tôi muốn sử dụng bộ lọc "Chọn tiết" để có thể thu hẹp danh sách và tìm kiếm các lịch dạy bù được xếp vào một tiết học nhất định.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Should |
| Estimate | 1 story point |
| Dependency | US 1.2.1 |
| Nguồn / Stakeholder | Giáo viên / Quản trị viên |
| Ghi chú | Nguồn dữ liệu dropdown (Tiết 1, Tiết 2...). |

#### US 1.2.8

Là Quản trị viên, tôi muốn nhập từ khóa vào ô tìm kiếm "Giáo viên dạy" để có thể dễ dàng tìm kiếm và xem toàn bộ lịch dạy bù của một giáo viên cụ thể.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Should |
| Estimate | 1 story point |
| Dependency | US 1.2.1 |
| Nguồn / Stakeholder | Ban giám hiệu / Giáo vụ |
| Ghi chú | Tìm kiếm tương đối theo tên giáo viên. Có thể ẩn với role Giáo viên thông thường nếu họ chỉ xem được lịch của mình. |

#### US 1.2.9

Là Quản trị viên, tôi muốn sử dụng tính năng "Nhập excel" để có thể đưa danh sách lịch dạy bù lên hệ thống hàng loạt một cách nhanh chóng, tiết kiệm thời gian so với nhập thủ công từng dòng.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Could |
| Estimate | 5 story points |
| Dependency | Yêu cầu phải có file template Excel chuẩn. |
| Nguồn / Stakeholder | Ban giám hiệu / Giáo vụ |
| Ghi chú | Cần có bước validate dữ liệu đầu vào (kiểm tra trùng lịch, sai định dạng, lớp/giáo viên không tồn tại). |

#### US 1.2.10

Là Quản trị viên, tôi muốn sử dụng tính năng "Xuất excel" để có thể tải toàn bộ (hoặc danh sách đã lọc) lịch dạy bù về máy tính phục vụ công tác lưu trữ hoặc báo cáo ngoại tuyến.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Could |
| Estimate | 2 story points |
| Dependency | US 1.2.1 |
| Nguồn / Stakeholder | Ban giám hiệu / Giáo vụ |
| Ghi chú | File xuất ra giữ nguyên các cột đang hiển thị trên lưới dữ liệu. |

## 2. Theme 2: Quản trị Hệ thống và Chữ ký số

Nhóm các chức năng dành cho quản trị viên và thiết lập bảo mật/pháp lý.

### 2.1. Epic 2.1: Quản lý cấu hình hệ thống (Gồm: Quản lý cấu hình -> Thời gian ký, Xếp loại)

Là **Quản trị viên hệ thống / Ban giám hiệu**, tôi muốn **thiết lập và quản lý các tham số cấu hình của sổ đầu bài như thời gian ký, tiêu chí xếp loại** để có thể **áp dụng các quy tắc đánh giá chuẩn xác và đồng bộ cho toàn trường**.

#### US 2.1.1

Là Quản trị viên, tôi muốn thiết lập tùy chọn thời gian ký cho Giáo viên bộ môn (Ký trước đó [x] ngày, Ký trong ngày, Ký trong buổi) để có thể kiểm soát chặt chẽ thời hạn hợp lệ mà giáo viên được phép cập nhật sổ đầu bài.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 2 story points |
| Dependency | Không |
| Nguồn / Stakeholder | Ban giám hiệu / Quản trị viên |
| Ghi chú | Ô nhập số ngày chỉ được kích hoạt (enable) khi người dùng chọn radio button "Ký trước đó". |

#### US 2.1.2

Là Quản trị viên, tôi muốn thiết lập tùy chọn thời gian ký cho GVCN/Nhà trường (Ký trước đó [x] tuần) để có thể giới hạn thời gian chốt sổ đầu bài hàng tuần theo quy định của nhà trường.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 2 story points |
| Dependency | Không |
| Nguồn / Stakeholder | Ban giám hiệu / Quản trị viên |
| Ghi chú | Ô nhập số tuần chỉ kích hoạt khi checkbox "Ký trước đó" được chọn. |

#### US 2.1.3

Là Quản trị viên, tôi muốn sử dụng nút "Lưu" để có thể ghi nhận và áp dụng các cấu hình thời gian ký mới lên toàn bộ hệ thống sổ đầu bài.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 1 story point |
| Dependency | US 2.1.1, US 2.1.2 |
| Nguồn / Stakeholder | Quản trị viên |
| Ghi chú | Cần có thông báo (toast message) "Lưu thành công" sau khi thao tác. |

#### US 2.1.4

Là Quản trị viên, tôi muốn xem danh sách các tiêu chí đánh giá tại màn hình "Xếp loại" (Mã, tên xếp loại, hệ số, trạng thái) để có thể nắm được các thang điểm/tiêu chuẩn đang áp dụng cho sổ đầu bài toàn trường.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 2 story points |
| Dependency | Không |
| Nguồn / Stakeholder | Ban giám hiệu / Quản trị viên |
| Ghi chú | Hiển thị mặc định khi truy cập tab Xếp loại. |

#### US 2.1.5

Là Quản trị viên, tôi muốn nhập từ khóa vào ô "Mã, tên xếp loại" để có thể tra cứu nhanh và chính xác một tiêu chí cụ thể trong danh sách.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Should |
| Estimate | 1 story point |
| Dependency | US 2.1.4 |
| Nguồn / Stakeholder | Quản trị viên |
| Ghi chú | Tìm kiếm theo dạng tương đối (chứa từ khóa). |

#### US 2.1.6

Là Quản trị viên, tôi muốn sử dụng tính năng "Sắp xếp theo" để có thể thay đổi thứ tự hiển thị của danh sách xếp loại (ví dụ: theo mã A-Z, hệ số tăng/giảm) giúp dễ dàng theo dõi.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Should |
| Estimate | 1 story point |
| Dependency | US 2.1.4 |
| Nguồn / Stakeholder | Quản trị viên |
| Ghi chú | Cần define rõ các tiêu chí trong dropdown sắp xếp. |

#### US 2.1.7

Là Quản trị viên, tôi muốn sử dụng nút "Tải lại" để có thể cập nhật dữ liệu bảng xếp loại mới nhất mà không cần tải lại toàn bộ trang web.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Could |
| Estimate | 1 story point |
| Dependency | US 2.1.4 |
| Nguồn / Stakeholder | Trải nghiệm người dùng (UX) |
| Ghi chú | Load lại API list. |

#### US 2.1.8

Là Quản trị viên, tôi muốn sử dụng nút "Thêm mới" để có thể khởi tạo thêm một tiêu chí xếp loại tiết học mới đưa vào sử dụng.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 2 story points |
| Dependency | Không |
| Nguồn / Stakeholder | Ban giám hiệu / Quản trị viên |
| Ghi chú | Mở ra popup hoặc trang thêm mới gồm các field: Mã, Tên, Hệ số, Trạng thái. |

#### US 2.1.9

Là Quản trị viên, tôi muốn nhấn vào biểu tượng "Sửa" (hình cây bút) trên từng dòng để có thể cập nhật, chỉnh sửa thông tin hoặc trạng thái (Hoạt động/Ngừng hoạt động) của tiêu chí xếp loại đó.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 2 story points |
| Dependency | US 2.1.4 |
| Nguồn / Stakeholder | Quản trị viên |
| Ghi chú | Sử dụng lại form của tính năng Thêm mới, đổ sẵn dữ liệu cũ. |

#### US 2.1.10

Là Quản trị viên, tôi muốn nhấn vào biểu tượng "Xóa" (hình thùng rác) hoặc tick chọn nhiều ô checkbox để xóa hàng loạt để có thể loại bỏ các tiêu chí xếp loại bị nhập sai hoặc không còn được sử dụng.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 2 story points |
| Dependency | US 2.1.4 |
| Nguồn / Stakeholder | Quản trị viên |
| Ghi chú | Cần có popup xác nhận "Bạn có chắc chắn muốn xóa?". Validate không cho xóa nếu xếp loại này đã được sử dụng trong dữ liệu sổ đầu bài (ràng buộc toàn vẹn dữ liệu). |

#### US 2.1.11

Là Quản trị viên, tôi muốn sử dụng tính năng "Nhập excel" để có thể đẩy hàng loạt danh sách các tiêu chí xếp loại từ file máy tính lên hệ thống một cách nhanh chóng.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Could |
| Estimate | 3 story points |
| Dependency | Yêu cầu phải có file template chuẩn để tải về. |
| Nguồn / Stakeholder | Quản trị viên |
| Ghi chú | Cần validate định dạng, kiểm tra trùng lặp Mã xếp loại trước khi import. |

#### US 2.1.12

Là Quản trị viên, tôi muốn sử dụng tính năng "Xuất excel" để có thể tải toàn bộ danh mục xếp loại hiện có về máy tính để sao lưu hoặc báo cáo.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Could |
| Estimate | 2 story points |
| Dependency | US 2.1.4 |
| Nguồn / Stakeholder | Quản trị viên |
| Ghi chú | File excel xuất ra cần giữ đúng định dạng và các cột đang hiển thị trên giao diện lưới. |

### 2.2. Epic 2.2: Quản lý Chứng thư số và Ủy quyền ký (Gồm: Quản lý chứng thư số, Phân công ký thay)

Là **Người dùng hệ thống**, tôi muốn **quản lý trạng thái chữ ký số cá nhân và thiết lập phân quyền ký thay** để có thể **đảm bảo tính pháp lý của hồ sơ và không làm gián đoạn quy trình phê duyệt khi tôi vắng mặt**.

#### US 2.2.1

Là Quản trị viên hoặc Giáo viên, tôi muốn xem danh sách các chứng thư số trên hệ thống để có thể kiểm tra thông tin, loại chữ ký và ngày hết hiệu lực của chứng thư.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 3 story points |
| Dependency | Không |
| Nguồn / Stakeholder | Quản trị viên / Giáo viên |
| Ghi chú | Phân quyền hiển thị: Giáo viên chỉ thấy chứng thư của mình, Admin thấy toàn bộ danh sách trường. |

#### US 2.2.2

Là Người dùng, tôi muốn sử dụng bộ lọc "Chọn loại chữ ký" để có thể tìm kiếm nhanh các chứng thư theo hình thức ký (ví dụ: Remote Signing, USB Token...).

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Should |
| Estimate | 1 story point |
| Dependency | US 2.2.1 |
| Nguồn / Stakeholder | Quản trị viên / Giáo viên |
| Ghi chú | Lấy danh sách loại chữ ký từ cấu hình danh mục hệ thống. |

#### US 2.2.3

Là Người dùng, tôi muốn sử dụng bộ lọc "Chọn trạng thái" để có thể lọc ra các chứng thư đang "Hoạt động", "Hết hạn" hoặc "Đã thu hồi".

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Should |
| Estimate | 1 story point |
| Dependency | US 2.2.1 |
| Nguồn / Stakeholder | Quản trị viên / Giáo viên |
| Ghi chú | Trạng thái hiển thị theo đúng thực tế kết nối với nhà cung cấp chữ ký số (CA). |

#### US 2.2.4

Là Quản trị viên, tôi muốn nhập từ khóa vào ô tìm kiếm "Chủ sở hữu" để có thể tra cứu nhanh chứng thư số của một giáo viên/nhân viên cụ thể.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Should |
| Estimate | 1 story point |
| Dependency | US 2.2.1 |
| Nguồn / Stakeholder | Quản trị viên |
| Ghi chú | Tìm kiếm dạng tương đối. |

#### US 2.2.5

Là Quản trị viên, tôi muốn sử dụng nút "Thêm mới" để có thể khai báo và tích hợp thêm chứng thư số mới cho giáo viên vào hệ thống.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 3 story points |
| Dependency | Yêu cầu API tích hợp với nhà cung cấp chứng thư số (CA). |
| Nguồn / Stakeholder | Quản trị viên |
| Ghi chú | Form nhập thông tin chứng thư, map với tài khoản người dùng trên hệ thống. |

#### US 2.2.6

Là Người dùng, tôi muốn nhấn vào biểu tượng "Xem chi tiết" (hình con mắt) để có thể xem đầy đủ các thông số kỹ thuật và thông tin pháp lý của chứng thư số đó.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 1 story point |
| Dependency | US 2.2.1 |
| Nguồn / Stakeholder | Quản trị viên / Giáo viên |
| Ghi chú | Mở popup hiển thị thông tin chi tiết (Subject, Issuer, Valid From, Valid To...). |

#### US 2.2.7

Là Quản trị viên, tôi muốn sử dụng nút "Xuất excel" để có thể tải danh sách chứng thư số về máy tính phục vụ rà soát, kiểm tra thời hạn đồng loạt.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Could |
| Estimate | 2 story points |
| Dependency | US 2.2.1 |
| Nguồn / Stakeholder | Quản trị viên |
| Ghi chú | Xuất theo kết quả đã lọc trên lưới. |

#### US 2.2.8

Là Quản trị viên hoặc Giáo viên, tôi muốn xem danh sách tại màn hình "Phân công ký thay" để có thể theo dõi các lịch ủy quyền ký sổ đầu bài đang có hiệu lực, chờ duyệt hoặc đã thu hồi.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 3 story points |
| Dependency | Không |
| Nguồn / Stakeholder | Quản trị viên / Giáo viên |
| Ghi chú | Phân quyền hiển thị: Giáo viên chỉ thấy các phân công liên quan đến mình (người nhờ ký hoặc người được nhờ), Admin thấy toàn trường. |

#### US 2.2.9

Là Người dùng, tôi muốn sử dụng bộ lọc "Chọn môn" và "Thời gian áp dụng" để có thể khoanh vùng tìm kiếm các phân công ký thay theo môn học hoặc theo một khoảng thời gian nhất định.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Should |
| Estimate | 2 story points |
| Dependency | US 2.2.8 |
| Nguồn / Stakeholder | Quản trị viên / Giáo viên |
| Ghi chú | Lọc dữ liệu trên lưới. Thời gian áp dụng chọn theo dạng (Từ ngày - Đến ngày). |

#### US 2.2.10

Là Quản trị viên, tôi muốn nhập từ khóa vào ô tìm kiếm "Tên giáo viên" để có thể tra cứu các lịch phân công liên quan đến một giáo viên cụ thể (bao gồm cả giáo viên dạy và giáo viên ký thay).

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Should |
| Estimate | 1 story point |
| Dependency | US 2.2.8 |
| Nguồn / Stakeholder | Quản trị viên |
| Ghi chú | Tìm kiếm dạng tương đối. |

#### US 2.2.11

Là Giáo viên, tôi muốn sử dụng nút "Thêm mới" để có thể tạo yêu cầu phân công đồng nghiệp ký thay sổ đầu bài trong thời gian tôi nghỉ phép/công tác.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 3 story points |
| Dependency | US 2.2.1 |
| Nguồn / Stakeholder | Giáo viên bộ môn |
| Ghi chú | Bản ghi do Giáo viên tạo sẽ có trạng thái mặc định là "Chờ duyệt" và chưa có hiệu lực ký thay. |

#### US 2.2.12

Là Quản trị viên, tôi muốn sử dụng nút "Thêm mới" để có thể chủ động thiết lập phân công ký thay cho các giáo viên.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 2 story points |
| Dependency | US 2.2.11 |
| Nguồn / Stakeholder | Ban giám hiệu / Giáo vụ |
| Ghi chú | Bản ghi do Admin tạo sẽ tự động có trạng thái "Đã duyệt" và có hiệu lực ngay lập tức. |

#### US 2.2.13

Là Quản trị viên, tôi muốn thao tác "Phê duyệt", "Từ chối" hoặc "Thu hồi" (ở cột Hành động) để có thể quản lý và kiểm soát tính hợp lệ của các yêu cầu phân công ký thay do giáo viên gửi lên.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 3 story points |
| Dependency | US 2.2.11 |
| Nguồn / Stakeholder | Ban giám hiệu / Giáo vụ |
| Ghi chú | Chỉ những bản ghi "Đã duyệt" thì giáo viên được phân công mới thấy dữ liệu ở tab "Ký thay" (US 1.1.2). |

#### US 2.2.14

Là Quản trị viên, tôi muốn sử dụng tính năng "Nhập excel" để có thể thiết lập hàng loạt các lịch phân công ký thay từ file dữ liệu có sẵn.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Could |
| Estimate | 3 story points |
| Dependency | Yêu cầu file template chuẩn. |
| Nguồn / Stakeholder | Ban giám hiệu / Giáo vụ |
| Ghi chú | Dữ liệu import thành công sẽ có trạng thái "Đã duyệt". Cần validate kỹ các thông tin: Lớp, Môn, Giáo viên dạy, Giáo viên ký thay, Thời gian. |

#### US 2.2.15

Là Quản trị viên, tôi muốn sử dụng tính năng "Xuất excel" để có thể kết xuất danh sách phân công ký thay ra file lưu trữ hoặc in ấn làm minh chứng.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Could |
| Estimate | 2 story points |
| Dependency | US 2.2.8 |
| Nguồn / Stakeholder | Ban giám hiệu / Giáo vụ |
| Ghi chú | Xuất ra định dạng Excel chuẩn theo các cột hiển thị trên màn hình. |

## 3. Theme 3: Giám sát và Báo cáo

Nhóm chức năng dành cho cấp quản lý để theo dõi số liệu và đánh giá.

### 3.1. Epic 3.1: Theo dõi Tổng quan và Báo cáo Thống kê (Gồm: Tổng quan, Báo cáo thống kê)

Là **Ban giám hiệu / Quản lý**, tôi muốn **xem màn hình tổng quan và trích xuất các báo cáo thống kê số liệu** để có thể **nắm bắt kịp thời tình hình tuân thủ quy định ký sổ của giáo viên và đánh giá chất lượng dạy học của trường**.

#### US 3.1.1

Là Quản trị viên, tôi muốn xem màn hình "Thống kê tình hình của giáo viên theo tuần" để có thể theo dõi tỷ lệ, tiến độ ký sổ đầu bài và sự chuyên cần của từng giáo viên trong trường.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 3 story points |
| Dependency | Phụ thuộc dữ liệu ký sổ của giáo viên ở Epic 1.1. |
| Nguồn / Stakeholder | Ban giám hiệu / Quản trị viên |
| Ghi chú | Bảng dữ liệu cần hiển thị các cột như: Tên GV, Tổng số tiết được phân công, Số tiết đã ký, Số tiết chưa ký, Tỷ lệ hoàn thành... |

#### US 3.1.2

Là Quản trị viên, tôi muốn sử dụng bộ lọc "Chọn tuần" để có thể xem số liệu thống kê của giáo viên trong một tuần học cụ thể.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 1 story point |
| Dependency | US 3.1.1 |
| Nguồn / Stakeholder | Ban giám hiệu |
| Ghi chú | Mặc định hiển thị tuần hiện hành khi mới truy cập. |

#### US 3.1.3

Là Quản trị viên, tôi muốn nhập từ khóa vào ô "Tên giáo viên, tài khoản" để có thể tra cứu nhanh số liệu thống kê của một giáo viên nhất định mà không cần dò tìm thủ công.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Should |
| Estimate | 1 story point |
| Dependency | US 3.1.1 |
| Nguồn / Stakeholder | Ban giám hiệu |
| Ghi chú | Tìm kiếm tương đối. Nếu không có dữ liệu khớp sẽ hiển thị empty state "Không có dữ liệu". |

#### US 3.1.4

Là Quản trị viên, tôi muốn sử dụng bộ lọc "Sắp xếp theo" để có thể thay đổi thứ tự danh sách giáo viên (ví dụ: Tỷ lệ ký giảm dần, Số tiết chưa ký giảm dần...) giúp dễ dàng phát hiện các trường hợp cần đôn đốc.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Should |
| Estimate | 1 story point |
| Dependency | US 3.1.1 |
| Nguồn / Stakeholder | Ban giám hiệu |
| Ghi chú | Cần định nghĩa rõ các tiêu chí sắp xếp trong dropdown. |

#### US 3.1.5

Là Quản trị viên, tôi muốn sử dụng nút "Tải lại" để có thể cập nhật số liệu thống kê mới nhất của giáo viên mà không cần phải reload toàn bộ trang.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Could |
| Estimate | 1 story point |
| Dependency | US 3.1.1 |
| Nguồn / Stakeholder | Trải nghiệm người dùng (UX) |
| Ghi chú | Gọi lại API lấy dữ liệu bảng. |

#### US 3.1.6

Là Quản trị viên, tôi muốn xem màn hình "Thống kê tình hình của lớp theo tuần" để có thể nắm bắt tổng quan tình hình học tập, kỷ luật, điểm xếp loại và tiến độ ký chốt sổ của các lớp.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 3 story points |
| Dependency | Phụ thuộc dữ liệu từ module Ký chốt sổ đầu bài (US 1.1.4). |
| Nguồn / Stakeholder | Ban giám hiệu / Quản trị viên |
| Ghi chú | Bảng cần hiển thị các cột: Tên lớp, GVCN, Tổng số tiết, Tổng điểm xếp loại, Trạng thái chốt sổ... |

#### US 3.1.7

Là Quản trị viên, tôi muốn sử dụng bộ lọc "Chọn khối" để có thể thu hẹp phạm vi hiển thị và chỉ xem số liệu thống kê của các lớp thuộc một khối học cụ thể.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 1 story point |
| Dependency | US 3.1.6 |
| Nguồn / Stakeholder | Ban giám hiệu |
| Ghi chú | Load danh sách khối từ dữ liệu danh mục của trường. |

#### US 3.1.8

Là Quản trị viên, tôi muốn sử dụng bộ lọc "Chọn lớp" để có thể xem chính xác số liệu thống kê của một lớp học duy nhất.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Should |
| Estimate | 1 story point |
| Dependency | US 3.1.7 |
| Nguồn / Stakeholder | Ban giám hiệu |
| Ghi chú | Dropdown lớp học sẽ thay đổi linh hoạt (cascade) dựa trên giá trị của bộ lọc "Chọn khối" ở trước đó. |

#### US 3.1.9

Là Quản trị viên, tôi muốn sử dụng bộ lọc "Chọn tuần" để có thể tra cứu số liệu thống kê của lớp học trong một mốc thời gian (tuần) cụ thể.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Must |
| Estimate | 1 story point |
| Dependency | US 3.1.6 |
| Nguồn / Stakeholder | Ban giám hiệu |
| Ghi chú | Mặc định hiển thị tuần hiện hành. |

#### US 3.1.10

Là Quản trị viên, tôi muốn sử dụng nút "Tải lại" để có thể cập nhật dữ liệu báo cáo của lớp mới nhất mà không cần tải lại toàn bộ trang web.

| Tiêu chí | Nội dung chi tiết |
|---|---|
| Priority (MoSCoW) | Could |
| Estimate | 1 story point |
| Dependency | US 3.1.6 |
| Nguồn / Stakeholder | Trải nghiệm người dùng (UX) |
| Ghi chú | Gọi lại API lấy dữ liệu bảng. |
