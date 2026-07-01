# Login Page — Thiết kế & Tài liệu áp dụng

## Tổng quan layout

Trang login chia **2 cột ngang** (split-screen), chiếm toàn màn hình (`h-screen`):

```
┌─────────────────────────────┬──────────────────────────────┐
│                             │                              │
│       LEFT — Brand Panel    │      RIGHT — Auth Panel      │
│         (lg:w-1/2)          │          (flex-1)            │
│      ẩn trên mobile         │      hiển thị mọi màn hình   │
│                             │                              │
└─────────────────────────────┴──────────────────────────────┘
```

> Trên mobile (< `lg`): chỉ hiển thị cột phải (auth panel), cột trái ẩn.

---

## LEFT — Brand Panel

### Cấu trúc lớp (layering)

```
┌─ Absolute layers (stacked) ──────────────────────────────────┐
│  [1] Background image — ảnh trường học (blur + dim)          │
│  [2] Gradient overlay — màu thương hiệu                      │
│  [3] Dot pattern — subtle texture                            │
└──────────────────────────────────────────────────────────────┘
┌─ Content (relative z-10) ────────────────────────────────────┐
│  [A] Logo (top-left, nền trắng)                              │
│  [B] Badge + Headline + Tagline                              │
│  [C] Illustration card (center)                              │
│  [D] Program tags row                                        │
│  [E] Stat cards — 3 cột (bottom)                             │
└──────────────────────────────────────────────────────────────┘
```

### Layer 1 — Background image

```css
background-image: url('...');
background-size: cover;
background-position: center;
filter: blur(1px) brightness(0.55);
transform: scale(1.06);   /* tránh viền trắng khi blur */
```

### Layer 2 — Gradient overlay (màu thương hiệu)

```css
background: linear-gradient(
  155deg,
  rgba(196,16,6,0.82)   0%,    /* đỏ thương hiệu */
  rgba(0,109,190,0.86)  45%,   /* xanh dương */
  rgba(98,4,2,0.93)     100%   /* đỏ sậm */
);
```

> **Áp dụng hệ thống khác:** thay 3 màu stop gradient theo brand color. Giữ nguyên góc `155deg` và opacity pattern.

### Layer 3 — Dot pattern

```css
background-image: radial-gradient(circle, rgba(255,255,255,0.25) 1px, transparent 1px);
background-size: 36px 36px;
opacity: 0.06;
pointer-events: none;
```

### Element A — Logo

```tsx
// Container: nền trắng 95%, rounded, padding nhỏ
<div style={{ background: "rgba(255,255,255,0.95)" }} className="inline-flex items-center px-3 py-1.5 rounded">
  <img src="/brand/logo.png" style={{ height: 36, width: "auto", objectFit: "contain", maxWidth: 200 }} />
</div>
```

### Element B — Badge + Headline + Tagline

```tsx
{/* Badge */}
<div style={{ background: "rgba(200,168,78,0.18)", border: "1px solid rgba(200,168,78,0.35)" }}
  className="inline-flex items-center gap-2 px-3 py-1.5 rounded-full mb-4">
  <Sparkles className="w-3 h-3" style={{ color: "#f2d878" }} />
  <span className="font-semibold text-[10.5px]" style={{ color: "#f2d878" }}>
    Nhãn badge hệ thống
  </span>
</div>

{/* Headline — clamp để responsive */}
<h2 className="text-white font-extrabold leading-[1.15] mb-2"
  style={{ fontSize: "clamp(22px, 2.2vw, 32px)" }}>
  Tiêu đề chính<br />
  <span style={{ color: "#f2d878" }}>Từ nhấn mạnh</span> phụ đề
</h2>

{/* Tagline */}
<p className="text-white/60 leading-relaxed text-xs">
  Mô tả ngắn về hệ thống
</p>
```

### Element C — Illustration card

```tsx
<div className="rounded-2xl overflow-hidden" style={{
  background: "rgba(255,255,255,0.93)",
  backdropFilter: "blur(8px)",
  boxShadow: "0 20px 60px rgba(0,0,0,0.28), 0 0 0 1px rgba(255,255,255,0.14)",
  padding: "10px 20px 4px",
}}>
  <img src="/illustration.png" style={{ height: 208, objectFit: "contain", display: "block" }} />
</div>
```

### Element D — Tags/chips row

```tsx
{TAGS.map((t) => (
  <div key={t.code} style={{ background: "rgba(255,255,255,0.09)", border: "1px solid rgba(255,255,255,0.1)" }}
    className="flex items-center gap-1.5 px-3 py-2 rounded-lg">
    <div className="w-1.5 h-1.5 rounded-full" style={{ backgroundColor: t.color }} />
    <span className="text-white font-bold text-[10px]">{t.code}</span>
  </div>
))}
```

