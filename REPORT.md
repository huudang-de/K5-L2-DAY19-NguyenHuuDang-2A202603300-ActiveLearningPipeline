# Báo cáo Day 19 · Active learning

Giữ các đề mục và điền nội dung vào từng chỗ trống. Nếu chưa có dữ liệu, điền `N/A` và lý do. Giữ thông tin cá nhân ngoài báo cáo.

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt` (cấu hình 50 epoch, `imgsz=640`, `freeze=23`, `batch=8`, `optimizer=AdamW`).
- **Số ảnh test và số box theo từng lớp:** 30 ảnh test (`labels/test.xml`), tổng 80 box gồm `car`: 64, `truck`: 7, `pedestrian`: 9.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do:** Chạy `python3 tools/al.py init --seed 42` để lấy ngẫu nhiên 20 ảnh từ `data/pool/images/` có kiểm tra giãn cách tối thiểu 3 giây giữa các ảnh cùng đoạn ghi, giúp tập train ban đầu đa dạng bối cảnh đường phố và góc nhìn thay vì lặp lại các frame liên tiếp.
- **Quy ước tôi tự thêm khi gán nhãn:** Áp dụng chặt chẽ `docs/GUIDELINE.md` (ngưỡng chiều cao ≥ 16 px trên ảnh 480×300, không gán nắp capo xe ghi hình, bóng phản chiếu trên kính lái, rơ-moóc đứng sau xe kéo, hay xe ở xa chỉ còn chấm tối không rõ hình dạng).

## 2. Kết quả từng phase

Dán bảng từ `results/summary.md` sau khi chạy `python3 tools/al.py summary`.

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.679 | 0.673 | 0.825 | 0.742 | 0.832 | 0.358 | 0.848 |
| round0 | 20 | 0.699 | 0.767 | 0.825 | 0.795 | 0.877 | 0.548 | 0.671 |
| round1 | 35 | 0.785 | 0.787 | 0.875 | 0.828 | 0.914 | 0.656 | 0.784 |
| round2 | 50 | 0.797 | 0.769 | 0.875 | 0.819 | 0.882 | 0.702 | 0.807 |

## 3. Từng vòng active learning

Dùng số ảnh trong `selections/roundN.txt` làm mẫu số. Lấy số box từ `labels/roundN.edits.json`. Nếu còn ảnh chưa duyệt, ghi lý do.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 44 / 10 / 2 / 4 / 6 | `d19_086.jpg` (uncertainty `0.9320`): có nhiều xe nối đuôi/xếp hàng ngang, kích thước nhỏ ở xa (chiều cao ~18–25 px) và có xe sát mép trái ảnh nên model phân vân về độ tin cậy và ranh giới box. |
| round2 | 15 / 15 | 35 / 3 / 0 / 2 / 6 | `d19_207.jpg` (uncertainty `0.8856`): có xe bị cắt một phần ở mép trái (`xtl=0`) và xe ở xa kích thước nhỏ sát ngưỡng 16 px (~16.5–19 px) khiến model dự đoán với độ tin cậy gần 0.5. |

## 4. Phân tích

- **So sánh model sau train với baseline COCO:** `mAP50` tăng đều từ `0.679` (baseline) lên `0.699` (`round0`), `0.785` (`round1`) và đạt `0.797` ở `round2` (+0.118). `Precision` tăng từ `0.673` lên `0.769`, `Recall` tăng từ `0.825` lên `0.875`, và `F1` tăng từ `0.742` lên `0.819`. Riêng theo từng lớp so với baseline: `car` tăng từ `0.832` lên `0.882`, `truck` tăng từ `0.358` lên `0.702`, còn `pedestrian` giảm nhẹ từ `0.848` xuống `0.807` (sau khi sụt xuống `0.671` ở `round0` và hồi phục dần ở `round1`–`round2`).
- **Lớp cải thiện nhiều nhất, lớp kém nhất và vì sao:** `truck` cải thiện mạnh nhất (+0.344 AP50, từ `0.358` lên `0.702`) vì baseline COCO có nhiều dự đoán dư (`fp = 10` ở baseline giảm còn `fp = 2` ở `round2`) và chưa khớp quy ước gán nhãn của bài lab (ví dụ chỉ ôm đầu kéo/thân xe tải thay vì rơ-moóc, phân biệt pickup với xe tải chuyên dụng). `pedestrian` kém nhất so với baseline (-0.041 AP50, từ `0.848` xuống `0.807`, `recall = 0.556` ở `round2`) do số mẫu `pedestrian` trong các vòng train rất ít (`round0`: 3, `round1`: 2, `round2`: 7) nên khi fine-tune bằng tập nhỏ, model ít gặp người đi bộ hơn so với tập COCO gốc.
- **Lỗi theo ID ảnh (vòng `round2`):**
  - **Bỏ sót (FN):** `d19_068.jpg` (nhãn test có 1 `car`, nhưng trong `results/round2/test_predictions.csv` không có dự đoán nào đạt ngưỡng 0.25) — giả thuyết: xe ở xa, kích thước nhỏ sát ngưỡng 16 px (cao đúng 16 px) nên độ tự tin của model bị đẩy xuống dưới ngưỡng 0.25. Ngoài ra `d19_084.jpg` cũng sót 1 `pedestrian` nhỏ đứng gần xe.
  - **Nhận nhầm (FP):** `d19_280.jpg` (nhãn test có 5 `car`, nhưng model dự đoán tới 8 `car` ở ngưỡng ≥ 0.25) — giả thuyết: các xe ở rất xa (dưới ngưỡng 16 px nên không được gán trong ground truth) hoặc chi tiết nền vẫn được model gán box `car` với độ tin cậy trên 0.25.
- **Ảnh model chọn khác gì so với ảnh tôi tự chọn ở vòng 0?** Ảnh vòng 0 chọn ngẫu nhiên theo seed (`init --seed 42`) phân bố đều các cảnh đơn giản lẫn trung bình (20 ảnh có 39 box). Ngược lại, ảnh model chọn ở vòng 1 và 2 tập trung vào các khung hình khó: đông xe chồng lấp, xe cắt mép ảnh, xe nhỏ sát ngưỡng 16 px hoặc tình huống dễ nhầm giữa `car` và `truck`, giúp giảm nhanh lỗi và tăng `mAP50` mạnh ở vòng 1 (+0.086 so với vòng 0).

## 5. Giới hạn

- **Bộ test 30 ảnh từ ba đoạn ghi giới hạn cách diễn giải kết quả như thế nào?** Số lượng ảnh test nhỏ (30 ảnh) và chỉ đến từ 3 đoạn ghi nên bối cảnh ánh sáng, thời tiết, góc camera khá đồng nhất; đặc biệt lớp `truck` (7 box) và `pedestrian` (9 box) có mẫu rất ít, chỉ cần đúng/sai thêm 1–2 box là AP50 và thứ hạng giữa các vòng biến động mạnh.
- **Tôi dừng ở vòng nào, vì sao và sẽ làm gì nếu có thêm hai giờ?** Tôi dừng ở `round2` (tổng 50 ảnh train) theo đúng tiến độ 2 vòng active learning bắt buộc vì chỉ số `mAP50` đã cải thiện rõ (`0.797`) và số box phải sửa tay giảm đáng kể (`adjusted` giảm từ 10 ở `round1` xuống 3 ở `round2`). Nếu có thêm hai giờ, tôi sẽ thực hiện thêm `round3` (tập trung bổ sung các ảnh có `pedestrian` và `truck` từ pool để cân bằng lớp), rà lại các box nhỏ sát ngưỡng 16 px trong tập train và thử đối chiếu thêm với weight lớn hơn như `yolo26s.pt` trên cùng bộ test.
