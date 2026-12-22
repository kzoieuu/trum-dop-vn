# 🍜 Trùm Đớp VN

> Website khám phá và chọn quán ăn tại TP. Hồ Chí Minh

**Link website:** https://trum-dop-vn.onrender.com  
**Lớp:** 12.1 | **Nhóm:** Trùm Đớp VN

---

## 📖 Website là gì?

Trùm Đớp VN giúp người dùng tìm quán ăn phù hợp tại TP. Hồ Chí Minh theo loại món, mức giá và khu vực. Người dùng có thể xem thông tin chi tiết, đánh giá quán, dùng vòng quay để quyết định ăn gì, và nhận gợi ý cá nhân dựa trên sở thích.

---

## 👤 Dành cho ai?

Người đang phân vân không biết hôm nay ăn gì, muốn tìm quán ngon nhanh mà không mất thời gian lướt mạng.

---

## 🚀 Cách dùng

1. Truy cập **https://trum-dop-vn.onrender.com**
2. Dùng ô tìm kiếm hoặc bộ lọc để tìm quán theo loại món, mức giá, khu vực
3. Bấm vào thẻ quán để xem chi tiết: menu, giờ mở cửa, đánh giá, chỉ đường
4. Dùng **Vòng quay** nếu không biết ăn gì
5. **Đăng ký / Đăng nhập** để lưu sở thích và nhận gợi ý cá nhân

---

## ✨ Tính năng điểm nhấn: AI Tóm tắt đánh giá

Hệ thống tự động gọi **OpenAI API (ChatGPT)** để phân tích toàn bộ đánh giá của khách hàng và tóm tắt thành 2 mục ngắn gọn:
- ✅ **Điểm khen:** những gì khách hàng thích
- ⚠️ **Điểm chê:** những gì khách hàng chưa hài lòng

Kết quả được lưu cache vào SQLite, chỉ gọi API khi có đánh giá mới — tiết kiệm chi phí.  
Người dùng có thể bấm **"🔄 Làm mới"** để cập nhật tóm tắt bất cứ lúc nào.

**Khác biệt so với website tương tự:** Các website như Foody, Google Maps chỉ hiển thị danh sách đánh giá thô. Trùm Đớp VN dùng AI tự động rút ra điểm khen/chê, giúp người dùng quyết định trong vài giây mà không cần đọc hàng chục nhận xét.

---

## ⚙️ Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Backend | Python 3.11 + Flask 3.0 |
| Giao diện | HTML, CSS, JavaScript (Vanilla) |
| Database | SQLite (module `sqlite3`) |
| Font | Nunito (Google Fonts) |
| AI | OpenAI API — model `gpt-4o-mini` |
| Deploy | Render.com |
| Quản lý code | GitHub |

---

## 👥 Thành viên nhóm

| Họ và tên | Task phụ trách |
|---|---|
| Nguyễn Thành Ngọc Hân | Task 01, Task 02 — Lấy khóa API, tạo bảng database |
| Huỳnh Quốc Nam Phương | Task 03, Task 04 — Viết logic gọi API, thêm route Flask |
| Đỗ Bội Di | Task 05, Task 06 — Xử lý lỗi API, thêm khung HTML |
| Nguyễn Quỳnh Anh | Task 07, Task 08 — Viết CSS, viết JS hiển thị kết quả |
| Mai Ánh Phương | Task 09, Task 10 — Hiển thị loading/lỗi, nút làm mới |
| Nguyễn Phạm Dương Anh | Task 11, Task 12 — Kiểm thử tích hợp, kiểm tra bảo mật |
| Nguyễn Nhật Khoa | Task 13, Task 14 — Kiểm thử đa thiết bị, deploy Render |

---

## 📁 Cấu trúc thư mục

```
trum-dop-vn/
├── docs/
│   └── specs/
│       ├── requirements.md   # Yêu cầu tính năng AI
│       ├── design.md         # Thiết kế kỹ thuật
│       └── tasks.md          # Phân công công việc
├── templates/                # Giao diện HTML
├── static/
│   ├── css/style.css
│   └── js/main.js
├── app.py                    # Flask routes
├── database.py               # Khởi tạo SQLite
├── seed.py                   # Dữ liệu mẫu
├── ai_summary.py             # Logic gọi OpenAI API
├── requirements.txt
├── .env.example              # Mẫu biến môi trường
└── README.md
```

---

## 🔧 Cài đặt và chạy local

```bash
# 1. Clone repo
git clone https://github.com/kzoieuu/trum-dop-vn.git
cd trum-dop-vn

# 2. Tạo môi trường ảo
python -m venv venv
venv\Scripts\activate      # Windows
source venv/bin/activate   # Mac/Linux

# 3. Cài thư viện
pip install -r requirements.txt

# 4. Tạo file .env
cp .env.example .env
# Điền SECRET_KEY và OPENAI_API_KEY vào .env

# 5. Nạp dữ liệu mẫu
python seed.py

# 6. Chạy server
python app.py
```

Mở trình duyệt tại **http://127.0.0.1:5000**
