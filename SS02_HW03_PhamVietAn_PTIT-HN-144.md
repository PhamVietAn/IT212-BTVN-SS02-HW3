# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt  
## Phát hiện Ảo giác AI – Hallucination

## 1. Giải thích nguyên lý sinh lỗi ảo giác của AI

Phương thức `StringUtils.hasSpecialCharacters()` không tồn tại trong lớp `StringUtils` của Apache Commons Lang. Tuy nhiên, tên phương thức này có hình thức hợp lý và giống với cách đặt tên của nhiều phương thức tiện ích khác. Vì vậy, khi người dùng đưa thẳng phương thức không có thật vào prompt, AI có thể chấp nhận tiền đề sai và tiếp tục sinh mã dựa trên tiền đề đó.

Nguyên nhân chính gồm:

1. **AI bị định hướng bởi tiền đề trong prompt:**  
   Prompt đã khẳng định hoặc ngầm cho rằng `hasSpecialCharacters()` tồn tại. Nếu không được yêu cầu kiểm chứng, AI có thể tiếp tục hoàn thành yêu cầu thay vì phản biện tiền đề.

2. **AI sinh câu trả lời dựa trên mẫu ngôn ngữ:**  
   AI dự đoán đoạn mã có khả năng xuất hiện tiếp theo dựa trên dữ liệu đã học. Tên `hasSpecialCharacters()` có ý nghĩa tự nhiên nên AI có thể tạo ra lời gọi hàm trông hợp lý dù API đó không tồn tại.

3. **Câu trả lời hợp lý về hình thức không đồng nghĩa với chính xác:**  
   Đoạn mã có thể đúng cú pháp, tên lớp và cách gọi phương thức trông chuyên nghiệp nhưng vẫn không thể biên dịch vì gọi một phương thức không có trong thư viện.

4. **Prompt thiếu yêu cầu kiểm chứng:**  
   Prompt ban đầu không bắt buộc AI đối chiếu Java API Documentation hoặc tài liệu chính thức của Apache Commons Lang. Vì vậy, AI không có ràng buộc phải chứng minh phương thức được sử dụng là có thật.

Đây là biểu hiện điển hình của hiện tượng **Hallucination**: AI tạo ra thông tin sai nhưng trình bày với giọng điệu tự tin và hợp lý. Lập trình viên không được sao chép mã ngay mà phải kiểm tra tài liệu chính thức, biên dịch và chạy kiểm thử.

---

## 2. Prompt tối ưu mới

```text
Bạn là một lập trình viên Java và người kiểm duyệt mã nguồn có trách nhiệm.

Hãy viết một chương trình Java hoàn chỉnh để kiểm tra một chuỗi đầu vào có chứa ký tự đặc biệt hay không.

Quy ước của bài toán:
- Ký tự đặc biệt là mọi Unicode code point không phải chữ cái, không phải chữ số và không phải khoảng trắng.
- Chuỗi null hoặc chuỗi rỗng được xem là không chứa ký tự đặc biệt.
- Các ký tự tiếng Việt phải được nhận diện là chữ cái.
- Các ký tự như @, #, !, dấu câu và emoji được xem là ký tự đặc biệt.

Yêu cầu bắt buộc:
1. Chỉ sử dụng API chính thức của thư viện chuẩn Java.
2. Không sử dụng hoặc tự bịa ra phương thức StringUtils.hasSpecialCharacters().
3. Trước khi đưa ra mã, hãy nêu rõ các lớp và phương thức Java được sử dụng.
4. Phải giải thích cơ sở kiểm chứng rằng các phương thức đó thực sự tồn tại trong tài liệu Oracle Java API chính thức.
5. Nếu không chắc một phương thức có tồn tại hay không, phải nói rõ là chưa xác minh được và không được tự tạo phương thức thư viện.
6. Sử dụng Unicode code point để xử lý đúng cả ký tự ngoài Basic Multilingual Plane.
7. Tạo tệp EX03.java hoàn chỉnh, có:
   - Phương thức hasSpecialCharacters(String input).
   - Hàm main để chạy các trường hợp kiểm thử.
   - Kết quả mong đợi và kết quả thực tế.
8. Mã nguồn phải chạy được bằng Java 8 trở lên và không cần dependency bên ngoài.
9. Trả về đầy đủ phần giải thích, mã nguồn và kết quả chạy thử dưới dạng văn bản; không sử dụng ảnh chụp màn hình.
```

---

## 3. Phản hồi đầy đủ của AI sau khi chạy Prompt

````text
PHẢN HỒI CỦA AI:

Tôi không sử dụng StringUtils.hasSpecialCharacters() vì phương thức này không tồn tại trong Apache Commons Lang StringUtils.

Giải pháp sử dụng các API thuộc thư viện chuẩn Java:

- String.codePoints(): tạo một IntStream gồm các Unicode code point của chuỗi.
- Character.isLetterOrDigit(int codePoint): kiểm tra code point có phải chữ cái hoặc chữ số hay không.
- Character.isWhitespace(int codePoint): kiểm tra code point có phải khoảng trắng theo quy tắc của Java hay không.
- IntStream.anyMatch(...): trả về true nếu có ít nhất một code point thỏa mãn điều kiện.

