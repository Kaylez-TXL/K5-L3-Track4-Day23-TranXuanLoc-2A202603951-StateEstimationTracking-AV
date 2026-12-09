# Day 23 · Trần Xuân Lộc · AV

- MSSV: `2A202603951`
- Nhánh chính: AV. Nhánh phụ: Robot.
- Dùng AI: Codex hỗ trợ triển khai lời giải và bonus, ghi dự đoán trước khi chạy, chạy kiểm tra và soạn báo cáo dựa trên kết quả của runner.
- Trong các bảng A–D, mỗi ô là trung bình của 4 seed của split và mật độ ghi trên bảng. HOTA, IDF1 và MOTA dùng thang 0–1. IDSW và FP là số đếm trung bình mỗi seed. Số liệu lấy từ [results.json của AV](../../src/av/results.json) và [results.json của Robot](../../src/robot/results.json).

## 1. TODO

Lệnh `python -m pytest -q tests` trong `src/av`: `24 passed in 2.16s`, gồm hai test ORU. TODO 4 cần giải bài toán gán sau khi gate. Chẳng hạn, với ma trận `[[0.49, 0.51], [0, 0.49]]` và ngưỡng 0.5, giải trên ma trận gốc rồi lọc sẽ chỉ giữ một cặp. Đặt giá phạt lớn cho ô 0.51 trước khi giải giữ được hai cặp hợp lệ.

## 2. Bộ lọc · A

**Dự đoán ban đầu**

> Tôi dự đoán cấu hình tăng độ lệch chuẩn nhiễu đo vừa phải so với mặc định sẽ tăng HOTA và đưa NIS trung bình gần 2 ở tuning normal, vì detector LiDAR khi bị che có sai số lớn hơn mô hình danh định.

| Cấu hình | HOTA tuning normal | NIS tuning normal | HOTA eval normal | NIS eval normal |
|---|---:|---:|---:|---:|
| Mặc định, σa = 1, r_scale = 1 | 0.4554 | 2.6502 | 0.4043 | 2.7170 |
| Chọn, σa = 8, r_scale = 3 | 0.6388 | 0.5018 | 0.5663 | 0.5475 |

- Q lấy từ mô hình vận tốc không đổi và gia tốc trắng rời rạc, với `Q = σa² GGᵀ`. R dùng `(r_scale × σ_nominal(khoảng cách))² I₂`. Giá trị 3 tương ứng phương sai đo gấp 9 lần danh định. Runner chọn cặp có HOTA tuning cao nhất.
- Dự đoán đúng về chiều tăng HOTA, sai về hiệu chuẩn NIS. NIS eval của cấu hình chọn thấp hơn 2 1.4525, dưới ngưỡng 1.6 của kết luận `underconfident`. Cổng χ² cắt đuôi innovation, cổng tầng hai còn chặt hơn. Lấy các cặp qua gate và được gán cũng thiên về residual nhỏ, mặc dù gán nhầm đôi khi tạo residual lớn. Vì vậy NIS thấp vừa phản ánh độ bất định dự báo lớn, vừa chịu ảnh hưởng bởi mẫu được chọn.
- Cùng tỉ lệ σa/r_scale = 2, từ (2, 1) sang (4, 2), HOTA tuning normal tăng 0.4824 → 0.6042 và NIS giảm 2.5985 → 0.9583. Nhân cả hai độ lệch chuẩn lên 2 làm Q và R tăng 4 lần. NIS và khoảng cách Mahalanobis phụ thuộc thang tuyệt đối của hiệp phương sai innovation. P khởi tạo còn có phương sai vận tốc cố định nên việc đổi thang cũng có thể đổi Kalman gain lúc đầu và các cặp qua gate.

## 3. Liên kết · B

**Dự đoán ban đầu**

> Tôi dự đoán thêm ByteTrack sau Mahalanobis và Hungarian sẽ tăng HOTA eval nhiều nhất, nhất là dense, vì phản hồi điểm thấp trong lúc xe bị che vẫn có thể duy trì ID qua cổng chặt.

