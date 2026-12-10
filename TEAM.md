# TEAM · Track 5 · Day 09

- **Tên nhóm** BaChiEm
- **Lớp** L3
- **Nhóm đọc chéo sổ đăng ký AI của chúng tôi**: Nhóm onlyVSF

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 9 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @nguyenkhoinguyen07122005-cpu | Nguyễn Khôi Nguyên | 2A202603453 | Mạch 1: ba chu trình (`ba-tuyen.csv`, `cam-su-dung.md`, `hoi-dong.md`); mạch 4: Lab 9 phần B kiểm toán (`tra-loi.md`, `ket-qua/kt1–kt4`) |
| 2 | @ngocsangnguyen | Nguyễn Ngọc Sang | 2A202603444 | Mạch 2: Lab 9 phần A (`tiep-nhan.csv`, `danh-gia-tac-dong.md` cho BonusFit, `lab-9.md`) |
| 3 | @daothithuphuong-1801 | Đào Thị Thu Phương | 2A202603457 | Mạch 3: capstone (`so-dang-ky-ai.csv`, `chinh-sach-ai.md`, mục "Bộ máy quản trị AI" trong Charter) |

## Vai trong ba chu trình và Lab 9

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to phiếu, hồ sơ, đối chiếu quy tắc phân cấp, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-09/lab-9.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ba tuyến | @nguyenkhoinguyen07122005-cpu | @ngocsangnguyen | @daothithuphuong-1801 |
| Chu trình 2 · Chính sách và tiếp nhận | @nguyenkhoinguyen07122005-cpu | @daothithuphuong-1801 | @ngocsangnguyen |
| Chu trình 3 · Ủy ban quyết định | @nguyenkhoinguyen07122005-cpu | @ngocsangnguyen | @daothithuphuong-1801 |
| Lab 9 | @ngocsangnguyen | @daothithuphuong-1801 | @nguyenkhoinguyen07122005-cpu |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @nguyenkhoinguyen07122005-cpu

- Việc đã làm: Lập fork, phân công và hướng dẫn cho nhóm. Mạch 1: đặt 7 vai vào ba tuyến (Nhóm Kiểm định báo cáo cho CRO, không cho CTO; Kiểm toán nội bộ báo cáo Ủy ban Kiểm toán), viết 3 sử dụng bị cấm (biến thay thế giới tính, tuổi, vùng trong DriverFast; suy luận cảm xúc tài xế; khóa tài khoản, giữ tiền cuốc, từ chối hồ sơ tự động khi chưa có người xem xét), và đóng vai Ủy ban trả lại hồ sơ DriverFast v2 với 9 bằng chứng còn thiếu, người nộp và hạn. Mạch 4: chạy kt1–kt4 cho phần B kiểm toán (κ = 0.49, quá SLA một cửa 96.67%, 11 lần chấp nhận rủi ro sai thẩm quyền, sổ còn đúng 33.33%), đề xuất sửa câu chữ R3b và bắt 9 đoạn governance theatre trong báo cáo thường niên.
- Điều học được: Mình nhận ra rằng quản trị AI không chỉ nằm ở việc có quy trình hay tổ chức các cuộc họp, mà quan trọng là phải có sự kiểm tra độc lập và phản biện thực chất. Một hệ thống chỉ được xem là kiểm soát tốt khi các rủi ro được phát hiện, xử lý và có bằng chứng rõ ràng; không thể chỉ dựa vào tỷ lệ phê duyệt hay số lượng hoạt động.

### @ngocsangnguyen
- Việc đã làm: Hoàn thiện mạch 2 Lab 9 phần A: tiếp nhận T1–T4 theo CM1–CM5 và R0–R3c; xác định người phê duyệt, bộ bằng chứng cần nộp, chủ sở hữu và lịch thẩm định lại; sinh sổ đăng ký Lab; lập đánh giá tác động BonusFit gồm 4 tác hại, 4 biện pháp và đề xuất chấp nhận có điều kiện; ghi căn cứ và nguồn đối chiếu trong `ngay-09/lab-9.md`.
- Điều học được: Phân cấp nội bộ phải dựa vào quyết định và người chịu tác động, không chỉ loại dữ liệu: BonusFit ảnh hưởng thu nhập từng tài xế nên cần quy tắc R3b, còn đề xuất bị cấm phải dừng ngay ở R0. Tiếp nhận hồ sơ không đồng nghĩa được triển khai; DPIA bảo vệ dữ liệu không thay thế đánh giá tác động tới thu nhập, an toàn và quyền khiếu nại. Kiểm định phải độc lập, chủ hệ thống nghiệp vụ vẫn chịu trách nhiệm về rủi ro và không tự phê duyệt hệ thống cấp 2, cấp 3.


### @daothithuphuong-1801

- Việc đã làm: Mạch 3 capstone. Chép danh mục AI và bảng xếp loại rủi ro Ngày 8 của nhóm sang, lập sổ đăng ký AI cho 10 hệ thống (CAP_1 1, CAP_2 6, CAP_3 3), chuyển 4 công cụ shadow AI A11–A14 sang `TAM_DUNG` theo mục cấm 4, và đổi chủ hệ thống Phát hiện gian lận từ khối Rủi ro sang Trưởng phòng Vận hành tài xế để tuyến 2 không tự giám sát hệ thống của mình. Viết bản phác thảo chính sách AI 9 mục (đưa 4 mục cấm vào mục 6, ghi kế hoạch kiểm định độc lập có hạn cho DriverFast, SafeScore, Phát hiện gian lận) và điền mục "Bộ máy quản trị AI" trong Charter.
- Điều học được: Khi điền sổ đăng ký, mình thấy ba hệ thống cấp 3 đang chạy mà chưa từng được kiểm định độc lập, và Phát hiện gian lận còn tự giữ tiền cuốc trước khi có người xem lại, trái với chính sách nhóm vừa viết. Sổ đăng ký không chỉ là danh sách cho đủ thủ tục: điền đúng từng cột là cách nhanh nhất để lộ ra khoảng trống giữa chính sách trên giấy và cách hệ thống thật sự đang chạy.
