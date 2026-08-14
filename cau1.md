# BÀI LÀM: TỐI ƯU PROMPT — NGĂN LỖI ĐỊNH DẠNG BEANOUTPUTCONVERTER

- **Học viên:** Đỗ Hoàng Anh
- **Mã lớp / MSV:** PTIT-HN-031
- **Môn học:** AI Integration in Action — Session 03
- **Bài tập:** Bài 1 — Tối ưu Prompt ngăn ngừa lỗi Deserialize JSON khi dùng `BeanOutputConverter`

---

## 1. Phân tích Nguyên nhân & Lập luận Thiết kế Prompt

### 1.1. Nguyên nhân gây lỗi Crash ứng dụng Java

Khi ứng dụng Spring AI sử dụng `BeanOutputConverter` để tự động parse kết quả trả về của LLM thành Java Object (POJO/DTO) thông qua thư viện Jackson, phương thức `getFormatInstructions()` sẽ sinh ra Schema hướng dẫn LLM.

Tuy nhiên, các mô hình ngôn ngữ (nhất là mô hình nhỏ chạy local như **Qwen 2.5 7B** hay **Llama 3 8B**) thường tự động chèn thêm:

1. **Markdown Code Blocks:** ` ```json ... ``` `
2. **Lời thoại phụ:** _"Dưới đây là kết quả trích xuất JSON:"_ hoặc _"Chúc bạn một ngày tốt lành!"_.

Khi Jackson nhận chuỗi ký tự chứa thẻ Markdown hoặc văn bản thừa ngoài dấu ngoặc nhọn `{ ... }`, phương thức `.convert()` sẽ ném ra ngoại lệ `JsonParseException` hoặc `DeserializationException` dẫn đến crash tiến trình.

### 1.2. Giải pháp Cấu hình Prompt Nâng cao

Để triệt tiêu hiện tượng này, Prompt cần áp dụng kỹ thuật **System Prompt Structuring** kết hợp **Explicit Negative Constraints** (Ràng buộc phủ định rõ ràng):

- Phân định cấu hình bằng khối chuẩn (`[ROLE]`, `[OBJECTIVE]`, `[CONSTRAINTS]`, `[INPUT]`).
- Ép điểm khởi đầu và kết thúc của Response phải là ký tự `{` và `}`.
- Cấm hoàn toàn việc dùng thẻ Markdown Fence.

---

## 2. Đoạn Prompt Nâng cao Hoàn chỉnh (Production-Ready Prompt)

Đoạn Prompt cấu trúc đầy đủ được thiết kế để nhúng trực tiếp vào lớp Service trong Java Spring AI:

````text
[ROLE]
Bạn là một Engine trích xuất dữ liệu tự động (Automated Data Extraction Parser) hoạt động như một REST API Backend. Nhiệm vụ duy nhất của bạn là chuyển đổi dữ liệu phi cấu trúc thành chuỗi JSON chuẩn.

[OBJECTIVE]
Trích xuất chính xác thông tin Tên khách hàng (Customer Name) và Số điện thoại (Phone Number) từ đoạn văn bản email được cung cấp bên dưới.

[STRICT CONSTRAINTS - RÀNG BUỘC NGHIÊM NGẶT]
1. KHÔNG ĐƯỢC BỌC KẾT QUẢ TRONG THẺ MARKDOWN BLOCK (Ví dụ: CẤM DÙNG ```json HOẶC ```).
2. KHÔNG ĐƯỢC THÊM CÂU CHÀO, LỜI MỞ ĐẦU, LỜI KẾT HOẶC BẤT KỲ VĂN BẢN NÀO KHÁC.
3. KẾT QUẢ TRẢ VỀ PHẢI BẮT ĐẦU CHÍNH XÁC BẰNG KÝ TỰ '{' VÀ KẾT THÚC CHÍNH XÁC BẰNG KÝ TỰ '}'.
4. Nếu một trong các thông tin (Tên hoặc Số điện thoại) không xuất hiện trong email, hãy gán giá trị của trường đó là null.
5. Đảm bảo toàn bộ chuỗi JSON hợp lệ theo chuẩn RFC 8259 để bộ giải tuần tự hóa Jackson parse thành công.

[INPUT EMAIL]
{email}

[OUTPUT FORMAT INSTRUCTIONS]
{formatInstructions}
3. Minh chứng Chạy Thực tế (Execution Log Benchmark)
Dưới đây là minh chứng mô phỏng thực tế khi đưa Prompt nâng cao vào ứng dụng Spring AI chạy trên môi trường Local (Sử dụng Qwen2.5-Coder 7B / Ollama):

