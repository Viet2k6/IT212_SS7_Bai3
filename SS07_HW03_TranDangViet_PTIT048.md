# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)

## 1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu

### 1.1. Đặt tên biến không có ý nghĩa

Các biến:

```java
f, out, r, l, t, p, w
```

không thể hiện rõ mục đích sử dụng.

Ví dụ:

```java
String l;
double t = 0;
```

Người đọc khó hiểu:

- l là line hay list?
- t là total hay tax?

Điều này làm giảm khả năng bảo trì mã nguồn.

---

### 1.2. Vi phạm nguyên tắc SRP (Single Responsibility Principle)

Phương thức:

```java
gen()
```

đang thực hiện đồng thời nhiều nhiệm vụ:

- Đọc file
- Parse dữ liệu
- Kiểm tra điều kiện
- Tính tổng
- Lưu danh sách đơn hàng
- Ghi file báo cáo
- In log

Một phương thức chỉ nên đảm nhận một trách nhiệm duy nhất.

---

### 1.3. Xử lý ngoại lệ chưa an toàn

Khai báo:

```java
throws Exception
```

quá tổng quát.

Ngoài ra:

```java
Double.parseDouble(...)
```

có thể phát sinh:

```java
NumberFormatException
```

và làm sập toàn bộ chương trình.

---

### 1.4. Không kiểm tra dữ liệu đầu vào

Không kiểm tra:

```java
f == null
out == null
```

hoặc chuỗi rỗng.

Không kiểm tra số lượng phần tử sau khi split:

```java
String[] p = l.split(",");
```

nếu dữ liệu lỗi sẽ gây:

```java
ArrayIndexOutOfBoundsException
```

---

### 1.5. Quản lý tài nguyên thủ công

```java
r.close();
w.close();
```

Nếu có Exception xảy ra trước đó thì tài nguyên có thể không được đóng.

Nên sử dụng:

```java
try-with-resources
```

---

### 1.6. Không có Logging

Đang sử dụng:

```java
System.out.println(...)
```

Thực tế doanh nghiệp thường sử dụng:

```java
Slf4j
```

để hỗ trợ:

- Debug
- Trace
- Error Monitoring

---

### 1.7. Hardcode logic trong một phương thức

Điều kiện:

```java
COMPLETED
```

và:

```java
amt > 100
```

được viết trực tiếp trong code.

Khó mở rộng và bảo trì.

---

## 2. Chuỗi Prompt Refinement Chain

### Vòng 1 - Robustness

```text
Hãy đóng vai trò là Senior Java Developer.

Nhiệm vụ của bạn là refactor đoạn code ReportGenerator sau để tăng độ ổn định (Robustness).

Yêu cầu:

1. Kiểm tra tham số đầu vào null hoặc rỗng.
2. Xử lý IOException an toàn.
3. Xử lý NumberFormatException an toàn.
4. Nếu gặp một dòng dữ liệu lỗi thì bỏ qua dòng đó và tiếp tục xử lý các dòng còn lại.
5. Không được làm sập toàn bộ chương trình.
6. Sử dụng try-with-resources để tự động đóng tài nguyên.
7. Giải thích rõ các thay đổi đã thực hiện.

Chỉ tập trung vào Robustness, chưa cần tách lớp hay thêm logging.
```

---

### Vòng 2 - Clean Code & SRP

```text
Tiếp tục cải tiến phiên bản ở Vòng 1.

Yêu cầu:

1. Áp dụng nguyên tắc Single Responsibility Principle (SRP).
2. Tách chức năng đọc file thành phương thức hoặc lớp riêng.
3. Tách chức năng xử lý dữ liệu thành phương thức hoặc lớp riêng.
4. Tách chức năng ghi báo cáo thành phương thức hoặc lớp riêng.
5. Đổi toàn bộ tên biến theo chuẩn CamelCase và có ý nghĩa nghiệp vụ.
6. Giảm độ phức tạp của phương thức.
7. Giải thích các cải tiến Clean Code đã thực hiện.

Chưa cần thêm logging.
```

---

### Vòng 3 - Logging & Context Tuning