| Cấu hình | HOTA eval normal | IDF1 normal | IDSW normal | HOTA eval dense | IDF1 dense | IDSW dense |
|---|---:|---:|---:|---:|---:|---:|
| Euclid 2 m, greedy, 1 tầng | 0.5081 | 0.5774 | 13.00 | 0.4815 | 0.5601 | 11.50 |
| Mahalanobis, greedy, 1 tầng | 0.5212 | 0.5966 | 12.75 | 0.4957 | 0.5872 | 19.25 |
| Mahalanobis, Hungarian, 1 tầng | 0.5308 | 0.6091 | 12.25 | 0.4948 | 0.5890 | 19.75 |
| Mahalanobis, Hungarian, ByteTrack | 0.5663 | 0.6632 | 10.00 | 0.5225 | 0.6287 | 14.25 |
| Euclid 2 m, Hungarian, ByteTrack | 0.5515 | 0.6257 | 7.25 | 0.5234 | 0.6170 | 12.25 |

- Dự đoán đúng về cặp tăng nhiều nhất. Thêm ByteTrack vào Mahalanobis + Hungarian tăng HOTA **0.0355** ở normal và **0.0277** ở dense. Dự đoán mức tăng lớn hơn ở dense sai. Tầng hai mở thêm phép đo yếu cho track đã xác nhận và giữ lại nhiều lần ghép đúng, thể hiện trong DetA eval tăng 0.5203 → 0.5625 ở normal và 0.4747 → 0.5231 ở dense. Ở dense, nhiều phản hồi yếu gần các xe khác có thể làm phần cải thiện liên kết nhỏ hơn, với AssA tăng 0.0079 so với 0.0259 ở normal.
- Khi chỉ đổi greedy sang Hungarian với Mahalanobis một tầng, HOTA thay đổi +0.0096 ở normal và −0.0009 ở dense. Một lượt đo bổ sung trên 4 seed tuning với cùng cổng B đếm 6.428/7.326 hàng có ứng viên ở normal chỉ có một ứng viên qua gate (87.7%). Ở dense tỷ lệ là 7.052/8.640 (81.6%). Hungarian giải tốt xung đột theo cost của khung hiện tại, nhưng cost vị trí vẫn có thể ưu tiên sai ID khi xe ở gần nhau.
- Tầng hai vẫn cho mức tăng lớn nhất ở dense. Tuy vậy, cấu hình có HOTA tuyệt đối cao nhất trên eval dense là Euclid + Hungarian + ByteTrack (0.5234). Runner chọn cấu hình Mahalanobis + Hungarian + ByteTrack từ HOTA tuning normal.

## 4. Vòng đời · C

**Dự đoán ban đầu**

> Tôi dự đoán tăng max_age từ 10 lên 40 ở tuning normal sẽ giảm IDSW vì track sống qua các đoạn che ngắn, còn n_init thấp có thể tăng FP do chấp nhận sớm nhiễu LiDAR.

| `n_init`, `max_age` | HOTA tuning normal | HOTA eval normal | FP eval normal | IDSW eval normal |
|---|---:|---:|---:|---:|
| Mặc định 3, 10 | 0.6388 | 0.5663 | 15.25 | 10.00 |
| Chọn 1, 10 | 0.6567 | 0.5863 | 30.25 | 21.25 |

Giảm `n_init` cho phép xuất track ngay từ detection đủ điểm. HOTA eval tăng 0.0200 dù FP và IDSW cùng tăng, phù hợp với DetA tăng 0.5625 → 0.6019. Dự đoán về FP đúng. Dự đoán về kéo dài vòng đời sai ở cấu hình đối chứng cùng `n_init = 3`: khi tăng `max_age` từ 10 lên 40, IDSW tuning normal tăng 5.50 → 28.00 và FP tăng 5.75 → 44.75. Track cũ có thể còn trong danh sách ghép sau khi dự đoán đã trôi, dẫn đến gán nhầm khi có detection mới. Với `output_coast = 0`, các track dự đoán thuần túy không trực tiếp xuất ra để tính FP.

## 5. Lỗi còn lại · chẩn đoán và trình xem

| Seed tuning normal | Đổi ID | Đổi ngay | Mất 2–10 bước | Mất ≥11 bước | Xe máy | Ô tô hoặc xe buýt | Cặp xe máy | Sau che khuất |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 692356 | 9 | 6 | 0 | 3 | 9 | 0 | 4 | 0 |
| 216217 | 7 | 2 | 3 | 2 | 6 | 1 | 2 | 0 |
| 730811 | 7 | 3 | 3 | 1 | 7 | 0 | 2 | 0 |
| 554227 | 22 | 7 | 8 | 7 | 19 | 3 | 4 | 6 |
| Tổng | 45 | 18 | 14 | 13 | 41 | 4 | 12 | 6 |

