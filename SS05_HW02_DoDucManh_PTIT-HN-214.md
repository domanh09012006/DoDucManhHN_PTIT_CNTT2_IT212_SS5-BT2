# BÀI 2: Tối ưu Prompt (Multiple Options + Trade-offs + What-if Analysis)

## 1. Prompt sau khi tối ưu

```text
Role:
Bạn là một Software Architect chuyên thiết kế hệ thống backend có khả năng mở rộng cao (High Scalability System).

Goal:
Thiết kế giải pháp gửi thông báo (Email + SMS) bất đồng bộ cho hệ thống có 1 triệu người dùng trong sự kiện khuyến mãi.

Context:
Hệ thống hiện tại đang gặp vấn đề timeout nếu gửi đồng bộ khi user trigger API.
Yêu cầu hệ thống:
- Gửi Email
- Gửi SMS
- Có khả năng xử lý tải lớn (1M users)
- Không làm nghẽn API chính

Constraint:
- Không chỉ viết code ngay lập tức.
- Phải đề xuất ít nhất 3 kiến trúc khác nhau.
- Phân tích trade-offs của từng giải pháp.
- Đánh giá khả năng scale khi tăng lên 10M users.
- Phân tích rủi ro (failure, retry, message loss).
- Sau đó mới chọn 1 giải pháp tối ưu nhất.
- Có thể đề xuất công nghệ như:
  Spring @Async, Message Queue (Kafka/RabbitMQ), Batch Processing.

Format:

1. Danh sách ít nhất 3 giải pháp kiến trúc.
2. Bảng so sánh Trade-offs.
3. What-if analysis (khi tải tăng đột biến).
4. Đề xuất giải pháp tối ưu.
5. Mã nguồn minh họa (Java/Spring Boot) cho giải pháp được chọn.
```

---

## 2. Output mô phỏng AI (kiến trúc + code)

## (1) Các giải pháp kiến trúc

### Giải pháp 1: Spring @Async (Thread Pool)

- Gửi email/sms bằng thread pool trong ứng dụng

### Giải pháp 2: Message Queue (Kafka / RabbitMQ)

- Đẩy message vào queue, worker xử lý bất đồng bộ

### Giải pháp 3: Batch Processing (Scheduled Jobs)

- Gom nhóm user và xử lý theo batch mỗi X phút

---

## (2) Bảng so sánh Trade-offs

```text
| Giải pháp        | Ưu điểm                          | Nhược điểm                          | Khả năng scale |
|------------------|----------------------------------|--------------------------------------|----------------|
| @Async           | Dễ triển khai                   | Dễ quá tải thread pool              | Thấp           |
| Message Queue    | Chịu tải lớn, retry tốt         | Phức tạp hệ thống                   | Cao            |
| Batch Processing | Giảm tải hệ thống chính         | Delay gửi thông báo                 | Trung bình     |
```

---

## (3) What-if Analysis

### Trường hợp 1: 1 triệu user cùng lúc

- @Async → thread pool bị full → timeout API
- Batch → delay lớn, không real-time
- MQ → xử lý ổn định, queue tăng nhưng không crash

### Trường hợp 2: 10 triệu user

- @Async → sập hệ thống
- Batch → backlog lớn
- MQ → scale horizontal consumer → ổn định nhất

### Trường hợp 3: Consumer bị crash

- MQ → cần retry + dead letter queue
- @Async → mất request nếu không handle
- Batch → có thể re-run job

---

## (4) Giải pháp tối ưu được chọn

👉 Message Queue (Kafka / RabbitMQ)

---

## (5) Code minh họa (Spring Boot + Kafka)

```java
@Service
public class NotificationProducer {

    private final KafkaTemplate<String, String> kafkaTemplate;

    public NotificationProducer(KafkaTemplate<String, String> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void sendNotification(String userId, String message) {
        String payload = userId + ":" + message;
        kafkaTemplate.send("notification-topic", payload);
    }
}
```

```java
@Service
public class NotificationConsumer {

    @KafkaListener(topics = "notification-topic", groupId = "notification-group")
    public void consume(String message) {

        String[] data = message.split(":");

        String userId = data[0];
        String content = data[1];

        System.out.println("Send notification to user: " + userId);
    }
}
```

---

## Kết luận

Prompt tối ưu giúp AI:

- Không nhảy vào code ngay
- So sánh nhiều kiến trúc (Multiple Options)
- Phân tích ưu/nhược điểm (Trade-offs)
- Kiểm tra khả năng chịu tải (What-if)
- Cuối cùng mới chọn giải pháp phù hợp nhất (Message Queue)

=> Đây là cách thiết kế prompt đúng chuẩn kiến trúc hệ thống thực tế.