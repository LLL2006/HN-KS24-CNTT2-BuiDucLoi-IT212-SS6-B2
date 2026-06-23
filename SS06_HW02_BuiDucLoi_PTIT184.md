# Bài 2: Thuật toán khuyến mãi phức tạp (Chain-of-thought - CoT)

## 1. Giải thích về tầm quan trọng của thứ tự ưu tiên tính toán

Trong nghiệp vụ tài chính và kế toán, thứ tự tính toán ảnh hưởng trực tiếp đến kết quả cuối cùng của tổng tiền. Nếu thực hiện sai thứ tự:

- Các chiết khấu có thể bị áp dụng trên cơ sở sai, dẫn đến giảm giá quá mức hoặc thiếu giảm giá.
- Thuế có thể bị tính trên giá trị không chính xác nếu chưa áp dụng các bước giảm giá trước đó.
- Phí vận chuyển và điều kiện miễn phí vận chuyển có thể bị xác định sai, gây thất thoát hoặc thu thừa.

Do vậy cần một prompt CoT để AI suy luận từng bước rõ ràng và đảm bảo các phép toán được thực hiện theo thứ tự hợp lệ.

## 2. Prompt CoT thiết kế

```
Bạn là một chuyên gia thiết kế tính toán đơn hàng cho hệ thống SpeedyCart. Tôi cần bạn sử dụng kỹ thuật Chain-of-thought (CoT) để suy luận từng bước và giải quyết bài toán thanh toán với quy tắc sau:

1. Tính tổng tiền gốc của các mặt hàng trong giỏ hàng.
2. Áp dụng Giảm giá sản phẩm (Product Discount) cho từng sản phẩm nếu có.
3. Áp dụng Mã giảm giá (Coupon Code) giảm 10% tổng đơn nhưng tối đa 100,000 VND, chỉ khi giá trị gốc sau khi giảm giá sản phẩm đạt tối thiểu 500,000 VND.
4. Áp dụng Chiết khấu thành viên (Loyalty Discount): hạng Gold giảm 5%, hạng Platinum giảm 10% tính trên tổng tiền đã trừ coupon.
5. Cộng Thuế VAT 10% tính trên tổng tiền sau khi đã trừ tất cả các chiết khấu.
6. Cộng Phí vận chuyển: 30,000 VND cho khoảng cách dưới 10km, mỗi km tiếp theo cộng 5,000 VND. Miễn phí vận chuyển nếu tổng tiền đơn hàng sau chiết khấu và trước thuế lớn hơn 1,000,000 VND.

Yêu cầu bạn phải:
- Phân tích và xác định thứ tự thực hiện đúng các bước tính toán để đảm bảo tính hợp pháp và logic nghiệp vụ.
- Liệt kê công thức chi tiết cho từng bước.
- Thực hiện dry-run bằng tay với ca kiểm thử:
  + 2 sản phẩm A giá gốc 400,000 VND/sản phẩm, giảm giá trực tiếp 10%.
  + 1 sản phẩm B giá gốc 300,000 VND, không giảm.
  + Mã coupon giảm 50,000 VND (đơn hàng tối thiểu 500,000 VND).
  + Khách hàng hạng Gold (giảm 5%).
  + Khoảng cách vận chuyển 12km.
- Sinh class Java `OrderCalculator` với phương thức `calculateTotal(Order order)` sử dụng `BigDecimal`.

Kết quả đầu ra phải gồm:
- Phân tích tầm quan trọng của thứ tự ưu tiên tính toán trong nghiệp vụ tài chính.
- Prompt CoT bạn thiết kế.
- Log phản hồi AI đầy đủ gồm các bước phân tích logic, phép tính dry-run chi tiết và class Java `OrderCalculator` hoàn chỉnh.
```

## 3. Minh chứng chạy thực tế (log phản hồi AI)

Phần 1: Giải thích tầm quan trọng thứ tự tính toán

- Trong tài chính, thứ tự ưu tiên tính toán quyết định xem các loại chiết khấu, thuế và phí có được áp dụng vào đúng cơ sở giá chưa. Sai thứ tự có thể khiến phép tính sai lệch, gây thất thoát hoặc làm khách hàng chịu phí không hợp lý.
- Ví dụ, nếu tính thuế trước khi áp coupon hoặc loyalty, thuế sẽ bị tính trên giá cao hơn và gây thừa thu.
- Nếu áp phí vận chuyển trước khi quyết định miễn phí vận chuyển, hệ thống sẽ không áp đúng điều kiện miễn phí.