### Element E — Stat cards (3 cột, bottom)

```tsx
{STATS.map((s) => (
  <div key={s.label} style={{
    background: "rgba(255,255,255,0.1)",
    backdropFilter: "blur(12px)",
    border: "1px solid rgba(255,255,255,0.12)",
  }} className="flex flex-col items-start gap-1.5 px-4 py-3 rounded-xl">
    {/* Icon container */}
    <div className="w-7 h-7 rounded-lg flex items-center justify-center"
      style={{ background: "rgba(255,255,255,0.15)" }}>
      <s.Icon className="w-3.5 h-3.5 text-white" />
    </div>
    <p className="text-white font-bold text-xl leading-none">{s.value}</p>
    <p className="text-white/55 text-[10px] leading-tight">{s.label}</p>
  </div>
))}
```

---

## RIGHT — Auth Panel

### Cấu trúc vertical

```
┌──────────────────────────────────────┐
│  Spacer (h-[76px]) — align với logo  │
│  trên cột trái                       │
├──────────────────────────────────────┤
│  Logo                                │
│  Welcome text / title                │
│  Notice / Warning banner (nếu có)    │
│  Form (login hoặc change-password)   │
├──────────────────────────────────────┤
│  Trust badges (bottom, h-[130px])    │
└──────────────────────────────────────┘
```

> **Kỹ thuật alignment:** `shrink-0 h-[76px]` top spacer + `shrink-0 h-[130px]` bottom spacer mirror chiều cao các khu vực tương ứng ở cột trái, tạo cảm giác 2 cột "thở" đồng đều.

### Logo (phía auth)

```tsx
<img src="/brand/logo.png" style={{ height: 44, width: "auto", objectFit: "contain", maxWidth: 220 }} />
```

### Welcome text

```tsx
<h1 className="text-[26px] font-bold text-foreground mb-1">
  {view === "change" ? "Đổi mật khẩu" : "Chào mừng trở lại"}
</h1>
<p className="text-muted-foreground text-[13.5px]">
  {view === "change"
    ? "Lần đầu đăng nhập — đặt mật khẩu mới để tiếp tục"
    : "Đăng nhập vào tài khoản của bạn"}
</p>
```

### Input style (dùng chung cho mọi ô nhập)

```tsx
className="w-full px-4 py-3.5 rounded-2xl text-[13.5px] text-foreground
           placeholder:text-muted-foreground bg-secondary border-2 border-transparent
           outline-none transition-all
           focus:bg-card focus:border-primary/30 focus:ring-0"
```

| Trạng thái | Visual |
|---|---|
| Default | nền `bg-secondary`, border trong suốt |
| Focus | nền `bg-card` (sáng hơn), border `primary/30` |

### Button submit — gradient

```tsx
<button
  type="submit"
  disabled={loading}
  className="w-full py-3.5 text-white rounded-2xl text-[15px] font-bold
             transition-all disabled:opacity-70 hover:opacity-90 active:scale-[0.99]"
  style={{
    background: "linear-gradient(135deg, #b30904 0%, #006dbe 60%, #004d8f 100%)",
    boxShadow: "0 6px 20px rgba(0,109,190,0.30)",
  }}
>
  {loading ? "Đang đăng nhập..." : "Đăng nhập"}
</button>
```

> **Áp dụng hệ thống khác:** thay màu gradient và màu `boxShadow` theo brand color.

### OR divider

```tsx
<div className="flex items-center gap-3 py-1">
  <div className="flex-1 h-px bg-secondary" />
  <span className="text-[11px] text-muted-foreground font-medium">Hoặc đăng nhập bằng</span>
  <div className="flex-1 h-px bg-secondary" />
</div>
```

### Button đăng nhập thứ 3 (VNeID / SSO / Google…)

```tsx
<button
  type="button"
  className="w-full flex items-center justify-center gap-2.5 py-3 rounded-2xl
             text-[13.5px] font-semibold transition-all hover:shadow-md
             active:scale-[0.99] border"
  style={{
    color: "var(--success)",
    background: "var(--success-soft)",
    borderColor: "color-mix(in srgb, var(--success) 25%, transparent)",
  }}
>
  <ShieldCheck className="w-4 h-4" />
  Đăng nhập bằng VNeID
</button>
```

### Error banner

```tsx
{error && (
  <div className="p-3 rounded-xl" style={{ background: "#fff1f0", border: "1px solid #fca5a5" }}>
    <p className="text-[12px] text-red-600">{error}</p>
  </div>
)}
```

### Notice banner (thành công / cảnh báo)

