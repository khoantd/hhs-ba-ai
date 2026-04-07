# Tài liệu Yêu cầu Nghiệp vụ (BRD)
**Tên dự án:** Ứng dụng Web Hành trình Bệnh nhân Tích hợp AI (Hybrid AI-Assisted Patient Journey Web App)
**Ngày:** 07-04-2026

---

## 1. Tóm tắt Thực thi
Ứng dụng Web Hành trình Bệnh nhân Tích hợp AI (Hybrid AI-Assisted Patient Journey Web App) là một nền tảng chăm sóc sức khỏe đổi mới nhằm cách mạng hóa quá trình khám chữa bệnh lâm sàng. Bằng cách kết nối quy trình tiếp nhận bệnh nhân không đồng bộ (asynchronous) với hỗ trợ thăm khám trực tiếp đồng bộ (synchronous) tích hợp AI, dự án giải quyết vấn đề cấp bách về gánh nặng hành chính. Hệ thống cho phép các bác sĩ tập trung 100% sự chú ý vào việc chăm sóc bệnh nhân thông qua việc tự động hóa nhập liệu, tổng hợp bệnh sử và sử dụng công nghệ lắng nghe xung quanh (ambient listening) để tự động hóa việc viết bệnh án.

## 2. Mục tiêu Dự án & Tuyên bố Vấn đề
*   **Tuyên bố Vấn đề:** Hiện tại, các bác sĩ dành quá nhiều thời gian cho việc ghi chép bệnh án, nhìn vào màn hình máy tính và quản lý hệ thống dữ liệu (EHR) thay vì tương tác trực tiếp với bệnh nhân. Trong khi đó, bệnh nhân thường gặp phải quy trình tiếp nhận rời rạc và nhận được các hướng dẫn điều trị chung chung, khó hiểu sau khi khám.
*   **Mục tiêu Kinh doanh:**
    *   **Giảm Gánh nặng Hành chính:** Mang lại trải nghiệm khám bệnh "không cần gõ phím" cho bác sĩ bằng cách sử dụng công nghệ chuyển đổi giọng nói AI và tự động tạo bệnh án SOAP.
    *   **Cải thiện Quá trình Sàng lọc Bệnh nhân:** Số hóa quy trình tiếp nhận thông qua các công cụ kiểm tra triệu chứng động và OCR AI để thu thập dữ liệu toàn diện *trước khi* quá trình thăm khám bắt đầu.
    *   **Đảm bảo Khả năng Truy xuất Dữ liệu:** Triển khai khung "Lưu trữ Toàn bộ Dữ liệu" (Persist All Data) nghiêm ngặt để thiết lập vòng lặp phản hồi liên tục và duy trì tính tuân thủ pháp lý.

## 3. Bản đồ các Bên liên quan (Stakeholder)
*   **Các bên liên quan chính (Primary):**
    *   **Bệnh nhân & Người chăm sóc:** Người dùng chính của luồng tiếp nhận, tải tài liệu và nhận kế hoạch chăm sóc dễ hiểu sau khi khám.
    *   **Bác sĩ / Nhân viên y tế:** Người dùng bảng điều khiển sàng lọc (triage dashboard) của nhà cung cấp dịch vụ, trợ lý AI từ xa và Hệ thống Hỗ trợ Quyết định Lâm sàng (CDSS).
*   **Các bên liên quan phụ (Secondary):**
    *   **Nhân viên Hỗ trợ Lâm sàng (Điều dưỡng/Hành chính):** Người vận hành, theo dõi hàng đợi phân loại và quản lý lịch hẹn.
    *   **Nhóm Kỹ sư AI & Khoa học Dữ liệu:** Người sử dụng các bản phân tích dữ liệu được lưu trữ theo dõi logic của kết quả AI so với chẩn đoán cuối cùng của bác sĩ.
*   **Điều hành & Pháp lý:**
    *   Ban Giám đốc (Theo dõi tỷ suất hoàn vốn ROI), Cán bộ Pháp luật và Tuân thủ (Kiểm toán Dữ liệu, tuân thủ HIPAA/GDPR), và Kiến trúc sư Hệ thống (Khả năng mở rộng hệ thống).

## 4. Phạm vi Yêu cầu Chức năng
Phạm vi chức năng được chia thành ba miền khả năng chính:

