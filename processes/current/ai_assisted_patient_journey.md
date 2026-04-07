# AI-Assisted Patient Journey (Hành Trình Chăm Sóc Bệnh Nhân Hỗ Trợ AI)

This document outlines the end-to-end business process for direct patient care with AI assistance, extracted from the data in `Cac function can cai dat.xlsx`.

## Process Flowchart

```mermaid
flowchart TD
    subgraph Giai_Doan_1 [1. Đăng Ký & Tiếp Nhận]
        1[1. Đăng ký & Onboarding] --> 2[2. Khai báo Demographics]
        2 --> 3[3. Khai báo Tiền sử & Thuốc]
        3 --> 4[4. Nhập Triệu chứng]
        4 --> 5[5. OCR Tài liệu y tế]
        5 --> 6[6. Validation & Đối chiếu]
        6 --> 7[7. Lên lịch & Phân luồng]
    end

    subgraph Giai_Doan_2 [2. Khám & Chẩn Đoán Trực Tiếp]
        7 --> 8[8. Gặp Bác sĩ]
        8 --> 9[9. Speech-to-text lâm sàng]
        9 --> 10[10. Trích xuất NLP]
        10 --> 11[11. Phân tích đa phương thức AI]
        11 --> 12[12. Sinh Báo cáo SOAP]
        12 --> 13[13. Bác sĩ xác nhận/chỉnh sửa]
        13 --> 14[14. Chốt chẩn đoán]
    end

    subgraph Giai_Doan_3 [3. Điều Trị & Lưu Trữ]
        14 --> 15[15. Phân tầng nguy cơ]
        15 --> 16[16. Lập kế hoạch điều trị]
        16 --> 17[17. Chỉ định chuyển tuyến]
        17 --> 18[18. Tích hợp EHR]
        18 --> 19[19. Lưu log & Audit trail]
    end

    subgraph Giai_Doan_4 [4. Theo Dõi & Cải Tiến Hệ Thống]
        19 --> 20[20. Theo dõi sau khám]
        20 --> 21[21. Monitoring & Feedback]
        21 --> 22[22. AI-driven Adjustments]
        22 --> 23[23. Kiểm định mô hình]
        23 --> 24[24. Tinh chỉnh AI]
        24 --> 25[25. Phân tích sức khỏe cộng đồng]
    end
```

## Detailed Steps

### Giai Đoạn 1: Tiếp Nhận & Sàng Lọc (Pre-Visit)
| TT | Hành động của Hệ thống / Bệnh nhân | Giải pháp AI |
|----|------------------------------------|--------------|
| 1 | **Đăng ký bệnh nhân:** Check-in, tạo hồ sơ ban đầu. | Trợ lý AI tự động onboarding cho bệnh nhân. |
| 2 | **Thu thập thông tin:** Demographics, BHYT, nghề nghiệp. | Thiết kế intake tối ưu cho quản trị health population. |
| 3 | **Tiền sử bệnh & thuốc:** Bệnh sử, dị ứng. | AI tự động chuẩn hóa và đối chiếu medication. |
| 4 | **Triệu chứng:** Người bệnh nhập dấu hiệu sức khỏe. | Mô hình thu thập bám sát workflow y tế Việt Nam. |
| 5 | **OCR tài liệu:** Đọc CCCD, BHYT, toa thuốc giấy. | AI OCR đa nguồn cho tài liệu lâm sàng tiếng Việt. |
| 6 | **Validation:** Đối chiếu EHR, phát hiện screening quá hạn. | AI so khớp và phát hiện các "care gap". |
| 7 | **Phân luồng:** Lên lịch bác sĩ. | Gợi ý và điều phối thứ tự ưu tiên tối ưu nguồn lực. |

#### Chi tiết Framework Sàng Lọc & Xác Minh

**Layer 1: Người dân tự khai (Self-report)**  
*Mục tiêu: tạo hồ sơ population health*
* **PHẦN A. Thông tin cơ bản (Demographics + Social Determinants)**
  * Họ tên, DOB, giới tính, CCCD / mã BHYT, Địa chỉ, Nghề nghiệp, Trình độ học vấn, Thu nhập (optional), Bảo hiểm (BHYT / private).
  * *Social determinants (Thêm mới quan trọng):* Nhà ở ổn định không, tiếp cận thực phẩm, stress tài chính, hỗ trợ gia đình.
* **PHẦN B. Tiền sử bệnh (Medical History Core)**
  * Nhóm bệnh: Tim mạch (tăng huyết áp, CAD), Nội tiết (đái tháo đường, tuyến giáp), Hô hấp (hen, COPD), Thần kinh, Tâm thần, Tiêu hóa, Thận, Ung thư, Cơ xương khớp.
* **PHẦN C. Thuốc và điều trị**
  * Danh sách thuốc hiện tại, OTC và supplements, Tuân thủ thuốc, Dị ứng thuốc.
* **PHẦN D. Triệu chứng hiện tại (Symptom Screening)**
  * *Phần quan trọng cần bổ sung:* Đau ngực, Khó thở, Sụt cân, Mệt mỏi kéo dài, Đau đầu, Rối loạn giấc ngủ, Rối loạn tiêu hóa.
  * *Logic AI:* Nếu symptom = YES → trigger referral.
* **PHẦN E. Sức khỏe tâm thần (Behavioral Health)**
  * PHQ-9 (depression), GAD-7 (anxiety), AUDIT-C (alcohol), PTSD (nếu cần), Suicide screening.
* **PHẦN F. Lối sống (Lifestyle Medicine)**
  * Hút thuốc, Rượu bia, Exercise (WHO guideline), Diet pattern, Sleep (giờ ngủ), BMI.
