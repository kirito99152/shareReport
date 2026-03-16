# Đề cương Nghiên cứu Khoa học

**Tên đề tài:** Phát triển trợ lý ảo trong xây dựng thao trường an ninh mạng.

---

## 1. Mở đầu và Tính cấp thiết của đề tài

Việc xây dựng các bài thực hành, thao trường an ninh mạng (Cyber Range) phục vụ công tác đào tạo và huấn luyện an toàn thông tin hiện nay đòi hỏi nhiều nguồn lực. Người quản trị cần có chuyên môn sâu về mạng, hiểu biết về các công cụ ảo hóa và phải thao tác thủ công nhiều bước phức tạp (cấu hình mạng, cài đặt lỗ hổng, thiết lập máy chủ mục tiêu).

Mặc dù đã có các công cụ tự động hóa hạ tầng (như Terraform, Ansible), nhưng rào cản kỹ thuật để sử dụng chúng vẫn còn cao. Do đó, việc nghiên cứu và phát triển một **hệ thống trợ lý ảo thông minh**, có khả năng hiểu yêu cầu bằng **ngôn ngữ tự nhiên** và tự động hóa toàn bộ quá trình thiết kế, triển khai hạ tầng thao trường là một nhu cầu cấp thiết.

## 2. Mục tiêu nghiên cứu

### 2.1. Mục tiêu tổng quát
Ứng dụng các Mô hình Ngôn ngữ Lớn (LLM) và kiến trúc Đặc vụ Tự trị (Autonomous Agent) để phát triển một trợ lý ảo giúp tự động hóa quá trình xây dựng, cấu hình và vận hành thao trường an ninh mạng dựa trên yêu cầu bằng tiếng Việt.

### 2.2. Mục tiêu cụ thể
- Nghiên cứu cơ chế chuyển đổi yêu cầu ngôn ngữ tự nhiên thành mã khai báo hạ tầng (Infrastructure as Code - IaC).
- Xây dựng quy trình tự động triển khai hạ tầng mạng ảo trên nền tảng giả lập.
- Phát triển các đặc vụ tự trị có khả năng truy cập trực tiếp vào các máy ảo để tự động cài đặt phần mềm, cấu hình dịch vụ hoặc giả lập lỗ hổng bảo mật.
- Nghiên cứu cơ chế tự động phát hiện và phục hồi lỗi (Self-Healing) khi sinh lệnh cấu hình sai.

## 3. Đối tượng và Phạm vi nghiên cứu

- **Đối tượng nghiên cứu:** Trí tuệ nhân tạo tạo sinh (Generative AI), hệ thống điều phối đặc vụ tự trị, các công cụ quản trị hạ tầng và cấu hình (Terraform, Ansible), nền tảng ảo hóa mạng (ví dụ: EVE-NG).
- **Phạm vi nghiên cứu:** 
  - Hệ thống xử lý ngôn ngữ tiếng Việt.
  - Xây dựng hệ thống phần mềm nguyên mẫu (Prototype).
  - Thử nghiệm tự động sinh các mô hình mạng và kịch bản tấn công/phòng thủ cơ bản (Web vulnerability, cấu hình định tuyến tĩnh/động).

## 4. Phương pháp nghiên cứu

1. **Nghiên cứu lý thuyết:** Phân tích tài liệu, các công bổ khoa học về xử lý ngôn ngữ tự nhiên ứng dụng trong vận hành hệ thống (AIOps).
2. **Nghiên cứu thực nghiệm:** Lập trình phần mềm, xây dựng kiến trúc đa đặc vụ (Multi-Agent), tích hợp luồng xử lý thực tế với hệ thống ảo hóa dưới nền.
3. **Đánh giá và Kiểm thử:** Xây dựng tập dữ liệu các câu lệnh mô tả thao trường, đo lường tỷ lệ sinh mã hạ tầng chính xác, tốc độ phục hồi lỗi và độ trễ của hệ thống.

---

## 5. Kiến trúc Hệ thống Dự kiến (Sơ đồ)

Hệ thống được thiết kế theo hướng module hóa, xử lý từ khâu tiếp nhận ngôn ngữ đến khâu gửi lệnh thực thi xuống hệ thống ảo hóa.

### 5.1 Kiến trúc Tổng thể

