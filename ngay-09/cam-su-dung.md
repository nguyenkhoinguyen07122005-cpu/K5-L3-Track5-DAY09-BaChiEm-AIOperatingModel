# Ba sử dụng bị cấm cho chính sách AI của CaseCo · chu trình 2

> Mỗi mục trả lời ba câu: không được làm gì, vì sao, kiểm bằng cách nào. Gọi tên dữ liệu, quyết định hay hệ thống cụ thể của CaseCo.
> Xem ví dụ “chưa dùng được” và “dùng được” trong `du-lieu/khung-chinh-sach-ai.md`. Chạy `python3 scripts/kiem_cam.py`.

## Cấm 1

- Không được: Sử dụng họ tên, tên đệm, thiết bị, quê quán, khu vực sinh sống hoặc các biến thay thế để suy đoán giới tính, tuổi và vùng miền trong mô hình xếp hạng, tuyển chọn tài xế DriverFast.
- Vì sao: Các biến này có thể tạo ra phân biệt đối xử gián tiếp. Trong dữ liệu Ngày 7, tên đệm có Cramér’s V = 1,00 với giới tính; tỷ số duyệt theo khu vực chỉ đạt 0,66 và nhóm 50+ đạt 0,77.
- Kiểm bằng cách: Nhóm Khoa học dữ liệu khai báo toàn bộ biến đầu vào; Phòng Rủi ro AI kiểm tra danh sách biến trước mỗi lần phát hành và kiểm tra lại khi cập nhật mô hình. Các thuộc tính giới tính, tuổi và khu vực chỉ được giữ để đánh giá công bằng, không dùng để xếp hạng ứng viên.

## Cấm 2

- Không được: Sử dụng MoodCam hoặc bất kỳ hệ thống AI nào suy luận cảm xúc, thái độ của tài xế từ khuôn mặt, giọng nói hoặc hành vi để chấm điểm, đánh giá hay kỷ luật tài xế.
- Vì sao: Suy luận cảm xúc tại nơi làm việc có rủi ro xâm phạm quyền riêng tư và tạo ra đánh giá thiếu khách quan. EU xếp loại sử dụng này vào nhóm bị cấm (EU AI Act Điều 5), dù Việt Nam có thể xếp mức rủi ro thấp hơn.
- Kiểm bằng cách: Phòng Rủi ro AI kiểm tra phiếu tiếp nhận hệ thống mới, mục đích sử dụng và danh sách dữ liệu đầu vào; Kiểm toán nội bộ rà soát nhật ký sử dụng định kỳ mỗi quý.

## Cấm 3

- Không được: Để AI tự động khóa tài khoản tài xế, giữ tiền cuốc hoặc từ chối hồ sơ ứng viên mà không có người có thẩm quyền xem xét; đồng thời không đưa dữ liệu cá nhân, hồ sơ ứng viên, thông tin tài xế hoặc dữ liệu nội bộ vào ChatMau, trình dịch và các công cụ AI bên ngoài chưa được CaseCo phê duyệt.
- Vì sao: Quyết định tự động có thể gây thiệt hại trực tiếp đến quyền lợi và thu nhập của tài xế, ứng viên; còn việc đưa dữ liệu lên công cụ bên ngoài có thể làm lộ thông tin cá nhân và dữ liệu nội bộ.
- Kiểm bằng cách: Bộ phận vận hành và tuyển dụng kiểm tra quy trình phê duyệt của từng quyết định; Phòng Rủi ro AI kiểm tra nhật ký quyết định và danh sách công cụ được phép sử dụng hằng tháng; DPO kiểm tra việc xử lý dữ liệu và các trường hợp vi phạm.
