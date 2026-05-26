Dưới đây là bài làm đầy đủ cho bài **“Phân tích tác động của các loại độ phủ mã nguồn”**.

---

# Phần 1: Phân tích logic

## 1. Vì sao dự án có Line Coverage cao nhưng vẫn tiềm ẩn nhiều bug logic?

**Line Coverage** cho biết có bao nhiêu dòng code đã được chạy khi thực thi test.

Ví dụ dự án báo cáo:

```text
Line Coverage = 90%
```

Điều này có nghĩa là 90% số dòng code đã từng được chạy qua trong quá trình test.

Tuy nhiên, chỉ số này **không đảm bảo rằng logic đã được kiểm thử đầy đủ**.

Một dòng code có thể được chạy, nhưng không có nghĩa là tất cả các trường hợp logic bên trong nó đã được kiểm tra.

Ví dụ:

```java
if (orderAmount > 1000000) {
    discount = 0.1;
}
```

Nếu test chỉ chạy với `orderAmount = 2_000_000`, dòng `if` đã được chạy. Nhưng test chưa kiểm tra trường hợp:

```java
orderAmount <= 1000000
```

Tức là hệ thống chưa biết hành vi khi **không được giảm giá** có đúng hay không.

Vì vậy, một dự án có thể đạt Line Coverage cao nhưng vẫn bị bug do:

```text
1. Chỉ test kịch bản thành công, thiếu kịch bản thất bại.
2. Chỉ chạy qua dòng code, nhưng không kiểm tra đủ nhánh true/false.
3. Không kiểm tra các giá trị biên.
4. Không kiểm tra các trường hợp exception.
5. Không kiểm tra đầy đủ vòng lặp, switch-case, try-catch.
6. Test chỉ xác nhận chương trình không lỗi, nhưng không assert kết quả nghiệp vụ.
```

---

# 2. Phân biệt Line Coverage và Branch Coverage

## Line Coverage là gì?

**Line Coverage** đo tỷ lệ số dòng code được thực thi trong quá trình chạy test.

Công thức đơn giản:

```text
Line Coverage = Số dòng đã chạy / Tổng số dòng có thể chạy
```

Ví dụ:

```java
public int calculateDiscount(int totalAmount) {
    int discount = 0;

    if (totalAmount >= 1000000) {
        discount = 100000;
    }

    return discount;
}
```

Nếu test gọi:

```java
calculateDiscount(1500000);
```

Thì các dòng trong hàm đều được chạy. Line Coverage có thể rất cao.

Nhưng nếu chưa test:

```java
calculateDiscount(500000);
```

Thì nhánh không được giảm giá chưa được kiểm tra.

---

## Branch Coverage là gì?

**Branch Coverage** đo tỷ lệ các nhánh logic đã được kiểm thử.

Các nhánh thường xuất hiện ở:

```text
if / else
switch / case
for
while
try / catch
toán tử ba ngôi ? :
điều kiện logic &&, ||
```

Ví dụ:

```java
if (totalAmount >= 1000000) {
    discount = 100000;
} else {
    discount = 0;
}
```

Câu lệnh trên có 2 nhánh:

```text
Nhánh 1: totalAmount >= 1000000 là true
Nhánh 2: totalAmount >= 1000000 là false
```

Muốn đạt Branch Coverage tốt, cần test cả hai trường hợp.

---

# 3. So sánh Line Coverage và Branch Coverage

| Tiêu chí            | Line Coverage                       | Branch Coverage                       |
| ------------------- | ----------------------------------- | ------------------------------------- |
| Mục đích            | Kiểm tra dòng code nào đã được chạy | Kiểm tra nhánh logic nào đã được chạy |
| Tập trung vào       | Số dòng code                        | Luồng xử lý                           |
| Phát hiện bug logic | Yếu hơn                             | Tốt hơn                               |
| Kiểm tra if/else    | Có thể chỉ chạy một nhánh           | Bắt buộc quan tâm cả true và false    |
| Kiểm tra case lỗi   | Có thể bị bỏ sót                    | Dễ phát hiện nhánh chưa test          |
| Độ tin cậy          | Không đủ nếu dùng một mình          | Tốt hơn để đánh giá chất lượng test   |

---

# 4. Vì sao Branch Coverage quan trọng hơn trong việc phát hiện lỗi logic?

Trong dự án thực tế, bug thường không nằm ở việc một dòng code có được chạy hay không. Bug thường nằm ở việc **một nhánh logic nào đó xử lý sai**.

Ví dụ trong hệ thống quản lý đơn hàng:

```text
1. Đơn hàng hợp lệ
2. Đơn hàng thiếu sản phẩm
3. Đơn hàng hết hàng
4. Đơn hàng có mã giảm giá hết hạn
5. Đơn hàng bị hủy
6. Đơn hàng thanh toán thất bại
```

Nếu chỉ test trường hợp đơn hàng hợp lệ, nhiều dòng code vẫn có thể được chạy. Nhưng các nhánh lỗi như hết hàng, mã giảm giá sai, thanh toán thất bại lại chưa được kiểm tra.

