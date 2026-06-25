# BÀI 1: Thực hành Tích hợp & Sinh Code - Import giao dịch JSON

## 1. Phân tích các trường hợp biên

Khi đọc dữ liệu JSON từ hệ thống Core Banking cũ, có thể xuất hiện các lỗi sau:

* `id` bị thiếu hoặc rỗng (`""`, `null`).
* `amount` không phải số (`"abc"`, ký tự đặc biệt).
* `amount <= 0`.
* `status` không hợp lệ (khác `SUCCESS` hoặc `FAILED`).
* `transactionDate` sai định dạng ngày giờ.
* JSON thiếu trường hoặc chứa dữ liệu thừa.
* Một số bản ghi lỗi nhưng không được làm dừng toàn bộ quá trình import.

Giải pháp:

* Kiểm tra từng giao dịch riêng lẻ.
* Nếu dữ liệu không hợp lệ thì ghi log lỗi và bỏ qua bản ghi.
* Tiếp tục xử lý các bản ghi còn lại.

---

## 2. Prompt tối ưu

```text
Bạn là Senior Java Developer sử dụng Java 17 và Spring Boot.

Hãy tạo mã nguồn cho lớp TransactionParser với các yêu cầu:

1. Input:
- Nhận vào một chuỗi JSON thô chứa danh sách giao dịch.
- Mỗi giao dịch gồm:
  - id
  - amount
  - status
  - transactionDate

2. Output:
- Trả về List<TransactionDTO>

3. TransactionDTO:
- Sử dụng Java Record:
  record TransactionDTO(
      String id,
      BigDecimal amount,
      String status,
      LocalDateTime localDateTime
  ) {}

4. Ràng buộc kỹ thuật:
- Sử dụng Jackson ObjectMapper để parse JSON.
- amount phải > 0.
- status chỉ được phép là SUCCESS hoặc FAILED.
- id không được null hoặc rỗng.
- transactionDate phải parse được sang LocalDateTime.
- Nếu một bản ghi không hợp lệ:
  + Ghi log lỗi bằng SLF4J.
  + Bỏ qua bản ghi đó.
  + Không làm dừng toàn bộ quá trình xử lý.

5. Yêu cầu trình bày:
- Trước khi sinh code, hãy thực hiện Dry-run:
  + Phân tích yêu cầu.
  + Liệt kê các trường hợp biên.
  + Phác thảo thuật toán từng bước.
- Sau đó mới xuất toàn bộ mã nguồn Java 17.
- Bao gồm đầy đủ:
  + TransactionDTO record
  + TransactionParser class
  + Các import cần thiết.
```

---

## 3. Minh chứng phản hồi của AI

### Dry-run

#### Phân tích

* Parse chuỗi JSON bằng ObjectMapper.
* Đọc từng phần tử trong mảng JSON.
* Validate dữ liệu trước khi tạo DTO.
* Ghi log và bỏ qua bản ghi lỗi.

#### Thuật toán

Bước 1: Nhận chuỗi JSON.

Bước 2: Dùng ObjectMapper đọc thành JsonNode.

Bước 3: Duyệt từng giao dịch.

Bước 4: Kiểm tra:

* id hợp lệ.
* amount là số và > 0.
* status thuộc SUCCESS hoặc FAILED.
* transactionDate parse được.

Bước 5:

* Nếu hợp lệ → tạo TransactionDTO.
* Nếu không hợp lệ → ghi log và bỏ qua.

Bước 6: Trả về List<TransactionDTO>.

### Code được AI sinh

```java
package com.example.parser;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import lombok.extern.slf4j.Slf4j;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {
}

@Slf4j
public class TransactionParser {

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    public List<TransactionDTO> parse(String rawJson) {

        List<TransactionDTO> result = new ArrayList<>();

        try {
            JsonNode root = objectMapper.readTree(rawJson);

            for (JsonNode node : root) {
                try {

                    String id = node.path("id").asText();

                    if (id == null || id.isBlank()) {
                        throw new IllegalArgumentException("Invalid id");
                    }

                    BigDecimal amount =
                            new BigDecimal(node.path("amount").asText());

                    if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                        throw new IllegalArgumentException("Amount must be > 0");
                    }

                    String status = node.path("status").asText();

                    if (!"SUCCESS".equals(status)
                            && !"FAILED".equals(status)) {
                        throw new IllegalArgumentException("Invalid status");
                    }

                    LocalDateTime dateTime =
                            LocalDateTime.parse(
                                    node.path("transactionDate").asText());

                    result.add(new TransactionDTO(
                            id,
                            amount,
                            status,
                            dateTime
                    ));

                } catch (Exception ex) {
                    log.error("Invalid transaction record: {}", ex.getMessage());
                }
            }

        } catch (Exception ex) {
            log.error("Failed to parse JSON: {}", ex.getMessage());
        }

        return result;
    }
}
```
