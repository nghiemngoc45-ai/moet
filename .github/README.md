📘 SaaS Platform Engineering Handbook (V2.0)
Chào mừng bạn đến với hệ thống microservices hiệu năng cao. Đây là tài liệu hướng dẫn vận hành môi trường phát triển (Local Development) dành cho kỹ sư hệ thống.
🏛️ Triết lý hệ thống
• **Production-first mindset:** Code phải chịu được môi trường production ngay từ máy của developer.
• **Zero-Config Dev:** Lập trình viên kết nối trực tiếp đến hạ tầng dùng chung (Shared Infra), không cần cài đặt DB/Kafka local.
• **Polyglot Persistence:** Mỗi dịch vụ sở hữu database riêng (YugabyteDB, MongoDB, ClickHouse) tùy theo đặc thù dữ liệu.
--------------------------------------------------------------------------------
🛠 1. Chuẩn bị môi trường (Prerequisites)
Trước khi bắt đầu, máy cá nhân của bạn cần cài đặt các công cụ sau:

| Công cụ | Phiên bản | Mục đích |
| ------- | --------- | -------- |
| **Golang** | 1.22+ | Backend Engine |
| **Node.js & PNPM** | Latest LTS | Quản lý Frontend Monorepo & Dependencies |
| **Docker** | Latest | Đóng gói Container & chạy công cụ hỗ trợ |
| **Protoc** | Latest | Biên dịch gRPC/Protobuf |
| **Make** | Tiêu chuẩn | Thực thi các lệnh vận hành chuẩn hóa |
| **Wire** | Latest | Dependency Injection cho Go (`go install github.com/google/wire/cmd/wire@latest`) |

--------------------------------------------------------------------------------
🚀 2. Quy trình khởi chạy (Quick Start)
Thực hiện theo các bước sau kể từ khi clone repo:
Bước 1: Clone và nạp Submodules
Hệ thống sử dụng **Git Submodules** để quản lý các service độc lập trong Monorepo.

```
git clone <repo-url>
cd <repo-name>
```

Bước 2: Khởi tạo hệ thống (Hydration Phase)
Sử dụng lệnh `init` để tự động hóa việc nạp mã nguồn, cài đặt dependencies và cấu hình môi trường.

```
make init
```

*Lệnh này sẽ thực hiện:*

1. `git submodule update --init --recursive`.
2. `pnpm install` cho các module frontend.
3. **Tự động sao chép** `.env.example` thành `.env.local` cho từng service để kết nối tới Shared Infra.
    Bước 3: Đồng bộ API Contract & DI
    Nếu có sự thay đổi về Protobuf hoặc cấu trúc các lớp (Dependency Injection), bạn cần sinh lại mã.

```
make gen
```

--------------------------------------------------------------------------------
💻 3. Vận hành trong quá trình phát triển
3.1 Chạy Backend Services (Go)
Bạn có thể chạy một hoặc nhiều dịch vụ cùng lúc. Dịch vụ sẽ tự động kết nối tới Shared DB (YugabyteDB, Mongo, Redis).

```
# Chạy một service
make run app=authentication

# Chạy nhiều service đồng thời (ngăn cách bởi dấu phẩy)
make run app=authentication,gateway,tenant
```

*Lưu ý:* Luôn tuân thủ **Namespace kỷ luật** cho Redis/Kafka: `{tenant_id}:{service_name}:{dev_name}:{key}` để tránh nhiễu dữ liệu của đồng nghiệp.
3.2 Chạy Frontend (React/NextJS)
Sử dụng Turborepo để quản lý Micro-frontends.

```
# Chạy toàn bộ giao diện
make dev-ui

# Chạy đích danh ứng dụng cụ thể
make dev-ui app=shell-app,core
```

--------------------------------------------------------------------------------
⚖️ 4. Các quy tắc kỷ luật (Engineering Rules)
Hệ thống CI/CD sẽ tự động từ chối (Fail build) nếu bạn vi phạm các luật sau:

1. **Naming Convention:** Toàn bộ bảng và trường trong Database phải là `snake_case`. Primary Key phải là `id` dạng UUID v7.
2. **Soft Delete:** Tuyệt đối cấm sử dụng lệnh `DELETE` vật lý. Mọi bản ghi phải sử dụng trường `deleted_at`.
3. **Security:** Không để lộ IP, Port hoặc Secret trong code (Hard-coded Config).
4. **Idempotency:** Mọi API xử lý dữ liệu (CUD) phải an toàn khi gọi lại nhiều lần (Retry-safe).
    --------------------------------------------------------------------------------
    📦 5. Đóng gói và Đẩy mã nguồn
    Kiểm thử (Quality Gate)
    Trước khi đẩy code, hãy đảm bảo mọi test case đều vượt qua với cơ chế Mocked DB.

```
make test
```

Đẩy mã nguồn (Commit & Push)
Sử dụng lệnh `commit` để đồng bộ hóa trạng thái giữa Repo con và Repo cha một cách nhất quán.

```
# Định dạng: make commit go=... reactjs=... m="tin nhắn"
make commit go=authentication reactjs=shell-app m="feat: add login flow"
```
*Nếu không truyền m, hệ thống sẽ mặc định lấy {tên\_người\_dùng} commit.*

Để commit repo cha, chạy lệnh
```
make clean ; make update-all ; make commit;
```
--------------------------------------------------------------------------------
🧹 6. Dọn dẹp (Cleanup)
Sau một thời gian làm việc, hãy dọn dẹp các tệp tin rác và build artifacts để giải phóng bộ nhớ.

```
make clean
```

**System Architect** *Last Updated: 2026-01-16* *Version: 2.7 (Multi-Tenant Routing Implementation)*
