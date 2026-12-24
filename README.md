# 📸 Tuicam — Android Camera App Powered by Rust & Custom AI / Tuicam — Ứng dụng Camera Android với Lõi Xử Lý Ảnh Rust & AI Tùy Chỉnh

Tuicam is an open-source Android camera application that combines a sleek Kotlin / Jetpack Compose UI with native image-processing power written in Rust (libtuicam_core.so) and a custom AI Engine (ONNX Runtime)./ Tuicam là ứng dụng camera mã nguồn mở dành cho Android, kết hợp giao diện Kotlin / Jetpack Compose mượt mà với sức mạnh xử lý hình ảnh cấp độ native từ Rust (libtuicam_core.so) và engine AI (ONNX Runtime).

If you are looking for a camera app focused on raw image quality, high processing speed without Dalvik/ART bottlenecks, and deep customization from algorithms to watermarks, Tuicam is built for you.
Nếu bạn đang tìm kiếm một ứng dụng camera tối ưu chất lượng ảnh gốc, tốc độ xử lý cao không bị giới hạn bởi máy ảo Java và hỗ trợ tùy biến sâu từ thuật toán đến watermark, Tuicam sinh ra để dành cho bạn.

✨ Key Highlights / Điểm Nổi Bật Đáng Chú Ý


🦀 Rust Native Core Power / Sức Mạnh Lõi Rust Native (tuicam-core)

Instead of relying on traditional Java/Kotlin image pipelines, all heavy computational algorithms run directly at the native layer via JNI (com.tuicam.app.NativeLib), supporting 3 major ABIs: arm64-v8a, armeabi-v7a, and x86_64. / Thay vì xử lý ảnh trên tầng Java/Kotlin truyền thống, toàn bộ pipeline thuật toán nặng đều chạy trực tiếp dưới tầng native qua giao tiếp JNI (com.tuicam.app.NativeLib), hỗ trợ đầy đủ 3 kiến trúc phổ biến: arm64-v8a, armeabi-v7a và x86_64.

• Real-time Quality Analysis (nativeAnalyzeFrame): Instantly measures sharpness (Laplacian variance), noise levels, exposure, blur, glare, and red-eyes directly from CameraX preview frames./ Phân tích chất lượng thời gian thực: Đo lường tức thì độ sắc nét (Laplacian variance), mức nhiễu, độ phơi sáng, điểm mờ, điểm lóa và mắt đỏ ngay trên luồng preview của CameraX.

• Multi-stage Post-processing Pipeline (nativeProcessCapture): Features spatial denoising (Bilateral / Non-local means), Unsharp Mask sharpening, local HDR tone-mapping, red-eye removal, highlight glare recovery, and motion deblurring (Wiener / Richardson-Lucy)./ Pipeline hậu kỳ đa tầng: Tích hợp khử nhiễu không gian, làm nét Unsharp Mask, mở rộng dải động cục bộ (HDR tone-mapping), khử mắt đỏ, phục hồi vùng cháy sáng và khử mờ chuyển động.

• 4 Flexible Optimization Levels: Switch effortlessly between Off, Light, Balanced, and Max, or override individual modules on the fly./ 4 mức tối ưu linh hoạt: Chuyển đổi nhanh giữa Off, Light, Balanced và Max hoặc tùy chỉnh bật/tắt từng thuật toán riêng lẻ.

🤖 Custom AI Engine (ONNX) & Smart Beauty / AI Tùy Chỉnh & Làm Đẹp Thông Minh

• Custom ONNX Model Support: Easily integrate your own enhancement neural networks (Super-Resolution, Denoise, Enhance) by dropping an .onnx file into models/ and building with --features ai. Automatically falls back to the classic Rust pipeline if no model is loaded.
Hỗ trợ model ONNX riêng: Dễ dàng tích hợp mạng nơ-ron tăng cường ảnh bằng cách đặt file .onnx vào thư mục models/ và biên dịch với cờ --features ai. Tự động quay về pipeline Rust cổ điển nếu chưa nạp model.