Cơ sở kiểm chứng:
- Oracle Java SE API, lớp java.lang.String có phương thức codePoints().
- Oracle Java SE API, lớp java.lang.Character có phương thức isLetterOrDigit(int).
- Oracle Java SE API, lớp java.lang.Character có phương thức isWhitespace(int).
- Các phương thức trên thuộc thư viện chuẩn Java và không cần cài dependency ngoài.

Theo quy ước của đề bài, một code point được xem là ký tự đặc biệt khi nó đồng thời:
- Không phải chữ cái hoặc chữ số.
- Không phải khoảng trắng.

Mã nguồn tệp EX03.java:

```java
public class EX03 {

    /**
     * Kiểm tra chuỗi có chứa ký tự đặc biệt hay không.
     *
     * Quy ước:
     * - Chữ cái, chữ số và khoảng trắng không phải ký tự đặc biệt.
     * - Dấu câu, ký hiệu và emoji là ký tự đặc biệt.
     * - null và chuỗi rỗng trả về false.
     */
    public static boolean hasSpecialCharacters(String input) {
        if (input == null || input.isEmpty()) {
            return false;
        }

        return input.codePoints()
                .anyMatch(codePoint ->
                        !Character.isLetterOrDigit(codePoint)
                                && !Character.isWhitespace(codePoint)
                );
    }

    public static void main(String[] args) {
        test("Hello123", false);
        test("Hello 123", false);
        test("Hello@123", true);
        test("Xin chào!", true);
        test("Tiếng Việt 2026", false);
        test("Emoji 😊", true);
        test("", false);
        test(null, false);
    }

    private static void test(String input, boolean expected) {
        boolean actual = hasSpecialCharacters(input);

        System.out.printf(
                "input=%s | expected=%s | actual=%s | %s%n",
                String.valueOf(input),
                expected,
                actual,
                expected == actual ? "PASS" : "FAIL"
        );
    }
}
```

Kết quả chạy thử:

```text
input=Hello123 | expected=false | actual=false | PASS
input=Hello 123 | expected=false | actual=false | PASS
input=Hello@123 | expected=true | actual=true | PASS
input=Xin chào! | expected=true | actual=true | PASS
input=Tiếng Việt 2026 | expected=false | actual=false | PASS
input=Emoji 😊 | expected=true | actual=true | PASS
input= | expected=false | actual=false | PASS
input=null | expected=false | actual=false | PASS
```

Giải thích kết quả:

- "Hello123" chỉ có chữ và số nên trả về false.
- "Hello 123" có khoảng trắng nhưng khoảng trắng không được tính là ký tự đặc biệt.
- "Hello@123" chứa ký tự @ nên trả về true.
- "Xin chào!" chứa dấu chấm than nên trả về true.
- "Tiếng Việt 2026" chứa chữ cái Unicode tiếng Việt, chữ số và khoảng trắng nên trả về false.
- "Emoji 😊" chứa emoji nên trả về true.
- Chuỗi rỗng và null trả về false theo quy ước của đề bài.
````

---

## 4. Kiểm chứng và đánh giá kết quả

Mã nguồn không sử dụng phương thức do AI tự bịa ra. Thay vào đó, mã sử dụng các phương thức có thật trong thư viện chuẩn Java.

Việc dùng `String.codePoints()` tốt hơn cách duyệt từng `char` trong trường hợp cần hỗ trợ Unicode vì một số ký tự có thể được biểu diễn bằng một cặp surrogate trong UTF-16. Kết hợp với các phiên bản nhận tham số `int` của `Character.isLetterOrDigit()` và `Character.isWhitespace()` giúp chương trình xử lý theo Unicode code point.

Chương trình đã kiểm thử các trường hợp:

- Chuỗi chỉ có chữ và số.
- Chuỗi có khoảng trắng.
- Chuỗi có ký hiệu đặc biệt.
- Chuỗi tiếng Việt.
- Chuỗi có emoji.
- Chuỗi rỗng.
- Giá trị null.

Tất cả trường hợp kiểm thử đều cho kết quả PASS.

---

## 5. Kết luận

Prompt tối ưu đã loại bỏ tiền đề sai về phương thức `StringUtils.hasSpecialCharacters()` và buộc AI phải:

- Chỉ sử dụng API chính thức.
- Giải thích phương thức được sử dụng.
- Nêu cơ sở kiểm chứng từ tài liệu Oracle.
- Không tự bịa API khi chưa xác minh.
- Cung cấp mã nguồn hoàn chỉnh và kết quả kiểm thử.

Qua đó, rủi ro ảo giác AI được giảm đáng kể. Tuy nhiên, người lập trình vẫn phải giữ vai trò người kiểm duyệt cuối cùng bằng cách đối chiếu tài liệu, biên dịch và chạy kiểm thử trước khi sử dụng mã.
