# EEG Blink Detection 

> Phát hiện nháy mắt từ tín hiệu EEG sử dụng phân tích năng lượng Delta band (0.5–4 Hz) trên cửa sổ trượt tại kênh trán **Fp1 / Fp2**.

---

## Giới thiệu

Nháy mắt tự nhiên tạo ra điện thế nhiễu **(EOG artifact)** rất đặc trưng ở dải tần **Delta (0.5–4 Hz)** tại các điện cực vùng trán **(Fp1, Fp2)**. Dự án này tận dụng đặc điểm đó để xây dựng một pipeline phát hiện blink hoàn chỉnh, không cần học máy, chỉ dùng xử lý tín hiệu số.

**Nguyên lý hoạt động:**

```
EEG raw (Fp1, Fp2)
    ↓  Bandpass filter [0.5–40 Hz] + Notch [50/60 Hz]
    ↓  Sliding Window (1s epoch, 0.5s overlap)
    ↓  Welch PSD → Delta Power / Total Power Ratio
    ↓  Adaptive Threshold (percentile + k·σ)
    ↓  Bilateral Check (Fp1 AND Fp2) + Refractory Period (0.3s)
    ↓  Detected Blink Events
```

---

## Cấu trúc thư mục

```
EEG blink detection/
├── eeg_blink_detection.ipynb   # Notebook chính
└── EEG_blink/                  # Dữ liệu EEG (Georgia Tech — EEG-IO)
    ├── S01_data.csv
    ├── S01_labels.csv
    ├── S02_data.csv
    ├── S02_labels.csv
    ├── S04_data.csv
    ├── S04_labels.csv
    ├── S05_data.csv
    └── S05_labels.csv
```

---

##  Yêu cầu cài đặt

```bash
pip install mne numpy scipy matplotlib pandas
```

| Thư viện      | Mục đích                                 |
|---------------|------------------------------------------|
| `mne`         | Lọc tín hiệu EEG (FIR bandpass + notch) |
| `numpy`       | Tính toán mảng số                        |
| `scipy`       | Welch PSD (`scipy.signal.welch`)         |
| `matplotlib`  | Visualization tín hiệu và kết quả        |
| `pandas`      | Load CSV, bảng tóm tắt kết quả           |

---

##  Dataset

**Georgia Tech EEG-IO Dataset**, ghi bằng thiết bị **OpenBCI** tại 2 kênh trán:

| Trường        | Mô tả                             |
|---------------|-----------------------------------|
| Kênh          | Fp1, Fp2                          |
| Tần số lấy mẫu | ~256 Hz                          |
| Định dạng     | CSV (dấu phân cách `;`)           |
| Label         | Timestamp của các blink thực tế   |
| Subjects      | S01, S02, S04, S05                |

Cấu trúc file `*_data.csv`:

```
Time (s); FP1; FP2
0.000;  12.3; -5.1
0.004;  11.8; -4.9
...
```

Cấu trúc file `*_labels.csv`:

```
(2 dòng header)
3.12, 1
7.45, 1
...
```
> `1` = có blink tại timestamp tương ứng (đơn vị giây).

---

##  Hướng dẫn chạy

### Chạy trên Google Colab (khuyến nghị)

1. Upload notebook `eeg_blink_detection.ipynb` lên Google Colab.
2. Mount Google Drive và đặt folder `EEG_blink/` vào Drive.
3. Chỉnh đường dẫn trong cell **Load dữ liệu**:
   ```python
   DATA_PATH   = '/content/drive/MyDrive/EEG_blink/S01_data.csv'
   LABELS_PATH = '/content/drive/MyDrive/EEG_blink/S01_labels.csv'
   ```
4. Chạy toàn bộ notebook (`Runtime → Run all`).

### Chạy local (Jupyter Notebook)

```bash
jupyter notebook eeg_blink_detection.ipynb
```

