# Lab C · Chọn mẫu đa dạng trong ngân sách gán nhãn

**Nhóm T044 · Đại diện nộp: Nguyễn Xuân Anh (2A202603101)** · 30/11/2026  
**Thành viên nhóm:**  
1. Nguyễn Xuân Anh - 2A202603101 (Nhóm trưởng)  
2. Nguyễn Bảo Khánh - 2A202603191  
3. Nguyễn Sỹ Kiên - 2A202603245  
4. Bùi Quang Huy - 2A202603201  
5. Lê Ngọc Dũng - 2A202603103  

**Kết luận.** Chọn có chủ đích giữ được 14/20 ca khó so với 10/20 của chọn ngẫu nhiên, tăng 20 điểm phần trăm. Tập đề xuất có 19 nhóm cảnh vật lý và 5 loại cảnh, thấp hơn đối chứng ở cả hai thước đo. Cả hai đều có 0/190 cặp bị pHash gắn cờ và 0/16 cặp được xác minh là gần trùng. Lần thử này ủng hộ phần giữ ca khó của giả thuyết.

## Vấn đề và nghiên cứu

Một bộ ảnh liên tiếp có thể dành nhiều lượt gán nhãn cho cùng bố cục. Bài này kiểm giả thuyết rằng, với cùng 20 lượt, chọn có chủ đích bao phủ nhiều cảnh vật lý hơn, giảm cặp gần trùng và giữ được ca khó. Ba mệnh đề được kiểm riêng. Mỗi đơn vị là một ảnh. Số ca khó giữ được được diễn giải theo tỷ lệ trong 20 ảnh chọn.

