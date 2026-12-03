# Checklist Thực Hành Lab Day 19 · Active Learning Pipeline

> Tài liệu tổng hợp các bước cần làm từ [README.md](README.md), [CHECKPOINTS.md](CHECKPOINTS.md), [docs/GUIDELINE.md](docs/GUIDELINE.md), [RULES.md](RULES.md), [RUBRIC.md](RUBRIC.md), [SUBMISSION.md](SUBMISSION.md) và [REPORT.md](REPORT.md).
>
> **Lưu ý trên Windows:** Thay `python3` bằng `py` hoặc `python` tùy theo môi trường máy của bạn.

---

## 0. Chuẩn bị & Thiết lập (Mốc 20 phút)

- [ ] Kiểm tra công cụ trên máy:
  - [ ] `git --version` (từ 2.28 trở lên)
  - [ ] `python3 --version` / `py --version` (từ 3.10 trở lên)
- [ ] Chuẩn bị tài khoản GitHub và Google Colab (dùng runtime GPU, ưu tiên T4 nếu có).
- [ ] Fork repo gốc về tài khoản cá nhân với chế độ **public** và đúng mẫu tên:
  - `K5-L2-DAY19-HoVaTen-MSSV-ActiveLearningPipeline` (`HoVaTen` viết liền không dấu).
- [ ] Clone repo fork về máy và `cd` vào thư mục repo.
- [ ] Kiểm tra cấu hình Git dùng bí danh và email noreply (tránh lộ email cá nhân):
  - `git config user.name "BI_DANH"`
  - `git config user.email "EMAIL_NOREPLY"`
- [ ] Kiểm tra `git remote -v` trỏ đúng repo fork và `python3 tools/al.py --help` chạy được.
- [ ] Đọc kỹ toàn bộ [docs/GUIDELINE.md](docs/GUIDELINE.md) trước khi gán ảnh đầu tiên.

---

## Quy tắc gán nhãn nhanh (Áp dụng đồng nhất cho Test & mọi vòng Train)

- **3 lớp cần gán:**
  - `car`: xe con, sedan, hatchback, SUV, crossover, minivan, **pickup** (thùng chuẩn/có giá nóc), taxi, xe cảnh sát, van chở người có cửa kính dọc thân.
  - `truck`: xe tải thùng kín/hở, đầu kéo, box truck, van giao hàng thân kín không kính bên, pickup lắp thùng chuyên dụng cao hơn cabin, xe rác, xe cứu hỏa, xe bồn.
  - `pedestrian`: người đứng, đi, chạy, ngồi ngoài xe; người **dắt** xe đạp; người đẩy xe nôi.
- **Bỏ hẳn (không gán):** xe buýt, xe shuttle cỡ lớn, xe đạp, xe máy, xe golf, ATV, người đang đạp xe/đi xe máy/ngồi trong xe, tượng/ảnh quảng cáo, đèn giao thông, biển báo, rơ-moóc (kể cả khi to hơn xe kéo), nắp capo xe đang ghi hình, ảnh/bóng phản chiếu trên kính lái hoặc capo.
- **Cách vẽ box:**
  - 1 vật = 1 box, ôm sát **phần nhìn thấy** (lệch ≤ 2 px), tính gương/cản/bánh xe, bỏ anten, không tính bóng đổ.
  - **Ngưỡng kích thước:** chiều cao **≥ 16 px** trên ảnh gốc 480 × 300 (box màu cam trong editor là dưới ngưỡng → bỏ).
  - Ảnh không có vật đạt tiêu chí: không vẽ box nhưng vẫn bấm **Đã duyệt**.
- **Quy trình 5 bước trên mỗi ảnh:**
  1. Bấm **Ẩn box**, quét từ trái sang phải (chú ý vùng xa, mép ảnh, bóng râm).
  2. Hiện box, kiểm tra đúng lớp từng box.
  3. Phóng to, chỉnh sát 4 cạnh.
  4. Xóa box trùng.
  5. Bấm **Đã duyệt** (nếu sửa lại sau khi duyệt thì kiểm tra và duyệt lại).
- Nếu có quy ước tự thêm cho trường hợp ngoài bảng, ghi lại **ID ảnh + quyết định** để điền vào [REPORT.md](REPORT.md).

---

## 1. Gán và chốt bộ Test (Mốc 65 phút · 25 điểm)

- [ ] Tạo trang gán nhãn bộ test:
  ```bash
  python3 tools/al.py batch test
  ```
- [ ] Mở `out/label/test.html`, gán từ đầu và bấm **Đã duyệt** cho **đủ 30 ảnh** (cả bộ test phải có ít nhất 1 box hợp lệ).
- [ ] Bấm **Tải XML** (lưu `test.xml`).
- [ ] Import và khóa mã băm bộ test:
  ```bash
  python3 tools/al.py import test ~/Downloads/test.xml
  ```
