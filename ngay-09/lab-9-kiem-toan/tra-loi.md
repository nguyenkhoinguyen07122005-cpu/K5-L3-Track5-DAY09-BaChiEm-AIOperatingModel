# Tờ trả lời Lab 9 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

Nhóm: BaChiEm

## 1 · Đồng thuận

- Fleiss kappa: 0.49
- Khoảng tin cậy 95% (thấp, cao): 0.34, 0.60
- Đề xuất đồng thuận thấp nhất (mã): P05
- Cặp cấp hay bị nhầm nhất: CAP_2–CAP_1
- Sửa quy tắc nào, sửa câu chữ ra sao để các nhóm bớt lệch nhau: Sửa R3b, vì cặp hay nhầm là CAP_2–CAP_1 và đề xuất thấp nhất P05 XepCa bị 7/12 nhóm xếp dưới cấp 3 do tài xế vẫn có quyền từ chối ca gợi ý, trong khi người nhận ca được ưu tiên nhận cuốc nên hệ thống vẫn tác động tới cơ hội kiếm thu nhập (tương tự P19 GiayPhep: hồ sơ không đọc được bị đẩy xuống cuối hàng chờ). Bổ sung câu chữ R3b: “Bao gồm cả hệ thống trực tiếp hoặc gián tiếp ảnh hưởng đến cơ hội được tuyển dụng, phân ca, ưu tiên nhận cuốc, thứ tự xử lý hồ sơ, khả năng tiếp tục làm việc hoặc thu nhập của tài xế, người lao động. Ví dụ: ưu tiên tài xế nhận ca gợi ý, xếp hồ sơ giấy phép xuống cuối hàng chờ hoặc giảm cơ hội nhận cuốc.”

## 2 · Hàng chờ

- Quá SLA khi một cửa (%): 96.67
- Quá SLA khi phân tầng (%): 0.00
- Hồ sơ còn tồn cuối năm khi một cửa: 48
- Sức chứa phiên Ủy ban tối thiểu để quá SLA dưới 10% (số, hoặc "không đạt"): không đạt
- Vì sao thêm sức chứa không cứu được mô hình một cửa: Tăng sức chứa mỗi phiên chỉ giúp xử lý nhiều hồ sơ hơn tại một thời điểm, không làm thay đổi tần suất họp 30 ngày một lần. SLA cấp 1 chỉ có 7 ngày, nên hồ sơ nộp ngay sau một phiên họp vẫn phải chờ gần 30 ngày, vượt SLA dù phiên sau xử lý bao nhiêu hồ sơ; ở mức 14 hồ sơ mỗi phiên vẫn quá SLA 42.50%. Nút thắt nằm ở chu kỳ họp và việc mọi hồ sơ phải qua một cửa, không phải ở sức chứa; phân tầng để cấp 1, 2 do chủ hệ thống và Phòng Rủi ro AI duyệt liên tục thì quá SLA về 0.00%.

## 3 · Thách thức

- Tỷ lệ duyệt nửa đầu và nửa sau (%): 72.00, 100.00
- Câu hỏi trên mỗi hồ sơ giảm bao nhiêu lần: 10.93
- Số lần chấp nhận rủi ro sai thẩm quyền: 11
- Tỷ lệ phát hiện dẫn tới đổi mô hình (%): 15.00
- Thách thức thật hay đóng dấu, dựa vào số nào: Có dấu hiệu đóng dấu, chưa phải thách thức thực chất. Tỷ lệ duyệt tăng từ 72.00% lên 100.00% trong khi thời gian mỗi hồ sơ giảm từ 17.40 xuống 4.05 phút và số câu hỏi trên mỗi hồ sơ giảm 10.93 lần, cho thấy Ủy ban gần như luôn chấp thuận thay vì phản biện. Chỉ 15.00% phát hiện dẫn tới đổi mô hình nên phần lớn phát hiện không tạo ra hành động khắc phục. Có 11 lần chấp nhận rủi ro sai thẩm quyền, trong đó chủ hệ thống tự chấp nhận rủi ro 8 lần, nên quyền thách thức và quyền chấp nhận rủi ro chưa được tách biệt.

## 4 · Sổ và production

- Hệ thống quá hạn thẩm định lại (mã, cách nhau dấu phẩy): A03, A08, A13
- Hệ thống lệch phiên bản (mã): A05, A06, A11
- Hệ thống chạy production ngoài sổ (mã): A14, A15
- Phần sổ còn đúng (%): 33.33

## 5 · Governance theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 6, 7, 8, 9, 12, 13
- Lý do ngắn cho từng đoạn: [2] mâu thuẫn với kt4: A14, A15 chạy production ngoài sổ, 6/9 hệ thống sai lệch, phần sổ đúng chỉ 33.33%; [4] tỷ lệ duyệt tăng và thời gian xử lý giảm không chứng minh hồ sơ tốt hơn, trong khi câu hỏi giảm 10.93 lần và chỉ 15% phát hiện dẫn đến đổi mô hình; [5] có 40 phát hiện không đồng nghĩa tuyến 2 thách thức thực chất khi chỉ 15% dẫn đến thay đổi mô hình; [6] mâu thuẫn với kt3: 57.14% phát hiện CAO được chấp nhận rủi ro và vẫn còn 1 phát hiện chưa xử lý; [7] gộp tự đánh giá rủi ro với đánh giá tác động, lại để chủ hệ thống tự điền, không bảo đảm vai trò thách thức của Phòng Rủi ro AI; [8] Nhóm Kiểm định báo cáo cho CTO là người phụ trách nhóm xây mô hình, vi phạm tính độc lập; [9] không có kênh báo cáo sự cố thì chưa đủ cơ sở kết luận không có sự cố; [12] Hội đồng chưa họp phiên nào nên việc thành lập mới chứng minh hoạt động tổ chức, chưa chứng minh hiệu quả; [13] A05 do Trưởng phòng Quản lý rủi ro thuộc khối CRO sở hữu, nên khẳng định không có đơn vị tuyến 2 nào sở hữu hệ thống là sai.