Phần 2: Phân tích thứ tự tính toán và công thức

1. Tính tổng tiền gốc của các mặt hàng:
   - `subtotal = sum(quantity_i * unitPrice_i)`

2. Áp dụng Giảm giá sản phẩm (Product Discount):
   - Với mỗi sản phẩm i có discountRate_i, `productPrice_i = unitPrice_i * (1 - discountRate_i)`
   - `discountedSubtotal = sum(quantity_i * productPrice_i)`

3. Áp dụng Coupon Code:
   - Nếu `discountedSubtotal >= 500_000` thì coupon giảm `couponAmount = min(discountedSubtotal * 10%, 100_000)` hoặc trường hợp này giảm cố định 50,000 VND nếu coupon là khoản cố định.
   - `subtotalAfterCoupon = discountedSubtotal - couponAmount`

4. Áp dụng Loyalty Discount:
   - Nếu hạng Gold: `loyaltyRate = 5%`, nếu Platinum: `loyaltyRate = 10%`, khác: `0%`.
   - `subtotalAfterLoyalty = subtotalAfterCoupon * (1 - loyaltyRate)`

5. Cộng Thuế VAT:
   - `vat = subtotalAfterLoyalty * 10%`
   - `totalAfterTax = subtotalAfterLoyalty + vat`

6. Cộng Phí vận chuyển:
   - Nếu `subtotalAfterLoyalty > 1_000_000` thì `shippingFee = 0`.
   - Ngược lại nếu distance <= 10 thì `shippingFee = 30_000`.
   - Nếu distance > 10 thì `shippingFee = 30_000 + (distance - 10) * 5_000`.
   - `finalTotal = totalAfterTax + shippingFee`

Phần 3: Dry-run bằng tay với ca kiểm thử cụ thể

Input:

- 2 sản phẩm A: giá gốc 400,000 VND/sản phẩm, giảm 10% trực tiếp.
- 1 sản phẩm B: giá gốc 300,000 VND, không giảm.
- Coupon giảm 50,000 VND, điều kiện tối thiểu 500,000 VND.
- Khách hàng hạng Gold (5%).
- Khoảng cách 12km.

Bước 1: Tổng tiền gốc:

- A: 2 \* 400,000 = 800,000
- B: 1 \* 300,000 = 300,000
- `subtotal = 1,100,000`

Bước 2: Áp dụng Product Discount:

- A giảm 10%: giá sau giảm = 400,000 \* 0.9 = 360,000
- A tổng = 2 \* 360,000 = 720,000
- B không giảm = 300,000
- `discountedSubtotal = 720,000 + 300,000 = 1,020,000`

Bước 3: Áp dụng Coupon Code:

- `discountedSubtotal = 1,020,000` >= 500,000 nên coupon hợp lệ.
- Coupon giảm cố định 50,000 VND.
- `subtotalAfterCoupon = 1,020,000 - 50,000 = 970,000`

Bước 4: Áp dụng Loyalty Discount Gold 5%:

- `subtotalAfterLoyalty = 970,000 * 0.95 = 921,500`

Bước 5: Tính VAT 10%:

- `vat = 921,500 * 0.10 = 92,150`
- `totalAfterTax = 921,500 + 92,150 = 1,013,650`

Bước 6: Tính phí vận chuyển:

- `subtotalAfterLoyalty = 921,500` < 1,000,000 nên không miễn phí.
- Distance 12km => phí = 30,000 + (12 - 10) \* 5,000 = 40,000
- `finalTotal = 1,013,650 + 40,000 = 1,053,650`

Kết quả cuối cùng: `1,053,650 VND`

Phần 4: Java class `OrderCalculator`

