# 🔩 ASME Bolt Tensioning Calculator (HTML/JavaScript)

## 📋 Mô Tả

Ứng dụng web **tính toán tự động** lực siết bulong theo tiêu chuẩn **ASME PCC-1**, dựa trên Work Instruction HX-207 và Quest Integrity Standards.

## 🎯 Tính Năng

✅ **Tính toán tự động** diện tích ren, ứng suất, lực siết  
✅ **50+ loại vật liệu bulong** tiêu chuẩn (ASTM, ISO, DIN, JIS)  
✅ **32+ dụng cụ căng Hydraulic** thông dụng  
✅ **Bảng áp suất bơm** chi tiết (4 pass)  
✅ **Kiểm tra xác thực** tự động (Validation)  
✅ **Giao diện responsive** đẹp mắt, mobile-friendly  
✅ **Chế độ dark/light** tự động theo hệ thống  

## 📁 Cấu Trúc File

```
bolt-tensioning-calculator/
│
├── index.html                    # File chính (HTML + CSS + JavaScript)
├── bolt_materials.json           # Dữ liệu 50 loại vật liệu bulong
├── tensioner_tools.json          # Dữ liệu 32 loại dụng cụ căng
├── README.md                     # File hướng dẫn này
└── CHANGELOG.md                  # Lịch sử cập nhật
```

## 🚀 Hướng Dẫn Sử Dụng

### 1️⃣ Cài Đặt & Chạy

**Phương pháp 1: Chạy cục bộ (Simple)**
```bash
# Tải 3 file về cùng một thư mục:
# - index.html
# - bolt_materials.json
# - tensioner_tools.json

# Mở file index.html bằng trình duyệt
# macOS: open index.html
# Windows: start index.html
# Linux: xdg-open index.html
```

**Phương pháp 2: Chạy trên Web Server**
```bash
# Nếu có Python 3.x
python -m http.server 8000

# Hoặc Node.js (http-server)
npx http-server .

# Sau đó mở: http://localhost:8000
```

### 2️⃣ Nhập Thông Số

**Block 1: Thông Tin Khớp Nối & Mặt Bích**
- Mã thiết bị (Tag)
- Loại khớp nối (Flange/Tubesheet)
- Loại & vật liệu Gasket
- Chiều dài kẹp (mm)

**Block 2: Thông Số Bulong**
- Đường kính bulong (inch)
- Số ren/inch (TPI)
- Số lượng bulong
- **Chọn vật liệu** từ danh sách 50 loại
- % Residual Yield Stress (thường 47.6%)
- Load Loss Factor - LTF (thường 1.10)
- Cross Load Factor - CLF (thường 1.25)
- **Chọn dụng cụ căng** từ danh sách 32 loại

### 3️⃣ Tính Toán

Nhấn nút **"📊 Tính Toán"** → Ứng dụng sẽ:
1. Tính diện tích ren (mm², in²)
2. Tính ứng suất dư (Residual Stress)
3. Tính lực siết áp dụng (Applied Load)
4. Tính áp suất bơm hydraulic (Bar & PSI)
5. Sinh bảng **4 pass** siết bulong
6. **Xác thực** tất cả thông số

### 4️⃣ Đọc Kết Quả

**Card 1: Thông Số Tải Trọng Bulong**
- Diện tích ren bulong
- Ứng suất dư & ứng suất áp dụng
- Lực dư & lực siết
- % Yield stress

**Card 2: Thông Số Dụng Cụ Căng**
- Tên dụng cụ
- Diện tích piston (mm²)
- Áp suất max
- Công suất (kN)

**Card 3: Bảng Áp Suất Bơm (Pump Procedure)**
```
┌──────────────────┬──────────────┬──────────────┬────────────┐
│ Công Đoạn (Pass) │ Áp Suất (Bar)│ Áp Suất (PSI)│ Lực (kN)   │
├──────────────────┼──────────────┼──────────────┼────────────┤
│ Pass 1 (Gia tải) │   X bar      │   Y psi      │  Z kN      │
│ Pass 2           │   X bar      │   Y psi      │  Z kN      │
│ Pass 3 (Giảm)    │   X/LTF      │   Y/LTF      │  Z/LTF     │
│ Pass 4           │   X/LTF      │   Y/LTF      │  Z/LTF     │
└──────────────────┴──────────────┴──────────────┴────────────┘
```