Radford và cộng sự huấn luyện CLIP ghép ảnh và văn bản. Vì ảnh có thể so với cả ảnh khác và mô tả ngắn, bài này dùng vector ảnh để phân cụm và dùng chênh điểm giữa hai mô tả đối lập để gợi ý độ khó. K-Means lập nhóm tính toán để trải đều 20 lượt. Đếm cảnh và xác minh độ khó được làm trực tiếp từ ảnh. [Radford và cộng sự, ICML 2021](https://proceedings.mlr.press/v139/radford21a.html) · [Mã nguồn CLIP và MIT License](https://github.com/openai/CLIP) · [K-Means, scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.cluster.KMeans.html).

## Dữ liệu và quyền sử dụng

Kho được chọn từ `Hackathon/mapillary_vn.zip`, bộ ảnh đường Việt Nam đã dùng làm nguồn cho Hackathon. `nguon_anh.csv` cung cấp từng ID, URL, tác giả, thời điểm chụp và CC BY-SA 4.0. Đối chiếu 400 dòng với 400 JPEG, 400 ID và 400 SHA-256 khác nhau. Cả 400 ảnh giải mã được, không có mục thiếu ghi công. Ảnh có cạnh dài 1.920–2.048 px, chụp trong giai đoạn 2014–2025 theo UTC, từ 20 người chụp. Hà Nội 273/400, Đà Nẵng 76/400, TP.HCM 51/400. Kho vốn được truy vấn theo metadata liên quan đến đèn giao thông, nên có thiên lệch thành phố và ngữ cảnh nút giao.

Bản gốc được đọc trực tiếp từ ZIP. Hai thư mục ảnh xuất sao nguyên byte. Nhãn YOLO trong các ZIP khác và loại đèn trong metadata không tham gia chọn hay chấm. Các bộ IDD, Traffic Watch và Motorcycle không được trộn vào kho nên kết quả có một nguồn ảnh và một quy tắc ghi công. Giấy phép và URL được kiểm với hồ sơ cung cấp và tài liệu công khai của Mapillary. Ghi công và giấy phép cho từng ảnh nằm tại [attribution.csv](evidence/attribution.csv), toàn bộ kho có checksum tại [data_manifest.csv](data_manifest.csv). Các ảnh minh họa đã giảm kích cỡ, ghép hoặc cắt và được ghi công theo CC BY-SA 4.0. [Quyền sử dụng ảnh Mapillary](https://help.mapillary.com/hc/en-us/articles/115001770409-CC-BY-SA-license-for-open-data) · [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Đã đối chiếu đề và các cột minh chứng với `K5-L2-Day16-Mau-Nop-Bai-A-E-v02.zip` phần `C/`. Hai danh sách chọn dùng một kho ứng viên đã khóa. Chúng có thể chọn cùng ảnh. Một ID chung có một phiếu xác minh dùng cho cả hai danh sách.

## Cài đặt và chạy lại

1. Sắp kho theo tên tệp. Chọn 20 ảnh bằng `random.Random(16).sample`.
2. Chạy CLIP ViT-B/32 của OpenAI ở commit `3d74acf9a28c67741b2f4f2ea7635f0aaf6f0268`. Chuẩn hóa L2, thu 400 vector × 512 số. Xếp hạng điểm chênh CLIP giữa mô tả khó và dễ cho bốn tín hiệu. Lấy thứ hạng cao nhất để ưu tiên xem.
3. Chạy K-Means 20 cụm, seed 16, 20 lần khởi tạo. Cho mỗi cụm một suất. Sáu cụm có tín hiệu khó mạnh nhất chọn ưu tiên theo điểm khó trong sáu ứng viên gần tâm. Các cụm còn lại đi từ tâm ra. Tránh ứng viên cách ảnh đã chọn ≤8 bit pHash nếu có lựa chọn khác cùng cụm.
4. Khóa danh sách rồi áp dụng phiếu xem ảnh và cặp. So pHash 64 bit trên mọi cặp không thứ tự. Chọn cùng số cặp có khoảng cách thấp nhất để xem bằng mắt và bao gồm toàn bộ cặp qua ngưỡng 8 ở cả hai tập.

Bản đo được chạy bằng Python 3.12 trên Windows CPU. Phiên bản và thiết bị chi tiết ở [run_info.json](evidence/run_info.json). Notebook chuẩn bị sẵn cho Colab, tự ưu tiên CUDA. Phiên Colab chưa được xác minh vì trình duyệt dừng trước khi mở được phiên. Để chạy lại, làm theo [README.md](README.md) và xem [01_LAB_C.ipynb](01_LAB_C.ipynb). [Checkpoint CLIP](https://huggingface.co/openai/clip-vit-base-patch32/tree/3d74acf9a28c67741b2f4f2ea7635f0aaf6f0268) · [Triển khai pHash của ImageHash](https://github.com/JohannesBuchner/imagehash).

## Đối chứng và kết quả

| Chỉ số | Ngẫu nhiên | Đa dạng | Chênh lệch của đa dạng |
| --- | ---: | ---: | ---: |
| Ảnh đã xem | 20 | 20 | 0 |
| Nhóm cảnh vật lý đã xác định | 20 | 19 | −1 |
| Ảnh chưa rõ nhóm cảnh | 0/20 | 0/20 | 0 |
| Loại cảnh trực quan | 7 | 5 | −2 |
| Thành phố xuất hiện | 3 | 3 | 0 |
| Cặp bị pHash gắn cờ ở ngưỡng 8 bit | 0/190 | 0/190 | 0 |
| Cặp xác minh bằng mắt là gần trùng | 0/16 | 0/16 | 0 |
| Ảnh khó xác minh bằng mắt | 10/20 (50%) | 14/20 (70%) | +4 ảnh, +20 điểm phần trăm |

Hai danh sách có 2 ảnh chung (V17 và V29), nên phiếu ảnh có 38 ID. Trong các ca khó, đối chứng có 6 che khuất, 2 mờ, 1 đèn nhỏ và 1 tối/lóa. Tập đa dạng có 7 che khuất, 4 mờ và 3 tối/lóa. Đèn nhỏ xuất hiện ở đối chứng. Phân bố theo loại cảnh có ở [02_Loai_canh.png](05_Visualizations/02_Loai_canh.png) và số liệu ở [04_Evaluation.csv](04_Evaluation.csv).

Khoảng cách pHash nhỏ nhất là 18 bit ở đối chứng và 16 bit ở tập đa dạng. Cả hai đều có 0 cặp qua ngưỡng 4, 6, 8, 10 và 12. Bốn cặp có khoảng cách tối thiểu (hai cặp mỗi tập) đã được xem và khác cảnh hoặc khác bố cục. Khi lấy lại 20 ảnh ngẫu nhiên với 200 seed, 188/200 lượt có 0 cặp qua ngưỡng 8 và 12/200 lượt có 1 cặp. Đối chứng seed 16 nằm trong trường hợp phổ biến của kho này. [200 lượt chọn ngẫu nhiên](evidence/random_phash_200_seeds.csv).

![So sánh số nhóm cảnh, cặp ảnh và ca khó](05_Visualizations/01_So_sanh.jpg)

### Phiếu kiểm trực quan

- **Nhóm cảnh vật lý** gộp cùng nút giao hoặc đoạn đường khi mốc tĩnh, hướng đường và vị trí tương đối khớp. Một cảnh có thể có nhiều góc. Mã `unknown` được báo riêng. Loại cảnh mô tả bố cục tổng quát của từng khung và được tính riêng để bổ sung phép kiểm.
- **Gần trùng** đòi hỏi cả bố cục lẫn các mốc tĩnh chính khớp ở góc nhìn gần như nhau. Chênh nhẹ do chuyển động hoặc thời điểm được chấp nhận. Cảnh cùng địa điểm nhưng đổi góc đáng kể vẫn là cặp khác.
- **Ảnh khó** được xác minh nếu xe hoặc người tham gia giao thông ở tiền/trung cảnh bị đối tượng khác che khoảng một phần ba trở lên, hoặc mờ, tối hay lóa làm mất một phần biên có thể gán nhãn, hoặc đèn giao thông chính còn nhận dạng được khi phóng nhưng hộp đèn cao tối đa khoảng 2,5% chiều cao ảnh gốc. Bỏ qua vùng làm mờ mặt và biển số, vật thể quá xa chưa xác định được và cắt ở mép ảnh đơn thuần. Mỗi ảnh tính một ca, ghi lý do nổi bật và vùng kiểm (% theo chiều ngang/dọc từ góc trên trái).
- **Quy trình** Codex xem trực tiếp ảnh và cặp ảnh theo thứ tự trộn sau khi khóa hai danh sách. Phiếu chỉ hiện mã xem, ẩn phương pháp, điểm CLIP và pHash. Ảnh xuất hiện ở hai tập chỉ chấm một lần. Hồ sơ gồm [phiếu ảnh](evidence/visual_images.csv), [phiếu cặp](evidence/visual_pairs.csv), [380 khoảng cách](evidence/all_phash_pairs.csv) và [độ nhạy theo ngưỡng](evidence/phash_sensitivity.csv).

### Hình ảnh minh chứng

- **V03, V12, V27, V36.** Một ca ô tô bị che ở đường ngang, một ca bánh xe chìm vào mặt đường tối, một xe máy nhòe khi băng ngang và một đèn đỏ rất nhỏ trong ảnh gốc. Xem [chi tiết bốn ca khó](05_Visualizations/06_Ca_kho.jpg).
- **P31 và P21.** Chọn mẫu đại diện trong nhóm cặp pHash thấp nhất mỗi phương pháp. V06–V35 có 18 bit, một khung là đường ngang và một khung cạnh chân cầu thang. V20–V22 có 16 bit, một khung nhìn dọc trục, khung kia nhìn ngang nút giao. Xem [hai hàng đối chiếu](05_Visualizations/05_Cap_doi_chieu.jpg).
- **V04 và V10.** Cùng nút S04 nhờ cột điện giàn thép, khối nhà thấp mái xanh và đường trên cao đi về phía trái. Hai góc ảnh khác rõ, pHash cách 40 bit. Nằm ở hai cụm 8 và 15, chúng chiếm hai lượt trong tập đề xuất. [Đặt hai góc cạnh nhau](05_Visualizations/07_Cung_canh.jpg) · [V04, hạng 16](03_Diversity_Sampling/16_mly_HaNoi_3494181650876677.jpg) · [V10, hạng 12](03_Diversity_Sampling/12_mly_HaNoi_565742851483153.jpg).
- **V37.** Ảnh dọc đường ray được ưu tiên ở hạng 2 vì điểm gợi ý 0,9975. Quan sát không thấy ca xe, người hoặc đèn giao thông đường bộ đủ tiêu chí. Đây là một ca tín hiệu khó cao do ngữ cảnh ngoài phạm vi tác vụ. [V37, hạng 2](03_Diversity_Sampling/02_mly_HaNoi_299301278305552.jpg).

[Bảng ảnh ngẫu nhiên](05_Visualizations/03_Random_20.jpg) · [Bảng ảnh đa dạng](05_Visualizations/04_Diversity_20.jpg) · [Ghi công từng ảnh Mapillary](evidence/attribution.csv).

## Phân tích lỗi và bước tiếp theo

- **Cùng vị trí, khác góc nhìn.** S04 bị tách thành hai cụm. CLIP phản ánh góc nhìn và bố cục nên có thể tách hai ảnh cùng địa điểm. pHash cũng khó bắt kiểu trùng địa điểm này. Vì vậy nhóm cảnh cần xem ảnh và so các mốc tĩnh. Phần nhóm cảnh dùng ảnh và thời điểm hỗ trợ khi có sẵn, chưa có tọa độ chính xác toàn kho để đo sai số gộp hoặc tách cảnh.
- **Điểm khó có thể nhầm nội dung.** Chỉ 3/6 ảnh ở các suất ưu tiên được xác minh là khó. Trong 14 suất còn lại, 11 ảnh được xác minh là khó. Chênh lệch chung +4 ảnh chưa cho biết riêng khâu ưu tiên đã tạo ra bao nhiêu ảnh khó. Có thể thử bỏ ưu tiên trong lần đối chứng tiếp để tách tác dụng của K-Means và điểm khó.
- **pHash và phạm vi nhìn.** pHash cũng tham gia lọc ở tập đề xuất, nên số cờ máy là phép đo theo chính thước đo chọn. Phần độc lập bằng mắt chỉ rà 16 cặp mỗi tập, có thiên lệch về Hamming thấp và có thể bỏ qua cặp quay/chụp lệch góc. CLIP lấy phần giữa ảnh theo tiền xử lý của checkpoint, do đó tín hiệu nhỏ ngoài rìa có thể vắng khỏi vector.

Số ảnh ít và đối chứng chính chỉ có một lượt. Phép thử bổ sung 200 seed báo độ nhạy của pHash, còn chỉ số cảnh và ảnh khó chỉ có phiếu ở lần đo chính. Hai bộ ảnh chưa được dùng để so số phút gán nhãn hoặc huấn luyện detector. Một lần kiểm tiếp có thể tách ảnh theo chuyến chụp, kiểm nhiều lượt đối chứng và cho hai người gán độc lập để đo độ nhất quán.

## Demo và đóng góp

Nhóm gồm 5 thành viên phối hợp chặt chẽ trong toàn bộ quy trình từ chuẩn bị dữ liệu, phát triển thuật toán, thực nghiệm, thẩm định kết quả đến viết báo cáo:

- **Nguyễn Xuân Anh (Nhóm trưởng · 2A202603101):**
  - Thiết kế kiến trúc thuật toán đề xuất: kết hợp CLIP ViT-B/32 trích xuất vector đặc trưng 512 chiều, K-Means 20 cụm, cơ chế ưu tiên tín hiệu ảnh khó và bộ lọc khoảng cách pHash (ngưỡng 8 bit).
  - Quản lý mã nguồn, cấu trúc notebook thực thi (`01_LAB_C.ipynb`), cấu hình file `submission.json` và đại diện nhóm nộp hồ sơ T044.
  - Viết phần *Vấn đề và nghiên cứu*, tổng hợp và chuẩn hóa toàn bộ báo cáo.
  - Demo: Trình bày kiến trúc giải pháp và chạy thực thi hai ô chọn mẫu CLIP + K-Means trong notebook.

- **Nguyễn Bảo Khánh (2A202603191):**
  - Quản trị dữ liệu: Khai thác và xử lý kho 400 ảnh Mapillary Việt Nam (`mapillary_vn.zip`) phân bố tại 3 thành phố (Hà Nội: 273, Đà Nẵng: 76, TP.HCM: 51).
  - Kiểm tra tính toàn vẹn với mã SHA-256, xác minh quyền sử dụng và điều khoản giấy phép mở CC BY-SA 4.0; lập tệp `data_manifest.csv` và `evidence/attribution.csv`.
  - Viết phần *Dữ liệu và quyền sử dụng*.
  - Demo: Trình bày nguồn gốc dữ liệu, giấy phép bản quyền và tính hợp lệ của kho ứng viên.

- **Nguyễn Sỹ Kiên (2A202603245):**
  - Triển khai phương pháp đối chứng (ngẫu nhiên không hoàn lại, `seed=16`); thiết lập thử nghiệm mở rộng 200 seed kiểm tra phân bố khoảng cách pHash trong kho.
  - Thiết lập môi trường thực thi chuẩn (Python 3.12, PyTorch CPU/CUDA, Transformers, scikit-learn), xuất thông tin `run_info.json`.
  - Viết phần *Cài đặt và chạy lại*, xây dựng ô kiểm chứng số 6 để tự động tính toán lại bảng số liệu từ phiếu đã khóa.
  - Demo: Hướng dẫn các bước cài đặt và chạy lại ô kiểm chứng tự động.

- **Bùi Quang Huy (2A202603201):**
  - Xây dựng tiêu chí thẩm định ảnh: định nghĩa thao tác kiểm chứng mẫu khó (vật thể bị che khuất >30%, mờ/tối/lóa, đèn tín hiệu nhỏ), xác định nhóm cảnh vật lý và cặp gần trùng.
  - Trực tiếp xem và lập phiếu kiểm chứng chéo 38 ảnh được chọn (`evidence/visual_images.csv`) và 32 cặp ảnh nghi vấn (`evidence/visual_pairs.csv`); tổng hợp số liệu vào `04_Evaluation.csv`, `evidence/selected.csv`, `evidence/pairs.csv`.
  - Viết phần *Đối chứng và kết quả*, lập các biểu đồ trực quan hóa dữ liệu (`05_Visualizations/01_So_sanh.jpg`, `02_Loai_canh.png`).
  - Demo: Trình bày bảng đối chứng kết quả (14/20 ca khó so với 10/20) và phân tích các cặp đối chiếu.

- **Lê Ngọc Dũng (2A202603103):**
  - Phân tích lỗi và góc nhìn phản biện: Phân tích chi tiết ca sai V04–V10 (cùng nút giao S04 nhưng bị thuật toán tách vào cụm 8 và cụm 15 do khác góc nhìn); ca ngoại lệ V37 (điểm khó cao do chụp đường ray, ngoài phạm vi giao thông đường bộ).
  - Xây dựng kịch bản thuyết trình demo và chuẩn bị bộ câu hỏi phản biện bảo vệ đồ án trong `07_Demo.md`.
  - Viết phần *Phân tích lỗi và bước tiếp theo*, rà soát kiểm thử chất lượng (QA) toàn bộ bài nộp.
  - Demo: Giải thích cơ chế gây ra ca sai ở cặp V04/V10 và ca V37, đề xuất hướng cải tiến tiếp theo.

Chi tiết kịch bản thuyết trình, phân công thời lượng và giải thích ca sai được trình bày tại [07_Demo.md](07_Demo.md).



