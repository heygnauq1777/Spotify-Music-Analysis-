# LLM Usage Log

Tài liệu này ghi nhận quá trình sử dụng công cụ AI (LLM) như một trợ giảng/gia sư hỗ trợ trong quá trình thực hiện đồ án môn **CSC17104 – Programming for Data Science**.

| Ngày | Công cụ | Nội dung đã hỏi / nhờ hỗ trợ | Cách kiểm chứng và điều chỉnh |
| :--- | :--- | :--- | :--- |
| 2026-12-12 | Antigravity (Gemini) | Lên lộ trình 3 ngày cho 1 người (`n=1`) bám sát `CSC17104_2026_Final_Project.pdf`, thiết lập cấu trúc repo và `environment.yml`. | Tự tạo thư mục, khởi tạo Git và cài đặt môi trường `pkhdl-spotify`, bổ sung `seaborn` và `ipykernel` khi chạy thực tế. |
| 2026-12-12 | Antigravity (Gemini) | Tạo khung code khám phá dữ liệu (`01_collection_exploration.ipynb`) và kiểm tra lỗi thiếu thư viện. | Tự chạy toàn bộ notebook, kiểm tra bảng `describe()` và `Missing Data`, phát hiện giá trị `track_duration_ms = 0.0` và cập nhật số liệu thực tế vào phần Tổng kết. |
| 2026-12-13 | Antigravity (Gemini) | Gợi ý 2 câu hỏi nghiên cứu (Non-ML đáp ứng D2–D6, ML đáp ứng 6 yêu cầu) và tạo khung code cho `02_analysis.ipynb`, `03_ml_question.ipynb`. | Tự chạy code, kiểm tra số dòng bị loại ở từng bước, hiểu rõ vai trò biến nhiễu `album_type` và các bước trong `Pipeline` / `GridSearchCV`. |
| 2026-12-14 | Antigravity (Gemini) | Rà soát nguy cơ *temporal data leakage* ở câu hỏi ML và kiểm tra nguyên nhân mất 201 + 1.280 dòng khi lọc `album_release_date`. | Tự chạy cell kiểm tra độ dài chuỗi ngày (`10` vs `4` vs `7` ký tự) để xác nhận 201 dòng `NaT` và 1.280 dòng `< 2009`, sau đó cập nhật lại phát biểu câu hỏi ML cho chính xác. |
| 2026-12-14 | Antigravity (Gemini) | Trích xuất biểu đồ từ `02_analysis.ipynb` và `03_ml_question.ipynb`, thiết kế slide HTML 16:9 và xuất file PDF thuyết trình (`Spotify_Trends_Popularity_Presentation.pdf`). | Kiểm tra lại số liệu, biểu đồ chèn đúng slide (Slide 5 & Slide 8) và đối chiếu nội dung trình bày với kết quả thực tế trong các notebook. |
