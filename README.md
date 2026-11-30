# Day 16 · Đề C · Chọn mẫu đa dạng trong ngân sách gán nhãn

**Người nộp:** T044-Nguyễn Xuân Anh-2A202603101  
**Kho ứng viên:** 400 ảnh Mapillary Việt Nam trong `mapillary_vn.zip`  
**Ngân sách:** 20 ảnh mỗi phương pháp · **Seed:** 16

**Kết quả chính:** Đa dạng 14/20 ảnh khó, 19 nhóm cảnh. Ngẫu nhiên 10/20 ảnh khó, 20 nhóm cảnh. Cả hai có 0/190 cặp bị pHash gắn cờ và 0/16 cặp gần trùng đã xác minh.

## Mở bài và kiểm minh chứng

| Tệp hoặc thư mục | Nội dung |
| --- | --- |
| [01_LAB_C.ipynb](01_LAB_C.ipynb) | Notebook có kết quả đã chạy, mã và hướng dẫn tiếng Việt |
| [02_Random_Sampling](02_Random_Sampling/) · [03_Diversity_Sampling](03_Diversity_Sampling/) | Mỗi thư mục có 20 JPEG, đánh số theo thứ hạng |
| [04_Evaluation.csv](04_Evaluation.csv) · [05_Visualizations](05_Visualizations/) | Số đo kèm mẫu số, biểu đồ, bảng ảnh và các ca minh họa |
| [06_Report.md](06_Report.md) · [07_Demo.md](07_Demo.md) | Báo cáo nghiên cứu theo khung giảng viên và kịch bản phản biện |
| [submission.json](submission.json) · [data_manifest.csv](data_manifest.csv) | Cấu hình và nguồn, quyền, SHA-256 cho toàn bộ kho |
| [selected.csv](evidence/selected.csv) · [pairs.csv](evidence/pairs.csv) | Bảng minh chứng theo đúng cột của Đề C |
| [visual_images.csv](evidence/visual_images.csv) · [visual_pairs.csv](evidence/visual_pairs.csv) | Nhận xét theo mã xem ảnh và quy tắc xác minh |
| [all_phash_pairs.csv](evidence/all_phash_pairs.csv) · [attribution.csv](evidence/attribution.csv) | Khoảng cách từng cặp, trạng thái kiểm và ghi công từng ảnh chọn |
| [run_info.json](evidence/run_info.json) · [review_inputs.zip](evidence/review_inputs.zip) | Phiên bản lần chạy và đầu vào đánh giá để tái lập |

## Chạy lại trên Google Colab