- Đổi ngay là nhóm lớn nhất (18/45, 40%). Xe máy chiếm 41/45 và cờ cặp xe máy xuất hiện 12 lần, so với 6 lần có cờ sau che khuất. Các cờ có thể cùng xuất hiện. Hai xe gần nhau có thể cho residual tương tự nên cost vị trí khó giữ đúng danh tính.
- Seed **554227**, **10.6 s**, xe máy thật **16** đổi từ track **15 → 7** sau khoảng cách 19 bước giữa hai lần ghép chẩn đoán và có cờ sau che khuất. Dùng `python run_lab.py view --mssv 2A202603951 --index 3` trong `src/av`. Tại 8.7 s, track 15 nằm ở (88.46, −3.46) m gần xe 16. Đến 10.6 s, track 7 nằm ở (97.78, −4.16) m cạnh xe 16 (97.85, −4.51) m, trong khi khung đó không còn hiển thị track 15. Dữ liệu khung lấy từ log nhúng của trình xem. [Từng sự kiện AV](../../src/av/results/diagnose_tuning_events.csv)
- Kích thước và hướng của cụm điểm LiDAR, hoặc dấu vết chuyển động theo làn, có thể cung cấp tín hiệu phân biệt xe ngay cả khi hai tâm gần nhau. Giữ một số giả thuyết ghép qua đoạn khuất cũng cho phép dùng thêm khung sau để xác nhận danh tính.

## 6. Thí nghiệm D · ORU

**Dự đoán ban đầu**

> Tôi dự đoán bật ORU sẽ giảm IDSW và tăng nhẹ HOTA ở tuning dense so với C-chosen, vì phép đo nội suy khi ghép lại giúp sửa vận tốc sau đoạn khuất ngắn; lợi ích có thể ít hơn ở normal.

Lượt tuning `oru` thay đổi duy nhất `{"oru": true}` từ cấu hình C. Chọn để kiểm định bonus vì HOTA tuning tăng 0.0023 ở dense, gần bằng mức giảm 0.0025 ở normal. Nhãn được chốt trước khi chạy `D --final` một lần. [Cấu hình ORU](../../src/av/configs/D-oru.json)

| Split, mật độ | HOTA C → ORU | IDF1 C → ORU | IDSW C → ORU |
|---|---:|---:|---:|
| tuning, normal | 0.6567 → 0.6542 | 0.7548 → 0.7522 | 7.50 → 8.50 |
| tuning, dense | 0.5884 → 0.5907 | 0.6821 → 0.6887 | 20.25 → 20.50 |
| eval, normal | 0.5863 → 0.5877 | 0.6875 → 0.6817 | 21.25 → 20.75 |
| eval, dense | 0.5571 → 0.5589 | 0.6588 → 0.6637 | 29.00 → 29.25 |

Dự đoán đúng về HOTA dense nhưng sai về IDSW dense. Trên eval, HOTA tăng chỉ 0.0014 ở normal và 0.0018 ở dense. ORU kích hoạt sau khi liên kết hiện tại thành công. Nó chạy lại KF từ trạng thái đã lưu bằng các điểm nội suy giữa hai phép đo thật để sửa vận tốc, nên chỉ ảnh hưởng đến trạng thái sau ghép và những khung sau. Một lượt đo bổ sung trên cùng 4 seed tuning cho thấy gap = 2 hoặc 3 bước chiếm **1.656/1.874** lượt ORU ở normal và **2.141/2.371** ở dense. Đó là 1–2 khung ở giữa thiếu phép đo, tức hai lần cập nhật thật cách nhau 0.2–0.3 s. Phần lớn quãng này ngắn nên ORU có ít cơ hội sửa vận tốc nhiều. Gap 19 bước ở ví dụ trên vượt thời gian giữ track của cấu hình C và dài hơn mọi gap ORU quan sát (tối đa 11 bước). Nội suy đường thẳng cũng có thể lệch khi xe đổi hướng hoặc điểm cuối đến từ xe khác. [D tuning](../../src/av/results/D_tuning.csv) · [D eval](../../src/av/results/D.csv)

## 7. Đọc metric

Ở B eval dense, giữ Hungarian và ByteTrack, đổi Euclid sang Mahalanobis làm **MOTA tăng 0.5412 → 0.5561** nhưng **HOTA giảm 0.5234 → 0.5225**. DetA tăng 0.5155 → 0.5231, còn AssA giảm 0.5353 → 0.5270. MOTA cộng FP, FN và IDSW vào cùng tử số, nên thêm các lần phát hiện đúng có thể bù chi phí một số lần đổi ID. HOTA cân bằng phát hiện với tính nhất quán liên kết qua các ngưỡng tương đồng. [B eval và tuning của AV](../../src/av/results/B.csv)

