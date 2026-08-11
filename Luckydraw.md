# 🎰 Lucky Draw - Hệ Thống Quay Số Trúng Thưởng

> Ứng dụng web quay số trúng thưởng (Lucky Draw) trực quan, sinh động, chạy hoàn toàn offline — không cần server hay API bên ngoài.

---

## 📌 Mục đích dự án

Dự án **Lucky Draw** là một ứng dụng web giúp tổ chức các buổi quay số trúng thưởng một cách chuyên nghiệp, sinh động và minh bạch. Ứng dụng phù hợp cho:

- **Sự kiện công ty:** Tiệc tất niên, gala dinner, lễ tổng kết, kickoff event
- **Chương trình khách hàng:** Quay số trúng thưởng tại hội chợ, triển lãm
- **Hoạt động nội bộ:** Bốc thăm trúng thưởng phòng ban, team building
- **Trường học / Cộng đồng:** Lễ hội, hội thao, bốc thăm may mắn

Ứng dụng mang đến trải nghiệm quay số kịch tính với hiệu ứng âm thanh, hình ảnh động, pháo giấy ăn mừng — tạo không khí sôi động cho mọi sự kiện.

---

## ✨ Tính năng nổi bật

### 🎯 Quay số thông minh
- **Animation quay số nhiều pha:** Tốc độ giảm dần theo thời gian (nhanh → chậm → khóa kết quả) tạo cảm giác hồi hộp
- **Âm thanh sống động:** Nhạc nền khi quay số + hiệu ứng âm thanh chiến thắng (fanfare) được tạo bằng Web Audio API
- **Hiệu ứng pháo giấy:** Tự động bắn pháo giấy (confetti) khi có người trúng giải
- **Hiển thị kết quả theo từng bước:** GEN → Họ tên, tạo bất ngờ cho khán giả

### 🏆 Quản lý giải thưởng
- Tạo nhiều giải thưởng với số lượng tùy chỉnh
- Mỗi giải có màu sắc riêng để phân biệt
- Theo dõi số lượng còn lại / đã quay theo thời gian thực
- Gán danh sách người tham gia riêng cho từng giải (tùy chọn)

### 👥 Quản lý người tham gia
- Nhập danh sách người tham gia theo định dạng `Tên,GEN` (CSV)
- Gán danh sách riêng cho từng giải thưởng
- Tự động loại trừ người đã trúng khi quay giải tiếp theo
- Phím tắt **Ctrl + Shift + Q** để mở nhanh danh sách (cần mật khẩu admin)

### 🎨 Tùy chỉnh hiển thị
- **Tiêu đề:** Nội dung, màu chữ, cỡ chữ, font chữ
- **Logo:** Tải logo riêng (PNG/JPG), điều chỉnh kích thước
- **Hình nền:** Tải ảnh nền tùy chỉnh
- **Nhạc nền:** Tải file âm thanh riêng (MP3/WAV/OGG)
- **Chữ phụ (Hàn Quốc):** Tùy chỉnh nhãn dưới các nút bấm (추첨하기, 확인, 재추첨)
- **Thời gian quay:** Điều chỉnh độ dài animation quay số (tính bằng giây)

### 📊 Quản lý kết quả
- Xem danh sách trúng giải theo từng giải thưởng
- Tìm kiếm nhanh theo tên hoặc GEN
- Tải xuống danh sách trúng giải dạng **CSV** (hỗ trợ UTF-8 cho Excel)
- Xóa từng người trúng hoặc reset toàn bộ (cần mật khẩu)

### 🔒 Bảo mật
- Mật khẩu bảo vệ thao tác xóa/reset kết quả
- Mật khẩu admin để truy cập danh sách người tham gia
- Mật khẩu mặc định: `tap`

---

## 💡 Hiệu quả & Lợi ích

| Khía cạnh | Hiệu quả |
|---|---|
| **Minh bạch** | Quay số ngẫu nhiên, không thể can thiệp kết quả |
| **Chuyên nghiệp** | Giao diện đẹp, hiệu ứng sinh động như chương trình truyền hình |
| **Tiết kiệm** | Không cần thuê MC hay thiết bị quay số chuyên dụng |
| **Linh hoạt** | Tùy chỉnh mọi thứ: giải thưởng, người tham gia, hình ảnh, âm thanh |
| **Offline** | Chạy hoàn toàn trên trình duyệt, không cần internet |
| **Nhanh chóng** | Thiết lập trong vài phút, sẵn sàng sử dụng ngay |
| **Bảo mật** | Dữ liệu lưu trong trình duyệt, không gửi đi đâu |

---

## 🛠️ Công nghệ sử dụng