Khi đó Line Coverage có thể cao, nhưng hệ thống vẫn lỗi ở staging.

Branch Coverage quan trọng hơn vì nó giúp QA biết:

```text
1. Nhánh true đã được test chưa?
2. Nhánh false đã được test chưa?
3. Các case trong switch đã được test chưa?
4. Vòng lặp đã test trường hợp 0 phần tử, 1 phần tử, nhiều phần tử chưa?
5. Khối catch đã được test chưa?
6. Các điều kiện biên đã được test chưa?
```

Vì vậy, với mục tiêu giảm lỗi nghiêm trọng trên staging, nhóm QA không nên chỉ nhìn vào Line Coverage mà cần kết hợp thêm Branch Coverage.

---

# 5. Ví dụ 1: Line Coverage cao nhưng thiếu nhánh giảm giá

## Mã nguồn minh họa

```java
public class DiscountService {

    public int calculateDiscount(int orderAmount, boolean isVipCustomer) {
        int discount = 0;

        if (orderAmount >= 1_000_000 || isVipCustomer) {
            discount = 100_000;
        }

        return discount;
    }
}
```

## Bộ test hiện tại

```java
@Test
void calculateDiscount_WhenOrderAmountGreaterThanOneMillion_ShouldReturnDiscount() {
    DiscountService service = new DiscountService();

    int result = service.calculateDiscount(1_500_000, false);

    assertEquals(100_000, result);
}
```

## Phân tích Line Coverage

Test trên chạy qua gần như toàn bộ các dòng:

```java
int discount = 0;
if (orderAmount >= 1_000_000 || isVipCustomer) {
    discount = 100_000;
}
return discount;
```

Line Coverage có thể rất cao.

Tuy nhiên, test mới chỉ kiểm tra trường hợp:

```text
orderAmount >= 1_000_000 là true
isVipCustomer là false
```

Chưa kiểm tra các trường hợp:

```text
orderAmount < 1_000_000 và isVipCustomer = true
orderAmount < 1_000_000 và isVipCustomer = false
orderAmount đúng bằng 1_000_000
```

---

## Bug có thể bị bỏ sót

Giả sử nghiệp vụ đúng là:

```text
Khách VIP luôn được giảm giá, dù đơn hàng dưới 1.000.000.
```

Nếu lập trình viên viết sai thành:

```java
if (orderAmount >= 1_000_000 && isVipCustomer) {
    discount = 100_000;
}
```

Test hiện tại có thể không phát hiện hết lỗi nếu chưa test khách VIP với đơn hàng nhỏ.

Ví dụ:

```java
calculateDiscount(500_000, true)
```

Kết quả đúng phải là:

```text
100.000
```

Nhưng code sai có thể trả về:

```text
0
```

---

## Branch Coverage phát hiện vấn đề như thế nào?

Branch Coverage sẽ báo rằng các nhánh logic chưa được kiểm thử đầy đủ:

```text
1. Điều kiện orderAmount >= 1_000_000 chưa được test đủ true/false.
2. Điều kiện isVipCustomer chưa được test đủ true/false.
3. Trường hợp không được giảm giá chưa được kiểm tra.
```

Cần bổ sung test:

```java
@Test
void calculateDiscount_WhenVipCustomerAndSmallOrder_ShouldReturnDiscount() {
    DiscountService service = new DiscountService();

    int result = service.calculateDiscount(500_000, true);

    assertEquals(100_000, result);
}

@Test
void calculateDiscount_WhenNormalCustomerAndSmallOrder_ShouldReturnZero() {
    DiscountService service = new DiscountService();

    int result = service.calculateDiscount(500_000, false);

    assertEquals(0, result);
}
```

---

# 6. Ví dụ 2: Line Coverage cao nhưng thiếu nhánh xử lý trạng thái đơn hàng

## Mã nguồn minh họa

```java
public class OrderService {

    public String getOrderMessage(String status) {
        String message = "";

        if ("PAID".equals(status)) {
            message = "Order has been paid";
        } else if ("CANCELLED".equals(status)) {
            message = "Order has been cancelled";
        } else if ("PENDING".equals(status)) {
            message = "Order is pending payment";
        } else {
            message = "Unknown order status";
        }

        return message;
    }
}
```

## Bộ test hiện tại

```java
@Test
void getOrderMessage_WhenStatusIsPaid_ShouldReturnPaidMessage() {
    OrderService service = new OrderService();

    String result = service.getOrderMessage("PAID");

    assertEquals("Order has been paid", result);
}
```

## Phân tích Line Coverage

Test trên chỉ kiểm tra trạng thái:

```text
PAID
```

Dòng code trong hàm được gọi, nhưng các nhánh còn lại chưa được kiểm tra:

```text
CANCELLED
PENDING
UNKNOWN
```

Nếu công cụ coverage chỉ tập trung vào dòng được chạy, nhóm phát triển có thể tưởng rằng hàm này đã được kiểm thử.

Nhưng thực tế, phần lớn logic rẽ nhánh chưa được xác minh.

---

## Bug có thể bị bỏ sót

Giả sử lập trình viên viết sai:

```java
} else if ("CANCELED".equals(status)) {
    message = "Order has been cancelled";
}
```

Ở đây code dùng `"CANCELED"` thay vì `"CANCELLED"`.

Nếu test chỉ có `PAID`, lỗi này sẽ không bị phát hiện.

Khi hệ thống thực tế truyền vào:

```java
getOrderMessage("CANCELLED")
```

Kết quả trả về sai:

```text
Unknown order status
```

Thay vì:

```text
Order has been cancelled
```

---

## Branch Coverage phát hiện vấn đề như thế nào?

Branch Coverage sẽ cho thấy các nhánh sau chưa được test:

```text
1. Nhánh CANCELLED
2. Nhánh PENDING
3. Nhánh else - Unknown status
```

Cần bổ sung test:

```java
@Test
void getOrderMessage_WhenStatusIsCancelled_ShouldReturnCancelledMessage() {
    OrderService service = new OrderService();

    String result = service.getOrderMessage("CANCELLED");

    assertEquals("Order has been cancelled", result);
}

@Test
void getOrderMessage_WhenStatusIsPending_ShouldReturnPendingMessage() {
    OrderService service = new OrderService();

    String result = service.getOrderMessage("PENDING");

    assertEquals("Order is pending payment", result);
}

@Test
void getOrderMessage_WhenStatusIsUnknown_ShouldReturnUnknownMessage() {
    OrderService service = new OrderService();

    String result = service.getOrderMessage("REFUNDED");

    assertEquals("Unknown order status", result);
}
```

---

# 7. Ví dụ 3: Try-catch cũng có thể làm Line Coverage cao nhưng Branch Coverage thấp

## Mã nguồn minh họa

```java
public class PaymentService {

    public String processPayment(int amount) {
        try {
            if (amount <= 0) {
                throw new IllegalArgumentException("Invalid amount");
            }

            return "Payment success";
        } catch (IllegalArgumentException e) {
            return "Payment failed";
        }
    }
}
```

## Test hiện tại

```java
@Test
void processPayment_WhenAmountValid_ShouldReturnSuccess() {
    PaymentService service = new PaymentService();

    String result = service.processPayment(100000);

    assertEquals("Payment success", result);
}
```

## Vấn đề

Test này chỉ kiểm tra nhánh thành công:

```text
amount > 0
```

Chưa kiểm tra nhánh lỗi:

```text
amount <= 0
```

Nếu khối `catch` xử lý sai, Line Coverage có thể vẫn tương đối cao, nhưng lỗi chưa bị phát hiện.

Cần bổ sung:

```java
@Test
void processPayment_WhenAmountInvalid_ShouldReturnFailed() {
    PaymentService service = new PaymentService();

    String result = service.processPayment(0);

    assertEquals("Payment failed", result);
}
```

---

# 8. Bài học rút ra

Line Coverage cao là tốt, nhưng **không đủ** để kết luận bộ test chất lượng cao.

Một bộ test tốt cần kết hợp nhiều loại coverage:

```text
1. Line Coverage: đảm bảo nhiều dòng code đã được chạy.
2. Branch Coverage: đảm bảo các nhánh logic đã được kiểm tra.
3. Condition Coverage: đảm bảo từng điều kiện con trong biểu thức logic đã được kiểm tra.
4. Path Coverage: đảm bảo nhiều đường đi xử lý khác nhau đã được kiểm tra.
```

Trong đó, với các hệ thống nghiệp vụ như quản lý đơn hàng, giỏ hàng, kho hàng, thanh toán, Branch Coverage đặc biệt quan trọng vì lỗi thường nằm ở:

```text
1. Điều kiện if/else bị sai.
2. Thiếu xử lý trường hợp biên.
3. Sai nhánh xử lý trạng thái.
4. Thiếu kiểm tra exception.
5. Thiếu test cho dữ liệu không hợp lệ.
```

---

# 9. Kết luận

Một dự án có thể đạt **90% Line Coverage** nhưng vẫn có nhiều bug logic vì Line Coverage chỉ cho biết dòng code đã được chạy, không cho biết tất cả các tình huống nghiệp vụ đã được kiểm thử.

Sự khác biệt chính là:

```text
Line Coverage kiểm tra dòng code.
Branch Coverage kiểm tra nhánh logic.
```

Branch Coverage quan trọng hơn trong việc phát hiện lỗi logic vì nó buộc nhóm phát triển phải kiểm thử đầy đủ các hướng xử lý như:

```text
true / false
if / else
switch / case
try / catch
vòng lặp chạy hoặc không chạy
dữ liệu hợp lệ và không hợp lệ
```

Do đó, để đạt mục tiêu chất lượng **ít hơn 2 lỗi nghiêm trọng mỗi tháng trên staging**, nhóm QA nên:

```text
1. Không chỉ dựa vào Line Coverage.
2. Theo dõi thêm Branch Coverage.
3. Viết test cho cả happy path và unhappy path.
4. Ưu tiên test các nghiệp vụ quan trọng.
5. Kiểm thử kỹ các giá trị biên và các nhánh exception.
```