## Tự kiểm trước khi trình bày

1. Tính tay một bước Kalman với dự đoán 10, phương sai dự đoán 4, phép đo 12 và phương sai đo 1. Đối chiếu trạng thái 11.6, phương sai 0.8 và NIS 0.8 với test TODO 2. Sau đó giải thích vì sao NIS eval của cấu hình AV được chọn là 0.5475 dù HOTA tăng.
2. Với ma trận `[[0.49, 0.51], [0, 0.49]]` và gate 0.5, liệt kê các cặp của greedy và Hungarian. Tự giải thích vì sao Hungarian cần áp gate trước khi tối ưu. Dùng kết quả B để giải thích vì sao ByteTrack giúp AV nhiều nhất còn CMC giúp Robot nhiều nhất.
3. Mở lại seed 554227 của AV ở 10.6 s và seed 571034 của Robot ở 10.3 s. Chỉ ra ID trên mỗi khung rồi giải thích bằng lời của mình vì sao ORU phải chờ ghép thành công, còn Re-ID có thể cấp nhầm ID khi hai người mặc giống nhau.

# Nhánh phụ

## Robot · TODO và bộ lọc A

Lệnh `python -m pytest -q tests` trong `src/robot`: `27 passed in 2.16s`, gồm test Re-ID dài hạn.

**Dự đoán ban đầu**

> Tôi dự đoán q và r mức trung gian sẽ tăng HOTA và đưa NIS gần 4 ở tuning normal; q quá nhỏ giữ dự đoán cứng khi người đổi hướng, còn r quá nhỏ khiến box dao động theo detector.

| Cấu hình | HOTA tuning normal | NIS tuning normal | HOTA eval normal | NIS eval normal |
|---|---:|---:|---:|---:|
| Mặc định, q = 0.6, r = 0.06 | 0.2888 | 2.5933 | 0.2923 | 2.6632 |
| Chọn, q = 0.6, r = 0.015 | 0.3182 | 19.9977 | 0.3185 | 19.5700 |

Q dùng độ lệch chuẩn gia tốc theo chiều cao box, với tâm có σ = q·h, kích thước có σ = q·h/4. R dùng σ = r·h cho bốn thành phần phép đo, với h tối thiểu 8 px. Runner giữ q mặc định và chọn r nhỏ nhất trong lưới theo HOTA tuning. Dự đoán đúng về một mức q trung gian, nhưng sai về r và về NIS gần 4. HOTA tăng trong khi NIS eval vượt 4 tới 15.5700. R giảm 16 lần về phương sai và dự đoán chưa bù chuyển động camera trong A. Cổng IoU chỉ cho tính NIS trên cặp đã ghép, nên mẫu bỏ qua nhiều residual lớn và có thể chứa vài phép gán nhầm. Hai ô cùng q/r = 40, (0.6, 0.015) và (1.2, 0.03), cho HOTA tuning normal 0.3182 và 0.3174 trong khi NIS đổi 19.9977 → 5.1900. Khi Q và R cùng tăng 4 lần, độ lớn của S thay đổi trực tiếp thang NIS. Kalman gain ở trạng thái ổn định có thể gần nhau, nhưng P khởi tạo không tăng đồng đều và vài box dự đoán đổi đủ để ảnh hưởng đến ghép cặp.

## Robot · Liên kết B

**Dự đoán ban đầu**

> Tôi dự đoán thêm bù chuyển động camera vào ByteTrack sẽ tăng HOTA eval nhiều nhất, vì odometry bù dịch chuyển chung của box khi robot quay; ở dense ngoại hình có thể giúp hơn do nhiều box chồng nhau.

| Cấu hình | HOTA eval normal | IDF1 normal | IDSW normal | HOTA eval dense | IDF1 dense | IDSW dense |
|---|---:|---:|---:|---:|---:|---:|
| IoU, greedy, 1 tầng | 0.3075 | 0.3721 | 146.25 | 0.2696 | 0.3301 | 258.50 |
| IoU, Hungarian, 1 tầng | 0.3054 | 0.3706 | 146.25 | 0.2703 | 0.3314 | 254.75 |
| ByteTrack | 0.3185 | 0.3791 | 148.75 | 0.2774 | 0.3309 | 256.75 |
| ByteTrack + ReID ngoại hình | 0.3182 | 0.3784 | 146.00 | 0.2805 | 0.3336 | 250.00 |
| ByteTrack + CMC | 0.4103 | 0.4505 | 79.00 | 0.3508 | 0.3925 | 128.50 |
| ByteTrack + ReID + CMC | 0.4126 | 0.4530 | 70.25 | 0.3556 | 0.3972 | 118.75 |

