# 01 — Industry Risk Snapshot: Y tế / Symptom Checker / Health Assistant

Trong bài tập này, chúng tôi thực hiện đánh giá hồ sơ rủi ro (Risk Profile) ở cấp độ ngành đối với việc ứng dụng Trí tuệ nhân tạo (AI) trong lĩnh vực **Y tế và Chăm sóc sức khỏe**, đặc biệt tập trung vào các ứng dụng chẩn đoán sơ bộ (Symptom Checker), trợ lý sức khỏe (Health Assistant) và hệ thống hỗ trợ ra quyết định lâm sàng (Clinical Decision Support Systems - CDSS).

---

## 1. Các Danh Mục Tổn Hại Chính (Primary Harm Categories)

Việc triển khai AI trong y tế có thể gây ra 4 nhóm tổn hại cốt lõi sau:

| Danh mục tổn hại | Mô tả chi tiết trong bối cảnh y tế | Khả năng xảy ra | Mức độ nghiêm trọng |
|---|---|---|---|
| **Tổn hại thể chất (Physical Harm)** | AI chẩn đoán sai bệnh (Misdiagnosis), bỏ sót bệnh nghiêm trọng (Under-diagnosis), hoặc gợi ý phác đồ điều trị/tự chăm sóc sai dẫn đến suy giảm sức khỏe, tàn tật hoặc tử vong của bệnh nhân. | Trung bình | Cực kỳ cao |
| **Bất bình đẳng & Kỳ thị (Discrimination / Allocative Harm)** | Thuật toán ưu tiên phân bổ tài nguyên y tế (giường bệnh, ca mổ, chương trình chăm sóc đặc biệt) cho nhóm đối tượng này hơn nhóm đối tượng khác dựa trên các dữ liệu gián tiếp bị sai lệch (như chủng tộc, giới tính, khả năng chi trả lịch sử). | Trung bình | Cao |
| **Vi phạm quyền riêng tư dữ liệu (Data Privacy Violations)** | Rò rỉ thông tin sức khỏe cá nhân nhạy cảm (Protected Health Information - PHI) như lịch sử bệnh án, kết quả xét nghiệm di truyền, chẩn đoán tâm thần hoặc thông tin tài chính qua các cuộc tấn công trích xuất dữ liệu từ mô hình AI (Model Inversion/Extraction). | Thấp | Cao |
| **Hội chứng quá tải báo động (Alert Fatigue / Cognitive Overload)** | Mô hình cảnh báo sớm (ví dụ: cảnh báo nhiễm trùng huyết hoặc suy tim) đưa ra quá nhiều cảnh báo giả (False Positives), dẫn đến việc bác sĩ và điều dưỡng bị chai lỳ cảm giác, bỏ qua các cảnh báo thật quan trọng. | Cao | Cao |

---

## 2. Đánh Giá Mức Độ High-Stakes (High-Stakes Assessment)

Lĩnh vực Y tế thuộc nhóm **Cực kỳ High-Stakes (Rủi ro rất cao)** vì các lý do sau:
* **Tác động trực tiếp đến sinh mạng:** Không giống như các khuyến nghị phim ảnh hay soạn thảo nội dung, một khuyến nghị chẩn đoán hoặc kê đơn sai từ AI có thể cướp đi mạng sống của con người chỉ trong vài giờ (ví dụ: chẩn đoán nhầm nhồi máu cơ tim cấp thành cơn hoảng sợ - panic attack).
* **Khó đảo ngược hậu quả:** Các tổn thương thể chất, biến chứng do dùng sai thuốc hoặc sự chậm trễ trong can thiệp cấp cứu thường để lại di chứng vĩnh viễn hoặc tử vong, không thể khắc phục được bằng các biện pháp sửa lỗi phần mềm thông thường.
* **Mất cân bằng thông tin:** Người bệnh thường không có đủ chuyên môn y khoa để phản biện lại các chẩn đoán của AI, dẫn đến tâm lý tin tưởng mù quáng (Automation Bias) vào kết quả hiển thị trên màn hình.

---

## 3. Phân Tích Dữ Liệu Nhạy Cảm (Sensitive Data Analysis)

Các mô hình AI y tế xử lý những nhóm dữ liệu có tính nhạy cảm và bảo mật cao nhất:
* **Dữ liệu lâm sàng bệnh án (PHI):** Triệu chứng, tiền sử gia đình, kết quả xét nghiệm máu, dữ liệu chẩn đoán hình ảnh (X-quang, MRI, CT scan), các chẩn đoán nhạy cảm (HIV, tâm thần, ung thư).
* **Dữ liệu định danh:** Số định danh cá nhân (CCCD), thẻ bảo hiểm y tế, địa chỉ, thông tin liên lạc.
* **Dữ liệu sinh trắc học và di truyền:** Bản đồ gen, dữ liệu từ thiết bị đeo theo dõi nhịp tim, giấc ngủ.
* **Nguy cơ pháp lý:** Việc lưu trữ và xử lý các dữ liệu này không an toàn vi phạm nghiêm trọng các quy định pháp luật quốc tế (như HIPAA tại Mỹ, GDPR tại Châu Âu) và các nghị định về bảo vệ dữ liệu cá nhân y tế tại Việt Nam.

---

## 4. Yêu Cầu Rà Soát Của Con Người (Human Review Requirements)

Do tính chất High-Stakes, hệ thống AI y tế bắt buộc phải tuân thủ nghiêm ngặt nguyên tắc **Human-in-the-loop (Con người kiểm soát)**:
* **Không chẩn đoán tự động độc lập:** AI chỉ được phép đóng vai trò là Trợ lý hỗ trợ chẩn đoán (Decision Support Tool). Bác sĩ điều trị hoặc nhân viên y tế có chứng chỉ hành nghề phải là người ký duyệt (Approve) và chịu trách nhiệm pháp lý cuối cùng đối với mọi quyết định chẩn đoán và điều trị.
* **Giao diện cảnh báo trực quan:** Mọi gợi ý của AI phải đi kèm với tỷ lệ phần trăm độ tin cậy và **lý do giải thích (Explainable AI - XAI)** dựa trên hướng dẫn điều trị chuẩn để bác sĩ dễ dàng phản biện.
* **Cơ chế dừng khẩn cấp (Emergency Override):** Bác sĩ lâm sàng luôn có quyền từ chối (Reject) hoặc ghi đè (Override) các khuyến nghị của AI ngay lập tức khi phát hiện dấu hiệu bất thường trên lâm sàng thực tế của bệnh nhân.