Cập nhật đường dẫn local trong notebook:
```python
DATA_PATH   = 'EEG_blink/S01_data.csv'
LABELS_PATH = 'EEG_blink/S01_labels.csv'
```

---

##  Tham số chính

| Tham số          | Giá trị mặc định | Mô tả                                              |
|------------------|------------------|----------------------------------------------------|
| `WIN_SEC`        | `1.0` s          | Độ dài cửa sổ Sliding Window                       |
| `STEP_SEC`       | `0.5` s          | Bước trượt giữa các epoch                          |
| `DELTA_BAND`     | `(0.5, 4.0)` Hz  | Dải tần Delta để tính năng lượng                   |
| `K_SIGMA`        | `2.0`            | Hệ số ngưỡng thích nghi (adaptive threshold)       |
| `BILATERAL`      | `True`           | Yêu cầu cả Fp1 và Fp2 vượt ngưỡng                 |
| `REFRACTORY_SEC` | `0.3` s          | Thời gian refractory giữa 2 blink liên tiếp        |
| `USE_RATIO`      | `True`           | Dùng Delta/Total ratio thay vì Delta power tuyệt đối|
| `TOLERANCE_SEC`  | `3.0` s          | Ngưỡng tolerance khi đánh giá với ground truth     |

---

##  Pipeline chi tiết

### 1. Load dữ liệu EEG
Đọc file CSV với separator `;`, trích xuất cột `Time (s)`, `FP1`, `FP2` và tính tần số lấy mẫu từ median khoảng cách mẫu.

### 2. Tiền xử lý tín hiệu
- **Bandpass filter**: FIR Hamming, `[0.5–40 Hz]` — loại bỏ DC drift và nhiễu tần số cao.
- **Notch filter**: `50 Hz` và `60 Hz` — loại nhiễu điện lưới.

### 3. Sliding Window PSD
- Chia tín hiệu thành các epoch dài 1s, bước 0.5s.
- Với mỗi epoch: tính PSD bằng **Welch method** → tích phân để ra **Delta power** và **Total power**.
- Lưu `Delta/Total ratio` tại thời điểm trung tâm epoch.

### 4. Adaptive Threshold
```python
threshold = percentile(delta_power, 10%) + k_sigma × std(delta_power)
threshold = max(threshold, 0.55)   # sàn tối thiểu
```

### 5. Phát hiện blink
- **Bilateral check**: epoch được chọn khi **cả Fp1 và Fp2** vượt ngưỡng.
- **Refractory period**: bỏ qua mọi blink trong vòng 0.3s sau blink trước.

### 6. Đánh giá kết quả
So sánh thời điểm detect với ground truth label, tính:
- **True Positive (TP)**: detect trong vòng ±`TOLERANCE_SEC` của ground truth.
- **False Positive (FP)**: detect không khớp ground truth nào.
- **False Negative (FN)**: ground truth không được detect.

---

##  Visualization

Notebook tạo 2 loại biểu đồ:

**Biểu đồ tổng quan (Overview):**
- Tín hiệu EEG (Fp1, Fp2) toàn bộ recording.
- Delta power theo thời gian cho cả 2 kênh.
- Đường ngưỡng thích nghi.
- Vùng vàng = detected blinks | Đường xanh lá = ground truth.

**Zoom từng blink:**
- Phóng to ±1.5s xung quanh mỗi blink được phát hiện.
- Hiển thị tín hiệu thô + PSD tương ứng.

---

## Tài liệu tham khảo

- **Dataset**: [Georgia Tech EEG-IO Dataset](https://www.kaggle.com/datasets/)
- **MNE-Python**: [mne.tools](https://mne.tools/stable/index.html)
- **Welch PSD**: Welch, P.D. (1967). *The use of Fast Fourier Transform for the estimation of power spectra.*
- **EOG Artifacts in EEG**: Croft & Barry (2000). *Removal of ocular artifact from the EEG.*

---

<p alig</p>