- CMC đúng là thành phần tăng HOTA nhiều nhất. Cặp lớn nhất trên cả hai mật độ là ReID riêng → ReID + CMC, tăng **0.0944** ở normal và **0.0751** ở dense. Từ mốc ByteTrack, bật CMC riêng tăng 0.0918 và 0.0734. Homography đưa box dự báo về tọa độ ảnh của khung mới khi robot quay, giúp phép đo đúng qua gate IoU và giảm gãy liên kết.
- Bật ReID riêng thay đổi HOTA −0.0003 ở normal, +0.0031 ở dense. Ngoại hình có ích khi box chồng lấn và vị trí vẫn qua gate. Nó khó cứu một box đã trượt xa khi camera quay và có thể nhầm người mặc giống nhau.
- Hungarian trừ greedy một tầng chênh −0.0021 ở normal và +0.0007 ở dense. Đo lại cổng của B trên 4 seed tuning cho thấy trong các hàng có ứng viên, 12.329/12.510 (98.6%) ở normal và 16.140/16.483 (97.9%) ở dense chỉ có một ứng viên. Tối ưu tổng cost mỗi khung có ít cơ hội đổi kết quả khi cổng hẹp. [B eval và tuning của Robot](../../src/robot/results/B.csv)

## Robot · Vòng đời C

**Dự đoán ban đầu**

> Tôi dự đoán tăng max_age từ 30 lên 60 sẽ giảm IDSW ở tuning normal nhờ giữ track qua đoạn che hoặc quay camera. Giảm n_init xuống 1 có thể tăng FP do box nhiễu được xác nhận ngay.

| `n_init`, `max_age` | HOTA tuning normal | HOTA eval normal | FP eval normal | IDSW eval normal |
|---|---:|---:|---:|---:|
| Mặc định 3, 30 | 0.4085 | 0.4126 | 10.50 | 70.25 |
| Chọn 1, 30 | 0.4249 | 0.4280 | 10.50 | 79.50 |

Giảm `n_init` làm FP tuning normal tăng 2.75 → 5.75 theo dự đoán, còn FP eval giữ 10.50. Xác nhận ngay có thêm detection sớm và nhiều cơ hội đổi ID. Giữ `n_init = 3` và giảm `max_age` từ 30 xuống 5 làm IDSW tuning normal tăng 70.25 → 91.75, nhưng kéo lên 60 cũng làm IDSW tăng nhẹ 70.25 → 72.00. Kéo dài từ 30 lên 60 không giảm IDSW như giả thuyết. Giữ dự đoán trong 3 giây cân bằng việc chờ người xuất hiện lại và tránh để quá nhiều track cũ tranh phép đo.

## Robot · Lỗi còn lại

| Seed tuning normal | Đổi ID | Đổi ngay | Mất 2–29 khung | Mất ≥30 khung | Đang quay | Mặc giống nhau |
|---|---:|---:|---:|---:|---:|---:|
| 571034 | 88 | 11 | 44 | 33 | 59 | 14 |
| 708244 | 81 | 7 | 37 | 37 | 48 | 4 |
| 167736 | 63 | 5 | 28 | 30 | 44 | 9 |
| 680354 | 64 | 2 | 31 | 31 | 44 | 8 |
| Tổng | 296 | 25 | 140 | 131 | 195 | 35 |

Nhóm mất 2–29 khung nhiều nhất (140/296, 47.3%), sát với nhóm mất từ 30 khung trở lên (131/296). Cờ robot quay xuất hiện 195 lần. CMC chỉ bù tâm theo yaw gần đúng và không thể sinh phép đo khi người ra khỏi ảnh. Sai số còn lại còn có thể đến từ tịnh tiến camera hoặc che khuất. Ước lượng độ sâu và dự báo vị trí trong hệ world có thể hạn chế sai lệch ở các trường hợp này.

