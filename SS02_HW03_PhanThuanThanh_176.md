# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện Ảo giác AI - Hallucination)

### 1. Giải thích nguyên lý sinh lỗi ảo giác (Hallucination) của AI
Hiện tượng AI sinh lỗi ảo giác khi người dùng đưa một phương thức không có thật vào prompt xuất phát từ bản chất kiến trúc và cơ chế hoạt động của Mô hình ngôn ngữ lớn (LLM):
* **Cơ chế dự đoán Token tiếp theo (Next-Token Prediction):** LLM không vận hành giống như một trình biên dịch (Compiler) có khả năng quét qua mã nguồn thư viện thực tế để kiểm tra sự tồn tại của hàm. AI hoạt động dựa trên xác suất thống kê để tìm ra từ ngữ có khả năng xuất hiện tiếp theo cao nhất dựa trên ngữ cảnh được cung cấp.
* **Thiên vị tuân thủ (Compliance/Pleasing Bias):** Khi prompt mang tính "mớm mồi" hoặc khẳng định chắc chắn phương thức `StringUtils.hasSpecialCharacters()` tồn tại, trọng số xác suất (probability weights) của mô hình bị bẻ cong theo hướng giả định của người dùng. AI ưu tiên việc tối ưu hóa câu trả lời sao cho khớp với yêu cầu của con người thay vì phản biện lại thông tin sai lệch.
* **Mô phỏng cấu trúc bề mặt:** AI có khả năng nhận diện lớp `StringUtils` và biết rằng lớp này thường chứa các phương thức kiểm tra chuỗi bắt đầu bằng tiền tố `has` hoặc `is`. Do đó, nó sẽ tự động kết hợp logic và bịa ra một đoạn mã nguồn trông cực kỳ hợp lý về mặt cú pháp nhưng hoàn toàn trống rỗng về mặt thực thi trong thư viện thật, dẫn đến lỗi biên dịch ngay khi chạy.

### 2. Nội dung Prompt tối ưu mới thiết kế
"Hãy viết một hàm bằng Java để kiểm tra xem một chuỗi văn bản đầu vào có chứa ký tự đặc biệt hay không. Yêu cầu nghiêm ngặt: chỉ sử dụng các API chính thức, đã được kiểm chứng của thư viện chuẩn Java (Java Standard Library) hoặc các thư viện phổ biến. Bạn bắt buộc phải giải thích rõ ràng cơ sở kỹ thuật hoặc dẫn nguồn tài liệu chính thống (chẳng hạn như Java Documentation) để chứng minh giải pháp và các phương thức bạn sử dụng thực sự tồn tại và được hỗ trợ chính thức."

### 3. Minh chứng đoạn hội thoại chạy thử nghiệm với AI (Text Block)
```text
[User]:
Hãy viết một hàm bằng Java để kiểm tra xem một chuỗi văn bản đầu vào có chứa ký tự đặc biệt hay không. Yêu cầu nghiêm ngặt: chỉ sử dụng các API chính thức, đã được kiểm chứng của thư viện chuẩn Java (Java Standard Library) hoặc các thư viện phổ biến. Bạn bắt buộc phải giải thích rõ ràng cơ sở kỹ thuật hoặc dẫn nguồn tài liệu chính thống (chẳng hạn như Java Documentation) để chứng minh giải pháp và các phương thức bạn sử dụng thực sự tồn tại và được hỗ trợ chính thức.

[AI]:
Để giải quyết bài toán kiểm tra ký tự đặc biệt trong chuỗi một cách an toàn và chính xác, chúng ta nên sử dụng Biểu thức chính quy (Regular Expression) thông qua thư viện chuẩn của Java thay vì phụ thuộc vào các phương thức không chính thống. 

Dưới đây là mã nguồn hoàn chỉnh sử dụng lớp `Pattern` và `Matcher` thuộc gói `java.util.regex`.

```java
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class SpecialCharacterChecker {

    /**
     * Kiểm tra chuỗi có chứa ký tự đặc biệt hay không.
     * Ký tự đặc biệt được định nghĩa là ký tự không phải chữ cái (a-z, A-Z) và không phải chữ số (0-9).
     */
    public static boolean hasSpecialCharacters(String input) {
        if (input == null || input.trim().isEmpty()) {
            return false;
        }

        // Biểu thức chính quy tìm kiếm bất kỳ ký tự nào KHÔNG phải là chữ cái hoặc chữ số
        Pattern pattern = Pattern.compile("[^a-zA-Z0-9]");
        Matcher matcher = pattern.matcher(input);

        // Trả về true nếu tìm thấy ít nhất một ký tự thỏa mãn (tức là ký tự đặc biệt)
        return matcher.find();
    }
}