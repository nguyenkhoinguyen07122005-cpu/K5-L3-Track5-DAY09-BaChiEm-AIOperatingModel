# Hướng dẫn cho chị Phương · Ngày 9

Đọc `huong-dan/chung.md` trước (clone repo, 5 bước cho mỗi file, mã hợp lệ). Chị Phương làm **mạch 3: capstone**, bắt đầu khi chị Sang nhắn "Xong mạch 2". Luôn `git pull` trước khi làm. Hạn capstone là 23:59 cùng ngày.

## 3a · Sổ đăng ký AI và chính sách AI

**Trước tiên nhóm chốt danh mục.** File `capstone/khung-ai/danh-muc-ai.csv` của repo Ngày 9 là bản mẫu của lớp (A11 là FaceCheck). Ở Ngày 8 nhóm dùng danh mục riêng (A11–A14 là 4 công cụ shadow AI). Script kiểm sổ đăng ký đòi **mọi hệ thống `la_ai = CO` trong `danh-muc-ai.csv` phải có dòng trong sổ**.
- Nếu dùng danh mục của nhóm: chép `danh-muc-ai.csv` và `xep-loai-rui-ro.csv` từ fork Ngày 8 (https://github.com/nguyenkhoinguyen07122005-cpu/K5-L3-Track5-DAY08-BaChiEm-AIRegulation/tree/main/capstone/khung-ai, nút **Raw**) sang, rồi sửa các dòng A11–A14 trong `so-dang-ky-ai.csv` cho khớp (tên, mục đích, chủ sở hữu, `bac_eu`, `muc_vn`).
- Nếu dùng bản mẫu: giữ nguyên.

**`capstone/khung-ai/so-dang-ky-ai.csv`**: mỗi hệ thống điền `cap_noi_bo`, `quy_tac`, `nguoi_phe_duyet`, `trang_thai`, `kiem_dinh_gan_nhat`, `tham_dinh_lai`, theo `du-lieu/quy-tac-phan-cap.md` (cách chị Sang làm ở `ngay-09/tiep-nhan.csv` là ví dụ).
- `bac_eu` hoặc `muc_vn` là `CAO` thì bắt buộc `CAP_3` (R3a).
- `trang_thai`: `DANG_CHAY`, `CHO_PHE_DUYET`, `TAM_DUNG`, `NGUNG`.
- `kiem_dinh_gan_nhat`: `YYYY-MM` hoặc `CHUA`. Cấp 3 đang chạy mà `CHUA` thì script nhắc ghi kế hoạch và hạn.
- `tham_dinh_lai`: `YYYY-MM`; chỉ cấp 1 được `KHI_DOI_MUC_DICH`.
- Chủ sở hữu không phải Rủi ro, Kiểm toán, Kiểm định (tuyến 2, 3 không sở hữu hệ thống mình giám sát).

**`capstone/khung-ai/chinh-sach-ai.md`**: 9 mục, mỗi mục vài gạch đầu dòng; câu hỏi gợi ý trong `du-lieu/khung-chinh-sach-ai.md`. Mục 6 lấy **3 mục cấm Nguyên đã viết** ở `ngay-09/cam-su-dung.md` (ít nhất 3 gạch đầu dòng).

Thêm mục cấm thứ 4 Nguyên tách ra từ Cấm 3 (đưa vào mục 6 chính sách AI, cùng ba ý):
- Không được: Đưa dữ liệu cá nhân, hồ sơ ứng viên, thông tin tài xế hoặc dữ liệu nội bộ vào ChatMau, trình dịch và các công cụ AI bên ngoài chưa được CaseCo phê duyệt.
- Vì sao: Đưa dữ liệu lên công cụ bên ngoài có thể làm lộ thông tin cá nhân và dữ liệu nội bộ.
- Kiểm bằng cách: Phòng Rủi ro AI kiểm tra danh sách công cụ được phép sử dụng hằng tháng; DPO kiểm tra việc xử lý dữ liệu và các trường hợp vi phạm.

```powershell
python scripts/kiem_so_dang_ky.py
```

Commit: `Mach 3a: so dang ky va chinh sach AI (Phuong)`.

## 3b · Charter (`capstone/van-hanh/charter-v0.md`)

**Bước 1 · Chép Charter Ngày 8.** File Charter ở repo Ngày 9 là bản trống. Mở Charter của nhóm ở fork Ngày 8:
https://github.com/nguyenkhoinguyen07122005-cpu/K5-L3-Track5-DAY08-BaChiEm-AIRegulation/blob/main/capstone/van-hanh/charter-v0.md
(bấm **Raw** để copy dễ). Chép phần từ `## Phạm vi và mục tiêu` tới hết mục `## Tuân thủ pháp luật về AI`, dán đè đúng phần đó trong file Ngày 9. **Giữ nguyên** mục `## Bộ máy quản trị AI` và các mục sau nó.

**Bước 2 · Điền mục "Bộ máy quản trị AI".** Thay dòng `Điền ở Ngày 9.` bằng 6 gạch đầu dòng theo khung ngay bên dưới (dòng bắt đầu bằng `>`). Không để lại `…`, `<...>`, `<link …>`: thay mỗi `<link …>` bằng đường dẫn thật, ví dụ `[ngay-09/ba-tuyen.csv](../../ngay-09/ba-tuyen.csv)`.
- Ủy ban Quản trị AI: ai chủ trì, thành viên, nhịp họp, nối với Hội đồng quản trị dữ liệu (Ngày 2) thế nào.
- Ba tuyến: lấy từ `ngay-09/ba-tuyen.csv`.
- Chính sách AI và ba mục cấm: lấy từ `capstone/khung-ai/chinh-sach-ai.md`.
- Sổ đăng ký: số hệ thống theo từng cấp (dòng "Theo cấp" khi chạy `python scripts/kiem_so_dang_ky.py`), ai giữ sổ, nhịp cập nhật.
- Quy trình tiếp nhận: cấp nào ai phê duyệt, cần bằng chứng gì.
- Hệ thống sẽ làm đánh giá tác động trước Checkpoint 2, phần nào dùng lại từ DPIA Ngày 6.

```powershell
python -m labkit --capstone
```

Phải in `Sẵn sàng nộp cả phần capstone.` (dòng `!` về `capstone/khung-ai/danh-gia-tac-dong.md` là bình thường: hạn là Ngày 10).

Commit: `Mach 3b: Charter bo may quan tri AI (Phuong)`. Nhắn nhóm: "Xong mạch 3, Nguyên làm phần B".
