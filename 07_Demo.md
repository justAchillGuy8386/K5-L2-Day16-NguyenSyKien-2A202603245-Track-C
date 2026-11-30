# Demo Lab C · T044

**Nhóm T044 · Đại diện nộp: Nguyễn Xuân Anh (2A202603101)** · Dự kiến 4 phút  
**Danh sách 5 thành viên tham gia:**  
1. **Nguyễn Xuân Anh (2A202603101 - Nhóm trưởng)**: Thiết kế giải pháp, điều phối chung  
2. **Nguyễn Bảo Khánh (2A202603191)**: Quản trị dữ liệu & Bản quyền Mapillary  
3. **Nguyễn Sỹ Kiên (2A202603245)**: Đối chứng ngẫu nhiên & Tái lập môi trường  
4. **Bùi Quang Huy (2A202603201)**: Thẩm định minh chứng ảnh & Trực quan hóa  
5. **Lê Ngọc Dũng (2A202603103)**: Phân tích lỗi (Error Analysis) & Trả lời phản biện  

| Thời gian | Người trình bày | Mở trên màn hình | Lời trình bày |
| --- | --- | --- | --- |
| 0:00–0:40 | **Nguyễn Bảo Khánh** | Phần nguồn trong [notebook](01_LAB_C.ipynb) & `data_manifest.csv` | “Bài so sánh hai cách chọn 20 ảnh từ cùng kho 400 ảnh Mapillary ở ba thành phố. Đối chứng dùng seed 16. Toàn bộ ảnh đã được kiểm tra SHA-256, đối chiếu URL, tác giả và tuân thủ giấy phép CC BY-SA 4.0.” |
| 0:40–1:20 | **Nguyễn Xuân Anh** & **Nguyễn Sỹ Kiên** | Hai ô CLIP và K-Means trong [notebook](01_LAB_C.ipynb) | “CLIP đổi từng ảnh thành 512 số. K-Means chia thành 20 cụm và mỗi cụm có một suất. Sáu cụm ưu tiên tín hiệu ảnh khó. pHash giúp tránh ảnh có bố cục gần nhau. Danh sách được khóa trước khi thẩm định để đảm bảo khách quan.” |
| 1:20–2:15 | **Bùi Quang Huy** | [Biểu đồ](05_Visualizations/01_So_sanh.jpg) và [ca khó](05_Visualizations/06_Ca_kho.jpg) | “Tập đa dạng có 14/20 ảnh khó, đối chứng có 10/20 (+4 ảnh khó cùng ngân sách). Cả hai không có cặp qua ngưỡng pHash 8 trên 190 cặp và không phát hiện cặp gần trùng trong 16 cặp xem bằng mắt ở mỗi tập.” |
| 2:15–3:20 | **Lê Ngọc Dũng** | [Cùng cảnh nhìn từ hai góc](05_Visualizations/07_Cung_canh.jpg) và [20 ảnh đa dạng](05_Visualizations/04_Diversity_20.jpg), hạng 2 | “V04 và V10 ở hai cụm nhưng cùng nút giao. Nhìn cột điện giàn thép, khối nhà và cầu vượt. Điều này giải thích vì sao tập đa dạng có 19 nhóm cảnh, còn đối chứng có 20. V37 là một ảnh đường ray được điểm khó cao nhưng ngoài phạm vi tác vụ đường bộ. Giả thuyết được ủng hộ mạnh ở khả năng giữ ca khó.” |
| 3:20–4:00 | **Nguyễn Xuân Anh** | Ô kiểm chứng số 6 và [phiếu cặp](evidence/visual_pairs.csv) | “Chạy lại ô kiểm chứng sau khi đã chạy các ô dữ liệu và chọn mẫu. Bảng kết quả tính lại trực tiếp từ phiếu đã khóa. Nhóm sẵn sàng trả lời các câu hỏi phản biện của Hội đồng.” |

## Câu hỏi phản biện dự kiến

**20 cụm có nghĩa là 20 cảnh khác nhau?**  
Cụm được tạo từ vector ảnh. Cảnh vật lý dựa trên mốc tĩnh khi xem ảnh. Hai góc V04 và V10 thuộc hai cụm nhưng cùng cảnh S04.

**Vì sao cả hai tập có 0 cặp gần trùng?**  
Ở ngưỡng 8 bit, 0/190 cặp của mỗi tập được gắn cờ. Xem thêm 16 cặp nghi vấn nhất của mỗi tập và thấy 0/16 gần trùng. Kết luận giới hạn ở ngưỡng này và phần đã xem. 188/200 lượt đối chứng bổ sung cũng có 0 cặp qua ngưỡng, nên có ít cơ hội để thể hiện mức giảm trong kho này.

**Thế nào là ảnh khó đã xác minh?**  
Ảnh có xe hoặc người bị che ở tiền/trung cảnh, ảnh mờ hoặc tối/lóa làm mất biên, hoặc đèn chính rất nhỏ còn nhận ra khi phóng. Phiếu ghi lý do và vùng ảnh. Ví dụ V12 có bánh xe lẫn nền tối, V36 có hộp đèn chính khoảng 20–30 px trên ảnh cao 1.540 px.

**Có thể nói sáu suất ưu tiên làm tăng ca khó?**  
So sánh đo tổ hợp CLIP, K-Means, ưu tiên ca khó và pHash. Ba trong sáu suất ưu tiên được xác minh là khó. Cần một lần chạy bỏ bước ưu tiên, giữ các thông số khác và kiểm ảnh bằng cùng tiêu chí để đo tác dụng riêng.

**Nhóm đã tối ưu thời gian gán nhãn chưa?**  
Bài giữ số ảnh bằng nhau và đo các đặc tính của tập được chọn. Muốn ước lượng số phút tiết kiệm phải gán nhãn thật và ghi thời gian ở cả hai tập.

**Chạy lại ở đâu và có kiểm độc lập không?**  
Notebook đã thực thi trên Windows CPU và cấu hình để tự dùng CUDA khi có trên Colab. Việc xem ảnh độc lập với số cụm và điểm gợi ý, theo mã trộn có ẩn phương pháp. Một lượt xem do Codex thực hiện. Có thể dùng cùng tiêu chí cho người chấm thứ hai nếu cần kiểm độ nhất quán.

Ảnh dùng trong demo do các cộng tác viên Mapillary chụp và được ghi công theo CC BY-SA 4.0. [Ghi công theo mã ảnh](evidence/attribution.csv).


