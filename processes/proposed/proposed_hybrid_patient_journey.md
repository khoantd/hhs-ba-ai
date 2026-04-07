# Proposed Hybrid System: AI-Assisted Patient Journey

This document outlines the proposed end-to-end business process for the new AI-assisted healthcare system. It combines the advanced synchronous data-capture elements from the existing model with the highly efficient, asynchronous triage workflow depicted in the recent system flowchart.

## Process Flowchart (Hybrid Model)

```mermaid
flowchart TD
    subgraph Giai_Doan_1 [1. Đăng Ký, Sàng Lọc & Triage (Asynchronous)]
        1[1. Khai báo thông tin & Triệu chứng] --> 2[2. OCR Tài liệu y tế]
        2 --> 3[3. AI Phân tích & Validation]
        3 --> 4[4. Sinh báo cáo Triage AI]
        4 --> 5{5. Bác sĩ đánh giá sơ bộ}
        5 -- Thiếu thông tin --> 6[6. Yêu cầu bệnh nhân bổ sung]
        6 --> 1
        5 -- Đủ thông tin --> 7[7. Phân luồng & Lên lịch]
    end

    subgraph Giai_Doan_2 [2. Khám & Phân Tích (Synchronous / In-Visit)]
        7 --> 8[8. Gặp Bác sĩ trực tiếp / Telehealth]
        8 --> 9[9. Speech-to-text lâm sàng]
        9 --> 10[10. NLP & Phân tích Đa phương thức]
        10 --> 11[11. Sinh Báo cáo SOAP]
        11 --> 12[12. Bác sĩ xác nhận/chỉnh sửa]
        12 --> 13[13. Chốt chẩn đoán]
    end

    subgraph Giai_Doan_3 [3. Điều Trị & Lưu Trữ Hệ Thống (Data Persistence)]
        13 --> 14[14. Phân tầng nguy cơ & Lập kế hoạch]
        14 --> 15[15. Cập nhật Y bạ vào EHR]
        15 --> 16[16. Lưu dữ liệu Audit & Model Training]
        16 -. Bao gồm .-> 16a[Raw Patient Input]
        16 -. Bao gồm .-> 16b[AI Intermediate Output]
        16 -. Bao gồm .-> 16c[Final Doctor Diagnosis]
        16 -. Bao gồm .-> 16d[Decision Logs]
        15 --> 17[17. Trả kết quả cho bệnh nhân]
    end

    subgraph Giai_Doan_4 [4. Theo Dõi & Quản Trị Mô Hình (Governance)]
        17 --> 18[18. Theo dõi sau khám]
        16 --> 19[19. Model Monitoring & Evaluation]
        19 --> 20[20. Future Model Retraining]
        20 --> 21[21. Clinical Audit & Compliance]
    end
```

## Detailed Steps

### Giai Đoạn 1: Tiếp Nhận, Sàng Lọc & Triage Bất Chấp Thời Gian
*Giai đoạn này tập trung vào số hoá hoàn toàn việc thu thập dữ liệu và hình thành vòng lặp Feedback giữa AI, Bệnh nhân và Bác sĩ trước khi gặp mặt.*

| TT | Hành động | Giải pháp AI / Hệ thống |
|----|-----------|-------------------------|
| 1 | **Nhập dữ liệu ban đầu:** Bệnh nhân điền thông tin demographics, tiền sử và triệu chứng hiện tại qua App/Web. | Form thông minh động, tự thay đổi câu hỏi theo context triệu chứng. |
| 2 | **OCR tài liệu cũ:** Bệnh nhân chụp CCCD, BHYT, kết quả xét nghiệm cũ. | AI dùng OCR bóc tách và map chuẩn từ khóa lâm sàng tiếng Việt. |
| 3 | **AI phân tích:** Đọc hiểu và tổng hợp toàn bộ dữ liệu. | Rule-based Validation + AI LLM rà soát thiếu sót (Care gaps). |
| 4 | **Báo cáo Triage:** Tạo bản tóm tắt chuyển cho Bác sĩ. | Structured Medical Report generation. |
| 5 & 6 | **Vòng lặp Asynchronous (Pre-Consultation):** Bác sĩ hoặc hệ thống review báo cáo. Nếu thiếu dữ liệu, gửi Notification về App bệnh nhân yêu cầu cung cấp thêm. Bệnh nhân trả lời -> AI phân tích lại. | Workflow tự động hóa, giao tiếp trực tiếp qua System không phụ thuộc thời gian khám. |
| 7 | **Phân luồng:** Chốt lịch gặp trực tiếp hoặc Telehealth. | Gợi ý lịch bác sĩ dựa trên độ nguy cấp của triệu chứng (Risk scoring). |

