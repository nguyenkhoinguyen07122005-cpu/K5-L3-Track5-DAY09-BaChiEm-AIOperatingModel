# Hướng dẫn cho Nguyên · Ngày 9

Đọc `huong-dan/chung.md` trước. Nguyên làm mạch 1 (ba chu trình, trên lớp) và mạch 4 (phần B, sau buổi).

## Chuẩn bị

1. ✓ Đã fork: https://github.com/nguyenkhoinguyen07122005-cpu/K5-L3-Track5-DAY09-BaChiEm-AIOperatingModel
2. Vào **Settings → Collaborators → Add people**, mời `ngocsangnguyen` và `daothithuphuong-1801`.
3. ✓ Đẩy `TEAM.md` và `huong-dan/`.

# Mạch 1 · Ba chu trình

## 1a · Ba tuyến (`ngay-09/ba-tuyen.csv`)

Đọc mục 1 của `du-lieu/tom-tat-bo-may-va-mrm.md`, `du-lieu/vai-tro.csv` (mỗi vai làm gì) và `du-lieu/to-chuc.csv` (ai báo cáo cho ai).

Mỗi dòng V1–V7 điền ba cột: `tuyen`, `bao_cao_cho` (mã trong `to-chuc.csv`), `ly_do` (một câu).

Câu hỏi tự trả lời cho từng vai:
- Vai này **sở hữu** rủi ro (tuyến 1), **thách thức** người sở hữu (tuyến 2), hay **đảm bảo độc lập** cho cơ quan quản trị (tuyến 3)? Hay nó chính là cơ quan quản trị (`QUAN_TRI`)?
- Người xây mô hình (V1) báo cáo cho ai? Người kiểm định (V3) mà báo cáo cho cùng người đó thì có còn độc lập không?
- Kiểm toán nội bộ (V6) kiểm toán cả ban điều hành. Vậy họ nên báo cáo cho ai trong `to-chuc.csv`?

```powershell
python scripts/kiem_ba_tuyen.py
```

Không còn `✗`. Nhóm phải nói được vì sao Nhóm Kiểm định không báo cáo cho CTO. Commit: `Mach 1a: ba tuyen (Nguyen)`.

## 1b · Ba sử dụng bị cấm (`ngay-09/cam-su-dung.md`)

Đọc `du-lieu/khung-chinh-sach-ai.md`, mục "Viết một sử dụng bị cấm": có ví dụ "chưa dùng được" và "dùng được".

Mỗi mục `## Cấm 1/2/3` có ba dòng, giữ nguyên chữ trước dấu `:`:
- `- Không được:` ít nhất 8 từ, **gọi tên dữ liệu, quyết định hay hệ thống cụ thể của CaseCo**. Tránh chữ chung chung như "phi đạo đức", "gây hại", "không phù hợp".
- `- Vì sao:` hậu quả với ai, hoặc luật hay bài học nào.
- `- Kiểm bằng cách:` kiểm **ở đâu**: phiếu tiếp nhận, danh sách biến, kiểm định, nhật ký, kiểm toán…

Câu hỏi gợi ý:
- Nhớ lại Ngày 7 và 8: hệ thống nào của CaseCo nhóm thấy nguy hiểm nhất? Biến nào có thể thay thế cho một thuộc tính nhạy cảm?
- Một người kiểm toán đọc câu "Không được", họ có biết **chính xác** cần tìm gì trong hồ sơ không?

```powershell
python scripts/kiem_cam.py
```

Không còn `✗`; mỗi `!` về độ cụ thể thì sửa cho cụ thể hơn. Commit: `Mach 1b: su dung bi cam (Nguyen)`.

## 1c · Ủy ban quyết định DriverFast v2 (`ngay-09/hoi-dong.md`)

Đọc `du-lieu/ho-so-hoi-dong.md`. Nhóm đóng vai Ủy ban Quản trị AI.

Điền 5 dòng, giữ nguyên chữ trước dấu `:`:
- `Quyết định:` một trong `DUYET`, `TU_CHOI`, `TRA_LAI`.
- `Bằng chứng còn thiếu:` mã trong `du-lieu/bang-chung.csv`, cách nhau `;`. Trả lại hay từ chối thì ít nhất 2 mã.
- `Lý do 1:`, `Lý do 2:` dẫn chi tiết trong hồ sơ.
- `Việc phải làm hoặc điều kiện:` thiếu gì, **ai nộp, trước ngày nào**.

Câu hỏi gợi ý, đi qua từng dòng bảng "Bằng chứng nộp kèm":
- Dòng ghi "Có", nhưng có thật sự đủ không? Báo cáo kiểm định do ai viết? Người đó có độc lập với người xây không?
- v2 tự động từ chối 18% hồ sơ: ứng viên bị từ chối sai thì làm gì được?
- v2 mở cho Ba Lan: dữ liệu huấn luyện, DPIA, ý kiến Pháp chế đã tính tới Ba Lan chưa?
- Đọc tiêu chí "Ủy ban (chu trình 3)" trong `RUBRIC.md` để biết giảng viên chấm gì.

```powershell
python scripts/kiem_hoi_dong.py
```

Commit: `Mach 1c: Uy ban DriverFast v2 (Nguyen)`. Nhắn nhóm: "Xong mạch 1, chị Sang làm mạch 2".

# Mạch 4 · Lab 9 phần B kiểm toán (sau buổi, trước Ngày 10)

Chờ chị Phương nhắn "Xong mạch 3" rồi `git pull`. Đọc `ngay-09/lab-9-kiem-toan/README.md`, mục "Đọc kết quả".

```powershell
python scripts/kt1_dong_thuan.py; python scripts/kt2_hang_doi.py; python scripts/kt3_thach_thuc.py; python scripts/kt4_so_dang_ky.py
```

Mỗi script ghi `ket-qua/kt1-dong-thuan`, `kt2-hang-doi`, `kt3-thach-thuc`, `kt4-so-dang-ky` (`.json` và `.md`). Mở các file `.md`, chép số (2 chữ số thập phân) và mã vào mục 1–4 của `ngay-09/lab-9-kiem-toan/tra-loi.md`. **Giữ nguyên chữ trước dấu `:`** vì máy chấm đọc theo nhãn. Điền dòng `Nhóm: BaChiEm`.

Các câu giải thích là phần nhóm tự viết: sửa quy tắc nào; vì sao thêm sức chứa không cứu được mô hình một cửa; thách thức thật hay đóng dấu.

**Câu 5 · Governance theatre:** đọc 14 đoạn trong `bao-cao-thuong-nien-quan-tri-ai.md`, đối chiếu với số ở câu 1–4 và `du-lieu/`. Với từng đoạn:
- Đếm **hoạt động** (số phiên họp, "100%") hay nói **kết quả** (rủi ro nào bị chặn)?
- Con số có khớp `ket-qua/kt1`–`kt4` không?
- Có vi phạm tách nhiệm vụ hay độc lập không?

Đoạn bắt nhầm bị trừ điểm, nên chỉ ghi đoạn có lý do rõ.

Commit cả `ket-qua/kt*` và `tra-loi.md`: `Mach 4: Lab 9 phan B kiem toan (Nguyen)`.
