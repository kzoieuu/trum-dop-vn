# BÁO CÁO NHÓM — Dự án cuối kì
**Tên file nộp:** 12.1_TrumDopVN  
**Lớp:** 12.1 | **Nhóm:** Trùm Đớp VN  
**Link website:** https://trum-dop-vn.onrender.com  
**Link mã nguồn:** https://github.com/kzoieuu/trum-dop-vn  

---

## a) Tính năng điểm nhấn

**Tên tính năng:** AI Tóm tắt đánh giá quán ăn

**Mô tả ngắn:**  
Hệ thống tự động gọi OpenAI API (ChatGPT - gpt-4o-mini) để phân tích toàn bộ đánh giá của khách hàng và tóm tắt thành 2 mục: điểm khen (✅) và điểm chê (⚠️). Kết quả hiển thị ngay trên trang chi tiết quán, được lưu cache vào SQLite để tiết kiệm chi phí API.

**Vì sao khác biệt so với website tương tự:**  
Các website như Foody, Google Maps chỉ hiển thị danh sách đánh giá thô, người dùng phải tự đọc hàng chục nhận xét. Trùm Đớp VN dùng AI tự động rút ra điểm khen/chê chỉ trong vài giây, giúp người dùng quyết định nhanh hơn mà không cần đọc từng bình luận.

---

## b) Bảng phân công

| Họ và tên | Trang / Tính năng đã làm |
|---|---|
| Nguyễn Thành Ngọc Hân | Trang chủ (bố cục, ô tìm kiếm, lọc nhanh, hộp gợi ý cá nhân) |
| Huỳnh Quốc Nam Phương | Trang danh sách quán (/restaurants) + bộ lọc loại món, mức giá, khu vực |
| Đỗ Bội Di | Trang chi tiết quán (/restaurants/<id>): ảnh, menu, địa chỉ, giờ mở cửa |
| Nguyễn Quỳnh Anh | Tính năng đánh giá & xếp hạng (F2): viết đánh giá, biểu đồ sao |
| Mai Ánh Phương | Tính năng đăng nhập / đăng ký / hồ sơ cá nhân (F9) |
| Nguyễn Phạm Dương Anh | Vòng quay "Hôm nay ăn gì?" (F7) + Bản đồ ẩm thực (F8) |
| Nguyễn Nhật Khoa | Deploy lên Render, cấu hình GitHub, tích hợp Google Maps (F3), seed dữ liệu |

---

## c) Prompt log (ít nhất 10 prompt tiêu biểu)

| # | Prompt (câu hỏi nhóm đã hỏi AI) | Kết quả AI trả về | Nhóm đã sửa gì |
|---|---|---|---|
| 1 | "triển khai dự án này" (gửi kèm file product.md) | AI tạo toàn bộ cấu trúc thư mục, Flask app, base.html, style.css và các trang trống | Nhóm chạy thử, xác nhận menu và bố cục |
| 2 | "tích hợp những mục bị thiếu vào phần hiển thị của trang chủ" | AI thêm section Khám phá, Đặt bàn, Ưu đãi vào trang chủ, menu scroll xuống section | Nhóm giữ nguyên |
| 3 | "oki" (xác nhận làm F4 danh sách quán) | AI viết route lấy dữ liệu từ SQLite, template hiển thị thẻ quán với tên, sao, khu vực | Nhóm chạy thử thấy đúng |
| 4 | "okay — làm hết đi" (sau khi xong F2, F5) | AI hoàn thiện F2 đánh giá, F5 gợi ý cá nhân, F7 vòng quay, F8 bản đồ cùng lúc | Nhóm test từng tính năng |
| 5 | "xoay cái mũi tên trên vòng quay để đầu nhọn quay vào trong" | AI sửa code canvas JavaScript, đổi hướng tam giác kim chỉ | Nhóm xác nhận kim chỉ đúng hướng |
| 6 | "khi tôi đưa chuột đến phần đánh giá ngôi sao nó tự zoom lên khiến việc đánh giá khó thao tác" | AI xóa CSS `transform: scale(1.2)` khỏi `.star-btn:hover` | Nhóm test lại thấy mượt hơn |
| 7 | "1. Lúc search tên món ăn nhấn vô phần kính lúp kh hoạt động, 2. không nhấn vô được để chọn khu vực, 3. phần tìm kiếm nhấn vô không chạy ra món, 4. ví dụ quay ra món xôi phần thì gợi ý quán ăn không hề liên quan đến món" | AI sửa 4 lỗi: form tìm kiếm, link khu vực, tìm theo từ khóa, map món → loại quán | Nhóm test lại 4 lỗi đều đã sửa |
| 8 | "deploy thật đi" | AI tạo render.yaml, gunicorn_config.py, hướng dẫn từng bước deploy lên Render | Nhóm làm theo, gặp lỗi database → AI sửa thêm auto seed |
| 9 | "Đọc .kiro/steering/product.md để hiểu website hiện tại. Tạo spec cho tính năng điểm nhấn mới: AI tóm tắt đánh giá" | AI tạo 3 file requirements.md, design.md, tasks.md với 14 task và phân công 7 thành viên | Nhóm điều chỉnh thứ tự phân công task |
| 10 | "sao không có quán nào hết" (sau khi deploy lên Render) | AI phát hiện Render dùng ephemeral filesystem, thêm code auto seed khi khởi động | Nhóm push lại, web hiện đủ 26 quán |

