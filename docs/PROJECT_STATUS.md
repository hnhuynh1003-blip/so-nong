# SN-001 — Project initialization

2026-12-06. Chủ dự án đã tạo repository public và yêu cầu Master Control thêm hồ sơ nền tảng. Owner đang chuẩn bị Firebase riêng.

- Repository: hnhuynh1003-blip/so-nong, branch main. Initial parent: 94a299b7164e264429fc23f3af2a85dfc624bfc0.
- Phạm vi SN-001: README, thông báo bản quyền, ghi công, nền tảng sản phẩm, baseline thiết kế, guardrails, Design Mirror và .gitignore.
- Gói VT-01-R2 đã duyệt làm nền tảng; manifest 38/38 khớp. Xem docs/design/VISUAL_BASELINE.md.
- Chưa có source/runtime, dependency, CI, cấu hình Firebase hoặc deploy; chưa kiểm thử chức năng.
- Hosting: chờ xác nhận project ID và site URL của Owner, không giả định đã tồn tại.
- Public là trạng thái tạm thời; chuyển private khi Owner quyết định, sau khi kiểm tra quy trình CI/Hosting. Không tuyên bố thu hồi bản sao public.

## Next gates (đề xuất)
SN-002: Design Studio hoàn thiện token, component spec và asset production, Owner duyệt.
SN-003: lệnh Engineering riêng, chốt stack và cô lập dữ liệu; triển khai Home trước.
SN-004: lệnh web preview riêng, Design Mirror và kiểm thử trên điện thoại.
Các phân hệ cân, offline/lưu bền vững, backup/restore và phát hành sử dụng thật cần các gate nghiệp vụ tương ứng. VT-02 đã loại bỏ; giữ nguyên ID các Visual Target.

Dừng ở SN-001 documentation foundation, chờ xác nhận môi trường và đặc tả. Không sửa app cũ.
