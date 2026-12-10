# Ghi chép Lab 9

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng ví dụ từ `ngay-09/tiep-nhan.csv` hoặc `ket-qua/so-dang-ky-lab.md`.

## Ba câu

- Đề xuất nào nhóm phân cấp khác nhau lúc đầu, và quy tắc nào giải quyết: Chưa có biên bản ghi nhận bất đồng ban đầu của nhóm, nên không khẳng định một cuộc thảo luận đã diễn ra; điểm cần làm rõ là T1 BonusFit dễ bị nhầm giữa cấp 2 và cấp 3. Nếu chỉ xét dữ liệu cá nhân và việc hiển thị mục tiêu vào app thì thấy R2a, R2b, nhưng R3b quyết định cấp cao hơn vì hệ thống đặt mục tiêu và mức thưởng riêng, ảnh hưởng thu nhập từng tài xế. Theo giả định của bài lab về tài xế tại Ba Lan, R3a cũng khớp với hệ thống quản lý người lao động nên dòng T1 ghi CAP_3, R3a;R3b;R2a;R2b. Nguy cơ tạo áp lực chạy quá giờ cần được đánh giá và kiểm soát, còn việc kết luận bị cấm theo CM5 cần căn cứ về thiết kế thao túng mà phiếu hiện tại chưa cung cấp.
- Nếu Ủy ban Quản trị AI chỉ có 30 phút mỗi tháng, sổ đăng ký và quy tắc phân cấp giúp Ủy ban thế nào: Sổ cho biết mỗi hồ sơ thuộc đường phê duyệt nào và còn phải chuẩn bị bằng chứng gì, để không đưa mọi đề xuất lên cùng một cửa. Trong bốn đề xuất, T1 CAP_3 lên UB_AI với DPO đồng phê duyệt; T2 CAP_2 do RR_AI và DPO xem xét, còn T3 CAP_1 do CHU_HT tự phê duyệt. T4 thuộc CAM theo R0/CM1, RR_AI ghi nhận TU_CHOI và báo Ủy ban, không xin phê duyệt để tiếp tục xây hệ thống bị cấm. Nhờ đó, Ủy ban tập trung thời gian thách thức bằng chứng của T1; TIEP_NHAN chỉ là đưa hồ sơ vào đường phê duyệt, chưa phải cho phép triển khai.
- Với BonusFit, bằng chứng nào khó có nhất, và vì sao: EV-KD là bằng chứng khó chuẩn bị nhất vì cần kiểm định độc lập về tính phù hợp của mô hình, kết quả và khả năng giám sát khi quyết định ảnh hưởng tới thu nhập khoảng 42.000 tài xế Việt Nam và dự kiến mở sang Ba Lan. Báo cáo không thể chỉ là kết quả dự báo trung bình do chính nhóm xây mô hình tự xác nhận: cần kiểm tra sai lệch giữa các nhóm làm việc tương đương, tác động của mục tiêu tới giờ lái và khả năng vận hành ngoài bối cảnh Việt Nam. EV-KD còn phụ thuộc EV-DS, kết quả công bằng EV-CB, đánh giá tác động EV-AIIA và thiết kế giám sát EV-CN; những tài liệu này chưa có đầy đủ trong repo, nên không khẳng định T1 đã đủ điều kiện chạy.

## Căn cứ tiếp nhận T1–T4

| Mã | Đối chiếu phiếu và quy tắc | Kết quả và lịch xem lại |
|---|---|---|
| T1 BonusFit | Đặt thưởng và mục tiêu riêng cho từng người: R3b; có dữ liệu cá nhân: R2a; tài xế thấy mục tiêu trong app: R2b. Ghi R3a cho phạm vi Ba Lan theo giả định tài xế là người lao động của bài lab và đối chiếu Phụ lục III, điểm 4(b) EU AI Act. Chưa có căn cứ xác định khớp CM1–CM5 từ phiếu hiện tại | CAP_3, TIEP_NHAN; UB_AI và DPO; chủ hệ thống là Giám đốc Vận hành tài xế. Dự kiến chạy 2027-03, thẩm định lại muộn nhất 2028-03 hoặc sớm hơn khi thay đổi đáng kể |
| T2 TomTat | Xử lý tên, số điện thoại, biển số và nội dung khiếu nại: R2a; dùng mô hình của nhà cung cấp ngoài: R2c. Phiếu chỉ mô tả tóm tắt cho nhân viên đọc, không nêu chức năng quyết định quyền dùng dịch vụ hay thưởng/phạt; không ghi R2b vì khách/tài xế không trực tiếp tương tác hay thấy nội dung AI trong phạm vi đã mô tả | CAP_2, TIEP_NHAN; RR_AI và DPO; cần EV-NCC do dùng nhà cung cấp, bên cạnh EV-HS, EV-TDG và EV-DPIA. Dự kiến chạy 2027-02, thẩm định lại muộn nhất 2029-02; nếu đổi cách dùng kết quả phải tiếp nhận và phân cấp lại |
| T3 SacDien | Dữ liệu gộp theo trạm/giờ, không có mã tài xế; tự xây, dùng nội bộ để lên lịch bảo trì, không quyết định về một người cụ thể. Theo phạm vi phiếu không khớp R3 hoặc R2 nên áp dụng R1 | CAP_1, TIEP_NHAN; CHU_HT là Giám đốc Hạ tầng sạc; EV-HS và EV-TDG; KHI_DOI_MUC_DICH. Vẫn phải tự đánh giá rủi ro dự báo sai làm tài xế chờ lâu |
| T4 GiongNoi | Suy luận bực bội/hài lòng từ giọng nói để ưu tiên cuốc, khớp CM1; không phải ngoại lệ phát hiện buồn ngủ/mất tập trung vì an toàn. Dừng ở sàng lọc R0, không phân cấp tiếp dù phiếu còn có dữ liệu cá nhân, sinh trắc và nhà cung cấp | CAM, TU_CHOI; RR_AI ghi nhận với EV-HS và báo UB_AI; chủ đề xuất là Giám đốc Chăm sóc khách hàng; tham_dinh_lai là KHONG |