Seed **571034**, **21.3 s**, người **0** đổi từ track **14 → 30** sau khoảng cách 113 khung, có cả hai cờ quay và mặc giống nhau. Dùng `python run_lab.py view --mssv 2A202603951 --index 0` trong `src/robot`. Dữ liệu khung của trình xem có track 14 ở sát biên phải tại 10.1 s (box x = 1205–1239 px). Ở 21.3 s, track 30 xuất hiện gần cùng mép (x = 1202–1222 px), yaw rate −0.54 rad/s. Khoảng gián đoạn hơn 11 giây cho thấy giới hạn của cửa sổ nhớ xấp xỉ 9 giây tính từ lần cập nhật cuối (`max_age = 30`, `reid_memory = 60`, 10 Hz). Cờ mặc giống nhau tự nó chỉ nhận diện tình huống rủi ro. [Từng sự kiện Robot](../../src/robot/results/diagnose_tuning_events.csv)

## Robot · D và bonus Re-ID dài hạn

**Dự đoán ban đầu**

> Tôi dự đoán bộ nhớ Re-ID dài hạn sẽ tăng IDF1 và giảm IDSW ở tuning normal khi người quay lại sau khi track đã bị xóa; ở dense, người mặc giống nhau có thể kéo HOTA xuống vì bị cấp lại nhầm ID.

Thử `{"reid_memory": 60}` trên tuning và chốt nhãn `reid-60` vì HOTA tăng ở cả hai mật độ. C đã bật `appearance` nên cấu hình D chỉ có một khóa. Thư viện lưu EMA của track đã xóa trong 60 khung. Một detection đủ điểm có thể nhận lại ID khi khoảng cách cosine nhỏ nhất không quá 0.15. [Cấu hình Re-ID](../../src/robot/configs/D-reid-memory.json)

| Split, mật độ | HOTA C → Re-ID | IDF1 C → Re-ID | IDSW C → Re-ID |
|---|---:|---:|---:|
| tuning, normal | 0.4249 → 0.4425 | 0.4641 → 0.5016 | 79.50 → 68.50 |
| tuning, dense | 0.3552 → 0.3708 | 0.4012 → 0.4324 | 145.75 → 129.50 |
| eval, normal | 0.4280 → 0.4682 | 0.4566 → 0.5306 | 79.50 → 63.00 |
| eval, dense | 0.3726 → 0.3998 | 0.4024 → 0.4528 | 132.50 → 112.25 |

Kết quả đúng về IDF1 và IDSW ở normal. HOTA dense vẫn tăng 0.0272 trên eval, đồng thời rủi ro nhầm người mặc giống nhau có thật. Tại **10.3 s** ở seed **571034**, một lượt replay tuning ghi nhận detection của người **1** được cấp lại ID **3**, gần nhất với vector lưu trong thư viện (khoảng cách cosine **0.0671**). ID 3 từng trùng box thật của người **0** tại 2.4 s (IoU ≥ 0.5). Hai người thuộc cùng cặp mặc giống nhau trong mô phỏng. Thêm điều kiện về vị trí trở lại hoặc đặc trưng phân biệt tốt hơn có thể chặn kiểu tái sử dụng này. Lượt replay chỉ đo trên tuning bằng dữ liệu mô phỏng, không dùng nhãn thật khi tracker chọn ID. [D tuning của Robot](../../src/robot/results/D_tuning.csv) · [D eval của Robot](../../src/robot/results/D.csv)

## So sánh hai nhánh

Cặp chỉ đổi một thành phần tăng HOTA nhiều nhất ở **eval normal, trung bình 4 seed** là bật **ByteTrack** sau Mahalanobis + Hungarian ở AV (0.5308 → 0.5663, **+0.0355**) và bật **CMC** sau ByteTrack + ReID ở Robot (0.3182 → 0.4126, **+0.0944**). Hai cặp này vẫn dẫn đầu ở eval dense, lần lượt **+0.0277** và **+0.0751**. Xe bị che vẫn có thể để lại phản hồi LiDAR yếu, còn tọa độ AV đã được đổi sang hệ world. Robot dùng box ở hệ ảnh, nên một cú quay dịch đồng thời nhiều detection và có thể đẩy các cặp đúng ra khỏi cổng IoU. CMC xử lý sự lệch tọa độ trước bước liên kết. HOTA của hai nhánh dùng hàm tương đồng khác nhau, vì thế so hiệu ứng trong từng cảnh bằng chênh lệch cấu hình. [B của AV](../../src/av/results/B.csv) · [B của Robot](../../src/robot/results/B.csv)
