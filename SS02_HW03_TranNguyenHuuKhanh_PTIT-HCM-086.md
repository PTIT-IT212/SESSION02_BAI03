

## BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện Ảo giác AI - Hallucination)

### 1. Giải thích nguyên lý sinh lỗi ảo giác (Hallucination)

Hiện tượng ảo giác xảy ra khi AI tự tin sinh ra code gọi một phương thức **không hề tồn tại** trong thực tế. Cơ chế gây ra lỗi này như sau:

**a) Hiệu ứng "mớm mồi" (Priming Effect):**
- Khi người dùng đưa vào prompt một tên phương thức cụ thể như `StringUtils.hasSpecialCharacters()`, AI coi đó là một "sự thật đã được xác nhận".
- AI không có khả năng truy vấn thời gian thực vào tài liệu thư viện để kiểm tra. Thay vào đó, nó dựa vào xác suất thống kê (next-token prediction) để dự đoán.
- Do được "mớm" rằng phương thức này tồn tại, AI tự tin sinh ra code hoàn chỉnh với cú pháp đúng, import hợp lệ, nhưng phương thức gốc thì **hoàn toàn bịa đặt**.

**b) Pattern Matching sai lệch:**
- AI đã được huấn luyện trên hàng triệu dòng code Java. Nó biết rằng `StringUtils` là class có thật trong Apache Commons Lang.
- AI cũng biết pattern đặt tên phương thức trong thư viện này (như `isBlank()`, `isEmpty()`, `isNumeric()`).
- `hasSpecialCharacters()` "nghe có vẻ hợp lý" theo pattern đặt tên đó, nên AI tự tin "điền vào chỗ trống" mà không nhận ra đó là ảo giác.

**c) Thiếu cơ chế xác minh (Grounding):**
- LLM thuần túy không có cơ chế tra cứu tài liệu chính thức (trừ khi được tích hợp RAG hoặc web search).
- Nếu không được yêu cầu rõ ràng phải dẫn nguồn hoặc giải thích, AI có xu hướng "làm hài lòng người dùng" bằng cách sinh ra code thay vì từ chối hoặc cảnh báo.

**Tóm lại:** Prompt mang tính "định hướng sai" khiến AI rơi vào trạng thái **xác nhận thiên kiến (confirmation bias)** — nó cố gắng hợp thức hóa yêu cầu của người dùng thay vì phản biện lại.

---

### 2. Prompt tối ưu mới

```
Viết một hàm Java kiểm tra xem một chuỗi văn bản đầu vào có chứa ký tự đặc biệt hay không.

Định nghĩa "ký tự đặc biệt": bất kỳ ký tự nào KHÔNG phải là chữ cái (a-z, A-Z), chữ số (0-9) hoặc khoảng trắng (space).

Yêu cầu BẮT BUỘC:
1. CHỈ sử dụng các API có trong thư viện chuẩn Java (java.lang.String, java.util.regex.Pattern...) hoặc các phương thức đã được xác minh từ thư viện phổ biến.
2. TRƯỚC KHI viết code, hãy liệt kê rõ ràng:
   - Phương thức/thư viện bạn định sử dụng.
   - Nguồn gốc/phạm vi của phương thức đó (JDK class nào? Thư viện nào? Phiên bản nào?).
   - Link đến tài liệu chính thức (JavaDoc) nếu có.
3. Nếu bạn không chắc chắn một phương thức có tồn tại hay không, hãy nêu rõ và đề xuất giải pháp thay thế an toàn.
4. Code phải bao gồm import đầy đủ và có thể biên dịch ngay được.
```

---

### 3. Mã nguồn Java do AI sinh ra sau khi chạy prompt mới

