# Cloudss
Cloudss -Connect to everything

# Giới thiệu Hệ thống Autofix - Xử lý dữ liệu Xã & Thôn/Xóm

---

## 1. Bối cảnh & Vấn đề
Trong chuẩn hóa thông tin dữ liệu tuyển dụng về địa chỉ hành chính, việc chuẩn hóa tên xã/phường và tách thôn/xóm là một công việc **lặp đi lặp lại, tốn thời gian và dễ sai sót**.

Cụ thể, khi xử lý thủ công bằng tay, người dùng phải đối chiếu từng dòng dữ liệu thô với danh sách tham chiếu, tự nhận diện tên xã đúng, sau đó copy/paste — với hàng nghìn dòng, quy trình này:

- **Mất nhiều thời gian:** Trung bình 5-10 giây/dòng × 1.000 dòng = **30 phút - 1 giờ làm việc liên tục**
- **Dễ sai sót:** Mệt mỏi, thiếu tập trung dẫn đến copy nhầm, bỏ sót dòng, sai tên xã
- **Không đồng nhất font chữ:** IN HOA, viết thường, có dấu/không dấu lẫn lộn
- **Khó kiểm tra lại:** Không có ghi chú rõ ràng về cách thức đã sửa, không thể truy vết


Từ thực tế đó, hệ thống **Autofix** được xây dựng để **tự động hóa toàn bộ quy trình** dựa trên logic thuật toán, thay thế thao tác thủ công bằng xử lý máy tính.

---

## 2. Mục đích

Hệ thống Autofix được xây dựng với các mục đích chính:

### 2.1. Tự động sửa tên xã
So khớp tên xã đầu vào (có thể sai chính tả, thiếu dấu, viết hoa/thường lẫn lộn) với cơ sở dữ liệu tham chiếu gồm **3.321 xã/phường** trên cả nước, tự động tìm ra tên xã đúng nhất.

### 2.2. Tự động tách thôn/xóm
Tách riêng thông tin thôn/xóm khỏi các thành phần thừa (tên xã, huyện, tỉnh, từ khóa hành chính) trong ô địa chỉ thô, trả về tên thôn/xóm sạch sẽ.

### 2.3. Lọc dữ liệu rác
Phát hiện và đánh dấu các dòng chứa dữ liệu không hợp lệ (số điện thoại, URL, ngày tháng, chuỗi vô nghĩa) để người dùng nhập lại.

### 2.4. Chuẩn hóa định dạng
Đồng nhất toàn bộ dữ liệu về dạng **Title Case** (viết hoa chữ cái đầu), có dấu tiếng Việt chuẩn.

### 2.5. Trực quan hóa kết quả
Cung cấp dashboard với biểu đồ và bảng thống kê, giúp người dùng đánh giá nhanh chất lượng xử lý mà không cần mở Excel kiểm tra thủ công.

---

## 3. Logic xử lý (Tóm tắt)

Hệ thống hoạt động dựa trên **4 lớp logic** xử lý tuần tự từng dòng dữ liệu:

### Lớp 1: Lọc dữ liệu rác
Trước khi xử lý, hệ thống kiểm tra xem ô dữ liệu có phải là "rác" hay không:
- Toàn số → có thể là số điện thoại, mã số
- Chứa URL (http, https, facebook...)
- Định dạng ngày tháng (dd/mm/yyyy)
- Chuỗi quá ngắn (< 2 ký tự chữ cái)
- Chuỗi lặp ký tự (vd: "jjjj")

→ Nếu là rác: đánh dấu "Dữ liệu rác", bỏ qua các bước sau.

### Lớp 2: So khớp tên xã (Fuzzy Matching)
Đây là logic cốt lõi:

1. **Lọc theo tỉnh:** Chỉ so sánh tên xã đầu vào với các xã thuộc cùng tỉnh (tăng độ chính xác, giảm sai lệch)
2. **Chuyển về không dấu:** Vd: "Mỹ Thới" → "MY THOI" — để so sánh không bị ảnh hưởng bởi dấu
3. **Tính độ tương đồng:** Dùng thuật toán `SequenceMatcher` tính tỷ lệ giống nhau giữa chuỗi đầu vào và chuỗi tham chiếu (0% - 100%)
4. **Phân loại kết quả:**

| Độ tương đồng | Đánh giá | Hành động |
|---------------|----------|-----------|
| 100% | Khớp hoàn toàn | Tự động sửa |
| ≥ 90% | Khớp gần đúng | Tự động sửa |
| 70 - 90% | Khớp | Tự động sửa |
| 50 - 70% | Đề xuất khớp | Sửa + đánh dấu kiểm tra |
| 30 - 50% | Khớp yếu | Đánh dấu kiểm tra |
| < 30% | Không khớp | Đánh dấu xem xét thủ công |

### Lớp 3: Tách thôn/xóm
Sau khi đã biết tên xã đúng, hệ thống loại bỏ các thành phần thừa khỏi ô địa chỉ thô:
- Loại tên tỉnh (có dấu + không dấu) ở mọi vị trí
- Loại tên xã đã khớp
- Loại từ khóa hành chính: "xã", "huyện", "tỉnh", "phường", "thị trấn", "thành phố", "tp"
- Loại ký tự đặc biệt: `-`, `.`, `/`, `|`, `?`, `:`, `;`, `_`
- Phần còn lại chính là tên thôn/xóm

