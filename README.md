# Day 24 Lab Assignment — AI Risk & Safety Assessment

**Học viên:** Lê Hồng Phong
**Mã học viên:** 2A202600911  
**Lớp:** AICB-P1 (AI Practical Competency Program, Phase 1)  
**Chủ đề bài tập:** Đánh giá rủi ro y tế và phân tích case study lỗi AI lâm sàng (Symptom Checker / Clinical Assistant).

---

## 1. Cấu Trúc Báo Cáo Nộp Bài

Repository chứa đầy đủ các báo cáo đánh giá rủi ro an toàn AI trong ngành y tế theo yêu cầu:

```text
2A202600911-LeHongPhong-Day24/
├── README.md                                    # File mục lục hướng dẫn này
├── 01-industry-risk-snapshot.md                 # Đánh giá rủi ro cấp ngành (Healthcare AI)
└── 02-case-studies.md                           # Phân tích 3 case study y tế (Babylon, Optum, Epic Sepsis) và Harm Maps
```

---

## 2. Tóm Tắt Nội Dung Phân Tích

* **Ngành được chọn:** Y tế / symptom checker / health assistant (Rủi ro cực kỳ High-Stakes do tác động trực tiếp đến mạng sống bệnh nhân).
* **Các tổn hại chính:** Chẩn đoán sai lệch (Physical harm), kỳ thị chủng tộc trong phân bổ điều trị (Allocative harm), rò rỉ dữ liệu y tế nhạy cảm (PHI), và hội chứng chai lỳ cảnh báo (Alert fatigue).
* **Bài học rút ra:** Hệ thống AI y tế phải đóng vai trò hỗ trợ quyết định (CDSS), bắt buộc có sự phê duyệt lâm sàng trực tiếp của con người (Human-in-the-loop) làm ranh giới bảo vệ chất lượng (Human Boundary).