```tsx
{/* Success notice */}
<div className="p-3 rounded-xl" style={{ background: "#f0fdf4", border: "1px solid #86efac" }}>
  <p className="text-[12px] text-green-700">{notice}</p>
</div>

{/* Warning notice */}
<div className="p-3 rounded-xl" style={{ background: "#fffbeb", border: "1px solid #fcd34d" }}>
  <p className="text-[12px] text-amber-700">{message}</p>
</div>
```

### Trust badges (bottom)

```tsx
{[
  { Icon: ShieldCheck, label: "TT 38/2023" },
  { Icon: Check,       label: "VNeID Verified" },
  { Icon: Check,       label: "ISO 27001" },
].map((t) => (
  <div key={t.label} className="flex items-center gap-1 text-muted-foreground" style={{ fontSize: "10px" }}>
    <t.Icon className="w-2.5 h-2.5" style={{ color: "var(--success)" }} />
    {t.label}
  </div>
))}
```

---

## View states

Trang login có **2 view** được toggle qua state `view`:

| View | Trigger | Form fields |
|---|---|---|
| `"login"` | Mặc định | Email + Password + Quên MK + Button login + VNeID |
| `"change"` | `passwordChangeRequired: true` từ API | Mật khẩu mới + Nhập lại + Button đổi MK |

### Luồng chuyển view

```
[Mặc định: login view]
    ↓ submit form
[API trả passwordChangeRequired: true]
    ↓
[Chuyển sang change view]
    ↓ submit đổi MK thành công
[Redirect vào dashboard]
```

---

## Logic xử lý form

### handleSubmit (đăng nhập)

```
1. setLoading(true)
2. Gọi login(email, password)
3. Nếu tenantSelectionRequired → hiển thị modal chọn tenant
4. Nếu passwordChangeRequired → chuyển view "change"
5. Nếu !success → setError(message)
6. Nếu success → navigate(defaultRoute)
7. finally: setLoading(false)
```

### handleChangePassword (đổi MK lần đầu)

```
1. Validate: newPwd >= 8 chars
2. Validate: newPwd === confirmPwd
3. Validate: newPwd !== currentPwd (không được giống cũ)
4. Gọi authApi.changePassword(current, new)
5. Thành công → clearTempPassword() → bootstrapFromMe() → navigate()
6. Thất bại → setError(message)
```

---

## Multi-tenant flow

Khi user thuộc nhiều tenant, API trả `tenants[]` + `preAuthToken`:

```
[login thành công]
    ↓ tenantSelectionRequired: true
[setPendingTenants / setPreAuthToken]
    ↓
[TenantSelectModal mở — user chọn workspace]
    ↓
[completeLogin(preAuthToken, tenantId)]
    ↓
[navigate vào dashboard]
```

---

## State summary

```ts
const [email, setEmail]             = useState("")
const [password, setPassword]       = useState("")
const [showPwd, setShowPwd]         = useState(false)
const [error, setError]             = useState<string | null>(null)
const [loading, setLoading]         = useState(false)
const [notice, setNotice]           = useState<string | null>(null)
const [view, setView]               = useState<"login" | "change">("login")
const [newPwd, setNewPwd]           = useState("")
const [confirmPwd, setConfirmPwd]   = useState("")
const [showNewPwd, setShowNewPwd]   = useState(false)
const [pendingTenants, ...]         = useState<TenantOption[]>([])
const [preAuthToken, ...]           = useState<string>("")
```

---

## Design tokens sử dụng

| Token | Mục đích |
|---|---|
| `bg-secondary` | Nền input mặc định |
| `bg-card` | Nền input khi focus |
| `text-foreground` | Text chính |
| `text-muted-foreground` | Placeholder, label phụ |
| `border-primary/30` | Border focus input |
| `var(--success)` | Màu nút VNeID / trust badge |
| `var(--success-soft)` | Nền nút VNeID |

---

## Checklist áp dụng cho hệ thống khác

- [ ] Thay ảnh background cột trái (URL hoặc file local)
- [ ] Thay màu gradient overlay theo brand color
- [ ] Thay logo (`/brand/logo.png`)
- [ ] Thay màu gradient button submit
- [ ] Cập nhật STATS (icon, value, label) phù hợp sản phẩm
- [ ] Cập nhật PROGRAMS/TAGS nếu có danh mục riêng
- [ ] Thay nhãn badge (Element B) theo thông tư/tiêu chuẩn áp dụng
- [ ] Thay trust badges (bottom) theo chứng chỉ/tiêu chuẩn của hệ thống
- [ ] Thay text "Đăng nhập bằng VNeID" nếu dùng SSO khác (Google, LDAP…)
- [ ] Xóa/ẩn multi-tenant flow nếu hệ thống single-tenant
- [ ] Xóa/ẩn view "change" nếu không cần ép đổi MK lần đầu
