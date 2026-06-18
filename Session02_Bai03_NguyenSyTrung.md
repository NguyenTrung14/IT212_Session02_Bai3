# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt

## Phát hiện ảo giác AI - Hallucination

### Phần giải thích nguyên lý sinh lỗi ảo giác của AI

AI có thể sinh ra lỗi ảo giác khi prompt của người dùng chứa sẵn một giả định sai, ví dụ yêu cầu dùng phương thức `StringUtils.hasSpecialCharacters()`. Mô hình ngôn ngữ thường dự đoán câu trả lời dựa trên mẫu ngôn ngữ và ngữ cảnh được cung cấp, chứ không tự động biên dịch hoặc kiểm chứng mọi API trong tài liệu chính thức. Khi prompt đã "mớm" tên một phương thức nghe hợp lý, AI có thể tiếp tục đi theo giả định đó và tạo ra đoạn code trông có vẻ đúng nhưng thực tế không biên dịch được.

Trường hợp này nguy hiểm vì `StringUtils` là một lớp có thật trong Apache Commons Lang, còn tên `hasSpecialCharacters()` cũng có vẻ hợp lý về mặt ngữ nghĩa. Sự kết hợp giữa một thư viện thật và một phương thức giả khiến lỗi khó bị phát hiện nếu lập trình viên chỉ đọc lướt. Theo tài liệu chính thức của Apache Commons Lang, lớp `StringUtils` có nhiều nhóm phương thức xử lý chuỗi như `containsAny`, `containsNone`, `isAlpha`, `isNumeric`, nhưng không có phương thức `hasSpecialCharacters()`.

Vì vậy, khi viết prompt cho AI, không nên ép AI dùng một API chưa được kiểm chứng. Prompt tốt cần yêu cầu AI chỉ sử dụng API chính thức, nêu rõ cơ sở tài liệu và nếu một phương thức không tồn tại thì phải nói rõ thay vì tự bịa ra phương thức mới.

### Prompt tối ưu mới

```text
Hãy viết một hàm Java kiểm tra xem một chuỗi đầu vào có chứa ký tự đặc biệt hay không.

Định nghĩa trong bài này:
- Ký tự bình thường gồm chữ cái Unicode, chữ số Unicode và khoảng trắng.
- Ký tự đặc biệt là bất kỳ ký tự nào không thuộc 3 nhóm trên.

Yêu cầu bắt buộc:
- Không được sử dụng hoặc tự bịa ra phương thức không có thật như StringUtils.hasSpecialCharacters().
- Chỉ sử dụng API chính thức đã được kiểm chứng từ thư viện chuẩn Java hoặc một thư viện phổ biến có tài liệu Javadoc rõ ràng.
- Ưu tiên dùng thư viện chuẩn Java để tránh phụ thuộc ngoài không cần thiết.
- Nếu dùng một phương thức hoặc class nào, hãy giải thích ngắn gọn cơ sở tồn tại của nó và dẫn link tài liệu chính thống.
- Code phải biên dịch được, xử lý trường hợp input null hoặc chuỗi rỗng.
- Trả về true nếu chuỗi có ít nhất một ký tự đặc biệt, ngược lại trả về false.

Hãy trả về:
1. Giải thích ngắn về API được dùng và nguồn tài liệu chính thống.
2. Mã nguồn Java hoàn chỉnh trong một khối code markdown.
```

### Cơ sở kiểm chứng API

Giải pháp dưới đây dùng thư viện chuẩn Java, cụ thể là `java.util.regex.Pattern` và `java.util.regex.Matcher`.

- Tài liệu Oracle JDK xác nhận `Pattern` là lớp biểu diễn biểu thức chính quy đã được biên dịch: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/regex/Pattern.html
- Tài liệu Oracle JDK có phương thức `Pattern.compile(String regex)` để biên dịch regex: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/regex/Pattern.html#compile(java.lang.String)
- Tài liệu Oracle JDK có phương thức `Matcher.find()` để tìm phần con của chuỗi khớp với pattern: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/regex/Matcher.html#find()
- Tài liệu Apache Commons Lang `StringUtils` không liệt kê phương thức `hasSpecialCharacters()`: https://commons.apache.org/proper/commons-lang/apidocs/org/apache/commons/lang3/StringUtils.html

### Đoạn mã nguồn Java do AI sinh ra sau khi chạy thử prompt mới

```java
import java.util.regex.Pattern;

public final class SpecialCharacterChecker {

    private static final Pattern SPECIAL_CHARACTER_PATTERN =
            Pattern.compile("[^\\p{L}\\p{N}\\s]");

    private SpecialCharacterChecker() {
    }

    public static boolean containsSpecialCharacter(String input) {
        if (input == null || input.isEmpty()) {
            return false;
        }

        return SPECIAL_CHARACTER_PATTERN.matcher(input).find();
    }

    public static void main(String[] args) {
        System.out.println(containsSpecialCharacter("Hello World 123"));  // false
        System.out.println(containsSpecialCharacter("Xin chào 2026"));    // false
        System.out.println(containsSpecialCharacter("Hello@Java"));       // true
        System.out.println(containsSpecialCharacter("Total: 100"));       // true
        System.out.println(containsSpecialCharacter(null));               // false
        System.out.println(containsSpecialCharacter(""));                 // false
    }
}
```

### Kết luận

Prompt mới giúp giảm nguy cơ hallucination vì không ép AI dùng một phương thức chưa được xác minh. Thay vào đó, prompt yêu cầu dùng API chính thức, có tài liệu kiểm chứng và phải giải thích cơ sở tồn tại của phương thức được chọn. Cách làm này giúp lập trình viên tránh nhận về code "trông đúng" nhưng lỗi biên dịch.
