 BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

 1. Nội dung Prompt sau khi tối ưu
Prompt: Hãy đóng vai trò là một Chuyên gia gỡ lỗi Java (Java Debugger Expert) giàu kinh nghiệm. Tôi đang chạy thử nghiệm một lớp Java quản lý người dùng và gặp lỗi sập chương trình kèm theo dấu vết lỗi (Stack Trace) dưới đây. Nhiệm vụ của bạn là: (1) Phân tích dấu vết lỗi để chỉ ra nguyên nhân gốc rễ (Root Cause) của lỗi `NullPointerException` này dựa trên dòng thông báo trên console. (2) Tiến hành sửa lại mã nguồn lớp `UserManager` bằng cách khởi tạo danh sách với `ArrayList`. Ràng buộc: Mã nguồn sửa đổi phải tuân thủ nghiêm ngặt tính bao đóng (Encapsulation) của lập trình hướng đối tượng OOP (giữ thuộc tính `users` ở phạm vi `private`, không mở rộng bừa bãi và bảo vệ dữ liệu bên trong lớp). Trình bày kết quả dưới dạng khối mã nguồn Java hoàn chỉnh kèm giải thích bằng tiếng Việt.

**Mã nguồn lỗi:**
 ```java
 import java.util.List;
 public class UserManager {
     private List<String> users; 
    
     public void addUser(String user) {
         users.add(user); 
     }
 }
 ```
 **Stack Trace từ Console:**
 ```text
 Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
 	at UserManager.addUser(UserManager.java:7)
 	at Main.main(Main.java:6)
 ```

---

 2. Đoạn mã nguồn Java hoàn chỉnh và an toàn do AI sinh ra (Minh chứng AI Verification)

```text
[User]: (Gửi nội dung Prompt tối ưu đã thiết kế ở trên)

[AI]: Chào bạn, tôi đã tiếp nhận mã nguồn và nội dung Stack Trace từ hệ thống của bạn. Dưới đây là phân tích chi tiết về nguyên nhân gốc rễ và giải pháp khắc phục an toàn theo đúng chuẩn lập trình hướng đối tượng (OOP).

1. PHÂN TÍCH NGUYÊN NHÂN GỐC RỄ (ROOT CAUSE)
Dựa vào dòng thông báo lỗi: 
"Cannot invoke "java.util.List.add(Object)" because "this.users" is null at UserManager.addUser(UserManager.java:7)"

- Nguyên nhân: Lỗi xảy ra tại dòng số 7 trong tệp `UserManager.java`. Tại đây, bạn đang cố gắng gọi phương thức `.add(user)` trên đối tượng `users`. Tuy nhiên, thuộc tính `users` mới chỉ được khai báo kiểu dữ liệu (`private List<String> users;`) mà chưa hề được cấp phát vùng nhớ (chưa khởi tạo bằng từ khóa `new`). Do đó, giá trị mặc định của nó là `null`, dẫn đến việc máy ảo Java (JVM) ném ra ngoại lệ `NullPointerException`.

2. MÃ NGUỒN JAVA HOÀN CHỈNH VÀ AN TOÀN (SAU KHI SỬA)
Để khắc phục lỗi này mà vẫn đảm bảo tính bao đóng (Encapsulation) của OOP, thuộc tính `users` sẽ được giữ nguyên phạm vi truy cập `private` và được khởi tạo trực tiếp bằng `ArrayList`. Đồng thời, bổ sung thêm cơ chế Validation an toàn cho dữ liệu đầu vào.

import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

public class UserManager {
    // 1. Giữ tính bao đóng (private) và khởi tạo ngay bằng ArrayList để tránh NullPointerException
    // Thêm từ khóa 'final' để đảm bảo tham chiếu danh sách không bị thay đổi vô ý sau khi tạo
    private final List<String> users = new ArrayList<>();
   
    /**
     * Phương thức thêm người dùng mới vào hệ thống
     * Thao tác gián tiếp qua phương thức public để bảo vệ dữ liệu bên trong lớp
     */
    public void addUser(String user) {
        // Kiểm tra điều kiện biên bảo vệ hệ thống (Validation)
        if (user == null || user.trim().isEmpty()) {
            throw new IllegalArgumentException("Tên người dùng không được để trống hoặc null.");
        }
        this.users.add(user); 
    }

    /**
     * Phương thức cung cấp danh sách người dùng bên ngoài (Read-Only)
     * Đảm bảo tính bao đóng: Không trả về trực tiếp danh sách gốc để tránh việc bên ngoài tự ý modify dữ liệu
     */
    public List<String> getUsers() {
        return Collections.unmodifiableList(this.users);
    }
}

Giải thích các điểm tối ưu và tính bao đóng (OOP):
- Khởi tạo an toàn: Việc sử dụng `new ArrayList<>()` ngay tại dòng khai báo đảm bảo rằng danh sách `users` luôn luôn sẵn sàng và không bao giờ bị `null` khi phương thức `addUser` được gọi.
- Bảo toàn tính bao đóng (Encapsulation): Thuộc tính `users` vẫn ở trạng thái `private`. Đối tượng bên ngoài không thể can thiệp trực tiếp để xóa sạch hoặc ghi đè danh sách này (vòng bảo vệ tối đa).
- Cơ chế Read-Only an toàn: Hàm `getUsers()` sử dụng `Collections.unmodifiableList()` để trả về một "bản xem" không thể chỉnh sửa. Nếu mã nguồn ở lớp khác (như class Main) cố tình gọi `getUsers().clear()`, hệ thống sẽ chặn đứng và báo lỗi ngay lập tức, giúp bảo vệ toàn vẹn dữ liệu nội bộ của lớp `UserManager`.