---

## d) Phản tư cá nhân

> Mỗi bạn viết 3–5 dòng thật của mình: AI giúp được gì, AI sai ở đâu, em sửa thế nào.

**Nguyễn Thành Ngọc Hân:**  
_(viết 3–5 dòng)_

**Huỳnh Quốc Nam Phương:**  
_(viết 3–5 dòng)_

**Đỗ Bội Di:**  
_(viết 3–5 dòng)_

**Nguyễn Quỳnh Anh:**  
_(viết 3–5 dòng)_

**Mai Ánh Phương:**  
_(viết 3–5 dòng)_

**Nguyễn Phạm Dương Anh:**  
_(viết 3–5 dòng)_

**Nguyễn Nhật Khoa:**  
_(viết 3–5 dòng)_

---

## e) Bảng kiểm thử (lớp 12 — ít nhất 10 trường hợp)

| # | Thao tác | Kết quả mong đợi | Kết quả thực tế | Đạt/Không đạt |
|---|---|---|---|---|
| 1 | Vào trang chủ https://trum-dop-vn.onrender.com | Hiển thị danh sách quán, đủ tên + sao + khu vực, số địa điểm đúng | Hiển thị 26 địa điểm, đủ thông tin | ✅ Đạt |
| 2 | Gõ "phở" vào ô tìm kiếm, bấm Tìm kiếm | Hiện các quán có từ "phở" trong tên hoặc loại món | Hiện đúng các quán phở | ✅ Đạt |
| 3 | Vào /restaurants, tick "Hải sản", bấm Áp dụng bộ lọc | Chỉ hiện quán loại Hải sản | Lọc đúng chỉ còn quán hải sản | ✅ Đạt |
| 4 | Tick "Bình dân" trong mức giá, bấm Áp dụng | Chỉ hiện quán Bình dân | Lọc đúng | ✅ Đạt |
| 5 | Bấm vào thẻ quán "Phở Lệ" | Chuyển đến /restaurants/1, hiện đúng thông tin Phở Lệ | Hiện đúng tên, địa chỉ, menu, đánh giá | ✅ Đạt |
| 6 | Bấm "Chỉ đường trên Google Maps" trong trang chi tiết | Mở tab mới Google Maps đúng địa chỉ quán | Mở đúng địa chỉ trên Maps | ✅ Đạt |
| 7 | Đăng ký tài khoản mới với email hợp lệ | Tạo tài khoản thành công, hiện thông báo xanh | Hiện "Đăng ký thành công! Hãy đăng nhập" | ✅ Đạt |
| 8 | Đăng nhập sai mật khẩu | Hiện thông báo lỗi đỏ | Hiện "Tên đăng nhập hoặc mật khẩu không đúng" | ✅ Đạt |
| 9 | Đăng nhập đúng tài khoản | Navbar hiện tên người dùng thay nút Đăng nhập | Hiện avatar + tên đúng | ✅ Đạt |
| 10 | Vào /spin, chọn "Ăn sáng", bấm QUAY! | Vòng quay xoay và dừng ở một món ngẫu nhiên, hiện gợi ý quán phù hợp | Vòng quay chạy, dừng đúng, gợi ý quán theo loại món | ✅ Đạt |
| 11 | Viết đánh giá quán (đã đăng nhập), chọn 5 sao, gõ nội dung, bấm Gửi | Đánh giá lưu và hiện ngay, điểm trung bình cập nhật | Đánh giá hiện ngay sau khi gửi | ✅ Đạt |
| 12 | Vào /map (Bản đồ ẩm thực) | Hiện bản đồ với ghim quán và bảng chú thích 3 loại ghim | Hiện đúng ghim và chú thích | ✅ Đạt |
