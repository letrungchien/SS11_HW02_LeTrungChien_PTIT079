# Bài 2: Tối Ưu Prompt Sinh Docstring & Giải Thích Logic

## 1. Phân tích lỗ hổng của Prompt cũ

Prompt cũ:

> "Giải thích hàm này làm gì và thêm comment vào code giúp tôi: [Đoạn code]"

### Lỗ hổng

- Không chỉ định **vai trò (Role)** nên AI không biết phải phân tích theo góc nhìn của lập trình viên hay chuyên gia bảo trì.
- Không nêu **mục tiêu (Task)** cụ thể như sinh Javadoc, giải thích nghiệp vụ hay ánh xạ biến.
- Thiếu **ngữ cảnh (Context)** của dự án nên AI chỉ giải thích theo nghĩa kỹ thuật, không đúng ngôn ngữ nghiệp vụ.
- Không có **ràng buộc (Constraints)** nên AI có thể:
    - đổi tên biến,
    - sửa logic,
    - giải thích không chính xác,
    - thêm comment quá chung chung.
- Không quy định **định dạng đầu ra (Output Format)** nên kết quả có thể lẫn giữa giải thích và mã nguồn, khó sử dụng.

---

# 2. Prompt tối ưu

```text
Đóng vai Senior Java Developer kiêm Software Maintainer có nhiều kinh nghiệm refactor và bảo trì hệ thống E-commerce.

## Mục tiêu
Phân tích đoạn code Java được cung cấp, giải thích chính xác logic nghiệp vụ và bổ sung tài liệu giúp đội phát triển dễ bảo trì.

## Ngữ cảnh
Đây là hàm cD() tính toán chiết khấu trong hệ thống bán hàng.
Code được viết bởi developer cũ đã nghỉ việc.
Các biến được đặt tên không có ý nghĩa và hiện không được phép thay đổi logic vì sợ phát sinh regression bug.

Quy ước nghiệp vụ:

- b = 1 → Khách hàng Silver
- b = 2 → Khách hàng Gold
- c → Voucher Freeship

## Ràng buộc

- Không thay đổi bất kỳ logic nào.
- Không đổi tên hàm hoặc biến.
- Giải thích đúng theo ngữ cảnh nghiệp vụ.
- Sinh đầy đủ Javadoc chuẩn cho phương thức.
- Thêm comment inline cho các đoạn xử lý phức tạp.
- Giải thích ý nghĩa từng biến.
- Nếu phát hiện logic chưa rõ thì ghi rõ giả định thay vì tự suy diễn.

## Định dạng đầu ra

1. Giải thích chức năng của hàm.
2. Bảng ánh xạ ý nghĩa các biến.
3. Mã nguồn Java có bổ sung Javadoc và comment inline.
4. Không thêm nội dung ngoài các mục trên.

Đoạn code:

[Đoạn code]
```

---

# 3. Kết quả AI sinh ra

## Giải thích chức năng

Hàm `cD()` dùng để tính mức chiết khấu cuối cùng cho đơn hàng dựa trên loại khách hàng và việc áp dụng voucher miễn phí vận chuyển.

### Ánh xạ biến

| Biến | Ý nghĩa |
|------|----------|
| a | Giá trị đơn hàng |
| b | Loại khách hàng (1 = Silver, 2 = Gold) |
| c | Có sử dụng voucher Freeship hay không |

---

```java
/**
 * Tính toán mức chiết khấu cho đơn hàng.
 *
 * <p>Quy tắc nghiệp vụ:
 * <ul>
 *     <li>b = 1: Khách hàng Silver được giảm 5%.</li>
 *     <li>b = 2: Khách hàng Gold được giảm 10%.</li>
 *     <li>Nếu c = true thì cộng thêm ưu đãi Freeship.</li>
 * </ul>
 *
 * @param a Giá trị đơn hàng.
 * @param b Loại khách hàng.
 *          1 = Silver.
 *          2 = Gold.
 * @param c Voucher Freeship.
 *          true = Có sử dụng.
 *          false = Không sử dụng.
 * @return Tổng giá trị ưu đãi của đơn hàng.
 */
public double cD(double a, int b, boolean c) {

    double d = 0;

    // Kiểm tra khách hàng Silver
    if (b == 1) {
        d = a * 0.05;
    }

    // Kiểm tra khách hàng Gold
    else if (b == 2) {
        d = a * 0.10;
    }

    // Nếu có voucher Freeship thì cộng thêm giá trị ưu đãi
    if (c) {
        d += 30000;
    }

    return d;
}
```

---

