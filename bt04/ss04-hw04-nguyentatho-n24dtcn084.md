 BÀI TẬP VỀ NHÀ: KỸ THUẬT PROMPT LẶP TỐI ƯU HÓA THUẬT TOÁN

 BÀI 4: Phân tích & Lựa chọn (Kỹ thuật Prompt lặp tối ưu hóa thuật toán)

 1. Đáp án lựa chọn
**Phương án B**

 2. Giải thích lý do lựa chọn
Phương án B là một minh chứng tiêu chuẩn cho kỹ thuật **Prompt lặp (Iterative Prompting)** hiệu quả trong lập trình nhờ đảm bảo đầy đủ các yếu tố cốt lõi:

* **Định vị lỗi chính xác (Context):** Cung cấp phản hồi rõ ràng cho AI biết vấn đề nằm ở đâu (hàm `fib` đệ quy) và hậu quả thực tế (treo hệ thống khi n = 50 do độ phức tạp thời gian tăng theo hàm mũ O(2^N)).
* **Định hướng giải pháp rõ ràng (Direction):** Chỉ định đích danh kỹ thuật cần áp dụng là **Quy hoạch động (Dynamic Programming)** kèm theo hai hướng tiếp cận cụ thể là **Tabulation** (Từ dưới lên - Bottom-up) hoặc **Memoization** (Từ trên xuống - Top-down).
* **Ràng buộc kỹ thuật chặt chẽ (Constraints):** Đặt ra mục tiêu hiệu năng cụ thể để AI thiết kế thuật toán, bao gồm độ phức tạp thời gian đạt O(N) và độ phức tạp không gian tối ưu O(1) hoặc O(N). 
* **Đảm bảo tính nhất quán (Consistency):** Yêu cầu giữ nguyên kiểu trả về là `long`, giúp đoạn mã mới dễ dàng tích hợp lại vào dự án hiện tại mà không làm ảnh hưởng đến các hàm phụ thuộc khác.

---

 3. Phân tích nhược điểm của các phương án còn lại

 Phương án A: *"Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."*
* **Nhược điểm:** Quá mơ hồ và thiếu thông tin (Too Vague). 
* **Hệ quả:** AI sẽ không hiểu chữ "chậm" ở đây là do cấu trúc đệ quy hay do cấu hình hệ thống. Do không có ràng buộc về mặt thuật toán, AI có thể sẽ sinh ra một đoạn mã khác nhưng vẫn không tối ưu (ví dụ: dùng đệ quy có cải tiến nhẹ nhưng vẫn giữ độ phức tạp lớn), hoặc chuyển sang một hướng đi không phù hợp với cấu trúc bài toán. Bạn sẽ phải tốn thêm nhiều lượt chat để định hình lại kết quả.

 Phương án C: *"Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."*
* **Nhược điểm:** Sai lầm về mặt tư duy tối ưu hóa thuật toán (Misguided Optimization).
* **Hệ quả:** Bản chất của việc nghẽn cổ chai (bottleneck) ở đây là do thuật toán đệ quy cũ lặp lại hàng tỷ phép tính trùng lặp O(2^N). Việc ép AI sử dụng `parallelStream()` chỉ là chia nhỏ các tác vụ lỗi xử lý ra nhiều luồng (thread) khác nhau chứ không làm thay đổi bản chất của số lượng phép tính. Thậm chí, việc gọi đệ quy lồng nhau trên các luồng song song của Stream API sẽ làm tiêu tốn tài nguyên CPU nghiêm trọng hơn và dễ dẫn đến lỗi tràn bộ đệm ẩn (`StackOverflowError`) nhanh hơn rất nhiều.

Prompt cho AI:
Đóng vai trò là một giảng viên môn Kỹ thuật Prompt và Thuật toán.

Hãy giải bài tập sau bằng tiếng Việt, trình bày theo định dạng Markdown để tôi có thể copy trực tiếp vào file .md.

# Đề bài

## Bối cảnh
AI đã sinh đoạn mã Java tính số Fibonacci bằng đệ quy:

```java
public class Fibonacci {
    public static long fib(int n) {
        if (n <= 1) return n;
        return fib(n - 1) + fib(n - 2);
    }
}
```

Thuật toán trên có độ phức tạp rất lớn và bị treo khi tính Fibonacci thứ 50.

Tôi muốn phản hồi lại AI bằng kỹ thuật **Iterative Prompting (Prompt lặp)** để yêu cầu AI tối ưu thuật toán sang **Dynamic Programming (Tabulation hoặc Memoization)**.

Có 3 phương án:

### Phương án A
"Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

### Phương án B
"Hàm fib đệ quy trên có độ phức tạp O(2^N), gây treo hệ thống khi n = 50. Hãy tối ưu lại hàm này sử dụng kỹ thuật Quy hoạch động (Dynamic Programming - Tabulation hoặc Memoization) để đưa độ phức tạp thời gian về O(N) và độ phức tạp không gian O(1) hoặc O(N). Giữ nguyên kiểu trả về long."

### Phương án C
"Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

# Yêu cầu

Hãy thực hiện đầy đủ các nội dung sau:

1. Chọn đáp án đúng (A, B hoặc C).

2. Giải thích chi tiết vì sao đáp án đó là tối ưu nhất.
   - Phân tích theo kỹ thuật Iterative Prompting.
   - Chỉ rõ prompt đã phản hồi dựa trên kết quả AI trước đó như thế nào.
   - Phân tích các thông số thuật toán được chỉ định (Big-O, Dynamic Programming, kiểu dữ liệu, ràng buộc kỹ thuật).

3. Phân tích nhược điểm của hai phương án còn lại.
   - Chỉ rõ điểm thiếu hoặc sai.
   - Phân tích nguy cơ AI hiểu sai yêu cầu.
   - Giải thích vì sao có thể sinh ra lời giải không tối ưu.

4. Viết kết luận ngắn khẳng định vì sao đáp án được chọn là tốt nhất.

5. Sau phần phân tích, hãy tạo **một Prompt hoàn chỉnh, tối ưu** mà tôi có thể gửi cho AI để yêu cầu tối ưu đoạn code Fibonacci trên.
Prompt phải:
- đóng vai Senior Java Developer,
- nêu rõ ngữ cảnh,
- yêu cầu sử dụng Dynamic Programming (Tabulation hoặc Memoization),
- yêu cầu độ phức tạp thời gian O(N),
- giữ nguyên kiểu trả về long,
- sử dụng Java 11,
- giải thích ngắn thuật toán sau khi sinh code.

6. Trình bày toàn bộ kết quả bằng Markdown, có tiêu đề rõ ràng, sử dụng bảng khi cần và không sử dụng hình ảnh.