### 4.1. Ứng dụng Dành cho Bệnh nhân (Luồng Asynchronous - Không đồng bộ)
*   **Tiếp nhận Thông minh:** Bệnh nhân điền vào bộ kiểm tra triệu chứng động, tự động điều chỉnh dựa trên dữ liệu đầu vào.
*   **Tải lên Thông minh:** Bệnh nhân có thể tải lên các hồ sơ y tế với hệ thống sử dụng OCR AI để tự động trích xuất và ánh xạ dữ liệu lâm sàng.
*   **Phản hồi Không đồng bộ:** Nhà cung cấp có thể gửi thông báo ("ping") cho bệnh nhân qua ứng dụng để làm rõ triệu chứng hoặc yêu cầu gửi thêm tài liệu trước khi chốt lịch khám.
*   **Sau thăm khám:** Cung cấp các kế hoạch điều trị được đơn giản hóa, nhắc nhở uống thuốc thông minh và các công cụ theo dõi tự động dựa trên chatbot.

### 4.2. Cổng thông tin Dịch vụ Y tế (Luồng Synchronous - Đồng bộ)
*   **Bảng Điều khiển Sàng lọc (Triage Dashboard):** Một hàng đợi bệnh nhân được AI xếp hạng ưu tiên, bao gồm các báo cáo tóm tắt trước thăm khám và đánh dấu các "khoảng trống chăm sóc" (care gaps) từ EHR.
*   **AI Lắng nghe Trực tiếp (Ambient AI):** Ghi âm chuyển hóa giọng nói thành văn bản trong thời gian thực khi khám. AI tổng hợp dữ liệu sàng lọc ban đầu cùng với cuộc trò chuyện thực tế để tức thì dự thảo một bệnh án SOAP cấu trúc.
*   **Hệ thống Hỗ trợ Quyết định Lâm sàng (CDSS):** Cảnh báo tương tác thuốc, sự liên quan giữa các loại bệnh và định tuyến chuyển viện thông minh để hỗ trợ bác sĩ trước khi ký xác nhận chẩn đoán.
*   **AI Có Thể Giải Thích (Explainable AI - XAI):** Các điểm đánh dấu trực quan làm nổi bật chính xác lý do vì sao AI lại đề xuất các bệnh lý cụ thể trong hồ sơ SOAP.

### 4.3. Quản trị Dữ liệu & Lưu trữ Hệ thống (Backend)
*   **Giao thức Lưu trữ Toàn bộ Dữ liệu (Persist All Data):** Hệ thống bắt buộc phải lưu trữ toàn vẹn chuỗi 4 bước: 
    1. Đầu vào thô của bệnh nhân 
    2. Kết quả AI bước trung gian 
    3. Chẩn đoán cuối cùng của Bác sĩ 
    4. Nhật ký Quyết định (độ lệch/thay đổi giữa AI và bệnh án thực tế do bác sĩ chốt).
*   **Vòng lặp Quản trị AI:** Nhật ký hệ thống sẽ tự động tính toán "Tỷ lệ Sửa đổi" (Correction Rates) cho các mô hình AI, liên tục cung cấp các tập dữ liệu tổng hợp để tinh chỉnh mô hình LLM.

## 5. Phạm vi Yêu cầu Phi chức năng
Để hỗ trợ các chức năng lâm sàng quan trọng, hệ thống phải tuân thủ nghiêm ngặt các tiêu chuẩn vận hành:
*   **Hiệu suất:** Độ trễ xử lý âm thanh thời gian thực phải dưới 500ms; quá trình chuyển đổi logic ở biểu mẫu tiếp nhận phải phản hồi trong thời gian chưa tới 1 giây để tạo cảm giác ngay tức thì.
*   **Độ tiện dụng (UX):** Ứng dụng của bác sĩ phải tuân theo cách tiếp cận "Giao diện Tàng hình" (Invisible UI) giúp các bác sĩ duy trì 100% thời gian giao tiếp bằng ánh mắt với bệnh nhân. Ứng dụng của bệnh nhân phải đạt tiêu chuẩn tiếp cận WCAG 2.1 AA và sử dụng ngôn ngữ trình độ lớp 8 trở xuống.
*   **Khả năng Mở rộng:** Kiến trúc phải chịu được các đợt tăng mạnh lưu lượng người dùng đột biến lên 300% (ví dụ: mùa dịch cúm) và duy trì thỏa thuận mức dịch vụ (SLA) thời gian hoạt động ở mức 99.9%.
*   **Bảo mật & Tuân thủ:** Sử dụng mã hóa đối xứng AES-256 cho dữ liệu được lưu trữ tại chỗ và TLS 1.3 cho dữ liệu truyền tải. Tuân thủ hoàn toàn các tiêu chuẩn dữ liệu y tế thế giới (như HIPAA, GDPR hoặc tương đương). Ban hành chặt chẽ Kiểm soát Truy cập Dựa trên Vai trò (RBAC).
*   **Khả năng tương tác (Interoperability):** Khả năng liên thông hệ thống toàn cầu qua API theo chuẩn HL7 v2 / FHIR, đảm bảo hệ thống dễ dàng cắm mượt mà vào bất kỳ môi trường bệnh viện doanh nghiệp nào.