**Card 4: Kiểm Tra & Xác Thực**
- ✅ Ứng suất dư (40-55%)
- ✅ Áp suất bơm vs Max cho phép
- ✅ Tỷ lệ % Yield stress (50-90%)

## 📊 Dữ Liệu Vật Liệu Bulong (50 loại)

### Tiêu Chuẩn ASME (US)
- **SA193**: B7, B7M, B8, B8M, B16, B16M, B30, B30M
- **ASTM A325**: Type 1, Type 3
- **ASTM A354**: Grade BC, Grade CD
- **ASTM A449**: Type 1
- **ASTM A490**: Type 1
- **ASTM F568M**: Class A325, Class A490

### Tiêu Chuẩn ISO (Europe/International)
- **ISO 4017**: Grade 8.8, 10.9, 12.9
- **ISO 3506-1**: Stainless Steel 304/316/316L (Grade 5.8-8.0)
- **EN 10091**: Grade 8.8, 10.9

### Tiêu Chuẩn DIN (Germany)
- **DIN 931, 933, 961**: Grade 8.8, 10.9, 12.9

### Tiêu Chuẩn JIS (Japan)
- **JIS B1180**: Grade 8.8, 10.9

### Hợp Kim Cao Cấp
- **Inconel 625, 718** (Superalloy Nickel)
- **Monel 400** (Nickel-Copper Alloy)
- **Titanium Grade 2, 5** (Ti-6Al-4V)
- **Duplex/Super Duplex Stainless Steel** (2205, 2507)
- **Austenitic SS 310, 310S** (High Temperature)
- **Copper-Nickel 90-10**
- **Aluminum Bronze 2024-T4**

## 🛠️ Dữ Liệu Dụng Cụ Căng (32 loại)

### Nhà Sản Xuất
- **BT (Generic)**: T24, BT26, BT58
- **HYTORC**: ASM M20-M42
- **Enerpac**: TFS-400/600/1000/1500
- **SKF**: TMBT-200/210/220/230
- **Atlas Copco**: CPT M20/M27/M36
- **Actuant SmartBolten**: M20/M24
- **Stubs HTT**: M20/M27/M36
- **Powermaster PT**: M20/M30
- **Bisco BT**: M16/M20/M33
- **Unipro TB**: M20/M24
- **Premier PTL**: M27/M36
- **Specialized ST**: M20/M30/M42

**Thông Số:**
- Diện tích piston: 6,000 - 42,000 mm²
- Áp suất tối đa: 800 - 1,500 bar
- Công suất: 90 - 420 kN
- Kết nối ren: M16 - M42

## 📐 Công Thức Tính Toán

### 1. Diện Tích Ren (Tensile Area)
```
A = (π/4) × (d - 0.9743/TPI)²
A (mm²) = A (in²) × 645.16
```

### 2. Ứng Suất Dư (Residual Stress)
```
σ_residual = σ_yield × (% Residual / 100)
```

### 3. Lực Dư (Residual Load)
```
F_residual = σ_residual × A
```

### 4. Ứng Suất Siết Áp Dụng (Applied Stress)
```
σ_applied = σ_residual × LTF × CLF
```

### 5. Lực Siết Áp Dụng (Applied Load)
```
F_applied = F_residual × LTF × CLF
```

### 6. Áp Suất Bơm (Pump Pressure)
```
P = (F / A_tool) × 10  [Bar]
P [PSI] = P [Bar] × 14.5038
```

### 7. Tỷ Lệ Yield Stress
```
% Yield = (σ_applied / σ_yield) × 100
```

## 🔧 Công Thức Bơm (Pump Passes)

