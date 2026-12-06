# Ranh giới kỹ thuật và an toàn dữ liệu

## Môi trường
- Repository duy nhất cho sản phẩm mới: hnhuynh1003-blip/so-nong.
- Sổ Nông Dân/Cân Lúa (so-nong-dan): không truy cập dữ liệu, không sửa source, ref, hosting, service worker hoặc cấu hình. Không nhập/migrate dữ liệu cũ nếu chưa được Owner cấp quyền riêng.
- Owner đang tạo Firebase Project riêng. Hosting origin HTTPS mới phải khác origin app cũ. Project ID/URL chưa xác minh; không dùng project cũ.
- Namespace IndexedDB, cache, service worker, backup format và app identity độc lập; tên sonong-local-v1 mới là đề xuất, chưa là hợp đồng lưu trữ. Không dùng thao tác clear storage chung.
- Ưu tiên local-first/offline. Chưa cấp phép Firestore, Auth, đồng bộ cloud, dịch vụ tính phí hay thay đổi billing; Firebase Hosting là định hướng, không mặc định bật database.
- Stack và định danh chưa khóa. Trình chứng minh cô lập dữ liệu trước triển khai.

## Dữ liệu và bảo mật
Không commit dữ liệu cân thật, backup, thông tin gia đình, khóa dịch vụ, token hoặc secrets. .gitignore chỉ hỗ trợ phòng ngừa, không bảo đảm chống rò rỉ. Chỉ dùng fixture giả lập đã đánh dấu. Không công khai ảnh gốc/gói bàn giao. Kiểm tra quyền tài nguyên và dependencies.

## Hành vi bắt buộc khi có triển khai
Trạng thái lưu/offline phải phản ánh trạng thái thực; không dùng số hardcode từ mockup cho dữ liệu thực. Lưu bền vững, chống ghi trùng, chỉnh sửa/hoàn tác và resume đúng phiên cần đặc tả, test riêng. Quay lại Home không tự kết thúc hoặc mất phiên. Backup/restore có kiểm thử độc lập trước dùng dữ liệu thật.

## Thẩm quyền
SN-001 chỉ là khởi tạo tài liệu. Mọi source, phụ thuộc, workflow triển khai, deploy, chuyển visibility và tích hợp dữ liệu phải theo lệnh riêng. Không force push hoặc tự nghiệm thu. Không coi UI mockup là test chức năng.
