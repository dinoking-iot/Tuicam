# 📸 Tuicam — Next-Gen Rust & AI Android Camera / Tuicam — Ứng dụng Camera Android thế hệ mới kết hợp lõi Rust & AI

---

Tuicam is an open-source Android camera application built for uncompromising photo and video quality. Combining a blazing-fast Rust native core, a modern Kotlin & Jetpack Compose UI, and customizable ONNX AI enhancement, Tuicam delivers pro-grade computational photography right in your pocket.
Tuicam là ứng dụng camera Android mã nguồn mở được thiết kế chuyên biệt cho chất lượng hình ảnh và video vượt trội. Kết hợp lõi xử lý native viết bằng Rust siêu tốc, giao diện Kotlin & Jetpack Compose hiện đại cùng công nghệ AI (ONNX) tùy biến, Tuicam mang sức mạnh nhiếp ảnh điện toán chuyên nghiệp đến ngay trên thiết bị của bạn.

---

✨ Key Features / Tính năng nổi bật

---

🦀 Blazing-Fast Rust Image Pipeline / Lõi xử lý ảnh Rust siêu tốc

• All heavy image processing runs natively via libtuicam_core.so, bypassing Dalvik/ART bottlenecks with full support for arm64-v8a, armeabi-v7a, and x86_64.
• Toàn bộ tác vụ xử lý nặng chạy trực tiếp trên mã máy qua thư viện libtuicam_core.so, loại bỏ giới hạn của máy ảo Dalvik/ART, hỗ trợ đa kiến trúc arm64-v8a, armeabi-v7a và x86_64.

• Real-time frame quality analysis (sharpness, noise, exposure, blur, glare) paired with classical algorithms: Denoise, Unsharp Mask, Local HDR, Red-Eye removal, De-glare, Motion Deblur, and Smart JPEG compression.
• Phân tích chất lượng khung hình theo thời gian thực (độ nét, nhiễu, phơi sáng, độ mờ, lóa) kết hợp bộ lọc xử lý toàn diện: Khử nhiễu, Làm nét, HDR cục bộ, Khử mắt đỏ, Khử lóa, Khử mờ chuyển động và nén JPEG thông minh.

🧠 Custom ONNX AI & Smart Beauty / AI ONNX tùy biến & Làm đẹp thông minh
• Drop your own .onnx neural network model into models/ and compile with --features ai for super-resolution and AI image enhancement (with automatic fallback to the classical pipeline).
• Dễ dàng tích hợp mô hình mạng nơ-ron .onnx cá nhân vào thư mục models/ và biên dịch với cờ --features ai để nâng cấp độ phân giải và tăng cường ảnh bằng AI (tự động dự phòng về bộ lọc cổ điển nếu chưa tải model).

• Bundled ML Kit Face Detection with 4-level Rust-powered Beauty mode (Off, Light, Balanced, Max) that smooths skin naturally while preserving sharp edges.
• Tích hợp sẵn ML Kit nhận diện khuôn mặt cùng chế độ làm đẹp 4 mức xử lý bằng Rust (Tắt, Nhẹ, Cân bằng, Tối đa), giúp làm mịn da tự nhiên mà vẫn giữ trọn chi tiết cạnh.

🎬 Real-Time OpenGL Video Watermark / Ghi hình & Đóng dấu Video thời gian thực

• Record crisp videos from SD 480p up to UHD 2160p with seamless switching between CameraX Recorder and a custom Camera2 + OpenGL ES + MediaCodec real-time pipeline.
• Quay video sắc nét từ SD 480p đến UHD 2160p, tự động chuyển đổi linh hoạt giữa CameraX Recorder và hệ thống Camera2 + OpenGL ES + MediaCodec thời gian thực.

• Burn multi-line watermarks directly into video frames during recording with live transparent preview, synchronized AAC audio, and multi-tier fallback protection.
• Đóng dấu watermark nhiều dòng trực tiếp lên khung hình ngay khi đang quay với lớp xem trước trong suốt, âm thanh AAC đồng bộ và cơ chế dự phòng đa tầng an toàn tuyệt đối.

🖋️ Artistic Watermarks, Geolocation & Custom Logos / Watermark nghệ thuật, Địa danh & Logo cá nhân

• Personalize every shot with up to 6 structured watermark lines: Artistic signature text (Cursive, Bold, Italic in multiple colors), custom user notes, credits, GPS coordinates, automatic reverse-geocoded street/district locality, and localized timestamps.
• Cá nhân hóa từng bức ảnh với tối đa 6 dòng watermark khoa học: Chữ ký nghệ thuật (Chữ viết tay, In đậm, In nghiêng với nhiều màu sắc), ghi chú tùy chỉnh, thông tin tác giả, tọa độ GPS, tự động dịch tên địa danh hành chính và ngày giờ theo ngôn ngữ máy.

• Overlay your own custom PNG logo on photos with adjustable sizing (8%–32%) and smart corner-avoidance so text and graphics never overlap.
• Chèn logo PNG cá nhân lên ảnh tĩnh với thanh chỉnh kích thước (8%–32%) và thuật toán tự động né góc chữ, đảm bảo bố cục luôn hài hòa.

📷 Pro Camera Controls & Built-in Gallery / Điều khiển chuyên nghiệp & Thư viện tích hợp
• Pinch-to-zoom, smooth zoom slider, tap-to-focus with AF/AE lock, flash modes, shutter sound toggle, and staged lens-switching resilience for legacy/limited front cameras.
• Phóng to thu nhỏ đa điểm, thanh trượt zoom mượt mà, chạm lấy nét kèm khóa sáng/nét AF/AE, tùy chỉnh đèn flash, bật/tắt tiếng màn trập và cơ chế chuyển đổi camera trước/sau đa bậc tương thích mọi dòng máy.

• Built-in swipeable media gallery with auto-refresh observers, system gallery integration, bilingual English / Vietnamese UI, and one-click JSON backup & restore (including Base64 logo embedding).
• Tích hợp trình xem ảnh/video vuốt ngang tự động cập nhật, ưu tiên mở bằng thư viện hệ thống, giao diện song ngữ Anh / Việt và tính năng sao lưu / khôi phục cấu hình JSON một chạm (nhúng sẵn cả logo Base64).

---

🎨 Credits & Community / Tác giả & Cộng đồng

• Design & Concept / Thiết kế & Ý tưởng: dinoking
• Community / Cộng đồng: facebook.com
⭐ If you find Tuicam useful, give this repository a star to support open-source mobile photography! / Nếu bạn thấy Tuicam hữu ích, hãy tặng dự án một ngôi sao (Star) để ủng hộ nhiếp ảnh di động mã nguồn mở nhé!

---

download

https://github.com/dinoking-iot/Tuicam/releases/tag/Tuicam1.8.0

---

![Mô tả ảnh](tuicam1.png)
![Mô tả ảnh](tuicam2.png)
![Mô tả ảnh](tuicam3.png)
![Mô tả ảnh](tuicam4.png)