### Lớp 4: Chuẩn hóa font chữ
Chuyển toàn bộ kết quả về dạng **Title Case** — viết hoa chữ cái đầu mỗi từ, viết thường phần còn lại:
- "MỸ THỚI" → "Mỹ Thới"
- "hiệp hoà" → "Hiệp Hòa"
- "tân tiến" → "Tân Tiến"

---

## 4. Hiệu quả

### 4.1. Trên dữ liệu thực tế (1.000 dòng)

| Chỉ số | Số lượng | Tỷ lệ |
|--------|----------|-------|
| Tổng số dòng xử lý | 1.000 | 100% |
| **Đã sửa tên xã tự động** | **~998** | **~99.8%** |
| **Đã tách thôn/xóm** | **~775** | **~77.5%** |
| Dữ liệu rác đã lọc | ~1 | ~0.1% |
| Cần xem xét thủ công | ~2 | ~0.2% |

### 4.2. So sánh trước/sau

| Tiêu chí | Xử lý thủ công | Dùng Autofix |
|----------|---------------|-------------|
| **Thời gian** | **30 phút - 1 giờ** (1.000 dòng) | **~4 giây** |
| **Độ chính xác** | Phụ thuộc con người, dễ sai | **~99.8%** |
| **Tính đồng nhất** | Tùy người, tùy lúc | **100% đồng nhất** |
| **Truy vết** | Khó kiểm tra lại | **Có ghi chú từng dòng** |
| **Số lượng người** | Cần nhiều người | **1 người vận hành** |

### 4.3. Tốc độ
- **~250 dòng/giây** (tùy cấu hình máy)
- 1.000 dòng → **~4 giây** hoàn tất
- So với thủ công: **30 phút - 1 giờ** → giảm **99.9% thời gian**


---

## 5. Cách sử dụng

### 5.1. Khởi động hệ thống

**Cách nhanh nhất:**
1. Mở thư mục chứa hệ thống
2. **Double-click** vào file **`Run_Web.bat`**
3. Cửa sổ terminal hiện lên → server đã chạy

**Cách bằng lệnh:**
```bash
cd "c:\Users\duc.luan1\Desktop\Autofix_s - Server"
python app.py
```

### 5.2. Truy cập giao diện web

Mở trình duyệt, truy cập:

| Đối tượng | Địa chỉ |
|-----------|---------|
| Máy của bạn | `https://127.0.0.1:5000` |
| Người dùng khác (cùng mạng) | `https://<IP-máy-chủ>:5000` |

> ⚠️ Trình duyệt sẽ cảnh báo "Kết nối không an toàn" do dùng SSL tự ký. Click **Advanced → Proceed to site** để tiếp tục.

### 5.3. Quy trình xử lý

```
Tải file mẫu → Điền dữ liệu → Upload → Xử lý tự động → Xem Dashboard → Download kết quả
```

**Chi tiết:**

**Bước 1: Tải file mẫu (tùy chọn)**
- Click **"📄 Tải mẫu CSV"** hoặc **"📊 Tải mẫu Excel"**
- Mở file mẫu, điền dữ liệu theo đúng cột

**Bước 2: Upload & Xử lý**
- Click **"Choose File"** → chọn file dữ liệu (.csv hoặc .xlsx)
- Click **"🔪 Xử lý"**
- Chờ 30-60 giây (tùy số lượng dòng)

**Bước 3: Xem Dashboard**
- **5 thẻ thống kê:** Tổng dòng, đã sửa, đã tách thôn, cần kiểm tra, dữ liệu rác
- **Biểu đồ tròn:** Tỷ lệ kết quả
- **Biểu đồ cột:** Thống kê theo tỉnh (Top 15)
- **Bảng preview:** 20 dòng đầu tiên

**Bước 4: Download kết quả**
- **"⬇️ Download CSV"** — file CSV (mở Excel không lỗi font)
- **"📊 Download Excel"** — file Excel (.xlsx)

### 5.4. Cấu trúc file đầu vào

| Cột | Mô tả | Bắt buộc |
|-----|-------|----------|
| ID | Mã dòng | ✅ |
| Provide_Input | Tên tỉnh | ✅ |
| Vie_Xa_Input | Tên xã (có dấu) | ✅ |
| Eng_Xa_Input | Tên xã (không dấu) | ❌ (tự sinh) |
| Vie_Thon/Xom_Input | Địa chỉ thôn/xóm thô | ❌ |
| Eng_Thon/Xom_Input | Địa chỉ thôn/xóm (không dấu) | ❌ |

### 5.5. Tắt hệ thống
- Nhấn **Ctrl+C** trong cửa sổ terminal
- Đóng cửa sổ terminal

---

## 6. Kết luận

Hệ thống Autofix chuyển đổi quy trình xử lý dữ liệu địa chỉ hành chính **từ thủ công (chậm, dễ sai) sang tự động (nhanh, chính xác, đồng nhất)**. Với logic so khớp thông minh và khả năng xử lý hàng nghìn dòng trong chưa đầy 1 phút, hệ thống tiết kiệm đáng kể thời gian và công sức, đồng thời đảm bảo tính chính xác và truy vết cho dữ liệu đầu ra.