## 6. Tổng quan Quy trình Nghiệp vụ (Mô Hình Lai - Hybrid Flow)

Sơ đồ quy trình dưới đây minh họa quá trình nghiệp vụ từ đầu đến cuối kết hợp việc thu thập dữ liệu không đồng bộ với hỗ trợ lâm sàng đồng bộ.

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

### 6.1 Giai Đoạn 1: Tiếp Nhận, Sàng Lọc & Triage Bất Chấp Thời Gian
Tập trung vào số hoá hoàn toàn việc thu thập dữ liệu và hình thành vòng lặp phản hồi trước khi khám.
* **Đầu vào ban đầu:** Bệnh nhân khai báo thông tin nhân khẩu học, tiền sử và triệu chứng qua biểu mẫu thích ứng.
* **OCR & AI Phân tích:** Dữ liệu tự động bóc tách, các khoảng trống y tế được xác định, báo cáo sàng lọc (Triage Report) từ AI được khởi tạo.
* **Vòng lặp không đồng bộ:** Bác sĩ yêu cầu bổ sung dữ liệu không cần phiên làm việc trực tuyến/gặp mặt thực tế.

### 6.2 Giai Đoạn 2: Xử Lý Trong Buổi Khám
Đưa AI vào quá trình khám bệnh đóng vai trò như một thư ký vô hình.
* **Thăm khám Trực tiếp:** Bác sĩ tương tác trực tiếp tự nhiên với bệnh nhân.
* **Lắng nghe Xung quanh (Ambient Listening):** Speech-to-text độ chuẩn xác y khoa cao tự động thu thập âm thanh buổi khám.
* **Khởi tạo SOAP:** Hệ thống gộp báo cáo sàng lọc + giọng nói để phác thảo hồ sơ chuẩn SOAP cùng các dấu hiệu mang tính logic AI giải thích được định hình (Explainable AI logic).

### 6.3 Giai Đoạn 3: Ra Quyết Định Chuyên Môn & Lưu Trữ Phục Vụ Máy Học
Tập trung vào ký xác thực y tế và chiến lược cốt lõi "Lưu trữ Toàn bộ Dữ liệu".
* **CDSS & Điều trị:** Hệ thống CDSS hỗ trợ bác sĩ hoàn tất phiên thăm khám và kiểm soát các rủi ro tương tác.
* **Vòng lặp lưu dữ liệu:** Phiên giao dịch được ghi trở lại hệ thống EHR tổng và tiếp tục lưu trữ toàn bộ chuỗi bảo mật chặt chẽ (Input -> Output -> Diagnosis) để phục vụ kiểm toán và nâng cấp mô hình.

### 6.4 Giai Đoạn 4: Quản Trị Hệ Thống & Cải Tiến Mô Hình
Chú trọng và duy trì một vòng lặp máy học liên tục học hỏi.
* **Theo dõi & Giám sát:** Tương tác theo dõi hậu thăm khám thông qua chatbot và kiểm tra độ lệch Output của AI liên tục.
* **Huấn luyện mô hình:** Đo đếm "Tỷ lệ Sửa đổi" (Correction Rates) từ đó xác định khu vực tinh chỉnh AI tiếp theo cũng như kiểm toán chuyên môn y học lâm sàng.