| Công nghệ | Vai trò |
|---|---|
| **React 19** | Framework UI |
| **TypeScript** | Ngôn ngữ lập trình |
| **Vite 6** | Build tool & dev server |
| **Tailwind CSS 4** | CSS framework |
| **Motion (Framer Motion)** | Animation |
| **canvas-confetti** | Hiệu ứng pháo giấy |
| **lucide-react** | Bộ icon |
| **Web Audio API** | Âm thanh chiến thắng (tạo bằng code, không cần file) |

---

## 📦 Yêu cầu hệ thống

- **Node.js** phiên bản 18 trở lên
- **npm** phiên bản 9 trở lên

---

## 🚀 Cách cài đặt và chạy

### Bước 1: Cài đặt thư viện

```bash
npm install
```

> ⚠️ Cần kết nối internet cho bước này. Sau khi cài xong, có thể chạy offline hoàn toàn.

### Bước 2: Chạy ứng dụng

```bash
# Chế độ development (có hot reload)
npm run dev
```

Mở trình duyệt tại: **http://localhost:3000**

### Bước 3: Build production (tùy chọn)

```bash
# Build bản production
npm run build

# Xem thử bản build
npm run preview
```

---

## 📖 Hướng dẫn sử dụng

### 1️⃣ Thiết lập ban đầu

1. Mở ứng dụng tại `http://localhost:3000`
2. Nhấn nút **⚙️ Cài đặt** (góc trên bên phải)
3. Trong phần **"Danh sách tất cả người tham gia"**, nhập danh sách theo định dạng:
   ```
   Nguyễn Văn A,A001
   Trần Thị B,B002
   Lê Văn C,C003
   ```
4. Cấu hình các giải thưởng: tên, số lượng, màu sắc
5. Nhấn **"Lưu thay đổi"**

### 2️⃣ Gán danh sách theo giải (nâng cao)

1. Trong màn Cài đặt, nhấn vào icon ⚙️ ở tiêu đề
2. Nhập mật khẩu admin: `tap`
3. Nhập danh sách người tham gia riêng cho từng giải (định dạng `Tên,GEN`)
4. Nhấn nút **💾 Lưu**

### 3️⃣ Quay số

1. Chọn giải thưởng ở cột bên trái
2. Nhấn nút **"Quay số"** lớn ở giữa màn hình
3. Chờ animation chạy (mặc định 9 giây)
4. Xem kết quả → Nhấn **"Xác nhận"** để lưu hoặc **"Quay lại"** để quay lại

### 4️⃣ Xem & tải kết quả

1. Nhấn nút **📋 Danh sách trúng giải** (góc trên bên phải)
2. Tìm kiếm nhanh bằng ô tìm kiếm
3. Nhấn nút **⬇️ Tải xuống** để xuất file CSV

### 5️⃣ Reset kết quả

1. Vào **Cài đặt** → cuộn xuống cuối
2. Nhấn **"Reset kết quả"**
3. Nhập mật khẩu: `tap`

---

## ⌨️ Phím tắt

| Phím tắt | Chức năng |
|---|---|
| `Ctrl + Shift + Q` | Mở danh sách người tham gia (cần mật khẩu admin) |

---

## 🔑 Mật khẩu mặc định

| Chức năng | Mật khẩu |
|---|---|
| Xóa người trúng / Reset kết quả | `tap` |
| Truy cập danh sách người tham gia (Admin) | `tap` |
| Mở khóa cài đặt chữ Hàn | `tap` |

---

## 📁 Cấu trúc dự án

```
Luckydraw-master/
├── index.html              # File HTML gốc
├── package.json            # Cấu hình & thư viện
├── vite.config.ts          # Cấu hình Vite
├── tsconfig.json           # Cấu hình TypeScript
├── src/
│   ├── main.tsx            # Điểm khởi đầu ứng dụng
│   ├── App.tsx             # Component chính (toàn bộ logic)
│   ├── index.css           # CSS toàn cục
│   ├── lib/
│   │   └── utils.ts        # Utility functions (cn, clsx, tailwind-merge)
│   ├── Image/               # Hình ảnh (Logo, Hero)
│   └── Sound/               # Âm thanh (nhạc nền quay số)
```

---

## ❓ Câu hỏi thường gặp

**Dữ liệu được lưu ở đâu?**
> Tất cả dữ liệu (danh sách, giải thưởng, cài đặt, kết quả) được lưu trong `localStorage` của trình duyệt. Xóa dữ liệu duyệt web sẽ mất toàn bộ.

**Có cần internet để chạy không?**
> Chỉ cần internet khi `npm install`. Sau đó chạy hoàn toàn offline.

**Có thể chạy trên điện thoại không?**
> Có, giao diện responsive nhưng khuyến nghị dùng màn hình lớn (laptop/máy chiếu) để trải nghiệm tốt nhất.

**Làm sao đổi mật khẩu?**
> Mật khẩu được hardcode trong `src/App.tsx`. Tìm chuỗi `'tap'` và thay bằng mật khẩu mong muốn.

---

## 🌐 Demo online

Xem bản demo tại: https://opluckydraw.netlify.app/