| Pass | Công Thức | Ứng Dụng |
|------|-----------|----------|
| Pass 1 | Full Pressure | Siết ban đầu toàn bộ bulong |
| Pass 2 | Full Pressure | Siết lại để kiểm tra, bù tổn hao |
| Pass 3 | P / LTF | Giảm áp để ổn định, loại bỏ tác động động |
| Pass 4 | P / LTF | Kiểm tra lần cuối, ghi chép số liệu |

## 📝 Mẫu Giá Trị Đầu Vào

### Ví dụ: Bulong M20×2.5, Vật Liệu SA193-B7, Tensioner T24

```
📋 Thông Tin Khớp Nối
- Tag: 022-E-207A/B/C/D
- Loại: Flange
- Gasket: SWG (Spiral Wound)
- Grip Length: 997 mm

📋 Thông Số Bulong
- Đường kính: 2.25 inch (M20×2.5)
- TPI: 8
- Số lượng: 56 cái
- Vật liệu: SA193-B7 (Fy=655 MPa)
- % Residual: 47.6%
- LTF: 1.10
- CLF: 1.25
- Tensioner: T24 (BT Standard)

📊 Kết Quả Dự Kiến
- Diện tích ren: ~245 mm²
- Ứng suất dư: ~312 N/mm²
- Lực siết: ~95 kN/bulong
- Áp suất bơm: ~1,100 bar
```

## 🖥️ Tương Thích Trình Duyệt

✅ Chrome/Chromium 90+  
✅ Firefox 88+  
✅ Safari 14+  
✅ Edge 90+  
✅ Mobile browsers (iOS Safari, Chrome Android)  

## 🔒 Bảo Mật

- ✅ **Chạy hoàn toàn cục bộ** (No server needed)
- ✅ **Không gửi dữ liệu** về internet
- ✅ **Không cần đăng nhập**
- ✅ **Không tracking/analytics**

## 📈 Giới Hạn & Cảnh Báo

⚠️ **Ứng suất dư** nên trong khoảng **40-55%**  
⚠️ **Áp suất bơm** không được vượt quá **max pressure** của dụng cụ  
⚠️ **Tỷ lệ % Yield** nên trong khoảng **50-90%**  
⚠️ **LTF & CLF** phải ≥ 1.0  

## 🐛 Khắc Phục Lỗi

### Lỗi: "Không thể tải dữ liệu"
**Giải pháp:**
1. Kiểm tra 3 file có cùng thư mục không
2. Chạy trên web server (không mở file từ disk)
3. Kiểm tra lỗi typo trong tên file JSON

### Lỗi: "Vui lòng chọn Vật Liệu Bulong"
**Giải pháp:**
1. Chắc chắn đã tải dữ liệu xong
2. Chọn vật liệu từ dropdown
3. Làm tươi (Refresh) trang

### Dữ Liệu Không Hiển Thị
**Giải pháp:**
1. Xóa cache trình duyệt (Ctrl+Shift+Delete)
2. Mở DevTools (F12) → Console → Tìm lỗi
3. Tải lại trang

## 📞 Hỗ Trợ & Liên Hệ

- 📧 Email: support@questintegrity.com
- 🌐 Website: https://www.questintegrity.com
- 📱 Standards: ASME PCC-1, HX-207

## 📄 Giấy Phép

**Open Source** - Tự do sử dụng cho mục đích thương mại & cá nhân

## 🔄 Lịch Sử Phiên Bản

### v1.0 (2025-01-XX)
- ✅ Phiên bản ban đầu
- ✅ 50 loại vật liệu bulong
- ✅ 32 loại dụng cụ căng
- ✅ Tính toán tự động
- ✅ Kiểm tra xác thực
- ✅ Giao diện responsive

### Sắp Tới (v1.1)
- 📋 Xuất PDF (Work Instruction)
- 📊 Xuất Excel (Data Sheet)
- 🌙 Dark Mode
- 🇬🇧 Hỗ trợ Tiếng Anh
- 💾 Lưu tính toán (LocalStorage)

---

**Phát triển bởi:** Quest Integrity + ASME Standards  
**Cập nhật lần cuối:** Tháng 1, 2025
