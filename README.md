# OULAD Risk

**Hệ thống AI dự đoán nguy cơ học yếu của sinh viên từ dữ liệu LMS và đưa ra gợi ý cải thiện học tập.**

OULAD Risk phân tích hành vi học tập của sinh viên trên hệ thống quản lý học tập (LMS): tần suất truy cập, mức độ đều đặn, tài liệu đã xem, tình hình nộp bài và điểm số. Từ đó hệ thống phát hiện sớm những sinh viên có nguy cơ rớt môn hoặc bỏ học ngay từ giữa học kỳ, giải thích các yếu tố dẫn đến nguy cơ và đề xuất hướng cải thiện cho từng sinh viên.

## Tính năng

- **Dự đoán sớm:** ước lượng xác suất học yếu tại các mốc tuần 4, 8, 12, 16 của học kỳ và chia thành 3 mức: An toàn, Cần chú ý, Nguy cơ cao.
- **Giải thích kết quả:** chỉ ra những yếu tố làm tăng nguy cơ, cho cả lớp và cho từng sinh viên (SHAP, Feature Importance).
- **Gợi ý cải thiện cá nhân hóa:** so sánh với nhóm sinh viên học tốt cùng học phần, ưu tiên những thay đổi giúp giảm nguy cơ nhiều nhất, kèm tài liệu học tập nên xem.
- **Trực quan hóa:** dashboard theo lớp học phần, theo nhóm học tập và theo từng cá nhân.
- **Bảo mật dữ liệu:** ẩn danh mã sinh viên, có cơ chế đăng nhập, tuân thủ quy định bảo vệ dữ liệu cá nhân.

## Bài toán

| | |
|---|---|
| Loại bài toán | Phân loại nhị phân có giám sát trên dữ liệu dạng bảng |
| Đầu vào | Thông tin sinh viên, hành vi truy cập LMS và điểm các bài đánh giá **tính đến tuần thứ t** của học kỳ |
| Biến mục tiêu | `at_risk = 1` nếu kết quả cuối cùng là Fail hoặc Withdrawn, ngược lại `at_risk = 0` |
| Chỉ số đánh giá | Accuracy, Precision, Recall, F1-score, ROC-AUC (ưu tiên Recall của lớp có nguy cơ) |

## Dữ liệu

Dự án sử dụng **Open University Learning Analytics Dataset (OULAD)**, gồm 7 bảng dữ liệu về hơn 32.000 sinh viên trong 7 học phần, với hơn 10 triệu bản ghi tương tác trên LMS.

| Bảng | Nội dung |
|---|---|
| `studentInfo` | Thông tin sinh viên và kết quả cuối cùng |
| `studentRegistration` | Ngày đăng ký, hủy đăng ký học phần |
| `studentVle` | Số lượt truy cập (click) hằng ngày vào từng tài nguyên |
| `vle` | Danh sách tài nguyên học tập và loại tài nguyên |
| `assessments` | Bài đánh giá: loại, hạn nộp, trọng số |
| `studentAssessment` | Ngày nộp bài và điểm của sinh viên |
| `courses` | Học phần và thời lượng |

Nguồn: [Kaggle – OULAD](https://www.kaggle.com/datasets/mexwell/open-university-learning-analytics) · [Trang gốc Open University](https://analyse.kmi.open.ac.uk/open-dataset)

## Phương pháp

1. **Phân tích khám phá (EDA):** phân bố kết quả, hành vi truy cập theo tuần, điểm số, dữ liệu thiếu.
2. **Tiền xử lý:** xử lý dữ liệu thiếu, trùng lặp, ngoại lệ; mã hóa biến phân loại; chuẩn hóa.
3. **Feature Engineering:** tổng lượt truy cập, số ngày hoạt động, xu hướng truy cập theo tuần, lượt truy cập theo loại tài nguyên, tỷ lệ nộp bài, điểm trung bình, tỷ lệ nộp trễ…
4. **Mô hình:** Logistic Regression (baseline), Random Forest, XGBoost, MLP.
5. **Tinh chỉnh:** RandomizedSearchCV / Optuna kết hợp Stratified K-Fold.
6. **Đánh giá:** chia dữ liệu theo thời gian (train trên các lớp năm 2013, test trên các lớp năm 2014) để tránh rò rỉ dữ liệu.
7. **Giải thích và gợi ý:** SHAP, Permutation Importance, gợi ý dựa trên luật và hành vi của nhóm học tốt, phân nhóm học tập bằng K-Means.

## Công nghệ

| Thành phần | Công nghệ |
|---|---|
| Xử lý dữ liệu, học máy | Python, Pandas, NumPy, Scikit-learn, XGBoost, SHAP |
| Huấn luyện | Jupyter Notebook trên Kaggle |
| Web demo | Streamlit |
| API | FastAPI |
| Quản lý mã nguồn | Git, GitHub |

## Cấu trúc dự án

```
oulad-risk/
├── backend/            # Xử lý dữ liệu, mô hình học máy, API
├── frontend/           # Giao diện web demo (Streamlit)
├── data/
│   ├── raw/            # Dữ liệu gốc OULAD
│   └── processed/      # Dữ liệu sau tiền xử lý và tạo đặc trưng
├── models/             # Mô hình đã huấn luyện
├── notebooks/kaggle/   # Notebook phân tích và huấn luyện trên Kaggle
├── reports/figures/    # Biểu đồ và kết quả đánh giá
├── docs/               # Đề cương, tài liệu tổng quan thuật toán
├── tests/              # Kiểm thử
├── requirements.txt
└── README.md
```

## Cài đặt

Yêu cầu Python 3.10 – 3.13.

```bash
git clone https://github.com/<tai-khoan>/oulad-risk.git
cd oulad-risk
python -m venv .venv
.venv\Scripts\activate            # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Tải bộ dữ liệu OULAD và giải nén 7 file CSV vào `data/raw/`.

## Lộ trình phát triển

- [x] Xác định bài toán, lập đề cương
- [x] Nghiên cứu thuật toán
- [ ] Khảo sát dữ liệu, dựng môi trường
- [ ] Thu thập dữ liệu và phân tích khám phá (EDA)
- [ ] Tiền xử lý dữ liệu
- [ ] Feature Engineering và mô hình baseline
- [ ] Huấn luyện mô hình chính
- [ ] Tinh chỉnh siêu tham số
- [ ] Xây dựng web demo
- [ ] Đánh giá, kiểm thử, đóng gói
- [ ] Báo cáo và bảo vệ

## Tác giả

**Võ Hoàng Khang** – MSSV 234923, Khoa Công nghệ thông tin, Trường Đại học Nam Cần Thơ
Giảng viên hướng dẫn: **ThS. Võ Văn Phúc**
Đồ án 2 – chuyên ngành Công nghệ thông tin, năm học 2026–2027

## Trích dẫn dữ liệu

Kuzilek J., Hlosta M., Zdrahal Z. (2017). Open University Learning Analytics dataset. *Scientific Data* 4, 170171. Giấy phép CC BY 4.0.
