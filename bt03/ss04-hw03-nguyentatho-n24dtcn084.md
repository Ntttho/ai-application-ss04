 BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

 1. Phân tích lý do Prompt thô ("Mã này bị lỗi gì?") dễ bỏ sót lỗi logic biên
Các prompt chung chung, thiếu ngữ cảnh kiểm thử rất dễ khiến AI bỏ sót các lỗi logic nghiệp vụ ngầm (semantic bugs) vì các nguyên nhân sau:
* **Mã nguồn đúng cú pháp 100%:** Đoạn code trên hoàn toàn hợp lệ về mặt cú pháp (Syntax), không vi phạm quy tắc kiểu dữ liệu, không gây lỗi biên dịch (Compile error) và không làm sập chương trình (Runtime exception). Khi nhận được câu hỏi quá rộng, AI có xu hướng quét các lỗi bề nổi như lỗi cú pháp, chuẩn đặt tên (Naming convention), hoặc rủi ro tràn mảng trước tiên.
* **Thiếu tiêu chí kiểm thử định hướng:** AI hoạt động theo cơ chế dự đoán token dựa trên phân tích cấu trúc. Nếu người dùng không cung cấp kết quả kỳ vọng (Expected Output) và kết quả thực tế bị sai (Actual Output), AI sẽ mặc định hiểu rằng vòng lặp lồng nhau lướt qua mảng là một thuật toán so sánh cặp (Brute Force) đang chạy bình thường, từ đó xác nhận nhầm rằng "code không có lỗi".

---

 2. Nội dung Prompt tối ưu mới thiết kế
*Prompt: Hãy đóng vai trò là một Chuyên gia kiểm toán mã nguồn (Code Auditor). Tôi có một hàm Java dùng để tìm phần tử trùng lặp đầu tiên trong một mảng số nguyên dưới đây. Hàm này đang gặp một lỗi logic nghiêm trọng: Khi tôi truyền vào một ca kiểm thử (Test Case) là mảng `{1, 2, 3, 4}` (một mảng hoàn toàn không có phần tử trùng lặp), kết quả mong muốn phải là `null`, nhưng thực tế hàm luôn luôn trả về `1` (phần tử đầu tiên). 

 Nhiệm vụ của bạn là: (1) Chỉ ra dòng lệnh cụ thể gây ra lỗi logic lặp này và giải thích tại sao nó lại hoạt động sai hướng. (2) Hãy sửa lại mã nguồn này nhưng tuyệt đối không dùng 2 vòng lặp `for` lồng nhau nữa ($O(N^2)$), thay vào đó hãy sử dụng cấu trúc dữ liệu `HashSet` để tối ưu hóa hiệu năng tốc độ xử lý xuống độ phức tạp thời gian là $O(N)$. Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh.
 
 **Mã nguồn lỗi gửi kèm:**
 ```java
 public class DuplicateFinder {
     public static Integer findDuplicate(int[] arr) {
         for (int i = 0; i < arr.length; i++) {
             for (int j = i; j < arr.length; j++) {
                 if (arr[i] == arr[j]) {
                     return arr[i];
                 }
             }
         }
         return null;
     }
 }
 ```

---

 3. Mã nguồn Java đã sửa hoàn chỉnh sử dụng HashSet do AI sinh ra (Minh chứng AI Verification)

```text
[User]: (Gửi nội dung Prompt tối ưu đã thiết kế ở trên)

[AI]: Chào bạn, với vai trò là một Code Auditor, tôi đã phát hiện chính xác lỗ hổng logic trong thuật toán duyệt mảng của bạn. Dưới đây là bài phân tích chi tiết và giải pháp tối ưu bằng cấu trúc dữ liệu `HashSet`.

1. VẠN SỰ KHỞI ĐẦU LỖI: PHÂN TÍCH VÒNG LẶP SAI LOGIC
Lỗi logic nằm ngay tại câu lệnh khởi tạo vòng lặp bên trong ở dòng số 5: `for (int j = i; j < arr.length; j++)`

- Cơ chế sai: Khi vòng lặp ngoài chạy lần đầu tiên (`i = 0`), vòng lặp trong thiết lập `j = i` (tức là `j = 0`). Ngay lập tức, câu lệnh điều kiện `if (arr[i] == arr[j])` biến thành `if (arr[0] == arr[0])`. 
- Hậu quả: Biểu thức so sánh một phần tử với chính nó luôn luôn trả về kết quả `true`. Do đó, hàm ngay lập tức kích hoạt câu lệnh `return arr[0];` (trả về giá trị 1 đối với mảng {1, 2, 3, 4}) ngay ở bước chạy đầu tiên mà không hề kiểm tra các phần tử phía sau. Đây là lý do tại sao mảng không trùng lặp vẫn bị trả về kết quả sai lệch.

2. MÃ NGUỒN JAVA TỐI ƯU HOÀN CHỈNH VỚI HASHSET
Để giải quyết triệt để lỗi logic này và nâng cấp hiệu năng từ O(N^2) xuống O(N), chúng ta sẽ sử dụng cấu trúc dữ liệu `HashSet`. Đặc tính của `HashSet` là không chứa các phần tử trùng lặp và có thời gian tra cứu/thêm mới cực nhanh đạt O(1).

import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    /**
     * Hàm tìm phần tử trùng lặp đầu tiên trong mảng
     * Độ phức tạp thời gian: O(N)
     * Độ phức tạp không gian: O(N)
     */
    public static Integer findDuplicate(int[] arr) {
        // Kiểm tra điều kiện biên mảng rỗng hoặc null
        if (arr == null || arr.length == 0) {
            return null;
        }

        // Tạo một HashSet để lưu trữ các phần tử đã duyệt qua
        Set<Integer> seenNumbers = new HashSet<>();

        for (int num : arr) {
            // Phương thức .add() của Set sẽ trả về false nếu phần tử đã tồn tại trong Set
            if (!seenNumbers.add(num)) {
                // Nếu không thể thêm vào, chứng tỏ 'num' chính là phần tử trùng lặp đầu tiên xuất hiện
                return num;
            }
        }

        // Trả về null nếu đi hết vòng lặp mà không tìm thấy phần tử nào trùng
        return null;
    }
}

So sánh hiệu năng kỹ thuật:
- Thuật toán cũ (Nested For): Với mỗi phần tử, hệ thống phải quét lại các phần tử còn lại, mất tối đa N * N lần duyệt => Độ phức tạp thời gian là O(N^2). Nếu mảng có 100.000 phần tử, hệ thống phải thực hiện tới 10 tỷ phép tính.
- Thuật toán mới (HashSet): Chương trình chỉ duyệt qua mảng đúng 1 lần duy nhất (Single Pass). Tại mỗi phần tử, việc kiểm tra và ghi nhớ vào HashSet chỉ tốn O(1) thời gian => Tổng độ phức tạp thời gian giảm xuống còn O(N). Với 100.000 phần tử, hệ thống chỉ mất 100.000 phép tính, giúp cải thiện tốc độ xử lý hàng nghìn lần trên các bộ dữ liệu lớn.