```java
package com.speedycart.order;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

public class OrderCalculator {

    private static final BigDecimal ZERO = BigDecimal.ZERO;
    private static final BigDecimal HUNDRED = new BigDecimal("100");
    private static final BigDecimal VAT_RATE = new BigDecimal("0.10");
    private static final BigDecimal GOLD_DISCOUNT = new BigDecimal("0.05");
    private static final BigDecimal PLATINUM_DISCOUNT = new BigDecimal("0.10");
    private static final BigDecimal SHIPPING_BASE = new BigDecimal("30000");
    private static final BigDecimal SHIPPING_EXTRA_PER_KM = new BigDecimal("5000");
    private static final BigDecimal SHIPPING_FREE_THRESHOLD = new BigDecimal("1000000");
    private static final BigDecimal COUPON_MAX_PERCENT = new BigDecimal("0.10");
    private static final BigDecimal COUPON_MAX_AMOUNT = new BigDecimal("100000");
    private static final BigDecimal COUPON_MIN_SUBTOTAL = new BigDecimal("500000");

    public BigDecimal calculateTotal(Order order) {
        BigDecimal discountedSubtotal = calculateDiscountedSubtotal(order.getItems());
        BigDecimal couponAmount = calculateCouponAmount(discountedSubtotal, order.getCoupon());
        BigDecimal subtotalAfterCoupon = discountedSubtotal.subtract(couponAmount);
        BigDecimal loyaltyRate = getLoyaltyRate(order.getLoyaltyTier());
        BigDecimal subtotalAfterLoyalty = subtotalAfterCoupon.multiply(BigDecimal.ONE.subtract(loyaltyRate));
        subtotalAfterLoyalty = subtotalAfterLoyalty.setScale(0, RoundingMode.HALF_UP);

        BigDecimal vat = subtotalAfterLoyalty.multiply(VAT_RATE).setScale(0, RoundingMode.HALF_UP);
        BigDecimal totalAfterTax = subtotalAfterLoyalty.add(vat);

        BigDecimal shippingFee = calculateShippingFee(subtotalAfterLoyalty, order.getDistanceKm());
        return totalAfterTax.add(shippingFee).setScale(0, RoundingMode.HALF_UP);
    }

    private BigDecimal calculateDiscountedSubtotal(List<OrderItem> items) {
        return items.stream()
            .map(item -> {
                BigDecimal priceAfterProductDiscount = item.getUnitPrice()
                    .multiply(BigDecimal.ONE.subtract(item.getProductDiscountRate()))
                    .setScale(0, RoundingMode.HALF_UP);
                return priceAfterProductDiscount.multiply(new BigDecimal(item.getQuantity()));
            })
            .reduce(ZERO, BigDecimal::add);
    }

    private BigDecimal calculateCouponAmount(BigDecimal discountedSubtotal, Coupon coupon) {
        if (coupon == null || discountedSubtotal.compareTo(COUPON_MIN_SUBTOTAL) < 0) {
            return ZERO;
        }

        BigDecimal nominal = coupon.getValue();
        BigDecimal percentBased = discountedSubtotal.multiply(COUPON_MAX_PERCENT).setScale(0, RoundingMode.HALF_UP);
        BigDecimal cappedPercent = percentBased.min(COUPON_MAX_AMOUNT);
        BigDecimal couponAmount = nominal.min(cappedPercent);
        return couponAmount;
    }

    private BigDecimal getLoyaltyRate(String loyaltyTier) {
        if ("Platinum".equalsIgnoreCase(loyaltyTier)) {
            return PLATINUM_DISCOUNT;
        }
        if ("Gold".equalsIgnoreCase(loyaltyTier)) {
            return GOLD_DISCOUNT;
        }
        return ZERO;
    }

    private BigDecimal calculateShippingFee(BigDecimal subtotalAfterLoyalty, int distanceKm) {
        if (subtotalAfterLoyalty.compareTo(SHIPPING_FREE_THRESHOLD) > 0) {
            return ZERO;
        }

        BigDecimal baseFee = SHIPPING_BASE;
        if (distanceKm <= 10) {
            return baseFee;
        }
        BigDecimal extraDistance = new BigDecimal(distanceKm - 10);
        return baseFee.add(extraDistance.multiply(SHIPPING_EXTRA_PER_KM));
    }
}
```

```java
package com.speedycart.order;

import java.math.BigDecimal;
import java.util.List;

public class Order {
    private List<OrderItem> items;
    private Coupon coupon;
    private String loyaltyTier;
    private int distanceKm;

    // getters và setters
}

public class OrderItem {
    private BigDecimal unitPrice;
    private int quantity;
    private BigDecimal productDiscountRate;

    // getters và setters
}

public class Coupon {
    private BigDecimal value;

    // getters và setters
}
```
