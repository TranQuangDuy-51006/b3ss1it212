# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (AI Verification)

## Prompt mới

```text
Hãy đóng vai một lập trình viên Java đang thực hiện code review. Kiểm tra đoạn code dưới đây không chỉ về cú pháp mà còn về logic nghiệp vụ.

Trong hệ thống, giá trị hóa đơn (amount) phải lớn hơn 0. Nếu amount nhỏ hơn hoặc bằng 0 thì đó là dữ liệu không hợp lệ và không được phép tính thuế VAT.

Hãy:
1. Chỉ ra lỗi logic hiện tại.
2. Giải thích rủi ro khi amount <= 0.
3. Sửa lại code Java để chặn trường hợp dữ liệu không hợp lệ trước khi tính VAT.

public class TaxCalculator {

    public static double calculateVAT(double amount) {

        return amount * 0.1;

    }

}
```

## Đoạn code Java đã được AI sửa đổi

```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Amount phải lớn hơn 0 để tính VAT."
            );
        }

        return amount * 0.1;
    }
}
```