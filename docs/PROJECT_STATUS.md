# SN-001 — Project initialization

2026-12-06. Chủ dự án đã tạo repository public và yêu cầu Master Control thêm hồ sơ nền tảng. Owner đã tạo Firebase Project riêng theo ảnh Project settings.

- Repository: hnhuynh1003-blip/so-nong, branch main. Initial parent: 94a299b7164e264429fc23f3af2a85dfc624bfc0.
- Phạm vi SN-001: README, thông báo bản quyền, ghi công, nền tảng sản phẩm, baseline thiết kế, guardrails, Design Mirror và .gitignore.
- Gói VT-01-R2 đã duyệt làm nền tảng; manifest 38/38 khớp. Xem docs/design/VISUAL_BASELINE.md.
- Chưa có source/runtime, dependency, CI, cấu hình Firebase hoặc deploy; chưa kiểm thử chức năng.
- Firebase: Project ID `so-nong`; display name `so-nong-dudu`, ghi nhận từ ảnh Project settings do Owner gửi ngày 2026-12-06. Hosting mặc định dự kiến `https://so-nong.web.app`; chưa kiểm chứng site, gói Spark, quyền deploy hoặc bản phát hành. Không lưu project number hay thông tin xác thực trong repo.
- Public là trạng thái tạm thời; chuyển private khi Owner quyết định, sau khi kiểm tra quy trình CI/Hosting. Không tuyên bố thu hồi bản sao public.

## Next gates (đề xuất)
SN-002: Design Studio hoàn thiện token, component spec và asset production, Owner duyệt.
SN-003: lệnh Engineering riêng, chốt stack và cô lập dữ liệu; triển khai Home trước.
SN-004: lệnh web preview riêng, Design Mirror và kiểm thử trên điện thoại.
Các phân hệ cân, offline/lưu bền vững, backup/restore và phát hành sử dụng thật cần các gate nghiệp vụ tương ứng. VT-02 đã loại bỏ; giữ nguyên ID các Visual Target.

SN-001: hồ sơ nền tảng và Project ID đã ghi nhận. Hosting readiness chưa kiểm chứng; tiếp tục SN-002 theo lệnh điều phối riêng. Không sửa app cũ.