Các mã trong cột `bang_chung` là bộ bằng chứng cần có trước phê duyệt, không phải xác nhận đã nộp đủ tài liệu thực tế. Với T1, EV-CB và EV-MB được thêm để kiểm tra công bằng và thông báo việc cá nhân hóa cho tài xế, ngoài bộ tối thiểu của CAP_3 và EV-DPIA; không thêm EV-NCC vì phiếu ghi mô hình tự xây. Tháng thẩm định lại tính từ tháng chạy dự kiến trong phiếu, không tính từ ngày làm bài.

## Nguồn đã kiểm lại

- Trợ lý AI hỗ trợ soạn các dòng tiếp nhận, đề xuất tác hại/biện pháp cho BonusFit, ghi chép và chạy script; các lập luận được đối chiếu với tài liệu đề bài dưới đây. Chưa có biên bản thảo luận nhóm, DPIA Ngày 6 hoặc báo cáo kiểm định thực tế trong checkout để xác nhận các trải nghiệm hay bằng chứng đó.
- [Phiếu tiếp nhận dạng đọc](../du-lieu/de-xuat-tiep-nhan.md) và [CSV nguồn](../du-lieu/de-xuat-tiep-nhan.csv): kiểm lại mục đích, cách dùng kết quả, đối tượng ảnh hưởng, dữ liệu cá nhân/sinh trắc, mô hình bên ngoài, tương tác trực tiếp, thị trường và tháng chạy của T1–T4.
- [Quy tắc phân cấp](../du-lieu/quy-tac-phan-cap.md): đối chiếu CM1–CM5, R0–R3c, thẩm quyền phê duyệt, bằng chứng tối thiểu và thời hạn thẩm định lại. Đối chiếu [hướng dẫn Lab 9](../docs/handouts/22-huong-dan-lab-9.md) cho giả định tài xế tại Ba Lan được coi là người lao động.
- [Mã người phê duyệt](../du-lieu/nguoi-phe-duyet.csv) và [mã bằng chứng](../du-lieu/bang-chung.csv): kiểm tra vai trò của UB_AI, RR_AI, DPO, CHU_HT và KD; KD ký báo cáo kiểm định, không phê duyệt. Người sở hữu các đề xuất được lấy từ chức danh nghiệp vụ trên phiếu.
- [Tóm tắt bộ máy và MRM](../du-lieu/tom-tat-bo-may-va-mrm.md): kiểm lại tuyến 1 sở hữu rủi ro, tuyến 2 thách thức và yêu cầu độc lập giữa người kiểm định và người xây mô hình.
- [Tóm tắt đánh giá tác động](../du-lieu/tom-tat-danh-gia-tac-dong.md): dùng cấu trúc sáu mục, phân biệt DPIA với tác động AI, xem xét người chịu tác hại và khả năng đảo ngược. Các mức nghiêm trọng/khả năng, điều kiện thử nghiệm, hạn phản hồi khiếu nại và nhịp giám sát trong bài là đề xuất quản trị định tính, không phải số đo hay thời hạn luật định.
- [EU AI Act trên EUR-Lex](https://eur-lex.europa.eu/eli/reg/2024/1689): kiểm tra Phụ lục III, điểm 4(b) về hệ thống ảnh hưởng điều kiện quan hệ lao động và quản lý công việc; dùng cùng giả định của bài lab để ghi R3a cho T1. Đây là lập luận phục vụ bài tập; câu hỏi cho Pháp chế là BonusFit trong phạm vi và thời điểm triển khai thực tế phải đáp ứng những nghĩa vụ cụ thể nào tại Việt Nam và Ba Lan?

## Kết quả tự kiểm

- `python scripts/kiem_tiep_nhan.py`: đủ 4/4 đề xuất, không còn lỗi hình thức và không có cảnh báo; đã sinh `ket-qua/so-dang-ky-lab.md`.
- `python scripts/kiem_danh_gia.py`: 4 tác hại, 4 biện pháp, đề xuất `CHAP_NHAN_CO_DIEU_KIEN`; không còn lỗi hình thức và không có cảnh báo.
- `python -m labkit`: sáu mục kiểm tra đạt, in `Sẵn sàng nộp.`. Đây là kiểm tra hình thức và tính nhất quán, không xác nhận mô hình đã được kiểm định hay lập luận được giảng viên chấm đúng.
