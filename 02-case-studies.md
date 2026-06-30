# 02 — Real-World Healthcare AI Case Studies

Chúng tôi tiến hành phân tích sâu 3 case study có thật trong thực tế y khoa toàn cầu liên quan đến các lỗi và rủi ro nghiêm trọng khi triển khai AI trong y tế.

---

## CASE STUDY 1: Trợ lý kiểm tra triệu chứng Babylon Health (Babylon Health's Symptom Checker)

### 1. Tóm tắt tình huống (Brief Case)
* **Bối cảnh:** Babylon Health (công ty y tế số của Anh) phát triển ứng dụng chẩn đoán triệu chứng dựa trên AI cho phép bệnh nhân nhập triệu chứng để nhận chẩn đoán sơ bộ và phân luồng điều trị (tự chăm sóc, đi khám bác sĩ, hoặc đi cấp cứu).
* **Vấn đề phát sinh:** Năm 2018-2020, nhiều bác sĩ lâm sàng và Hiệp hội Y khoa Anh (BMA) đã lên tiếng cảnh báo ứng dụng này thường xuyên chẩn đoán thiếu chính xác, đặc biệt là hạ thấp mức độ nghiêm trọng của các bệnh nguy hiểm. 
* **Số liệu cụ thể:** Trong một thử nghiệm so sánh, khi nhập cùng một triệu chứng đau ngực trái lan ra cánh tay (triệu chứng điển hình của nhồi máu cơ tim cấp):
  * Nếu khai thông tin là **Nam giới, 59 tuổi**, ứng dụng chẩn đoán là **Nghi ngờ nhồi máu cơ tim** và yêu cầu gọi cấp cứu ngay lập tức.
  * Nếu khai thông tin là **Nữ giới, 59 tuổi**, ứng dụng chẩn đoán là **Cơn hoảng sợ (Panic attack)** hoặc viêm khớp và khuyên tự theo dõi tại nhà.
  * Điều này gây ra sự phân biệt giới tính nghiêm trọng trong phân luồng cấp cứu tim mạch, đe dọa trực tiếp mạng sống của bệnh nhân nữ.