- [ ] Commit và push **trước khi chạy baseline hoặc train**:
  ```bash
  git add labels/test.xml labels/test.sha256
  git commit -m "Chot bo test"
  git push
  ```
- [ ] **Tuyệt đối không sửa** `labels/test.xml` và `labels/test.sha256` sau khi đã thấy kết quả model.

---

## 2. Chọn và gán Vòng 0 (Mốc 95 phút · 15 điểm)

- [ ] Tạo danh sách 20 ảnh ban đầu (có thể đổi seed hoặc tự chỉnh `selections/round0.txt` trước khi chạy `batch`):
  ```bash
  python3 tools/al.py init --seed 42
  ```
  - [ ] Đảm bảo đúng **20 ID ảnh khác nhau** trong `data/pool/images/`.
  - [ ] Hai ảnh cùng đoạn ghi phải cách nhau **ít nhất 3 giây**.
  - [ ] Ghi chú lại **cách chọn và lý do** để điền vào [REPORT.md](REPORT.md).
- [ ] Tạo trang gán nhãn vòng 0:
  ```bash
  python3 tools/al.py batch round0
  ```
- [ ] Mở `out/label/round0.html`, gán từ đầu, bấm **Đã duyệt** đủ 20 ảnh, rồi bấm **Tải XML**.
- [ ] Import, commit và push:
  ```bash
  python3 tools/al.py import round0 ~/Downloads/round0.xml
  git add selections/round0.txt labels/round0.xml
  git commit -m "Nhan vong 0"
  git push
  ```

---

## 3. Chạy Baseline & Train Vòng 0 trên Colab (Mốc 105 phút)

- [ ] Mở Google Colab → **File → Upload notebook** → chọn `notebooks/Day19_ActiveLearning.ipynb`.
- [ ] Chọn runtime **GPU** (T4 nếu có).
- [ ] Điền URL HTTPS của repo fork vào biến `REPO_URL`.
- [ ] Đặt `ROUND = "round0"` và chọn `WEIGHTS` (giữ nguyên `WEIGHTS`, 50 epoch, imgsz 640, `freeze=23` cho tất cả các vòng so sánh).
- [ ] Chạy lần lượt các ô cho đến khi thấy dòng **Đã hoàn tất**.
- [ ] Tải `round0_results.zip` ở ô cuối về máy.
- [ ] Giải nén kết quả vào repo trên máy:
  ```bash
  python3 tools/al.py unpack ~/Downloads/round0_results.zip --round round0
  ```
- [ ] Kiểm tra đã có:
  - [ ] `results/baseline/metrics.json`
  - [ ] `results/round0/metrics.json`
  - [ ] `selections/round1.txt` và `prelabels/round1.xml`

---

## 4. Hai vòng Active Learning (2 × 35 phút · 30 điểm)

### Vòng 1 (Mốc 140 phút · 15 điểm)

- [ ] Tạo trang gán nhãn vòng 1:
  ```bash
  python3 tools/al.py batch round1
  ```
- [ ] Mở `out/label/round1.html`, soát kỹ pre-label (ẩn box tìm vật bị sót, xóa box thừa, sửa sai lớp `car`/`truck`, chỉnh box lỏng/trùng), duyệt hết toàn bộ ảnh trong `selections/round1.txt` và bấm **Tải XML**.
- [ ] Import, commit riêng cho vòng 1 và push:
  ```bash
  python3 tools/al.py import round1 ~/Downloads/round1.xml
  git add labels/round1.xml labels/round1.edits.json selections prelabels results
  git commit -m "Nhan vong 1"
  git push
  ```
- [ ] Trên Colab: đặt `ROUND = "round1"`, giữ nguyên `WEIGHTS`, chạy các ô và tải `round1_results.zip`.
- [ ] Giải nén kết quả vòng 1:
  ```bash
  python3 tools/al.py unpack ~/Downloads/round1_results.zip --round round1
  ```
- [ ] Kiểm tra đã có `results/round1/metrics.json`, `selections/round2.txt` và `prelabels/round2.xml`.

### Vòng 2 (Mốc 175 phút · 15 điểm)

- [ ] Tạo trang gán nhãn vòng 2:
  ```bash
  python3 tools/al.py batch round2
  ```
- [ ] Mở `out/label/round2.html`, soát & sửa pre-label, duyệt hết danh sách trong `selections/round2.txt` và bấm **Tải XML**.
- [ ] Import, commit riêng cho vòng 2 và push:
  ```bash
  python3 tools/al.py import round2 ~/Downloads/round2.xml
  git add labels/round2.xml labels/round2.edits.json selections prelabels results
  git commit -m "Nhan vong 2"
  git push
  ```