1. Mở [Google Colab](https://colab.research.google.com/) và dùng **File → Upload notebook** để mở `01_LAB_C.ipynb`.
2. Qua thanh **Files**, tải `mapillary_vn.zip` ở thư mục Hackathon và `evidence/review_inputs.zip` của LAB vào `/content`. Có thể để tệp trong Drive riêng rồi cập nhật `input_default` và `review_default` ở ô cấu hình. Đọc ZIP trực tiếp, giữ nguyên tên và nội dung. SHA-256 mong đợi của ZIP là `2aaa92ecb6dfdad41677133df20a88037e5e518fb71f69aa7ff6b7bbbce0dbfd`.
3. Chọn **Runtime → Change runtime type → T4 GPU** nếu tùy chọn có sẵn. Ô cấu hình in thiết bị thực tế kiểu `cuda` hoặc `CPU`. PyTorch cần bản từ 2.6 để đọc checkpoint CLIP được ghim. Ô đầu tự cài các thư viện cần thiết.
4. Chọn **Runtime → Run all**. Lần đầu cần mạng để tải checkpoint CLIP của OpenAI. Cuối notebook sẽ hiện bảng, biểu đồ và ảnh. Tệp sinh lại được ghi vào `/content/DAY16_LAB_C_rerun`. Tải về trước khi đóng phiên nếu cần giữ kết quả.
5. Nếu số học khác phiên khiến danh sách đổi, ô kiểm dừng và báo nguyên nhân. Để kiểm lại đúng danh sách gốc, xem kết quả đã lưu trong notebook hoặc chạy lại cùng phiên bản CPU ở [run_info.json](evidence/run_info.json). Muốn chấm một danh sách khác cần lập phiếu xem ảnh và cặp mới.

Bản bàn giao đã thực thi trên **CPU Windows**. Phiên Colab ở trình duyệt hiện tại chưa xác minh được do trình duyệt dừng thao tác tự động trước khi mở được phiên.

## Chạy lại trên Windows hoặc Linux

Dùng Python 3.12 và môi trường riêng. Cài PyTorch theo [trang chính thức](https://pytorch.org/get-started/locally/) và các gói dưới đây. Để dùng phiếu đi kèm bản nộp này hoặc chạy trên máy khác, chỉ rõ vị trí ZIP, phiếu và thư mục kết quả trong ô cấu hình hoặc bằng `LAB_C_ARCHIVE`, `LAB_C_REVIEW`, `LAB_C_OUTPUT`.

```bash
python -m pip install transformers==4.51.3 ImageHash==4.3.2 scikit-learn==1.9.1 scipy==1.18.1 numpy==2.5.5 Pillow==13.0.0 pandas==3.1.1 matplotlib==3.11.2 jupyter nbconvert
python -m jupyter nbconvert --execute --to notebook --ExecutePreprocessor.timeout=1800 --output 01_LAB_C_rerun.ipynb 01_LAB_C.ipynb
```

Khi demo nhanh, mở notebook đã có kết quả để xem các ô cuối. Có thể mở [bảng 380 cặp](evidence/all_phash_pairs.csv), lọc `phash_flag=true` và đối chiếu cùng [phiếu cặp](evidence/visual_pairs.csv).

## Khung báo cáo nộp bài

### Vấn đề và nghiên cứu

Thực nghiệm so sánh việc giữ ảnh khó, độ phủ cảnh và trùng lặp trong hai tập cùng ngân sách 20 ảnh. CLIP biểu diễn ảnh để phân cụm và gợi ý ảnh khó từ mô tả. [Radford và cộng sự, ICML 2021](https://proceedings.mlr.press/v139/radford21a.html).

### Dữ liệu và quyền sử dụng

Cả hai cách chọn từ cùng 400 JPEG Mapillary Việt Nam. Đã đối chiếu ID, tác giả, đường dẫn, quyền sử dụng và SHA-256. Toàn bộ ảnh có nguồn CC BY-SA 4.0 và được ghi công theo từng ID. Kho nghiêng về ảnh Hà Nội và bối cảnh có đèn giao thông. [Manifest](data_manifest.csv) · [Ghi công từng ảnh](evidence/attribution.csv).

### Cài đặt và chạy lại

Đối chứng lấy không hoàn lại với seed 16. Phương pháp đề xuất dùng CLIP ViT-B/32, K-Means 20 cụm, ưu tiên tín hiệu khó và lọc pHash. Bản lưu đã chạy trên Windows CPU với Python 3.12.10, PyTorch 2.15.0+cpu, Transformers 4.51.3 và scikit-learn 1.9.1. Sau khi chạy các ô chọn mẫu, chạy ô **6. Kiểm chứng từ ảnh thật** để tính lại bảng từ phiếu đã khóa. [Notebook](01_LAB_C.ipynb) · [Thông tin lần chạy](evidence/run_info.json).

### Đối chứng và kết quả

| Chỉ số | Ngẫu nhiên | Đa dạng |
| --- | ---: | ---: |
| Ảnh khó đã xác minh | 10/20 (50%) | 14/20 (70%) |
| Nhóm cảnh vật lý | 20 | 19 |
| Cặp pHash gắn cờ ở ngưỡng 8 bit | 0/190 | 0/190 |
| Cặp gần trùng xác minh bằng mắt | 0/16 | 0/16 |

Phương pháp đề xuất giữ thêm 4 ảnh khó. Độ phủ cảnh thấp hơn một nhóm và hai cách cùng đạt 0 cặp gần trùng trong phần được xem. [CSV đánh giá](04_Evaluation.csv) · [Ảnh đã chọn](evidence/selected.csv) · [Cặp đã kiểm](evidence/pairs.csv) · [Biểu đồ](05_Visualizations/01_So_sanh.png).

### Phân tích lỗi và bước tiếp theo

Hai góc ảnh V04 và V10 thuộc hai cụm nhưng chụp cùng nút giao. Phiếu được Codex xem một lượt theo mã ẩn phương pháp. Khi kiểm thêm, có thể dùng nhiều seed và người chấm thứ hai để đo độ nhất quán. [Minh họa cùng cảnh](05_Visualizations/07_Cung_canh.jpg) · [Báo cáo chi tiết](06_Report.md).

### Demo và đóng góp

Nhóm gồm 5 thành viên (Nhóm T044):
- **Nguyễn Xuân Anh (2A202603101 - Nhóm trưởng)**: Thiết kế giải pháp trích chọn đa dạng (CLIP ViT-B/32 + K-Means 20 cụm + pHash), điều phối notebook `01_LAB_C.ipynb`, cấu hình `submission.json`, viết *Vấn đề và nghiên cứu*, đại diện nộp bài.
- **Nguyễn Bảo Khánh (2A202603191)**: Quản trị kho dữ liệu 400 ảnh Mapillary Việt Nam, xác minh bản quyền CC BY-SA 4.0 và mã SHA-256, lập `data_manifest.csv` và `attribution.csv`, viết *Dữ liệu và quyền sử dụng*.
- **Nguyễn Sỹ Kiên (2A202603245)**: Triển khai phương pháp đối chứng ngẫu nhiên (seed 16), chạy thử nghiệm mở rộng 200 seed, cấu hình môi trường `run_info.json`, viết *Cài đặt và chạy lại*.
- **Bùi Quang Huy (2A202603201)**: Thiết lập tiêu chí mẫu khó và cặp trùng, thực hiện kiểm chứng chéo 38 ảnh (`visual_images.csv`) và 32 cặp (`visual_pairs.csv`), lập `selected.csv`, `pairs.csv`, vẽ biểu đồ minh chứng, viết *Đối chứng và kết quả*.
- **Lê Ngọc Dũng (2A202603103)**: Phân tích ca sai V04/V10 (cùng cảnh khác góc) và ca ngoại lệ V37 (đường ray), xây dựng kịch bản trình bày demo và bộ câu hỏi phản biện tại [07_Demo.md](07_Demo.md), viết *Phân tích lỗi và bước tiếp theo*.

Chi tiết xem tại [06_Report.md](06_Report.md) và [07_Demo.md](07_Demo.md).

## Ghi công

Ảnh do các cộng tác viên Mapillary chụp. [Bảng ghi công](evidence/attribution.csv) nối từng ảnh được chọn với tác giả, liên kết ảnh gốc và giấy phép. Tệp JPEG trong hai thư mục mẫu là bản sao nguyên byte. Bảng ảnh minh họa được giảm kích cỡ, ghép và có ảnh cắt phục vụ kiểm chứng với vùng cắt được đánh dấu. Các hình có ảnh tuân theo CC BY-SA 4.0. [Hướng dẫn ghi công của Mapillary](https://help.mapillary.com/hc/en-us/articles/115001770409-CC-BY-SA-license-for-open-data) · [Giấy phép CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).