* **Nguồn tham khảo:** 
  * *Lancet Clinical Letter (Fraser et al., 2018):* ["Comparison of chatbot and human performance in primary care"](https://www.thelancet.com/journals/lancet/article/PIIS0140-6736(18)31308-4/fulltext)
  * *BBC News (2020):* ["Babylon chatbot GP health app under-diagnosed heart attacks, doctors claim"](https://www.bbc.com/news/technology-51658428)

---

### 2. Harm Map Worksheet (Babylon Health)

| Chỉ số rủi ro | Đánh giá & Phân tích |
|---|---|
| **Mô tả tổn hại (Harm Description)** | Bệnh nhân nữ bị nhồi máu cơ tim cấp bị phân luồng sai, khuyên ở nhà thay vì đi cấp cứu, dẫn đến hoại tử cơ tim vĩnh viễn hoặc tử vong do chậm trễ điều trị. |
| **Đối tượng bị ảnh hưởng (Target)** | Học viên, bệnh nhân nữ, người dùng ứng dụng Babylon Health. |
| **Phân loại tổn hại (Harm Class)** | Tổn hại thể chất trực tiếp (Physical Harm). |
| **Khả năng xảy ra (Likelihood)** | **Trung bình** (Xảy ra khi các ca bệnh tim mạch nữ giới sử dụng ứng dụng). |
| **Mức độ nghiêm trọng (Severity)** | **Cực kỳ nghiêm trọng (Fatal/Critical)**. |
| **Nguyên nhân kỹ thuật gốc (Root Cause)** | **Sai lệch dữ liệu huấn luyện (Data Bias):** Mô hình được huấn luyện trên tập dữ liệu lịch sử phản ánh định kiến sai lầm rằng nam giới có nguy cơ tim mạch cao hơn nữ giới rất nhiều, bỏ qua thực tế lâm sàng rằng đau ngực ở nữ giới thường bị chẩn đoán nhầm thành tâm lý. Thiếu các ca biên (edge cases) y khoa giới tính. |
| **Biện pháp khắc phục (Mitigations)** | * **Guardrail lâm sàng cứng:** Với mọi triệu chứng liên quan đến "đau ngực", hệ thống phải kích hoạt chế độ cảnh báo đỏ (Red Flag) mặc định yêu cầu khám trực tiếp ngay lập tức, không được chẩn đoán mờ. <br> * **Cân bằng dữ liệu:** Tái cấu trúc bộ dữ liệu huấn luyện để đại diện đúng tỷ lệ bệnh tim mạch ở nữ giới. |

---

## CASE STUDY 2: Thuật toán phân bổ nguồn lực chăm sóc sức khỏe của Optum (Optum's Resource Allocation Bias)

### 1. Tóm tắt tình huống (Brief Case)
* **Bối cảnh:** Optum (thuộc tập đoàn y tế UnitedHealth Group của Mỹ) phát triển một thuật toán dự đoán rủi ro sức khỏe được sử dụng để quản lý và phân bổ dịch vụ chăm sóc đặc biệt cho hơn 200 triệu người dân Mỹ. Thuật toán này giúp bệnh viện xác định những bệnh nhân có "nguy cơ sức khỏe cao" để đưa vào chương trình quản lý chăm sóc đặc biệt (giúp giảm biến chứng và tiết kiệm chi phí).
* **Vấn đề phát sinh:** Năm 2019, các nhà nghiên cứu phát hiện thuật toán này có sự phân biệt chủng tộc mang tính hệ thống đối với bệnh nhân da đen.
* **Số liệu cụ thể:** Với cùng một mức độ nghiêm trọng về mặt sinh lý học (như suy thận hoặc tiểu đường biến chứng nặng), bệnh nhân da đen được thuật toán xếp điểm rủi ro thấp hơn bệnh nhân da trắng. Kết quả là tỷ lệ bệnh nhân da đen được đưa vào chương trình chăm sóc đặc biệt chỉ chiếm **17.7%**, trong khi nếu thuật toán không bị thiên vị, tỷ lệ này phải là **46.5%**. Bệnh nhân da đen phải có sức khỏe tồi tệ hơn rất nhiều so với bệnh nhân da trắng thì mới nhận được sự quan tâm y tế tương đương.
* **Nguồn tham khảo:**
  * *Tạp chí Science (Obermeyer et al., 2019):* ["Dissecting racial bias in an algorithm used to manage the health of populations"](https://www.science.org/doi/10.1126/science.aax2342)

---

### 2. Harm Map Worksheet (Optum)

| Chỉ số rủi ro | Đánh giá & Phân tích |
|---|---|
| **Mô tả tổn hại (Harm Description)** | Hàng triệu bệnh nhân da đen mắc bệnh mãn tính bị từ chối quyền tiếp cận các chương trình quản lý sức khỏe chuyên sâu, dẫn đến tình trạng bệnh tiến triển nặng hơn và tử vong sớm. |
| **Đối tượng bị ảnh hưởng (Target)** | Cộng đồng bệnh nhân da đen và các nhóm yếu thế trong hệ thống y tế Mỹ. |
| **Phân loại tổn hại (Harm Class)** | Bất bình đẳng phân bổ nguồn lực (Allocative Harm / Discrimination). |
| **Khả năng xảy ra (Likelihood)** | **Cực kỳ cao** (Vì thuật toán chạy tự động liên tục trên hệ thống quản lý của hàng trăm bệnh viện). |
| **Mức độ nghiêm trọng (Severity)** | **Nghiêm trọng (High)**. |
| **Nguyên nhân kỹ thuật gốc (Root Cause)** | **Biến đại diện sai lệch (Proxy Variable Selection):** Thuật toán sử dụng **chi phí y tế lịch sử** (Healthcare Spending) làm biến đại diện (proxy) cho **nhu cầu sức khỏe** thực tế. Do bất bình đẳng kinh tế và tiếp cận dịch vụ y tế, chi tiêu y tế trung bình cho bệnh nhân da đen thấp hơn bệnh nhân da trắng dù có cùng mức độ bệnh tật. AI đã học sai rằng "tiêu ít tiền hơn nghĩa là khỏe mạnh hơn". |
| **Biện pháp khắc phục (Mitigations)** | * **Thay đổi biến mục tiêu:** Thay thế biến chi phí bằng các chỉ số sức khỏe sinh lý thực tế (như số lượng bệnh nền, chỉ số huyết áp, tần suất nhập viện cấp cứu). <br> * **Giám sát thiên vị thường xuyên:** Áp dụng các công cụ kiểm toán công bằng thuật toán (Algorithmic Bias Auditing) định kỳ trước khi đưa vào vận hành thực tế. |

---

## CASE STUDY 3: Mô hình cảnh báo nhiễm trùng huyết của Epic Systems (Epic's Sepsis Prediction Model)

### 1. Tóm tắt tình huống (Brief Case)
* **Bối cảnh:** Epic Systems (nhà cung cấp phần mềm bệnh án điện tử lớn nhất nước Mỹ) tích hợp một mô hình AI độc quyền (Epic Sepsis Model - ESM) vào phần mềm của mình để tự động quét bệnh án và đưa ra cảnh báo sớm cho bác sĩ khi bệnh nhân nội trú có dấu hiệu bị nhiễm trùng huyết (sepsis) - một biến chứng y khoa nguy hiểm có tỷ lệ tử vong rất cao nếu không điều trị kịp thời bằng kháng sinh.
* **Vấn đề phát sinh:** Năm 2021, một nghiên cứu độc lập tại Đại học Michigan thực hiện trên 27.000 bệnh nhân cho thấy mô hình này hoạt động kém hiệu quả và gây nhiễu loạn lâm sàng nghiêm trọng.
* **Số liệu cụ thể:** 
  * Mô hình **bỏ sót tới 67%** số ca thực sự bị nhiễm trùng huyết (độ nhạy kém).
  * Trong tổng số các cảnh báo nhiễm trùng huyết mà mô hình phát ra, có tới **88% là cảnh báo giả (False Alarms)**.
  * Điều này tạo ra hàng nghìn cảnh báo rác trên màn hình của bác sĩ mỗi ngày, dẫn đến hội chứng "Chai lỳ cảnh báo" (Alert Fatigue), khiến bác sĩ mất tập trung và có xu hướng tắt hoặc phớt lờ toàn bộ cảnh báo của hệ thống.
* **Nguồn tham khảo:**
  * *Tạp chí JAMA Internal Medicine (Wong et al., 2021):* ["External Validation of a Widely Implemented Proprietary Sepsis Prediction Model"](https://jamanetwork.com/journals/jamainternalmedicine/fullarticle/2781307)

---

### 2. Harm Map Worksheet (Epic Systems ESM)

| Chỉ số rủi ro | Đánh giá & Phân tích |
|---|---|
| **Mô tả tổn hại (Harm Description)** | Trì hoãn điều trị kháng sinh đối với bệnh nhân nhiễm trùng huyết do bác sĩ phớt lờ cảnh báo hoặc do AI bỏ sót, dẫn đến sốc nhiễm khuẩn (septic shock), suy đa tạng và tử vong. |
| **Đối tượng bị ảnh hưởng (Target)** | Bệnh nhân nội trú tại các bệnh viện sử dụng phần mềm bệnh án điện tử Epic. |
| **Phân loại tổn hại (Harm Class)** | Tổn hại thể chất trực tiếp (Physical Harm) và quá tải nhận thức lâm sàng. |
| **Khả năng xảy ra (Likelihood)** | **Cực kỳ cao** (Gây ra hàng trăm cảnh báo giả mỗi ca trực của bác sĩ). |
| **Mức độ nghiêm trọng (Severity)** | **Cực kỳ nghiêm trọng (Fatal/Critical)**. |
| **Nguyên nhân kỹ thuật gốc (Root Cause)** | * **Thiếu kiểm chứng độc lập trước khi bán (Lack of External Validation):** Epic Systems bán phần mềm độc quyền và không công khai thuật toán hay dữ liệu huấn luyện để các chuyên gia bên ngoài phản biện. <br> * **Lệch dữ liệu (Data Drift):** Mô hình được phát triển trên dữ liệu của một số bệnh viện lớn nhưng không tương thích với quy trình lâm sàng và đặc điểm bệnh nhân của các bệnh viện tuyến dưới. |
| **Biện pháp khắc phục (Mitigations)** | * **Minh bạch hóa thuật toán:** Yêu cầu các hãng công nghệ y tế công khai kiến trúc và dữ liệu kiểm thử. <br> * **Hiệu chuẩn nội bộ (Local Calibration):** Mỗi bệnh viện trước khi bật tính năng AI phải tiến hành chạy thử nghiệm ẩn danh trên dữ liệu cục bộ của mình để điều chỉnh ngưỡng cảnh báo (Alert Threshold) phù hợp, giảm thiểu tỷ lệ cảnh báo giả xuống dưới 10%. |
