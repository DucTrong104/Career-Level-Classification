# Dự Án Phân Loại Mức Độ Sự Nghiệp (Career Level Classification)

Dự án xây dựng mô hình học máy toàn diện giúp phân loại mức độ sự nghiệp (`career_level`) từ các thông tin tuyển dụng thực tế như tiêu đề công việc, mô tả công việc, địa điểm, chức năng phòng ban, và lĩnh vực công nghiệp.

## 📋 Tóm Tắt Các Kỹ Thuật Đã Sử Dụng

### 1. Tiền Xử Lý Dữ Liệu (Data Preprocessing)
- **Xử lý giá trị thiếu (Handling NaNs):** Loại bỏ các dòng khuyết bằng `.dropna()`.
- **Chuẩn hóa Địa điểm (Location Cleaning):**
  - Rút trích mã viết tắt 2 chữ cái của bang Hoa Kỳ (ví dụ: `TX`, `WA`) thông qua Regex.
  - Sử dụng từ điển mapping thủ công (`us_state_to_abbrev`) để chuẩn hóa tên bang đầy đủ về dạng viết tắt (ví dụ: `Texas` thành `TX`).
- **Xử lý dữ liệu hỗn hợp:** Ép kiểu toàn bộ các thuộc tính văn bản thành chuỗi (`astype(str)`) trước khi vectorize để tránh lỗi kiểu dữ liệu số nguyên phát sinh đột xuất.

### 2. Trích Xuất Đặc Trưng (Feature Extraction)
Sử dụng `ColumnTransformer` tích hợp nhiều bộ chuyển đổi song song:
- **`TfidfVectorizer` (TF-IDF):** 
  - Áp dụng trên các cột văn bản (`title`, `description`, `industry`).
  - Đối với thuộc tính cực kỳ dài và phức tạp là `description`, cấu hình n-gram từ (1, 2) và thiết lập ngưỡng tần suất từ `min_df=0.01` và `max_df=0.99` nhằm loại bỏ những từ quá hiếm gặp hoặc quá phổ biến, ngăn bùng nổ số chiều đặc trưng.
- **`OneHotEncoder`:** 
  - Áp dụng trên cột phân loại rời rạc (`location`, `function`).
  - Thiết lập thuộc tính `handle_unknown='ignore'` giúp Pipeline tránh lỗi khi gặp giá trị mới lạ ở tập kiểm thử.

### 3. Xử Lý Mất Cân Bằng Lớp (Class Imbalance)
- Áp dụng phương pháp tạo mẫu tổng hợp nâng cao **`SMOTEN`** (Synthetic Minority Over-sampling Technique for Nominal) dành riêng cho dữ liệu dạng chuỗi/định danh.
- Thiết lập chiến lược lấy mẫu cụ thể (`sampling_strategy`) để bổ sung các lớp thiểu số vô cùng khan hiếm lên số lượng mẫu mong muốn:
  - `bereichsleiter`: nâng lên 1,000 mẫu.
  - `specialist`, `director_business_unit_leader`, `managing_director_small_medium_company`: nâng lên 100 mẫu mỗi loại.

### 4. Lựa Chọn Đặc Trưng & Mô Hình Hóa (Feature Selection & Classifier)
- **`SelectPercentile(chi2, percentile=10)`:** Giữ lại top 10% tập đặc trưng tối ưu nhất dựa trên thuật toán Chi-Square, tăng tốc độ huấn luyện của mô hình.
- **`RandomForestClassifier`:** Thuật toán rừng ngẫu nhiên mạnh mẽ làm bộ phân lớp chính để phân loại thành 6 mức độ sự nghiệp mục tiêu.

## 🖥️ Trực Quan Hóa Với Three.js
- Dự án bao gồm file `index.html` được thiết kế với thư viện **Three.js** 3D tương tác mô phỏng không gian phân cụm của các đặc trưng học máy.
