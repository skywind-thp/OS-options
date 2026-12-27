# Hướng dẫn review cho GitHub Copilot (`skywind-thp/OS-options`)

Repository hiện đang ở giai đoạn khởi tạo (chưa có mã nguồn).

## Trọng tâm khi review PR
1. **Lỗi logic, edge case và hồi quy** ảnh hưởng luồng xử lý chính hoặc cấu hình hệ thống.
2. **Bảo mật**: kiểm tra xác thực, phân quyền, validation đầu vào, tránh command injection / path traversal, và không lộ secret/token.
3. **Tính tương thích và dễ bảo trì**: giữ thay đổi tối giản, kèm kiểm thử hoặc bước kiểm chứng phù hợp khi thêm mã nguồn mới.
4. **Hạn chế góp ý hình thức lặt vặt**: chỉ nêu vấn đề thực sự kèm mức độ (`Critical` / `Medium` / `Minor`), vị trí file/dòng và đề xuất sửa ngắn gọn.
5. Ưu tiên phản hồi ngắn gọn bằng **tiếng Việt**.