### Giai Đoạn 2: Xử Lý Trong Buổi Khám
*Giai đoạn này đưa AI vào phục vụ bác sĩ như một "thư ký vô hình" giúp tiết kiệm thời gian gõ máy án.*

| TT | Hành động | Giải pháp AI / Hệ thống |
|----|-----------|-------------------------|
| 8 | **Gặp bác sĩ:** Quá trình trao đổi, hỏi bệnh. | Bác sĩ tập trung 100% vào chuyên môn thay vì nhìn màn hình. |
| 9 | **Thu âm tự nhiên:** Ghi nhận hội thoại khám bệnh. | Speech-to-text tự động lọc tạp âm, tập trung ngôn ngữ Y khoa. |
| 10 | **Kết hợp Đa phương thức:** AI gộp chung kết quả Triage (GĐ 1) + Voice (GĐ 2). | NLP extraction mô hình đa dạng. |
| 11 | **Sinh Báo cáo SOAP:** Điền tự động vào bệnh án. | Áp dụng format chuẩn của Bộ Y Tế. |
| 12 & 13 | **Chốt bệnh án:** Bác sĩ sửa đổi và Finalize chẩn đoán. | XAI (Explainable AI) làm rõ vì sao AI gợi ý chẩn đoán đó. |


### Giai Đoạn 3: Ra Quyết Định Chuyên Môn & Lưu Trữ Phục Vụ Máy Học
*Giai đoạn này đảm bảo Bác sĩ đưa ra chỉ định chính xác, đồng thời hệ thống backend lưu vết chặt chẽ phục vụ cho Compliance và Training.*

| TT | Hành động | Giải pháp AI / Hệ thống |
|----|-----------|-------------------------|
| 14 | **Điều trị:** Phân tầng mức độ bệnh mạn tính, ra toa thuốc. | Hỗ trợ quyết định lâm sàng (CDSS) - Cảnh báo tương tác thuốc. |
| 15 | **Cập nhật hồ sơ EHR:** Lưu trữ toàn bộ về kho chung. | Mapping tự động theo chuẩn HL7 / FHIR. |
| 16 | **PERSIST ALL DATA (Tính năng Lõi cho AI):** Đóng gói 4 loại data: <br>- Input thô của bệnh nhân <br>- Kết quả AI xuất ra trung gian <br>- Bản sửa/Chốt của Bác sĩ <br>- Logs thay đổi. | Xây dựng Data Lake chuẩn chỉnh cho Data Science. Bắt buộc phục vụ truy vết pháp lý. |
| 17 | **Trả kết quả:** Cập nhật hướng dẫn điều trị lên App Bệnh nhân. | Tạo ra content cá nhân hoá, giải thích đơn thuốc bằng ngôn ngữ dễ hiểu. |


### Giai Đoạn 4: Quản Trị Hệ Thống & Cải Tiến Mô Hình
*Đảm bảo hệ sinh thái y tế liên tục tự học và khép kín.*

| TT | Hành động | Giải pháp AI / Hệ thống |
|----|-----------|-------------------------|
| 18 | **Giám sát sau khám:** Tương tác với người dùng ở nhà. | Chatbot nhắc thuốc, tiếp nhận triệu chứng mới phát sinh qua App. |
| 19 | **Đánh giá hiệu suất AI:** So sánh (AI Output) vs (Doctor Final). | Metric Monitoring: Đo lường mức độ Bác sĩ phải "edit" báo cáo do AI sinh ra. |
| 20 | **Đào tạo lại mô hình:** Sử dụng Data đã Audit ở Bước 16. | Xử lý Data Drift, tinh chỉnh LLM theo nghiệp vụ riêng của phòng khám. |
| 21 | **Kiểm toán lâm sàng:** Báo cáo định kỳ rủi ro y tế. | Audit Trail xuất thành dashboard cho Ban giám đốc Bệnh viện. |

---
**Tóm tắt Lợi ích của kiến trúc mới (Hybrid Workflow):**
1. **Tiết kiệm thời gian ở phòng khám:** Mọi dữ liệu cơ bản đã được AI Triage và xoay vòng bổ sung từ người bệnh ở nhà.
2. **Minh bạch và Chống rủi ro:** Giao thức `Persist All Data` ở tầng hệ thống giúp giải quyết dứt điểm câu chuyện ai chịu trách nhiệm (AI hay Bác sĩ) khi có sai sót. 
3. **Continuous AI Improvement:** Dữ liệu chuẩn hoá từ Input -> AI prediction -> Human correction sẽ tạo thành Ground Truth vô giá cho các phiển bản AI tiếp theo.
