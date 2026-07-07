# Phần 1: Nội dung Prompt sau khi tối ưu

**Role (Vai trò):** Bạn là một Chuyên gia gỡ lỗi Java (Java Debugger) dày dặn kinh nghiệm.

**Goal (Mục tiêu):** Phân tích dấu vết lỗi (Stack Trace) để tìm ra nguyên nhân và sửa lỗi sập chương trình.

**Context (Ngữ cảnh):** Tôi đang chạy thử nghiệm class `UserManager` và gặp lỗi. 
Dưới đây là mã nguồn:
```java
import java.util.List;

public class UserManager {
    private List<String> users;

    public void addUser(String user) {
        users.add(user); // Dòng 7
    }

    public static void main(String[] args) {
        UserManager manager = new UserManager();
        manager.addUser("Alice");
    }
}
```
Và Stack Trace trên Console:
```
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
	at UserManager.addUser(UserManager.java:7)
	at UserManager.main(UserManager.java:12)
```

**Constraint (Ràng buộc):** Bắt buộc phải giải thích nguyên nhân gốc rễ (Root Cause) của lỗi. Sau đó, đề xuất cách sửa an toàn nhất (khởi tạo danh sách bằng ArrayList) mà KHÔNG phá vỡ tính bao đóng (Encapsulation) của OOP (ví dụ: biến danh sách vẫn phải giữ là private).

**Format (Định dạng):** Trình bày phần giải thích bằng các gạch đầu dòng rõ ràng. Đoạn mã nguồn Java hoàn chỉnh sau khi sửa phải được đặt trong khối code markdown.

---

# Phần 2: Phản hồi từ AI (Kết quả thực thi Prompt tối ưu)

Chào bạn, với tư cách là một chuyên gia gỡ lỗi Java, tôi đã phân tích Stack Trace và mã nguồn của bạn. Dưới đây là nguyên nhân và cách khắc phục cho lỗi mà bạn đang gặp phải:

**1. Giải thích Nguyên nhân gốc rễ (Root Cause):**
- Lỗi `NullPointerException` xảy ra ở dòng số 7 là do biến `users` mới chỉ được khai báo kiểu dữ liệu là `List<String>`, nhưng chưa thực sự được cấp phát bộ nhớ và khởi tạo bằng từ khóa `new`. Do đó, tham chiếu (object reference) này đang mang giá trị mặc định là `null`.
- Khi bạn gọi phương thức `.add("Alice")` trên một đối tượng đang là `null` (cụ thể là `users.add(user)`), chương trình không có vùng nhớ thực tế nào để thực hiện thao tác thêm phần tử, lập tức dẫn đến việc ném ra ngoại lệ `NullPointerException` và làm sập chương trình.

**2. Khối mã nguồn Java an toàn:**
Để khắc phục lỗi này, chúng ta cần khởi tạo `users` là một instance của `ArrayList`. Việc này có thể được thực hiện ngay tại nơi khai báo biến (hoặc bên trong hàm tạo - Constructor). Dưới đây là mã nguồn đã được sửa lỗi, đồng thời biến `users` vẫn được giữ là `private` để tuân thủ tuyệt đối tính bao đóng (Encapsulation) của lập trình hướng đối tượng:

```java
import java.util.List;
import java.util.ArrayList;

public class UserManager {
    // Sửa lỗi: Khởi tạo danh sách bằng ArrayList ngay khi khai báo.
    // Biến users vẫn giữ access modifier là private để đảm bảo tính bao đóng.
    private List<String> users = new ArrayList<>();

    public void addUser(String user) {
        users.add(user); // Dòng 7 - Sẽ không còn báo lỗi NullPointerException
    }

    public static void main(String[] args) {
        UserManager manager = new UserManager();
        manager.addUser("Alice");
        System.out.println("Đã thêm người dùng thành công!");
    }
}
```
