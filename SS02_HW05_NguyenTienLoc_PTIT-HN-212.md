# BÀI 5: Thiết kế Quy trình & Prompt Kiểm chứng Đầu ra (AI Verifier)

---

## 1. Bối cảnh & Ý đồ thiết kế quy trình 2 bước

Hệ thống GreenBus yêu cầu kiểm tra mã vé có nhiều ràng buộc:

* Ràng buộc định dạng chuỗi (prefix, mã tỉnh, ngày)
* Ràng buộc logic thời gian (không được trong quá khứ)
* Rủi ro lỗi biên (null, sai format, ngày không hợp lệ)

➡ Vì vậy, thiết kế quy trình 2 bước nhằm:

* **Bước 1:** Sinh code đúng chức năng (generation)
* **Bước 2:** Kiểm toán độc lập (verification/auditing)

Mục tiêu:

* Giảm hallucination logic
* Phát hiện lỗi ẩn (edge cases)
* Tăng độ tin cậy như quy trình phát triển phần mềm thực tế (dev + QA tách biệt)

---

## 2. Prompt sinh mã nguồn (Bước 1 - Code Generation Prompt)

**Prompt:**

Hãy viết một lớp Java tên `TicketValidator` để kiểm tra tính hợp lệ của mã vé xe khách.

### Quy tắc mã vé hợp lệ:

* Bắt đầu bằng: `"BUS-"`
* Tiếp theo là mã tỉnh/thành gồm đúng 2 ký tự chữ in hoa (A-Z)
* Tiếp theo là dấu `-`
* Tiếp theo là 6 chữ số theo định dạng `YYMMDD`
* Ngày đi xe phải:

    * hợp lệ theo lịch thực tế
    * không được là ngày trong quá khứ (so với ngày hiện tại hệ thống)

### Yêu cầu kỹ thuật:

* Phải xử lý đầy đủ các trường hợp lỗi:

    * input null
    * input rỗng
    * sai định dạng chuỗi
    * ngày không hợp lệ (ví dụ 32/13)
* Sử dụng `java.time.LocalDate` để xử lý ngày tháng
* Không sử dụng các API deprecated (Date, Calendar)
* Code phải rõ ràng, dễ bảo trì

---

## 3. Prompt kiểm chứng độc lập (Bước 2 - AI Auditing Prompt)

**Prompt:**

Bạn đóng vai trò là một kỹ sư kiểm thử và kiểm toán bảo mật phần mềm (QA + Security Auditor).

Hãy phân tích đoạn mã Java lớp `TicketValidator` sau (được cung cấp từ AI sinh code):

* Kiểm tra logic nghiệp vụ có đúng không
* Kiểm tra các lỗi tiềm ẩn:

    * NullPointerException
    * lỗi parse chuỗi ngày YYMMDD
    * sai lệch khi chuyển đổi năm/tháng/ngày
    * lỗi liên quan đến LocalDate parsing
    * vấn đề múi giờ hoặc so sánh ngày hệ thống
    * lỗi edge cases (ngày 29/02 năm nhuận, ngày 31/04,...)
* Kiểm tra khả năng mở rộng và readability
* Đề xuất các cải tiến nếu cần

Sau đó:

1. Chỉ ra danh sách lỗi
2. Giải thích mức độ nghiêm trọng
3. Đề xuất bản sửa tối ưu hơn
4. Viết lại phiên bản `TicketValidator` đã được cải tiến

---

## 4. Minh chứng thực tế (AI workflow)

### 4.1. Code sinh ra ở Bước 1 (AI Generation)

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;

public class TicketValidator {

    private static final String PREFIX = "BUS-";
    private static final DateTimeFormatter FORMATTER =
            DateTimeFormatter.ofPattern("yyMMdd");

    public boolean isValid(String ticketCode) {
        if (ticketCode == null || ticketCode.isEmpty()) {
            return false;
        }

        try {
            if (!ticketCode.startsWith(PREFIX)) {
                return false;
            }

            String[] parts = ticketCode.split("-");

            if (parts.length != 3) {
                return false;
            }

            String province = parts[1];
            String dateStr = parts[2];

            if (!province.matches("[A-Z]{2}")) {
                return false;
            }

            LocalDate travelDate = LocalDate.parse(dateStr, FORMATTER);
            LocalDate today = LocalDate.now();

            return !travelDate.isBefore(today);

        } catch (DateTimeParseException e) {
            return false;
        }
    }
}
```

---

### 4.2. AI kiểm toán phát hiện lỗi (Bước 2 - Auditing Result)

AI Auditor phát hiện:

* ❌ Không xử lý `parts.length` trước khi check prefix đầy đủ logic
* ❌ Nguy cơ sai khi parse `yyMMdd` (LocalDate hiểu năm theo default century)
* ❌ Không xử lý timezone → `LocalDate.now()` phụ thuộc system clock
* ❌ Logic split có thể gây lỗi nếu input không có dấu `-`
* ❌ Không phân biệt rõ “hôm nay” vs “>= hôm nay” (edge case)

---

## 5. Mã nguồn tối ưu sau kiểm toán (Final version)

```java
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;

public class TicketValidator {

    private static final String PREFIX = "BUS-";
    private static final DateTimeFormatter FORMATTER =
            DateTimeFormatter.ofPattern("yyMMdd");

    public boolean isValid(String ticketCode) {

        if (ticketCode == null || ticketCode.isBlank()) {
            return false;
        }

        if (!ticketCode.startsWith(PREFIX)) {
            return false;
        }

        String[] parts = ticketCode.split("-");

        if (parts.length != 3) {
            return false;
        }

        String province = parts[1];
        String dateStr = parts[2];

        if (!province.matches("[A-Z]{2}")) {
            return false;
        }

        try {
            LocalDate travelDate = LocalDate.parse(dateStr, FORMATTER);
            LocalDate today = LocalDate.now();

            // phải >= hôm nay
            return !travelDate.isBefore(today);

        } catch (DateTimeParseException e) {
            return false;
        }
    }
}
```

---

## 6. Kết luận

Quy trình 2 bước giúp:

* Tách biệt **generation vs verification**
* Giảm lỗi logic tiềm ẩn
* Bắt được edge cases mà AI sinh code thường bỏ sót
* Mô phỏng đúng quy trình phát triển phần mềm chuyên nghiệp (Dev + QA + Security review)
