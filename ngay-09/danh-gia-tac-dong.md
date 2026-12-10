# Đánh giá tác động · T1 BonusFit · Lab 9 bước 5

> Đánh giá trước triển khai cho tình huống CaseCo giả lập, theo `du-lieu/tom-tat-danh-gia-tac-dong.md`. Có AI hỗ trợ soạn và đối chiếu tài liệu đề bài; chưa có kết quả kiểm định hay thử nghiệm BonusFit thực tế.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Chạy `python3 scripts/kiem_danh_gia.py`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: BonusFit là mô hình CaseCo tự xây, dự báo độ nhạy của từng tài xế với tiền thưởng từ lịch sử chuyến, thu nhập theo tuần, giờ trực tuyến và tỷ lệ nhận cuốc. Hệ thống dùng dự báo để đặt mục tiêu số chuyến và mức thưởng tuần riêng cho từng người, dự kiến chạy từ 2027-03; vì vậy có thể tác động trực tiếp tới thu nhập và cách tài xế làm việc.
- Ai dùng kết quả, có người duyệt trước không: Theo phiếu T1, hệ thống thưởng gửi mục tiêu thẳng vào app mỗi thứ Hai, không có người duyệt từng mức. Giám đốc Vận hành tài xế là chủ hệ thống, chịu trách nhiệm về quyết định dùng kết quả và các tác động; Nhóm Kiểm định mô hình kiểm định độc lập, UB_AI quyết định phê duyệt và DPO đồng phê duyệt phần xử lý dữ liệu cá nhân. Cơ chế hiện tại thiếu bước xem xét các quyết định bất lợi, nên phải bổ sung trước khi chạy.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Khoảng 42.000 tài xế tại Việt Nam và tài xế tại Ba Lan khi mở dịch vụ; phiếu chưa cho biết số tài xế ở Ba Lan. Cần xem xét riêng tài xế ít giờ trực tuyến, mới tham gia, có trách nhiệm chăm sóc gia đình hoặc phụ thuộc nhiều vào tiền thưởng, đồng thời xem xét khách đi xe và người tham gia giao thông có thể chịu tác động an toàn gián tiếp. Đây là các nhóm cần kiểm tra, chưa phải kết luận rằng họ đã bị thiệt hại.

Theo quy tắc nội bộ, T1 thuộc CAP_3 vì R3b; R2a và R2b cũng khớp. Ghi thêm R3a theo giả định của bài lab rằng tài xế tại Ba Lan được coi là người lao động và hệ thống đặt mục tiêu, mức thưởng cá nhân thuộc quản lý người lao động. Chưa có dấu hiệu đủ để kết luận T1 khớp CM1–CM5; nếu phát hiện thiết kế thao túng kín hoặc khuyến khích lái quá giờ an toàn theo CM5, phải dừng và sàng lọc cấm lại, không chỉ giữ nguyên đường phê duyệt cấp 3.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): Dùng lại cấu trúc mô tả nguồn và luồng dữ liệu, mục đích xử lý, người được truy cập, thời hạn lưu, cách thực hiện yêu cầu của chủ thể dữ liệu và các biện pháp bảo mật đã được xác nhận là phù hợp. Checkout hiện tại chưa có bản DPIA Ngày 6 của nhóm để đối chiếu, nên chưa thể xác nhận nội dung nào đã được phê duyệt cho BonusFit; không mặc nhiên coi DPIA của hệ thống khác là đủ. Chủ hệ thống phải bổ sung bản gốc và cùng DPO cập nhật cho dữ liệu thu nhập, dự báo độ nhạy với thưởng, quyết định cá nhân hóa và phạm vi Việt Nam/Ba Lan trước khi xin duyệt.
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: Dữ liệu được bảo vệ vẫn có thể dẫn tới mục tiêu và mức thưởng bất công, giảm cơ hội kiếm thu nhập, tạo áp lực lái xe hoặc khiến tài xế không phản đối được quyết định sai. Đánh giá này bổ sung việc mô hình quyết định gì, sai với nhóm nào, mức nghiêm trọng và khả năng đảo ngược của hậu quả, biện pháp hạn chế tác động và quyền dừng hệ thống; không thay thế DPIA.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---|---|---|
| H1. Mô hình dự báo một số tài xế vẫn chạy dù thưởng thấp, dẫn tới mức thưởng thấp hơn cho công việc tương đương; chênh lệch có thể kéo dài qua nhiều tuần | Tài xế bị dự báo là ít nhạy với thưởng; cần kiểm tra riêng nhóm phụ thuộc nhiều vào thu nhập và nhóm ít giờ trực tuyến | 3 | 2 | MOT_PHAN |
| H2. Mục tiêu tuần khó đạt và áp lực giữ thưởng khiến tài xế kéo dài thời gian lái hoặc bỏ nghỉ, làm tăng nguy cơ tai nạn | Tài xế, khách đi xe và người tham gia giao thông khác | 3 | 2 | KHONG |
| H3. Dữ liệu chuyến hoặc giờ trực tuyến sai, thiếu hay không còn phù hợp làm mức thưởng hoặc mục tiêu sai; việc gửi thẳng vào app khiến tài xế chịu thiệt trước khi có người xem xét | Tài xế có dữ liệu sai hoặc khác bối cảnh dữ liệu huấn luyện, kể cả tài xế Ba Lan khi mở rộng | 3 | 2 | MOT_PHAN |
| H4. Lộ hoặc sử dụng ngoài mục đích hồ sơ thu nhập, giờ hoạt động và dự báo độ nhạy với thưởng làm mất riêng tư và có thể bị lợi dụng để gây sức ép | Tài xế có dữ liệu được xử lý trong BonusFit | 2 | 2 | MOT_PHAN |