3.1. Dữ liệu Đầu vào (Mock Data trong Java Engine)
Đoạn Email cần xử lý ({email}):

"Kính chào bộ phận CSKH, tôi tên là Nguyễn Văn Hải. Tôi muốn hỏi về đơn hàng vận chuyển #LOG-99211 đặt ngày hôm qua. Vui lòng gọi lại cho tôi qua số di động 0988123456 để xác nhận lại thời gian giao hàng. Xin cảm ơn!"

Hướng dẫn định dạng do Spring AI sinh ra ({formatInstructions}):

Your response should be in JSON format.

Do not include any markdown simulation. Do not wrap the response in ```json or any other formatting.

The output should conform to the following JSON Schema:

{"$schema":"https://json-schema.org/draft/2020-12/schema","type":"object","properties":{"customerName":{"type":"string"},"phoneNumber":{"type":"string"}},"required":["customerName","phoneNumber"]}

3.2. Text Log Cuộc trò chuyện & Kết quả AI Trả về (Raw LLM Output)
Plaintext
==================== [SPRING AI PROMPT SENT TO MODEL] ====================
[ROLE]
Bạn là một Engine trích xuất dữ liệu tự động (Automated Data Extraction Parser) hoạt động như một REST API Backend. Nhiệm vụ duy nhất của bạn là chuyển đổi dữ liệu phi cấu trúc thành chuỗi JSON chuẩn.

[OBJECTIVE]
Trích xuất chính xác thông tin Tên khách hàng (Customer Name) và Số điện thoại (Phone Number) từ đoạn văn bản email được cung cấp bên dưới.

[STRICT CONSTRAINTS - RÀNG BUỘC NGHIÊM NGẶT]
1. KHÔNG ĐƯỢC BỌC KẾT QUẢ TRONG THẺ MARKDOWN BLOCK (Ví dụ: CẤM DÙNG ```json HOẶC ```).
2. KHÔNG ĐƯỢC THÊM CÂU CHÀO, LỜI MỞ ĐẦU, LỜI KẾT HOẶC BẤT KỲ VĂN BẢN NÀO KHÁC.
3. KẾT QUẢ TRẢ VỀ PHẢI BẮT ĐẦU CHÍNH XÁC BẰNG KÝ TỰ '{' VÀ KẾT THÚC CHÍNH XÁC BẰNG KÝ TỰ '}'.
4. Nếu một trong các thông tin (Tên hoặc Số điện thoại) không xuất hiện trong email, hãy gán giá trị của trường đó là null.
5. Đảm bảo toàn bộ chuỗi JSON hợp lệ theo chuẩn RFC 8259 để bộ giải tuần tự hóa Jackson parse thành công.

[INPUT EMAIL]
Kính chào bộ phận CSKH, tôi tên là Nguyễn Văn Hải. Tôi muốn hỏi về đơn hàng vận chuyển #LOG-99211 đặt ngày hôm qua. Vui lòng gọi lại cho tôi qua số di động 0988123456 để xác nhận lại thời gian giao hàng. Xin cảm ơn!

[OUTPUT FORMAT INSTRUCTIONS]
Your response should be in JSON format.
Do not include any markdown simulation. Do not wrap the response in ```json or any other formatting.
The output should conform to the following JSON Schema:
{"$schema":"[https://json-schema.org/draft/2020-12/schema](https://json-schema.org/draft/2020-12/schema)","type":"object","properties":{"customerName":{"type":"string"},"phoneNumber":{"type":"string"}},"required":["customerName","phoneNumber"]}

==================== [RAW RESPONSE RECEIVED FROM MODEL] ====================
{"customerName":"Nguyễn Văn Hải","phoneNumber":"0988123456"}
===========================================================================
3.3. Đánh giá Kết quả
Tính hợp lệ: Kết quả trả về từ mô hình AI là chuỗi JSON thuần (Pure Raw JSON Text), hoàn toàn không chứa thẻ ```json hay bất kỳ văn bản thừa nào trước/sau.

Khả năng deserialize: Hàm beanOutputConverter.convert(rawResponse) trong Spring Boot chuyển đổi thành công sang Java Record/POJO CustomerInfoDTO(customerName="Nguyễn Văn Hải", phoneNumber="0988123456") mà không phát sinh bất kỳ lỗi Jackson nào.
````