- [ ] Trên Colab: đặt `ROUND = "round2"`, giữ nguyên `WEIGHTS`, chạy các ô và tải `round2_results.zip`.
- [ ] Giải nén kết quả vòng 2:
  ```bash
  python3 tools/al.py unpack ~/Downloads/round2_results.zip --round round2
  ```
- [ ] Kiểm tra đã có `results/round2/metrics.json`. (Giữ lại `selections/round3.txt` và `prelabels/round3.xml` nếu dừng ở vòng 2).

### Vòng 3 (Tự chọn — không cộng điểm)

- [ ] Chỉ thực hiện nếu còn thời gian và model có chọn thêm ảnh (lặp lại `batch round3` → `import` → `push` → Colab `round3` → `unpack`).

---

## 5. Báo cáo, Kiểm tra & Nộp bài (Mốc 205 phút · 25 điểm kết quả + báo cáo + repo)

- [ ] Tạo bảng tổng hợp số liệu các vòng:
  ```bash
  python3 tools/al.py summary
  ```
- [ ] Chép model của vòng cuối đã train và giải nén thành `models/final.pt`:
  - **Windows PowerShell:** `Copy-Item results/round2/model.pt models/final.pt`
  - **macOS/Linux:** `cp results/round2/model.pt models/final.pt`
  *(Thay `round2` bằng vòng cuối thực tế của bạn nếu dừng sớm hoặc làm thêm vòng 3).*
- [ ] Hoàn thiện [REPORT.md](REPORT.md) (giữ đúng đề mục, không chứa thông tin cá nhân):
  - [ ] **1. Dữ liệu:** Weight khởi tạo; số ảnh test & số box từng lớp (`car`, `truck`, `pedestrian`); cách chọn + lý do 20 ảnh vòng 0; quy ước tự thêm (kèm ID ảnh nếu có).
  - [ ] **2. Kết quả từng phase:** Dán bảng từ `results/summary.md`.
  - [ ] **3. Từng vòng active learning:** Điền bảng cho `round1`, `round2` (và `round3` nếu có) với số ảnh đã duyệt/được chọn, thống kê chỉnh sửa từ `labels/roundN.edits.json`, ID ảnh bất định tiêu biểu và lý do model phân vân.
  - [ ] **4. Phân tích:** So sánh sau train với baseline COCO (AP50 từng lớp); lớp cải thiện nhiều nhất/kém nhất và lý do; ví dụ **bỏ sót (FN)** và **nhận nhầm (FP)** theo ID ảnh kèm giả thuyết (nếu `fn = 0` hoặc `fp = 0` trong `metrics.json` thì ghi `N/A (FN = 0)` hoặc `N/A (FP = 0)`); so sánh ảnh model chọn với ảnh tự chọn vòng 0.
  - [ ] **5. Giới hạn:** Hạn chế khi diễn giải kết quả trên bộ test 30 ảnh từ 3 đoạn ghi; vòng dừng, lý do và hướng làm tiếp nếu có thêm 2 giờ.
- [ ] Chạy kiểm tra cấu trúc và tính toàn vẹn bài nộp:
  ```bash
  python3 tools/al.py check
  ```
- [ ] Kiểm tra lại các điều kiện bắt buộc:
  - [ ] Không sửa tay số liệu trong `results/`.
  - [ ] Giữ nguyên `data/ATTRIBUTION.md` và `data/LICENSE-UDACITY.txt`.
  - [ ] Không chứa token, mật khẩu hay thông tin cá nhân trong repo.
- [ ] Commit và push bản cuối:
  ```bash
  git status --short
  git add -A
  git commit -m "Nop bai Day 19"
  git push
  ```
- [ ] Mở URL repo fork trong **cửa sổ ẩn danh** để xác nhận repo đang ở chế độ **public** và commit cuối đã hiển thị.
- [ ] Nộp URL repo dạng `https://github.com/<tai-khoan>/<ten-repo>` lên LMS trước **23:59 ngày làm lab (UTC+7)** (hoặc theo mốc Key Coach công bố).
- [ ] Điền form góp ý bài lab (chọn **L2 · Day19**, để trống **Track**).

---

## Xử lý nếu không kịp hoàn thành hết một vòng

- Nếu chưa duyệt hết ảnh trong một vòng train, import phần đã duyệt bằng cờ `--partial`:
  ```bash
  python3 tools/al.py import roundN ~/Downloads/roundN.xml --partial
  ```
- Ghi rõ **số ảnh đã duyệt / số ảnh được chọn** và **lý do** vào [REPORT.md](REPORT.md).
- Nếu thiếu dữ liệu cho mục nào trong báo cáo, điền `N/A` kèm lý do, tạo `summary.md` từ các vòng đã có, chép `models/final.pt` từ vòng cuối đã train & unpack, chạy `check` và nộp phần đã hoàn thành.