• Face Detection & 4-Level Beauty (nativeApplyBeauty): Powered by offline/bundled ML Kit Face Detection for real-time face tracking. Rust's edge-preserving smoothing and midtone gamma lift enhance portraits naturally without blurring the background.
Nhận diện khuôn mặt & Beauty 4 mức: Tích hợp sẵn ML Kit Face Detection (offline) giúp khoanh vùng khuôn mặt theo thời gian thực. Thuật toán của Rust giúp làm mịn da, bảo vệ chi tiết cạnh và nâng sáng midtones tự nhiên mà không làm bệt khung cảnh xung quanh.

🎨 Pro Watermarking for Photos & Videos / Watermark Chuyên Nghiệp Cho Ảnh & Video

Unlike temporary preview overlays, Tuicam renders watermarks directly into image and video pixels using Canvas with rich customization:
Khác với các lớp phủ tạm thời, Tuicam vẽ watermark trực tiếp vào pixel bằng Canvas với khả năng tùy biến toàn diện:

• Smart & Custom Metadata: Supports custom text (up to 60 chars), localized timestamps (English / Vietnamese / ISO), 6-decimal GPS coordinates, and automatic reverse geocoding for administrative addresses via Android Geocoder.
Thông tin tự động & cá nhân hóa: Hỗ trợ dòng chữ tùy chỉnh (tối đa 60 ký tự), ngày giờ đa ngôn ngữ (Tiếng Anh / Tiếng Việt / ISO), tọa độ GPS chính xác 6 chữ số thập phân và tự động dịch ngược địa danh hành chính qua Geocoder.

• Custom PNG Logo Overlay: Adjust logo size (8% – 32%), pick any of the 4 corners, and let Tuicam automatically shift the logo to avoid overlapping with watermark text.
Chèn Logo PNG cá nhân: Tùy chỉnh kích thước (8% – 32%), chọn 4 góc hiển thị và tự động né góc nếu trùng vị trí với khối chữ watermark.

• 3-Tier Fallback Video Watermarking: Stamps videos post-recording using hardware-accelerated EGL/GL Surface, falls back to CPU Bitmap processing if needed, and always preserves the original MP4 file if encoding fails.
Watermark cho Video (3 tầng dự phòng): Đóng dấu trực tiếp lên video sau khi quay thông qua tăng tốc phần cứng EGL/GL Surface, tự động chuyển sang CPU Bitmap nếu thiết bị không tương thích và luôn bảo toàn file MP4 gốc nếu gặp sự cố.

🎥 Complete Capture Experience / Trải Nghiệm Chụp & Quay Toàn Diện

• Multi-Resolution Video Recording: Quick chips to switch between SD 480p, HD 720p, FHD 1080p, and UHD 2160p (dynamically filtered by device hardware support).
Quay Video đa độ phân giải: Tùy chọn nhanh các mức chất lượng SD 480p, HD 720p, FHD 1080p và UHD 2160p (tự động nhận diện phần cứng hỗ trợ của máy).
• Intuitive Lens Controls: Smooth pinch-to-zoom + slider, tap-to-focus, long-press AF/AE lock, Flash toggle (OFF / AUTO / ON), and shutter sound toggle.
Kiểm soát ống kính trực quan: Pinch-to-zoom mượt mà kết hợp thanh trượt, chạm lấy nét, nhấn giữ khóa nét/phơi sáng (AF/AE Lock), xoay vòng chế độ Flash và bật/tắt âm thanh màn trập.

• Built-in Smart Gallery & Bilingual UI: Auto-refreshing media grid via ContentObserver, OOM-safe horizontal swipe pager, system viewer integration, and instant switching between English and Vietnamese.
Thư viện thông minh & Đa ngôn ngữ: Tự động cập nhật ảnh/video mới nhất theo thời gian thực, trình xem vuốt ngang chống tràn bộ nhớ và chuyển đổi tức thì giữa Tiếng Anh và Tiếng Việt.

download

https://github.com/dinoking-iot/Tuicam/releases/tag/Tuicam1.5.2

If you find this project useful, please give it a Star ⭐ to support future updates!
Nếu thấy dự án hữu ích, đừng quên nhấn Star ⭐ để ủng hộ tác giả tiếp tục phát triển thêm nhiều tính năng mới!
