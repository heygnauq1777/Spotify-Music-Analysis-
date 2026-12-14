# CSC17104 – Final Project: Spotify Global Music Analysis (2009–2025)

## 1. Thông tin thực hiện
- **Sinh viên thực hiện:** `Nguyễn Đình Minh Quang` — MSSV: `24127520`
- **Quy mô nhóm:** `n = 1` (2 câu hỏi nghiên cứu: 1 Non-ML, 1 ML)
- **Phân công:** Cá nhân tự thực hiện toàn bộ quy trình từ thu thập, khám phá, phân tích, xây dựng mô hình ML đến trình bày kết quả.

---

## 2. Mô tả Dataset
- **Tên dataset:** Spotify Global Music Dataset (2009–2025)
- **Nguồn:** Kaggle — [https://www.kaggle.com/datasets/wardabilal/spotify-global-music-dataset-20092025](https://www.kaggle.com/datasets/wardabilal/spotify-global-music-dataset-20092025) (Tác giả: `wardabilal`)
- **File sử dụng chính:** `data/raw/track_data_final.csv` (8.778 dòng, 15 cột) — chọn bản raw thay vì `spotify_data clean.csv` để tự thực hiện và ghi nhận toàn bộ quá trình làm sạch dữ liệu.
- **License:** [CC0: Public Domain](https://creativecommons.org/publicdomain/zero/1.0/)
- **Related Public Notebooks:** Không sao chép từ notebook công khai nào trên Kaggle. Các câu hỏi phân tích xu hướng có kiểm soát biến nhiễu (`album_type`), kiểm định Bootstrap 95% CI, Robustness check (D2–D6) và mô hình ML chia tập theo thời gian (time-based split) đều được tự thiết kế riêng cho đồ án này.

---

## 3. Danh sách câu hỏi nghiên cứu
1. **Câu hỏi 1 (Non-ML — `02_analysis.ipynb`):**  
   *Từ năm 2009 đến 2025, thời lượng bài hát (`track_duration_ms`) và tỷ lệ bài hát gắn nhãn `explicit` trên Spotify có xu hướng thay đổi như thế nào qua các giai đoạn, và xu hướng rút ngắn thời lượng có còn giữ nguyên khi kiểm soát theo loại phát hành (`album_type`: single vs. album) không?*
2. **Câu hỏi 2 (ML — `03_ml_question.ipynb`):**  
   *Một nghệ sĩ hoặc hãng thu âm có thể dự đoán một bài hát có đạt mức độ phổ biến cao (`track_popularity >= 60`) hay không dựa trên vị thế hiện tại của nghệ sĩ (`artist_popularity`, `artist_followers`) và cấu trúc phát hành (`track_duration_min`, `explicit`, `album_type`, `album_total_tracks`, `track_number`, `release_month`)?*

---

## 4. Key Findings (Kết quả chính)
- **Làm sạch dữ liệu (`8.778 → 7.297` dòng):** Loại bỏ 201 dòng thiếu ngày/tháng đầy đủ (`YYYY` hoặc `YYYY-MM`) và 1.280 dòng phát hành trước năm 2009.
- **Xu hướng thời lượng bài hát:** Từ giai đoạn `2009–2014` sang `2020–2025`, thời lượng trung bình giảm **`0,696 phút`** (~42 giây), với khoảng tin cậy 95% Bootstrap là **`[-0,751, -0,635]` phút**. Kết luận này giữ vững khi kiểm tra độ bền vững trên nhóm 1–10 phút (`-0,693 phút`, `95% CI: [-0,753, -0,639]`) và đúng ở cả `single` lẫn `album`.
- **Mô hình Machine Learning (Time-based split: Train 2009–2022 `n=5.345`, Test 2023–2025 `n=1.952`):**
  - `DummyClassifier` (Baseline): `F1 = 0.0000`, `ROC-AUC = 0.5000`
  - `LogisticRegression`: `F1 = 0.7735`, `ROC-AUC = 0.8866` (CV Train: `0.7495`)
  - `RandomForestClassifier`: `F1 = 0.7605`, `ROC-AUC = 0.8675` (CV Train: `0.7983`)
  - **Yếu tố quan trọng nhất (Permutation Importance):** Vị thế của nghệ sĩ (`artist_popularity`, `log_artist_followers`).

---

## 5. Hướng dẫn cài đặt và chạy lại
1. **Tạo môi trường Conda:**
   ```bash
   conda env create -f environment.yml
   conda activate pkhdl-spotify
   ```
2. **Tải dữ liệu:** Tải dataset từ link Kaggle ở mục 2 và giải nén `track_data_final.csv` vào thư mục `data/raw/`.
3. **Chạy các notebook theo thứ tự:**
   - `notebooks/01_collection_exploration.ipynb`
   - `notebooks/02_analysis.ipynb`
   - `notebooks/03_ml_question.ipynb`