* **PHẦN G. Phòng bệnh (Preventive Care)**
  * *Theo tuổi:* 18–39 (BMI, Blood pressure, STI screening); 40–64 (Cholesterol, Diabetes screening, Colon cancer); ≥65 (Fall risk, Cognitive screening).
  * *Theo giới:* Nữ (Pap smear, Mammogram); Nam (Prostate screening tùy guideline).
* **PHẦN H. Sức khỏe sinh sản**
  * Mang thai, Kế hoạch sinh con, Tránh thai.
* **PHẦN I. Đau và chất lượng cuộc sống**
  * Pain scale, ADL (Activities of Daily Living), Functional limitation.
* **PHẦN J. Chăm sóc ngoài hệ thống**
  * Khám ở phòng khám tư, Thuốc không kê đơn, Telehealth usage.

**Layer 2: Hệ thống / nhân viên y tế xác minh (Validation)**
* Chuyển hóa dựa trên sự kết hợp giữa Hệ thống tự động + Nhân viên y tế.
* **So khớp:** Self-report vs EHR.
* **Check:** Lab thiếu, vaccine thiếu, screening overdue.
* *Ví dụ logic AI:*
  * Chưa làm HbA1c trong 1 năm → flag.
  * 50 tuổi chưa nội soi đại tràng → flag.

### Giai Đoạn 2: Trong Buổi Khám (In-Visit)
| TT | Hành động của Hệ thống / Bác sĩ | Giải pháp AI |
|----|---------------------------------|--------------|
| 8 | **Gặp bác sĩ trực tiếp:** Khám thực tế. | Tích hợp "vô hình", không làm tăng tải công việc. |
| 9 | **Speech-to-text:** Nghe hội thoại thực tế. | Mô hình dictation chuyên trị tiếng Việt y khoa. |
| 10 | **Trích xuất thông tin:** Biến lời nói thành biến số bệnh. | NLP chuẩn hóa lời thu thập vào form. |
| 11 | **Phân tích tổng hợp:** AI ghép nối Voice, Text, OCR. | Mô hình đa phương thức cho clinical summary. |
| 12 | **Báo cáo cấu trúc:** Tạo tự động SOAP note. | Khớp dữ liệu tự nhiên vào chuẩn EHR. |
| 13 | **Xác nhận:** Bác sĩ chỉnh sửa, phê duyệt đầu ra. | Khung kiểm soát rủi ro, chuyển giao trách nhiệm học. |
| 14 | **Chẩn đoán:** Kết luận y khoa cuối cùng. | Explainable AI (XAI) hỗ trợ minh bạch. |

### Giai Đoạn 3: Ra Quyết Định & Dữ Liệu (Post-Decision Data Sync)
| TT | Hành động của Hệ thống / Bác sĩ | Giải pháp AI |
|----|---------------------------------|--------------|
| 15 | **Phân tầng:** Đánh giá độ rủi ro điều trị. | Stratification động (dynamic) theo real-time. |
| 16 | **Kế hoạch điều trị:** Đưa ra phương án giải quyết. | Personal hóa theo cấu hình người học. |
| 17 | **Chuyển tuyến:** Referral đến các chuyên khoa khác. | Hỗ trợ điều hướng "smart referral". |
| 18 | **Tích hợp EHR:** Lưu thành bệnh án hoàn chỉnh. | Tự mapping dữ liệu vào form cấu trúc. |
| 19 | **Audit trail:** Lưu lại vết quyết định hệ thống. | Quản trị dữ liệu và pháp lý y tế chuẩn mực. |

#### Chi tiết Đánh giá lâm sàng và Quyết định điều trị

**Layer 3: Bác sĩ kết luận (Clinical decision)**  
*Bác sĩ thực hiện các nội dung sau với sự hỗ trợ của AI:*
1. **Phân tầng nguy cơ (Risk Stratification)**
   * Nguy cơ thấp
   * Nguy cơ trung bình
   * Nguy cơ cao
2. **Phân loại bệnh mạn tính (Chronic Disease Classification)**
   * Đã kiểm soát
   * Chưa kiểm soát
3. **Chỉ định chuyển tuyến (Referral)**
   * Nội khoa
   * Tâm thần
   * Ung bướu
   * Theo dõi từ xa (Telehealth)
4. **Kế hoạch điều trị (Care Plan)**
   * Điều trị bằng thuốc
   * Can thiệp lối sống
   * Tái khám định kỳ: 3 tháng, 6 tháng hoặc 12 tháng

### Giai Đoạn 4: Quản Lý Hậu Khám & Cải Tiến AI (Follow-up & Governance)
| TT | Hành động của Hệ thống / Bệnh nhân | Giải pháp AI |
|----|------------------------------------|--------------|
| 20 | **Theo dõi sau khám:** Nhắc hẹn, uống thuốc. | Engagement engine cá nhân hóa. |
| 21 | **Monitoring:** Nhận feedback và triệu chứng đổi mới. | Quy trình "closed loop" cập nhật PROs. |
| 22 | **AI adjustments:** Gợi ý đổi phương pháp nếu thuốc không ăn. | AI tự động gợi ý vòng lặp dựa trên response. |
| 23 | **Clinical Validation:** Đo lường độ chuẩn xác ở thực tế. | Frame kiểm định độ an toàn thực tiễn. |
| 24 | **Model Improvement:** Đào tạo lại với dữ liệu mới. | Drift detection, quản trị sai kiến. |
| 25 | **Population Health:** Xem báo cáo vùng/y tế cộng đồng. | Report tổng hợp tự động theo insight. |

---
*Ghi chú: Quy trình này vạch ra một thiết kế lý tưởng cho phòng khám/bệnh viện ứng dụng hoàn hảo các điểm chạm AI (AI touchpoints) nhằm tối ưu hoá workflow của bác sĩ và cải thiện chất lượng của bệnh nhân.*