Các mức trên là nhận định định tính trước triển khai: 1 thấp, 2 vừa, 3 cao; chưa phải xác suất đo từ thử nghiệm. H1 và H3 có thể bù tiền nhưng khó khôi phục toàn bộ cơ hội đã mất; H2 xét hậu quả thương tích vĩnh viễn hoặc tử vong nên không đảo ngược được; dữ liệu đã lộ ở H4 không thể thu hồi hoàn toàn.

## 4. Quyền và lợi ích bị chạm tới

- H1: lợi ích được trả thưởng công bằng và không bị đối xử bất lợi do một đặc điểm suy ra hoặc biến thay thế; cần so sánh các tài xế có điều kiện làm việc tương đương thay vì chỉ so tổng thu nhập.
- H2: sức khỏe, an toàn tính mạng, khả năng nghỉ ngơi và quyền tự quyết nhận công việc; cần xét cả người không có dữ liệu trong BonusFit.
- H3: thu nhập, được biết lý do đặt mục tiêu, được sửa dữ liệu, khiếu nại và yêu cầu người có thẩm quyền xem xét lại.
- H4: quyền riêng tư, bảo vệ dữ liệu cá nhân và kiểm soát việc sử dụng hồ sơ thu nhập. Cơ sở pháp lý cụ thể cần Pháp chế và DPO xác nhận, không suy ra chỉ từ việc hệ thống được tiếp nhận.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| H1 | Trước thử nghiệm, chốt phương án thưởng chuẩn để so sánh, đánh giá chênh lệch mức thưởng và tỷ lệ đạt mục tiêu trong các nhóm làm việc tương đương; không tối ưu riêng chi phí thưởng. Kiểm tra biến thay thế và các nhóm dễ bị bất lợi; bảo đảm phương án thử nghiệm không làm giảm thưởng so với phương án chuẩn cho cùng công việc. Nhóm Kiểm định xem lại bằng chứng công bằng trước khi UB_AI xét; theo dõi hằng tuần và tạm dừng cá nhân hóa nếu phát hiện bất lợi chưa giải thích, khắc phục được | Giám đốc Vận hành tài xế |
| H2 | Chỉ đặt mục tiêu nằm trong giới hạn giờ lái và nghỉ đã được bộ phận vận hành cùng Pháp chế xác nhận; tài xế được từ chối mục tiêu cá nhân hóa mà không bị khóa tài khoản hay mất quyền nhận cuốc. Theo dõi giờ trực tuyến, dấu hiệu chạy quá giờ và sự cố an toàn hằng tuần, không coi giờ trực tuyến là phép đo đầy đủ của giờ lái. Giám đốc Vận hành tài xế được quyền dừng BonusFit và quay về phương án chuẩn ngay khi có dấu hiệu đáng tin cậy rằng mục tiêu gây hành vi lái không an toàn; không chờ phiên họp Ủy ban | Giám đốc Vận hành tài xế |
| H3 | Kiểm tra độ đầy đủ và chính xác dữ liệu trước mỗi lần tạo mục tiêu; trường hợp thiếu dữ liệu hoặc ngoài phạm vi kiểm định dùng phương án thưởng chuẩn. Trước khi gửi vào app, nhân viên có thẩm quyền phải xem xét mọi đề xuất giảm thưởng hoặc tăng mục tiêu so với phương án chuẩn, có quyền sửa và ghi lý do. Công bố cách giải thích, kênh khiếu nại và hạn xử lý nội bộ đề xuất là 2 ngày làm việc; hoàn trả chênh lệch khi xác nhận sai, lưu nhật ký để kiểm tra. Kiểm định riêng trên dữ liệu phù hợp trước khi mở sang Ba Lan | Giám đốc Vận hành tài xế |
| H4 | Chỉ lấy trường dữ liệu cần cho mục đích đã công bố, tách định danh khi phân tích, giới hạn truy cập theo nhiệm vụ, mã hóa và ghi nhật ký truy cập; không chia sẻ dự báo độ nhạy với thưởng cho mục đích khác khi chưa được xem xét. Hoàn thiện DPIA và thời hạn lưu cụ thể với DPO; kiểm tra quyền truy cập định kỳ hằng tháng, có quy trình xử lý sự cố và yêu cầu sửa/xóa dữ liệu phù hợp | Giám đốc Vận hành tài xế |

