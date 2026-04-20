# Rice Leaf Disease Classification – FPTU AI 2026

## 1. Giới thiệu

Notebook này xây dựng pipeline phân loại bệnh lá lúa từ ảnh.
Metric đánh giá: **Macro F1-score**.
Ràng buộc: **≤ 30M parameters**.

---

## 2. Cách chạy

### Bước 1: Chuẩn bị dataset

Cấu trúc:

```
dataset/
├── train/
├── test_speedup/
└── label_mapping.json
```

Trong notebook:

```python
DATASET_ROOT = "/kaggle/input/competitions/fptu-can-tho-olympic-ai-2026"
```

---

### Bước 2: Cài đặt thư viện

```bash
pip install torch torchvision timm albumentations scikit-learn pandas tqdm
```

---

### Bước 3: Chạy notebook

* Bật GPU
* Run toàn bộ các cell theo thứ tự
* Notebook sẽ tự:

  * Train 10 models (5 folds × 2 seeds)
  * Lưu weight
  * Inference với TTA + ensemble

---

## 3. Kết quả đầu ra

File submission:


/kaggle/working/best_model_fold0.pth
/kaggle/working/best_model_fold1.pth
/kaggle/working/best_model_fold2.pth  
/kaggle/working/best_model_fold3.pth  
/kaggle/working/best_model_fold4.pth  

/kaggle/working/submission.csv

Format:

```
image_id,label
xxx.jpg,0
```

---

## 4. Ghi chú

* Thời gian chạy phụ thuộc GPU (≈ vài giờ)
* Seed đã cố định để đảm bảo reproducibility

---

## 5. Thông tin

* Competition: FPTU AI Olympic 2026
* Author: *(điền tên bạn)*
