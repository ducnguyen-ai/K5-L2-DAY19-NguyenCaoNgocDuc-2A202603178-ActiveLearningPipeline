# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo** `yolo26n.pt` (COCO).
- **Số ảnh test và số box theo từng lớp** 30 ảnh, gồm 86 `car`, 5 `truck` và 11 `pedestrian`.
- **Cách tôi chọn 20 ảnh vòng 0 và lý do** Dùng `al.py init --seed 42` để lấy 20 ảnh từ nhiều đoạn ghi và giữ nguyên danh sách gợi ý. Cách lấy mẫu này giúp vòng đầu bao phủ nhiều đoạn ghi, đồng thời giữ khoảng cách ít nhất ba giây giữa các ảnh được chọn từ cùng một đoạn.
- **Quy ước tôi tự thêm khi gán nhãn** N/A vì dùng guideline chung. Giữ box sát phần nhìn thấy, áp dụng ngưỡng chiều cao 16 px và bỏ xe buýt.

## 2. Kết quả từng phase

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.574 | 0.806 | 0.775 | 0.790 | 0.865 | 0.229 | 0.629 |
| round0 | 20 | 0.651 | 0.863 | 0.804 | 0.832 | 0.913 | 0.419 | 0.621 |
| round1 | 35 | 0.693 | 0.821 | 0.853 | 0.837 | 0.942 | 0.440 | 0.698 |
| round2 | 50 | 0.652 | 0.830 | 0.863 | 0.846 | 0.933 | 0.380 | 0.645 |

## 3. Từng vòng active learning

Số ảnh được chọn lấy từ `selections/roundN.txt`, số lần chỉnh sửa lấy từ `labels/roundN.edits.json`.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15/15 | 60 / 7 / 0 / 9 / 13 | `d19_085.jpg` (độ bất định 0,8001). Các xe ở xa và chồng hình quanh giao lộ có thể làm model tách hoặc đặt box chưa sát. Sau khi rà, ảnh này có 3 box thêm và 3 box xóa, trong đó có một box `pedestrian` được bổ sung ở vỉa hè phải. |
| round2 | 15/15 | 42 / 5 / 1 / 2 / 8 | `d19_245.jpg` (độ bất định 0,7485). Model gợi ý hai box gần trùng nhau cho cùng một xe bên trái, một `car` và một `truck`. Xe nhìn ngang, vùng phía sau nằm trong bóng râm nên kiểu thân xe khó phân biệt. Nhãn sau khi rà giữ một box `car` cho xe đó. |

## 4. Phân tích

- **So sánh với baseline COCO** mAP50 tăng từ 0,574 ở baseline lên 0,651 ở vòng 0 và đạt cao nhất 0,693 ở vòng 1. Vòng 2 đạt 0,652, tăng 7,8 điểm phần trăm so với baseline và giảm 4,1 điểm so với vòng 1. Recall tại ngưỡng 0,25 tăng từ 0,853 lên 0,863 giữa hai vòng cuối. Recall tại một ngưỡng và AP50 trên nhiều ngưỡng đo hai đặc điểm khác nhau. Theo yêu cầu nộp bài, `models/final.pt` là model của vòng 2.
- **Kết quả theo lớp** Từ baseline đến vòng 2, AP50 của `car` tăng từ 0,865 lên 0,933, `truck` từ 0,229 lên 0,380 và `pedestrian` từ 0,629 lên 0,645. `truck` tăng nhiều nhất nhưng vẫn thấp nhất về AP50. `pedestrian` tăng ít nhất. Lượt bổ sung vòng 2 có 43 box `car`, 1 `truck` và 6 `pedestrian`. Dữ liệu bổ sung thiên về `car` và số nhãn `truck` rất ít, nên kết quả của lớp này cần được diễn giải thận trọng.
- **Bỏ sót** Trong `d19_214.jpg`, vòng 2 không có dự đoán `pedestrian` khớp nhãn ở ngưỡng 0,25. Box gốc chỉ rộng 5 px, cao 18 px, ở xa và trên nền tối. Kích thước nhỏ và độ tương phản thấp có thể làm dấu hiệu nhận dạng yếu.
- **Nhận nhầm** Trong `d19_024.jpg`, model dự đoán `truck` với độ tin cậy 0,511. Box có IoU 0,889 với box `car` trong nhãn test, nên được tính là sai lớp theo nhãn đã chốt. Hình dáng thân xe và các xe nằm sát nhau ở giao lộ có thể góp phần gây nhầm giữa hai lớp.
- **Ảnh model chọn khác vòng 0 như thế nào?** Danh sách vòng 0 được lấy theo seed từ 7 đoạn ghi. Vòng 1 và vòng 2 mỗi vòng tập trung vào 5 đoạn vì model xếp hạng theo bất định rồi loại ảnh gần nhau hoặc gần như trùng hình. Chẳng hạn `d19_085.jpg` có nhiều xe chồng hình và một người cần thêm nhãn. Dù được chọn vì bất định, nhiều box vẫn đúng và được giữ lại.

Các ví dụ lỗi được đối chiếu ở độ tin cậy từ 0,25 và IoU 0,50. AP50 còn tính các dự đoán dưới ngưỡng tin cậy 0,25.

## 5. Giới hạn

- **Giới hạn của bộ test** 30 ảnh đến từ ba đoạn ghi, mỗi đoạn 10 ảnh. Các ảnh cùng đoạn có thể lặp lại bối cảnh hoặc góc nhìn. Bộ test chỉ có 5 box `truck`, nên vài trường hợp khớp hoặc bỏ sót có thể làm AP50 của lớp này dao động mạnh. Kết quả mô tả hiệu năng trên bộ test đã chốt của lab.
- **Điểm dừng và bước tiếp theo** Dừng ở vòng 2 sau khi hoàn thành các vòng bắt buộc. Nếu có thêm hai giờ, tôi sẽ duyệt vòng 3 theo danh sách model chọn và kiểm xem các ảnh mới bổ sung được bao nhiêu `truck` và `pedestrian`, rồi đo tiếp trên cùng bộ test đã khóa.
