# Toast Component — Hệ thống thông báo dùng chung

## Dependency

```bash
npm install sonner lucide-react
```

> Yêu cầu: **Tailwind CSS** đã được cấu hình trong dự án.

---

## File 1 — `CustomToastItem.tsx`

```tsx
import { toast as sonnerToast } from "sonner";
import { CheckCircle2, XCircle, Info, AlertTriangle, Loader2, X } from "lucide-react";

export type ToastType = "success" | "error" | "info" | "warning" | "loading" | "default";

interface Props {
  id: string | number;
  type: ToastType;
  title: string;
  description?: string;
  duration?: number;
}

const variants: Record<ToastType, {
  card: string;
  iconBg: string;
  icon: React.ElementType;
  bar: string;
  title: string;
  desc: string;
}> = {
  success: {
    card: "bg-green-50 border-green-200",
    iconBg: "bg-green-500",
    icon: CheckCircle2,
    bar: "bg-green-500",
    title: "text-green-900",
    desc: "text-green-700",
  },
  error: {
    card: "bg-white border-red-200",
    iconBg: "bg-red-500",
    icon: XCircle,
    bar: "bg-red-500",
    title: "text-gray-900",
    desc: "text-gray-500",
  },
  info: {
    card: "bg-white border-blue-200",
    iconBg: "bg-blue-500",
    icon: Info,
    bar: "bg-blue-500",
    title: "text-gray-900",
    desc: "text-gray-500",
  },
  warning: {
    card: "bg-amber-50 border-amber-200",
    iconBg: "bg-amber-500",
    icon: AlertTriangle,
    bar: "bg-amber-500",
    title: "text-amber-900",
    desc: "text-amber-700",
  },
  loading: {
    card: "bg-white border-blue-200",
    iconBg: "bg-blue-500",
    icon: Loader2,
    bar: "bg-blue-400",
    title: "text-gray-900",
    desc: "text-gray-500",
  },
  default: {
    card: "bg-white border-gray-200",
    iconBg: "bg-gray-600",
    icon: Info,
    bar: "bg-gray-500",
    title: "text-gray-900",
    desc: "text-gray-500",
  },
};

export function CustomToastItem({ id, type, title, description, duration = 4000 }: Props) {
  const v = variants[type] ?? variants.default;
  const Icon = v.icon;
  const isLoading = type === "loading";

  return (
    <div
      className={`relative w-[360px] overflow-hidden rounded-2xl border shadow-xl ${v.card}`}
      style={{ fontSize: "13px" }}
    >
      {/* Content row */}
      <div className="flex items-start gap-3 p-3.5 pr-3">
        {/* Icon badge */}
        <div className={`shrink-0 w-8 h-8 rounded-full ${v.iconBg} flex items-center justify-center shadow-sm mt-0.5`}>
          <Icon className={`w-4 h-4 text-white ${isLoading ? "animate-spin" : ""}`} />
        </div>

        {/* Text */}
        <div className="flex-1 min-w-0">
          <p className={`font-semibold leading-snug ${v.title}`}>{title}</p>
          {description && (
            <p className={`mt-0.5 leading-snug ${v.desc}`} style={{ fontSize: "12px" }}>
              {description}
            </p>
          )}
        </div>

        {/* Close */}
        <button
          onClick={() => sonnerToast.dismiss(id)}
          className="shrink-0 w-6 h-6 flex items-center justify-center rounded-full text-gray-400 hover:text-gray-700 hover:bg-black/5 transition-colors mt-0.5"
        >
          <X className="w-3.5 h-3.5" />
        </button>
      </div>

      {/* Progress bar */}
      <div className="h-[3px] bg-black/5">
        {isLoading ? (
          /* Indeterminate shimmer */
          <div className="relative h-full overflow-hidden">
            <div
              className={`absolute h-full w-1/3 ${v.bar} rounded-full`}
              style={{ animation: "toast-shimmer 1.6s ease-in-out infinite" }}
            />
          </div>
        ) : (
          /* Determinate progress bar */
          <div
            className={`h-full ${v.bar} origin-left rounded-full`}
            style={{ animation: `toast-progress ${duration}ms linear forwards` }}
          />
        )}
      </div>
    </div>
  );
}
```

---

## File 2 — `toast.ts`

```tsx
import { createElement } from "react";
import { toast as _toast, type ExternalToast } from "sonner";
import { CustomToastItem, type ToastType } from "./CustomToastItem";

const DURATION = 4000;

function build(type: ToastType) {
  return (title: unknown, opts?: ExternalToast) => {
    const id = _toast.custom(
      (toastId) =>
        createElement(CustomToastItem, {
          id: toastId,
          type,
          title: String(title ?? ""),
          description:
            typeof opts?.description === "string" ? opts.description : undefined,
          duration: DURATION,
        }),
      { duration: Infinity, ...(opts?.id !== undefined ? { id: opts.id } : {}) }
    );

    // Auto-dismiss sau khi progress bar chạy xong — đặt ngoài component
    // để React re-renders không reset timer.
    if (type !== "loading") {
      setTimeout(() => _toast.dismiss(id), DURATION);
    }

    return id;
  };
}

export const toast = Object.assign(build("default"), {
  success: build("success"),
  error:   build("error"),
  info:    build("info"),
  warning: build("warning"),
  loading: build("loading"),
  dismiss: _toast.dismiss,
  promise: _toast.promise,
  custom:  _toast.custom,
  message: build("default"),
}) as typeof _toast;
```

---

## File 3 — CSS animations (thêm vào global stylesheet)

```css
@keyframes toast-progress {
  from { transform: scaleX(1); }
  to   { transform: scaleX(0); }
}

@keyframes toast-shimmer {
  0%   { left: -33%; }
  100% { left: 133%; }
}
```

---

## Đăng ký `Toaster` trong App root

```tsx
import { Toaster } from "sonner";

// Đặt một lần duy nhất trong root component (App.tsx hoặc layout):
<Toaster
  position="top-right"
  toastOptions={{
    style: {
      background: "transparent",
      border: "none",
      boxShadow: "none",
      padding: 0,
    },
  }}
/>
```

---

## Cách dùng

```tsx
import { toast } from "@/providers/toast";

// Các loại toast cơ bản:
toast.success("Lưu thành công");
toast.error("Có lỗi xảy ra");
toast.warning("Cảnh báo!");
toast.info("Thông tin");

// Kèm mô tả:
toast.error("Tạo đơn thất bại", { description: "Vui lòng thử lại sau." });

// Loading toast — không tự đóng, phải dismiss thủ công:
const id = toast.loading("Đang xử lý...");
// Sau khi hoàn tất:
toast.dismiss(id);
toast.success("Hoàn thành!");
```

---

## Cấu trúc file gợi ý

```
src/
├── components/
│   └── ui/
│       └── CustomToastItem.tsx   ← File 1
├── providers/
│   └── toast.ts                  ← File 2
└── styles/
    └── index.css                 ← Thêm CSS animations vào đây
```