```text
Tiếp tục cải tiến phiên bản ở Vòng 2.

Yêu cầu:

1. Tích hợp Lombok.
2. Sử dụng annotation @Slf4j.
3. Thay thế toàn bộ System.out.println bằng log.info(), log.warn(), log.error().
4. Không hardcode giá trị trong code nếu có thể cấu hình.
5. Các tham số đầu vào phải được truyền động qua constructor hoặc method parameter.
6. Giải thích lợi ích của Logging trong môi trường production.
7. Sinh ra mã nguồn Java hoàn chỉnh cuối cùng theo chuẩn doanh nghiệp.

Trả lời gồm:
- Giải thích cải tiến.
- Mã nguồn hoàn chỉnh.
```

---

## 3. Mã nguồn Java hoàn chỉnh sau tối ưu

```java
import lombok.extern.slf4j.Slf4j;

import java.io.BufferedReader;
import java.io.IOException;
import java.io.PrintWriter;
import java.nio.file.Files;
import java.nio.file.Path;
import java.util.ArrayList;
import java.util.List;

@Slf4j
public class ReportGenerator {

    private final double minimumAmount;

    public ReportGenerator(double minimumAmount) {
        this.minimumAmount = minimumAmount;
    }

    public void generateReport(String inputFilePath,
                               String outputFilePath) {

        if (inputFilePath == null || inputFilePath.isBlank()) {
            throw new IllegalArgumentException(
                    "Input file path cannot be empty");
        }

        if (outputFilePath == null || outputFilePath.isBlank()) {
            throw new IllegalArgumentException(
                    "Output file path cannot be empty");
        }

        ReportResult reportResult =
                processOrders(readLines(inputFilePath));

        writeReport(outputFilePath, reportResult);

        log.info("Report generated successfully from {}",
                inputFilePath);
    }

    private List<String> readLines(String filePath) {

        List<String> lines = new ArrayList<>();

        try (BufferedReader reader =
                     Files.newBufferedReader(Path.of(filePath))) {

            String line;

            while ((line = reader.readLine()) != null) {
                lines.add(line);
            }

        } catch (IOException exception) {

            log.error("Failed to read file: {}",
                    filePath,
                    exception);
        }

        return lines;
    }

    private ReportResult processOrders(List<String> orderLines) {

        double totalAmount = 0;
        List<String> completedOrderIds =
                new ArrayList<>();

        for (String line : orderLines) {

            try {

                String[] columns = line.split(",");

                if (columns.length < 3) {
                    log.warn("Invalid record: {}", line);
                    continue;
                }

                String orderId = columns[0];
                double amount =
                        Double.parseDouble(columns[1]);
                String status = columns[2];

                if ("COMPLETED".equals(status)
                        && amount > minimumAmount) {

                    totalAmount += amount;
                    completedOrderIds.add(orderId);
                }

            } catch (NumberFormatException exception) {

                log.warn(
                        "Skipping invalid amount record: {}",
                        line
                );
            }
        }

        return new ReportResult(
                totalAmount,
                completedOrderIds
        );
    }

    private void writeReport(String outputFilePath,
                             ReportResult reportResult) {

        try (PrintWriter writer =
                     new PrintWriter(
                             Files.newBufferedWriter(
                                     Path.of(outputFilePath)))) {

            writer.println(
                    "Total: "
                            + reportResult.totalAmount());

            for (String orderId :
                    reportResult.completedOrderIds()) {

                writer.println(
                        "Order ID: " + orderId);
            }

        } catch (IOException exception) {

            log.error(
                    "Failed to write report to {}",
                    outputFilePath,
                    exception
            );
        }
    }
}
```

```java
import java.util.List;

public record ReportResult(
        double totalAmount,
        List<String> completedOrderIds
) {
}
```

---

## Kết luận

Sau 3 vòng Refinement Chain, mã nguồn đã được cải thiện đáng kể:

- Tăng độ ổn định (Robustness).
- Xử lý ngoại lệ an toàn.
- Áp dụng SRP.
- Đặt tên biến rõ nghĩa.
- Sử dụng try-with-resources.
- Tích hợp Lombok và Slf4j.
- Loại bỏ System.out.println().
- Dễ bảo trì, mở rộng và phù hợp với tiêu chuẩn phát triển phần mềm doanh nghiệp.
