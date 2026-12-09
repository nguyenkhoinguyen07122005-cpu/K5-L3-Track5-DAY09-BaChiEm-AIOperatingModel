# Ủy ban Quản trị AI · DriverFast v2 · chu trình 3

> Đọc `du-lieu/ho-so-hoi-dong.md`. Quyết định là `DUYET`, `TU_CHOI` hoặc `TRA_LAI`. Mã bằng chứng lấy trong `du-lieu/bang-chung.csv`, cách nhau bằng `;`.
> Chạy `python3 scripts/kiem_hoi_dong.py`.

- Quyết định: TRA_LAI. Chưa cho DriverFast v2 triển khai hoặc mở rộng sang Ba Lan. Chưa cần từ chối vĩnh viễn vì các thiếu sót có thể khắc phục; trong thời gian bổ sung bằng chứng giữ nguyên v1 và không bật chức năng tự động từ chối hồ sơ dưới 0,2. Lý do cốt lõi: v2 vừa thay đổi cách ra quyết định, vừa mở rộng sang một quốc gia mới, nhưng đánh giá tác động, dữ liệu, kiểm định độc lập và giám sát của con người chưa được cập nhật tương ứng.
- Bằng chứng còn thiếu: EV-DS; EV-DPIA; EV-KD; EV-CB; EV-MC; EV-AIIA; EV-GS; EV-CN; EV-PC
- Lý do 1: Khoảng 18% hồ sơ có điểm dưới 0,2 sẽ bị từ chối tự động mà không qua nhân viên. Nếu mô hình đánh giá sai, ứng viên có thể mất cơ hội việc làm nhưng hồ sơ chưa có kênh khiếu nại và bước xem xét lại bởi con người (EV-CN). Đây là thay đổi ảnh hưởng trực tiếp đến quyền lợi ứng viên, không thể coi là thay đổi kỹ thuật nhỏ.
- Lý do 2: Ở v1, nhân viên chỉ đảo đề xuất của máy trong 2% hồ sơ, cho thấy con người can thiệp còn rất hạn chế và chưa chứng minh được nhân viên thực sự kiểm tra độc lập thay vì chấp nhận kết quả AI; bỏ hẳn bước nhân viên quyết định cuối ở v2 làm rủi ro tăng thêm. Ngoài ra, báo cáo kiểm định do chính Nhóm Khoa học dữ liệu viết nên không phải kiểm định độc lập, và mở rộng sang Ba Lan từ tháng 3/2027 khi datasheet chỉ có 977 hồ sơ Việt Nam và chưa có ý kiến Pháp chế là chưa đủ cơ sở.
- Việc phải làm hoặc điều kiện: Các bên trong bảng dưới nộp bằng chứng trước hạn; chỉ xem xét DUYET sau khi các bằng chứng được bổ sung, kiểm định độc lập hoàn tất, có cơ chế con người xem xét quyết định bất lợi và Pháp chế xác nhận nghĩa vụ tại Ba Lan. Nếu chưa đạt, tiếp tục giữ TRA_LAI.

## Bằng chứng “Có” nhưng chưa dùng được

- EV-KD: có báo cáo nhưng do chính Nhóm Khoa học dữ liệu xây dựng mô hình tự viết, nên không phải kiểm định độc lập.
- EV-CB: mới kiểm tra chênh lệch theo giới tính, chưa đánh giá theo tuổi; chưa đủ để kết luận mô hình công bằng.
- EV-MC: mới là bản nháp, thiếu giới hạn sử dụng nên chưa phải model card hoàn chỉnh.
- EV-DS: chỉ gồm 977 hồ sơ Việt Nam, không đại diện cho ứng viên Ba Lan.
- EV-DPIA: viết cho v1 tại Việt Nam, chưa đánh giá rủi ro của từ chối tự động và việc mở rộng sang Ba Lan.

## Ai nộp, trước ngày nào

| Bằng chứng | Người thực hiện | Hạn |
|---|---|---|
| EV-DS · Datasheet | Nhóm Khoa học dữ liệu bổ sung dữ liệu, mô tả nguồn và tính đại diện của ứng viên Ba Lan | Trước 28/02/2027 |
| EV-DPIA · DPIA | Trưởng phòng Tuyển dụng tài xế (chủ hệ thống) cập nhật cho từ chối tự động và xử lý dữ liệu tại Ba Lan; DPO duyệt | Trước 28/02/2027 |
| EV-KD · Kiểm định độc lập | Nhóm Kiểm định mô hình (báo cáo cho CRO), không để nhóm phát triển tự đánh giá | Trước khi Ủy ban xét lại |
| EV-CB · Kiểm định công bằng | Nhóm Khoa học dữ liệu kiểm tra thêm chênh lệch theo tuổi và các nhóm liên quan; Nhóm Kiểm định mô hình xem lại | Trước khi Ủy ban xét lại |
| EV-MC · Model card | Nhóm Khoa học dữ liệu hoàn thiện, ghi rõ giới hạn và trường hợp không được sử dụng | Trước khi Ủy ban xét lại |
| EV-AIIA · Đánh giá tác động AI | Trưởng phòng Tuyển dụng tài xế lập; Phòng Rủi ro AI thách thức | Trước khi Ủy ban xét lại |
| EV-GS · Kế hoạch giám sát | Trưởng phòng Tuyển dụng tài xế lập kế hoạch giám sát sau triển khai, có ngưỡng và hành động | Trước khi triển khai |
| EV-CN · Giám sát của con người | Trưởng phòng Tuyển dụng tài xế thiết kế lại bước nhân viên xem xét, kênh khiếu nại và xử lý yêu cầu xem xét lại | Trước khi triển khai |
| EV-PC · Ý kiến Pháp chế | Giám đốc Pháp chế đánh giá nghĩa vụ của CaseCo với tư cách nhà cung cấp khi đưa hệ thống vào Ba Lan | Trước 28/02/2027 |
