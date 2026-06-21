# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

## 1. Vì sao prompt thô dễ bỏ sót lỗi?

Prompt **"Mã này bị lỗi gì?"** quá ngắn và thiếu ngữ cảnh nên AI có thể chỉ kiểm tra lỗi cú pháp hoặc lỗi compile.

Trong bài này, chương trình vẫn biên dịch và chạy bình thường nên AI dễ bỏ qua lỗi logic. Thực tế, vòng lặp bên trong bắt đầu từ `j = i`, khiến phần tử luôn tự so sánh với chính nó (`arr[i] == arr[i]` luôn đúng), vì vậy hàm luôn trả về phần tử đầu tiên của mảng.

---

## 2. Prompt tối ưu

Hãy đóng vai trò là một **Code Auditor** chuyên kiểm tra lỗi logic trong Java.

Tôi có đoạn mã sau:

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

Ca kiểm thử:

```java
int[] arr = {1, 2, 3, 4};
```

Kết quả mong đợi: `null` (không có phần tử trùng lặp).

Kết quả thực tế: `1`.

Hãy:

1. Phân tích nguyên nhân lỗi logic.
2. Giải thích vì sao ca kiểm thử trên thất bại.
3. Sửa lại chương trình bằng cách sử dụng `HashSet`.
4. Tối ưu độ phức tạp từ O(N²) xuống O(N).
5. Trả về mã nguồn Java hoàn chỉnh sau khi sửa.

---

## 3. Mã nguồn Java đã sửa

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        Set<Integer> seen = new HashSet<>();

        for (int num : arr) {
            if (seen.contains(num)) {
                return num;
            }
            seen.add(num);
        }

        return null;
    }

}
```
