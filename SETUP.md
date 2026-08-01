# 🚀 HƯỚNG DẪN THIẾT LẬP NHANH

## 📥 Bạn Đã Tải Được 4 File:

1. **index.html** (31 KB) - Ứng dụng web chính
2. **bolt_materials.json** (13 KB) - Dữ liệu 50 loại vật liệu bulong
3. **tensioner_tools.json** (16 KB) - Dữ liệu 32 loại dụng cụ căng
4. **README.md** (9.2 KB) - Hướng dẫn chi tiết

---

## ✅ Bước 1: Tải File Về

Tất cả 4 file ở trên **phải được lưu trong cùng 1 thư mục**

```
my_calculator/
├── index.html
├── bolt_materials.json
├── tensioner_tools.json
└── README.md
```

---

## 🖥️ Bước 2: Mở Website

### **Cách 1: Mở trực tiếp từ file (Đơn giản nhất)**

**macOS:**
```bash
open index.html
```

**Windows:**
- Tìm file `index.html`
- Double-click để mở bằng trình duyệt

**Linux:**
```bash
xdg-open index.html
```

### **Cách 2: Sử dụng Web Server (Nếu Cách 1 không hoạt động)**

**Với Python 3 (Có sẵn trên hầu hết máy):**
```bash
# Mở Terminal/CMD tại thư mục chứa 4 file
cd /path/to/my_calculator

# Chạy web server
python -m http.server 8000
```
Sau đó mở trình duyệt: `http://localhost:8000`

**Với Node.js (Nếu đã cài):**
```bash
npx http-server .
# Mở: http://localhost:8080
```

---

## 📝 Bước 3: Sử Dụng

1. **Nhập thông số** (Block 1 & 2)
2. **Chọn vật liệu** từ dropdown (50 loại)
3. **Chọn dụng cụ căng** từ dropdown (32 loại)
4. **Nhấn "📊 Tính Toán"**
5. **Xem kết quả** & bảng áp suất bơm

---

## 🎯 Ví Dụ Nhanh

```
✐ Đầu vào:
  - Đường kính: 2.25 inch
  - TPI: 8
  - Số lượng: 56
  - Vật liệu: SA193-B7
  - % Residual: 47.6%
  - Dụng cụ: T24

📊 Kết quả:
  - Diện tích ren: 245.3 mm²
  - Lực siết: 95.2 kN/bulong
  - Áp suất Pass 1: 1,100 bar
  - Áp suất Pass 3: 1,000 bar
```

---

## ⚙️ Xử Lý Sự Cố

### ❌ "Không thể tải dữ liệu"
→ Dùng **Cách 2: Web Server** thay vì mở file trực tiếp

### ❌ "Không thấy dropdown dữ liệu"
→ Làm tươi trang (Ctrl+R hoặc Cmd+R)

### ❌ Giao diện xấu/lỗi
→ Xóa cache: Ctrl+Shift+Delete → Clear All

---

## 💡 Tips

- ✅ Tất cả tính toán **chạy cục bộ** (offline)
- ✅ Không cần internet để sử dụng
- ✅ Dữ liệu không bao giờ được gửi đi
- ✅ Tương thích với mọi trình duyệt hiện đại

---

## 📚 Để Biết Thêm

→ Xem file **README.md** để có hướng dẫn chi tiết

---

**Chúc bạn sử dụng thành công! 🎉**
