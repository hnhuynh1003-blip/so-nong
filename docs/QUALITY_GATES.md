# Quality gates — DUDU Design Mirror

Áp dụng DUDU Product Design / Design Mirror tại revision bac0a8195e04119e589e8e0d063929aef7e66a08:
https://github.com/hnhuynh1003-blip/dudu-skills/blob/bac0a8195e04119e589e8e0d063929aef7e66a08/skills/dudu-product-design/references/design-mirror.md

Trước mỗi bàn giao UI: đối chiếu ảnh/target thực với baseline, thử tác vụ và đường phục hồi, kiểm tra typography tiếng Việt, mật độ, tương phản, responsive, focus và trạng thái nghiệp vụ. Với ảnh tĩnh, chỉ review thị giác, không báo chức năng PASS. Với runtime, xem render thực và kiểm thử hành vi ở viewport mục tiêu. Phân loại P0 (mất dữ liệu/an toàn), P1 (tắc nghiệp vụ/trạng thái gây hiểu nhầm), P2 (UX đáng kể), P3 (chi tiết hoàn thiện). Sửa phạm vi được phép, kiểm tra lại; bàn giao trước/sau, SHA, viewport, trạng thái, lỗi còn lại và NOT TESTED.

Tách Author self-review, Independent QA và Owner Acceptance. Không cài Impeccable CLI/detector/hook khi chưa có lệnh. Owner duyệt đặc tả trước Engineering, duyệt phát hành riêng. P0/P1 chưa xử lý là blocker của phạm vi bị ảnh hưởng. Không dùng dữ liệu thật trong ảnh hoặc evidence public.
