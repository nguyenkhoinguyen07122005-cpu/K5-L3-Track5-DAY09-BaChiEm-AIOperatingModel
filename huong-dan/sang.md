# Hướng dẫn cho chị Sang · Ngày 9

Đọc `huong-dan/chung.md` trước (clone repo, 5 bước cho mỗi file, mã hợp lệ). Chị Sang làm **mạch 2: Lab 9 phần A**, bắt đầu khi Nguyên nhắn "Xong mạch 1". Luôn `git pull` trước khi làm.

Đọc 4 phiếu trong `du-lieu/de-xuat-tiep-nhan.md` và `du-lieu/quy-tac-phan-cap.md`. Chạy script sau mỗi bước:

```powershell
python scripts/kiem_tiep_nhan.py
```

## 2a · Bước 1–4 · Tiếp nhận T1–T4 (`ngay-09/tiep-nhan.csv`)

**Bước 1 · Sàng lọc cấm (`cam`):** đề xuất có khớp mục nào trong CM1–CM5 không? Nếu có: `cam = CO`, `cap = CAM`, `quy_tac = R0`, `ket_qua = TU_CHOI`. Ghi nhớ mục CM nào khớp (dùng ở 2c).

**Bước 2 · Phân cấp (`cap`, `quy_tac`)** cho đề xuất không bị cấm: xét từ cấp 3 xuống, ghi **mọi** quy tắc khớp, cách nhau `;`.
- Có dữ liệu sinh trắc không (R3c)?
- Có ra hay hỗ trợ quyết định về việc làm, **thu nhập**, khóa tài khoản, quyền dùng dịch vụ của **một người cụ thể** không (R3b)?
- Thị trường có EU không? Nếu có, bậc EU (Ngày 8) có phải rủi ro cao không (R3a)?
- Có dữ liệu cá nhân (R2a)? Tương tác với khách hay tài xế (R2b)? Mô hình bên thứ ba (R2c)?
- Không khớp gì thì `CAP_1` với `R1`.

Script kiểm: `CAP_3` phải có ít nhất một `R3…`; `CAP_2` không được có `R3…`; `CAP_1` chỉ có `R1`.

**Bước 3 · Phê duyệt, bằng chứng, kết quả** (bảng Bước 3 trong `quy-tac-phan-cap.md`):
- `nguoi_phe_duyet`: theo cấp. Có dữ liệu cá nhân (cột `du_lieu_ca_nhan` trong `du-lieu/de-xuat-tiep-nhan.csv`) thì thêm `DPO` cho cấp 2, 3. `KD` không bao giờ là người phê duyệt.
- `bang_chung`: tối thiểu của cấp, thêm `EV-DPIA` nếu có dữ liệu cá nhân, `EV-NCC` nếu mô hình bên thứ ba, `EV-MB` nếu cấp 2 có R2b.
- `ket_qua`: bị cấm thì `TU_CHOI`; còn lại `TIEP_NHAN` hay `BO_SUNG` (phiếu có thiếu gì để phân cấp không?).

**Bước 4 · Ghi sổ:**
- `chu_so_huu`: **chức danh nghiệp vụ** (thường là người đề xuất), không phải IT hay Khoa học dữ liệu.
- `tham_dinh_lai`: cấp 3 tối đa 12 tháng sau tháng chạy (`ngay_chay` trong phiếu), cấp 2 tối đa 24 tháng, dạng `YYYY-MM`; cấp 1 `KHI_DOI_MUC_DICH`; bị cấm `KHONG`.

Xong khi không còn `✗`, không còn `!` "thiếu bằng chứng tối thiểu" hay "chưa có DPO". Script ghi `ket-qua/so-dang-ky-lab.md`: **commit cả file này**. Commit: `Mach 2a: tiep nhan T1-T4 (Sang)`.

## 2b · Bước 5 · Đánh giá tác động BonusFit (`ngay-09/danh-gia-tac-dong.md`)

Đọc `du-lieu/tom-tat-danh-gia-tac-dong.md` và phiếu T1 BonusFit.

Sáu mục, thay mọi `…`:
1. **Hệ thống và bối cảnh:** mục đích, ai dùng kết quả, có người duyệt không, ai bị ảnh hưởng, bao nhiêu người, ở đâu.
2. **Dùng lại từ DPIA:** phần lấy được từ DPIA Ngày 6, và phần DPIA **không** trả lời được. Phải có chữ "DPIA" hoặc "Ngày 6".
3. **Tác hại:** ít nhất 3 dòng; nghiêm trọng và khả năng là `1`, `2`, `3`; đảo ngược được là `CO`, `KHONG`, `MOT_PHAN`.
4. **Quyền và lợi ích bị chạm tới.**
5. **Biện pháp:** mỗi tác hại một biện pháp; người chịu trách nhiệm là **chức danh nghiệp vụ**.
6. **Rủi ro còn lại và đề xuất:** dòng `- Đề xuất:` là `CHAP_NHAN`, `CHAP_NHAN_CO_DIEU_KIEN` hoặc `KHONG_CHAP_NHAN`, rồi điều kiện hoặc lý do.

Câu hỏi gợi ý:
- Mục tiêu và mức thưởng gửi thẳng vào app, không ai duyệt từng mức. Nếu mô hình sai với một tài xế thì người đó mất gì? Ai phát hiện?
- Mô hình dự báo "độ nhạy với tiền thưởng": tài xế nào có thể bị trả ít hơn cho cùng một công việc?
- Mục tiêu số chuyến cao có đẩy tài xế lái quá giờ không?
- Tác hại nào không đảo ngược được?

```powershell
python scripts/kiem_danh_gia.py
```

Commit: `Mach 2b: danh gia tac dong BonusFit (Sang)`.

## 2c · Bước 6 · Ghi chép (`ngay-09/lab-9.md`)

Ba câu, mỗi câu 2–4 câu văn, **dẫn ví dụ từ `tiep-nhan.csv` hoặc `ket-qua/so-dang-ky-lab.md`** (mã đề xuất, cấp, quy tắc):
1. Đề xuất nào nhóm phân cấp khác nhau lúc đầu, và quy tắc nào giải quyết?
2. Ủy ban chỉ có 30 phút mỗi tháng: sổ đăng ký và quy tắc phân cấp giúp thế nào? (Đề xuất nào phải lên Ủy ban, đề xuất nào không?)
3. Với BonusFit, bằng chứng nào khó có nhất, và vì sao?

Mục **Nguồn đã kiểm lại**: phần nào trợ lý AI gợi ý và nhóm đã đối chiếu với file nào trong `du-lieu/` (RULES.md bắt buộc).

```powershell
python -m labkit
```

Phải in `Sẵn sàng nộp.` Commit: `Mach 2c: ghi chep Lab 9 (Sang)`. Nhắn nhóm: "Xong mạch 2, Phương làm mạch 3".
