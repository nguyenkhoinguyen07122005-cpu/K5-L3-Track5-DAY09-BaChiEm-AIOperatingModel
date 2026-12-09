# Hướng dẫn chung · Ngày 9 · nhóm BaChiEm

> Thư mục `huong-dan/` chỉ để nhóm làm theo; xóa trước khi nộp. Không sửa gì trong `du-lieu/`.

## Bốn mạch việc

Mỗi người làm **trọn một mạch** rồi mới tới người sau. Trong mạch, xong mỗi file thì commit và push một lần (mạch nào cũng có vài commit). Người sau chỉ bắt đầu khi người trước nhắn "Xong mạch …". Trước khi bắt đầu luôn `git pull`.

| Mạch | Người | Khi nào | Việc | File |
|---:|---|---|---|---|
| 1 | Nguyên | Trên lớp, 0:10–1:10 | Chu trình 1 ba tuyến · chu trình 2 ba sử dụng bị cấm · chu trình 3 Ủy ban xét DriverFast v2 | `ngay-09/ba-tuyen.csv`, `cam-su-dung.md`, `hoi-dong.md` |
| 2 | Sang | Trên lớp, 1:20–2:10 | Lab 9 phần A: bước 1–4 tiếp nhận T1–T4 · bước 5 đánh giá tác động BonusFit · bước 6 ghi chép | `ngay-09/tiep-nhan.csv`, `ket-qua/so-dang-ky-lab.md`, `danh-gia-tac-dong.md`, `lab-9.md` |
| 3 | Phương | Trên lớp, 2:10–2:45 (hạn 23:59) | Capstone: sổ đăng ký AI · chính sách AI · chép Charter Ngày 8 và điền mục "Bộ máy quản trị AI" | `capstone/khung-ai/so-dang-ky-ai.csv`, `chinh-sach-ai.md`, `capstone/van-hanh/charter-v0.md` |
| 4 | Nguyên | Sau buổi, trước Ngày 10 | Lab 9 phần B kiểm toán (30 điểm): câu 1–5 | `ket-qua/kt1–kt4`, `ngay-09/lab-9-kiem-toan/tra-loi.md` |

Sau đó mỗi người điền mục INDIVIDUAL của mình trong `TEAM.md`. Đánh giá tác động capstone (`capstone/khung-ai/danh-gia-tac-dong.md`) nộp ở Checkpoint 2 (Ngày 10), nhóm chia sau.

## Lần đầu: clone repo (2 chị làm một lần)

1. Mở email hoặc https://github.com/notifications, **Accept** lời mời collaborator của repo Ngày 9.
2. Mở PowerShell:

```powershell
cd $HOME\Documents
git clone https://github.com/nguyenkhoinguyen07122005-cpu/K5-L3-Track5-DAY09-BaChiEm-AIOperatingModel.git
```

```powershell
cd K5-L3-Track5-DAY09-BaChiEm-AIOperatingModel; $env:PYTHONUTF8 = "1"; python check_setup.py
```

Thấy `Sẵn sàng` là được. Nếu máy báo không có `python`, thay bằng `py`.

## Mỗi file trong mạch: 5 bước

```powershell
cd $HOME\Documents\K5-L3-Track5-DAY09-BaChiEm-AIOperatingModel; $env:PYTHONUTF8 = "1"
```

```powershell
git pull
```

1. Mở file cần làm bằng VS Code hoặc Notepad (lưu dạng **UTF-8**). File `.csv` mở bằng VS Code, **không mở bằng Excel** (Excel làm hỏng dấu tiếng Việt và dấu phẩy).
2. Thay mọi `…` bằng nội dung của nhóm.
3. Chạy script của file đó (ghi trong file hướng dẫn của từng người) tới khi không còn `✗`. Mỗi `!` thì sửa hoặc ghi lý do.
4. Commit và push:

```powershell
git add -A; git commit -m "Mach <so>: <viec> (<Ten>)"; git push
```

5. Xong file cuối của mạch thì nhắn nhóm: "Xong mạch …".

Nếu `git push` báo bị từ chối (rejected): chạy `git pull` rồi `git push` lại.

## Mã hợp lệ

| Cột | Giá trị |
|---|---|
| `tuyen` | `TUYEN_1`, `TUYEN_2`, `TUYEN_3`, `QUAN_TRI` |
| `bao_cao_cho` | mã trong `du-lieu/to-chuc.csv`: `CO_DONG`, `HDQT`, `UB_KT`, `CEO`, `CTO`, `COO`, `CPO`, `CRO`, `GC` |
| Quyết định Ủy ban | `DUYET`, `TU_CHOI`, `TRA_LAI` |
| `cam` | `CO`, `KHONG` |
| `cap` | `CAM`, `CAP_3`, `CAP_2`, `CAP_1` |
| `quy_tac` | `R0`, `R1`, `R2a`, `R2b`, `R2c`, `R3a`, `R3b`, `R3c` (nhiều quy tắc cách nhau `;`) |
| `nguoi_phe_duyet` | `CHU_HT`, `RR_AI`, `DPO`, `UB_AI` (`KD` **không** phê duyệt) |
| `bang_chung` | mã trong `du-lieu/bang-chung.csv`, cách nhau `;` |
| `ket_qua` | `TIEP_NHAN`, `BO_SUNG`, `TU_CHOI` |
| `tham_dinh_lai` | `YYYY-MM`, `KHI_DOI_MUC_DICH` (chỉ cấp 1), `KHONG` (chỉ đề xuất bị cấm) |
| Đề xuất đánh giá tác động | `CHAP_NHAN`, `CHAP_NHAN_CO_DIEU_KIEN`, `KHONG_CHAP_NHAN` |
| `trang_thai` (sổ capstone) | `DANG_CHAY`, `CHO_PHE_DUYET`, `TAM_DUNG`, `NGUNG` |

## Ba lỗi bị trừ ở mọi bài (RUBRIC.md)

1. Chủ hệ thống là IT, Kỹ thuật dữ liệu hay nhóm xây mô hình. Phải là **chức danh nghiệp vụ** dùng kết quả.
2. Sửa dữ liệu trong `du-lieu/`.
3. Chủ hệ thống **tự phê duyệt** hệ thống cấp 2 hay cấp 3.

## Đọc trước

- `du-lieu/tom-tat-bo-may-va-mrm.md`: ba tuyến, Ủy ban, kiểm định độc lập (10 phút).
- `du-lieu/quy-tac-phan-cap.md`: quy tắc R0–R3c, ai phê duyệt, bằng chứng tối thiểu.
- `du-lieu/khung-chinh-sach-ai.md`: cách viết một sử dụng bị cấm "dùng được".
- `du-lieu/tom-tat-danh-gia-tac-dong.md`: đánh giá tác động khác DPIA ở đâu.
