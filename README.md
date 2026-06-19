# BÀI 4: Phân tích và lựa chọn Prompt lặp tối ưu hóa thuật toán

## 1. Đáp án lựa chọn

**Chọn phương án B.**

## 2. Lý do lựa chọn phương án B

Phương án B là phản hồi tốt nhất trong kỹ thuật Iterative Prompting vì nó dựa trực tiếp trên kết quả chưa tốt ở lượt chat trước và bổ sung các yêu cầu kỹ thuật có thể kiểm chứng.

Prompt đã chỉ rõ:

- Vấn đề hiện tại là hàm Fibonacci đệ quy có độ phức tạp thời gian theo cấp số mũ, thường được biểu diễn là O(2^N).
- Ca gây vấn đề cụ thể là `n = 50`.
- Kỹ thuật cần sử dụng là Quy hoạch động, theo hướng Tabulation hoặc Memoization.
- Mục tiêu độ phức tạp thời gian là O(N).
- Mục tiêu độ phức tạp không gian là O(1) hoặc O(N), tùy cách triển khai.
- Kiểu trả về `long` phải được giữ nguyên.

Những thông số này giúp AI hiểu chính xác khía cạnh nào của câu trả lời trước cần được cải thiện. Kết quả cũng dễ đánh giá: mã mới phải tránh cây lời gọi đệ quy lặp lại, giữ nguyên kiểu `long` và đạt giới hạn độ phức tạp đã nêu.

Nếu ưu tiên cả thời gian O(N) và không gian O(1), lựa chọn phù hợp nhất là Tabulation rút gọn chỉ lưu hai giá trị Fibonacci gần nhất:

```java
public class Fibonacci {

    public static long fib(int n) {
        if (n < 0) {
            throw new IllegalArgumentException("n phải là số không âm");
        }

        if (n <= 1) {
            return n;
        }

        long previous = 0;
        long current = 1;

        for (int i = 2; i <= n; i++) {
            long next = previous + current;
            previous = current;
            current = next;
        }

        return current;
    }
}
```

Đoạn mã trên có thời gian O(N), không gian phụ O(1) và vẫn trả về kiểu `long`.

## 3. Nhược điểm của phương án A

Phương án A: "Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

Các hạn chế:

- Chỉ mô tả cảm nhận "chạy chậm" mà không chỉ ra nguyên nhân là đệ quy lặp.
- Không nêu độ phức tạp hiện tại và mục tiêu cần đạt.
- Không chỉ định sử dụng Quy hoạch động.
- Không ràng buộc độ phức tạp không gian.
- Không yêu cầu giữ nguyên kiểu trả về `long`.

Với prompt này, AI có thể chỉ thêm bộ nhớ đệm, đổi sang một thuật toán khác nhưng không giải thích độ phức tạp, hoặc thay đổi chữ ký phương thức. Kết quả có thể nhanh hơn nhưng không chắc đáp ứng đúng tiêu chí của bài.

## 4. Nhược điểm của phương án C

Phương án C yêu cầu dùng Java Stream API và chạy song song. Cách này không giải quyết nguyên nhân gốc rễ là cùng một bài toán con Fibonacci bị tính lặp lại rất nhiều lần.

Các hạn chế:

- Stream API không tự biến thuật toán đệ quy O(2^N) thành O(N).
- Các lời gọi `fib(n - 1)` và `fib(n - 2)` có quan hệ phụ thuộc, không phù hợp để xử lý song song một cách đơn giản.
- Chi phí tạo tác vụ, lập lịch luồng và đồng bộ có thể làm chương trình chậm hơn.
- Không yêu cầu Quy hoạch động hoặc giới hạn độ phức tạp.
- Việc chạy song song chỉ cố tăng tài nguyên tính toán, không loại bỏ số lượng phép tính dư thừa.

## 5. Kết luận

Phương án B phù hợp nhất với Iterative Prompting vì phản hồi trực tiếp vào điểm yếu của mã đã sinh, đưa ra thuật toán mục tiêu, độ phức tạp mong muốn và ràng buộc kiểu dữ liệu. Phương án này giúp AI tối ưu đúng bản chất thay vì chỉ thay đổi cách viết hoặc tăng mức sử dụng tài nguyên.