```mermaid
graph TD
    ND(["Người Quản Trị"]) -- "Yêu cầu thao trường (Tiếng Việt)" --> TL[Trợ lý Ảo Trung Tâm]
    TL -- "Phân loại mục tiêu" --> DP[Khối Điều Phối Đặc Vụ]
    
    subgraph Kien_Truc_Da_Dac_Vu [Kiến Trúc Đa Đặc Vụ]
        DP -- "Xây dựng hạ tầng cứng" --> HT[Đặc vụ Sinh mã Hạ tầng]
        DP -- "Cấu hình hàng loạt" --> CH[Đặc vụ Cấu hình Mạng]
        DP -- "Thao tác trên từng máy" --> DV[Đặc vụ Tự trị Cục bộ]
    end
    
    HT -- "Áp dụng cấu hình (.tf)" --> V[Nền tảng Ảo hóa Mạng]
    CH -- "Chạy kịch bản tập trung" --> V
    DV -- "Kết nối SSH trực tiếp" --> V
```

### 5.2 Luồng xử lý Tự phục hồi lỗi Hạ tầng (Self-Healing)

```mermaid
sequenceDiagram
    participant ND as Người dùng
    participant TL as Trợ lý Ảo
    participant TF as Công cụ Triển khai
    participant VN as Nền tảng Ảo hóa
    
    ND->>TL: Yêu cầu dựng bài kiểm tra (Lab)
    TL->>TF: Sinh mã định hình mạng
    TF->>VN: Giao tiếp API thực thi
    VN-->>TF: Báo lỗi (Khởi tạo thất bại)
    
    Note over TL,TF: Bắt đầu quy trình Tự phục hồi
    
    TF-->>TL: Gửi nhật ký lỗi (Logs)
    TL->>TL: Phân tích & Suy luận sửa lỗi
    TL->>TF: Cập nhật mã định hình mới
    TF->>VN: Thử khởi tạo lại lần 2
    
    VN-->>TF: Chấp nhận khởi tạo
    TF-->>ND: Thông báo thành công
```

### 5.3 Vòng lặp hành động của Đặc vụ tự trị

```mermaid
stateDiagram-v2
    state "Tiếp nhận mục tiêu" as NMT
    state "Lập kế hoạch" as LKH
    state "Thực thi lệnh SSH" as TTL
    state "Phân tích kết quả" as PTKQ
    state "Hoàn thành" as HT
    state "Thất bại" as TB

    [*] --> NMT : Nhận mục tiêu (Cài đặt dịch vụ)
    NMT --> LKH
    LKH --> TTL : Gửi lệnh bash
    TTL --> PTKQ : Đọc Output/Error
    
    PTKQ --> LKH : Có lỗi / Chưa xong (Sửa lệnh)
    PTKQ --> HT : Mục tiêu đạt yêu cầu
    PTKQ --> TB : Vượt giới hạn thử lại
    
    HT --> [*]
    TB --> [*]
```

---

## 6. Kế hoạch Thực hiện Dự kiến

```mermaid
gantt
    title Kế hoạch triển khai chuyên đề nghiên cứu
    dateFormat  YYYY-MM-DD
    axisFormat  %m-%Y
    
    section Giai đoạn 1: Khảo sát
    Khảo sát tài liệu & công cụ         :a1, 2026-04-01, 20d
    Phân tích và Thiết kế hệ thống     :a2, after a1, 15d
    
    section Giai đoạn 2: Phát triển
    Thiết kế Cốt lõi Đặc vụ Tự trị      :b1, after a2, 30d
    Phát triển Khối Quản lý Hạ tầng     :b2, after a2, 30d
    Tích hợp nền tảng Ảo hóa            :b3, after b2, 20d
    
    section Giai đoạn 3: Đánh giá
    Triển khai các kịch bản Lab mẫu     :c1, after b3, 25d
    Tinh chỉnh cơ chế bắt lỗi tự động   :c2, after b3, 20d
    
    section Giai đoạn 4: Viết báo cáo
    Tổng hợp số liệu & Đánh giá         :d1, after c1, 15d
    Hoàn thiện tài liệu và nghiệm thu   :d2, after d1, 15d
```

## 7. Kết quả dự kiến

1. **Về mặt công nghệ:** Một hệ thống phần mềm nguyên mẫu kết nối thành công giữa giao diện hội thoại tiếng Việt và trình quản lý máy ảo mạng.
2. **Về mặt khoa học:** Đóng góp một hướng tiếp cận mới sử dụng AI tạo sinh đóng vai trò "kiến trúc sư mạng".
3. **Về mặt ứng dụng:** Hỗ trợ giảng viên và sinh viên đẩy nhanh tốc độ thiết kế, vận hành và khôi phục các thao trường an ninh mạng.
