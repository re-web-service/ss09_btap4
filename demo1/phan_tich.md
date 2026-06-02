# Phân tích: Sự khác biệt về cấu hình Logging giữa môi trường Dev và Prod

Việc tách biệt chiến lược ghi log giữa môi trường Phát triển (Dev) và Vận hành (Prod) là bắt buộc vì mục đích sử dụng và hạ tầng của hai môi trường này hoàn toàn khác nhau:

| Tiêu chí | Môi trường Dev (Development) | Môi trường Prod (Production) |
| :--- | :--- | :--- |
| **Mục đích chính** | Phục vụ Debug, theo dõi luồng đi của code luân phiên, sửa lỗi nhanh khi viết tính năng mới. | Giám sát trạng thái hệ thống, phục vụ hậu kiểm (Auditing), điều tra nguyên nhân sự cố sau khi đã xảy ra. |
| **Vị trí lưu trữ** | **Console (Stdout):** Tiện lợi, đập ngay vào mắt Dev khi chạy ứng dụng trên IDE (IntelliJ, Eclipse). Không cần lưu file vì tắt máy là hết phiên làm việc. | **Rolling File (Ổ đĩa):** Lưu trữ cố định vào file để tránh mất mát dữ liệu khi restart app. Đồng thời cho phép các công cụ (như ELK, Filebeat) thu thập về kho log tập trung. |
| **Mức độ chi tiết (Log Level)** | **DEBUG hoặc TRACE:** Ghi lại mọi thông tin chi tiết nhất (câu lệnh SQL, dữ liệu request/response...) để dễ tìm ra bug. | **INFO trở lên (INFO, WARN, ERROR):** Chỉ ghi nhận các mốc sự kiện quan trọng và lỗi. Tắt DEBUG để tiết kiệm tài nguyên CPU, băng thông I/O và dung lượng ổ cứng. |
| **Chiến lược dọn dẹp** | Không cần quản lý. | **Rotation (Cắt/Nén file):** Bắt buộc phải có cơ chế giới hạn dung lượng (ví dụ: 10MB/file) và thời gian lưu trữ (ví dụ: 30 ngày) kèm nén `.gz` để tránh việc file log phình to vô hạn làm cạn kiệt ổ cứng (Disk Full) gây sập server. |