Chủ hệ thống chịu trách nhiệm triển khai các biện pháp; Nhóm Khoa học dữ liệu và Công nghệ thực hiện phần kỹ thuật, DPO xem xét bảo vệ dữ liệu, Phòng Rủi ro AI thách thức kết quả và Nhóm Kiểm định kiểm định độc lập. Các hạn xử lý, nhịp kiểm tra và cơ chế bảo đảm thưởng nêu trên là điều kiện quản trị được đề xuất, chưa phải biện pháp đã có hoặc thời hạn luật định.

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: Dù có bảo đảm thưởng và con người xem xét, mô hình vẫn có thể sai trên nhóm ít dữ liệu; một số tài xế vẫn có thể tự tăng giờ lái để đạt mục tiêu. Biện pháp bảo mật không loại trừ hoàn toàn việc lộ dữ liệu và khiếu nại không khôi phục được mọi cơ hội đã mất. Chưa có dữ liệu thử nghiệm để kết luận rủi ro đã xuống mức chấp nhận được, đặc biệt với H2 nghiêm trọng và không đảo ngược được.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: Chỉ chấp nhận tiếp tục chuẩn bị và xin phép thử nghiệm có kiểm soát sau khi hoàn tất các điều kiện dưới đây; không đồng ý triển khai nguyên trạng theo phiếu T1. `TIEP_NHAN` trong sổ là đưa vào đường phê duyệt, không chứng minh đã có bằng chứng hay đã được UB_AI phê duyệt.

1. Trước ngày dự kiến chạy 2027-03, Giám đốc Vận hành tài xế nộp EV-HS, EV-AIIA, EV-DS, EV-MC, EV-GS, EV-CN và bản DPIA cập nhật cho DPO xem xét; Nhóm Kiểm định độc lập nộp EV-KD, kèm kết quả kiểm định công bằng EV-CB. Bổ sung EV-MB để tài xế hiểu việc cá nhân hóa, cách yêu cầu xem xét và lựa chọn phương án chuẩn; đây là yêu cầu bổ sung cho hồ sơ, không phải khẳng định các tài liệu đã sẵn có.
2. Trước khi xin phép thử nghiệm, chủ hệ thống và Phòng Rủi ro AI trình UB_AI bộ tiêu chí chấp nhận gồm chênh lệch thưởng trong các nhóm tương đương, lỗi dữ liệu, khiếu nại và dấu hiệu lái quá giờ; ghi rõ cách đo, ngưỡng dừng và người hành động. Không mở thử nghiệm khi các ngưỡng còn chưa được phê duyệt; khi có dấu hiệu an toàn nghiêm trọng, dừng ngay theo H2. Chưa có kết quả nên không kết luận mô hình đạt các tiêu chí này.
3. UB_AI quyết định trên báo cáo kiểm định độc lập và ý kiến DPO; Giám đốc Vận hành tài xế không tự phê duyệt. Mọi thử nghiệm phải có phạm vi và thời hạn được duyệt, phương án thưởng chuẩn dự phòng, quyền can thiệp thực chất và nguồn lực tiếp nhận khiếu nại; không tự mở rộng sang Ba Lan từ kết quả ở Việt Nam. Thẩm định lại muộn nhất 2028-03 nếu bắt đầu chạy 2027-03, và sớm hơn khi đổi mục đích, thị trường hoặc có sự cố đáng kể.
4. Pháp chế nộp EV-PC trước khi UB_AI xét. Câu hỏi cho Pháp chế: với mục đích, thời điểm và phạm vi Việt Nam/Ba Lan của BonusFit, nghĩa vụ nào áp dụng cho việc lập hồ sơ tài xế, đặt thưởng cá nhân hóa và giám sát của con người; cần đáp ứng điều kiện nào trước khi xử lý dữ liệu và mở dịch vụ tại mỗi thị trường?

Nếu chưa đáp ứng điều kiện trước mốc chạy dự kiến, hoãn triển khai và yêu cầu bổ sung bằng chứng; không coi lịch kinh doanh là lý do bỏ qua kiểm định hay chấp nhận rủi ro an toàn.