```java
import java.util.regex.Pattern;

/**
 * Tiện ích kiểm tra chuỗi có chứa ký tự đặc biệt hay không.
 *
 * API được sử dụng:
 * - java.util.regex.Pattern (JDK, từ Java 1.4+)
 *   JavaDoc: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/regex/Pattern.html
 * - java.lang.String.matches() (JDK, từ Java 1.0+)
 *   JavaDoc: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/String.html#matches(java.lang.String)
 *
 * Phương thức matches() nội bộ sử dụng Pattern.matches(regex, this).
 */
public class StringValidator {

    /**
     * Regex giải thích:
     *   ^         - Bắt đầu chuỗi
     *   [a-zA-Z0-9\\s]* - Chỉ chứa chữ cái, chữ số và khoảng trắng (0 hoặc nhiều lần)
     *   $         - Kết thúc chuỗi
     *
     * Nếu chuỗi KHÔNG khớp với pattern trên → có chứa ký tự đặc biệt.
     */
    private static final Pattern ALLOWED_PATTERN = Pattern.compile("^[a-zA-Z0-9\\s]*$");

    /**
     * Kiểm tra chuỗi có chứa ký tự đặc biệt hay không.
     *
     * @param input Chuỗi đầu vào cần kiểm tra
     * @return true nếu chuỗi CÓ chứa ký tự đặc biệt, false nếu không
     * @throws IllegalArgumentException nếu input là null
     */
    public static boolean hasSpecialCharacters(String input) {
        if (input == null) {
            throw new IllegalArgumentException("Input không được null");
        }

        // Nếu chuỗi khớp với pattern chỉ chứa ký tự cho phép → không có ký tự đặc biệt
        // Ngược lại → có ký tự đặc biệt
        return !ALLOWED_PATTERN.matcher(input).matches();
    }

    /**
     * Phương thức thay thế: kiểm tra bằng Stream API (Java 8+).
     * Duyệt từng ký tự, kiểm tra bằng Character.isLetterOrDigit() và Character.isWhitespace().
     *
     * Ưu điểm: Không dùng regex, dễ hiểu, hiệu năng tốt với chuỗi ngắn.
     *
     * API sử dụng:
     * - java.lang.Character.isLetterOrDigit(char) (JDK 1.0+)
     *   JavaDoc: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Character.html#isLetterOrDigit(char)
     * - java.lang.Character.isWhitespace(char) (JDK 1.1+)
     *   JavaDoc: https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Character.html#isWhitespace(char)
     */
    public static boolean hasSpecialCharactersStream(String input) {
        if (input == null) {
            throw new IllegalArgumentException("Input không được null");
        }

        return input.chars().anyMatch(ch ->
            !Character.isLetterOrDigit(ch) && !Character.isWhitespace(ch)
        );
    }

    // Demo nhanh
    public static void main(String[] args) {
        System.out.println(hasSpecialCharacters("Hello World"));    // false
        System.out.println(hasSpecialCharacters("Hello@World"));   // true
        System.out.println(hasSpecialCharacters("12345"));         // false
        System.out.println(hasSpecialCharacters("abc#123"));       // true
        System.out.println(hasSpecialCharacters(""));              // false (chuỗi rỗng không có ký tự đặc biệt)

        System.out.println("--- Stream version ---");
        System.out.println(hasSpecialCharactersStream("Hello World"));  // false
        System.out.println(hasSpecialCharactersStream("Hello@World")); // true
    }
}
```

### Phân tích kết quả

Prompt mới đã loại bỏ hoàn toàn hiện tượng ảo giác bằng cách:

1. **Không "mớm" tên phương thức**: Không nhắc đến `StringUtils.hasSpecialCharacters()`.
2. **Yêu cầu dẫn nguồn**: AI phải liệt kê API cụ thể kèm link JavaDoc → tự kiểm chứng trước khi viết code.
3. **Cho phép từ chối**: Yêu cầu AI "nêu rõ nếu không chắc chắn" → giảm áp lực phải làm hài lòng bằng mọi giá.
4. **Hai giải pháp thay thế**: Regex + Stream API, cả hai đều dùng thư viện chuẩn JDK, được kiểm chứng.
