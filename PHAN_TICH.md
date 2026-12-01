# Phân tích lỗi: báo cáo bảng giá
## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ
- Lệnh prices.sort(reverse=True) lỗi vì sort thay đổi trực tiếp thứ tự niêm yết
- Cách sửa: sorted(prices,reverse=True) để tạo một danh sách đã sắp xếp và cắt lấy n phần tử đầu, sau đó return
## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)
- prices.sort() chỉ trả về none không trả về danh sách đã sắp xếp, do đó ranked nhận giá trị None và [:k] gây lỗi
## 3. Bản sao trong average_price
- Lệnh này tạo thêm một danh sách chứa 100000 phần tử với 100000 sản phẩm, việc sao chép không cần thiết do hàm chỉ đọc và tính tổng. Bộ nhớ phụ trước khi sửa là O(n) và sau khi sửa là O(1)
## 4. ZeroDivisionError và cách sửa
- Lỗi do len(prices) = 0 nên dẫn đến phép chia cho 0
- Cách sửa: kiểm tra danh sách rỗng trước khi thực hiện phép chia: if not prices: return None
## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết
- Không tạo list mới, lệnh làm giảm giá niêm yết: discounted = prices
## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)
def cheapest_after_discount(prices, percent):
    cheapest = None
    for p in prices:
        discounted_price = p * (100 - percent) // 100
        if cheapest is None or discounted_price < cheapest:
            cheapest = discounted_price
    return cheapest
## 7. Bảng độ phức tạp sau khi sửa

|           Hàm             | Thời gian | Bộ nhớ phụ |
| `top_prices`              | O(n log n)|O(n)        |
| `average_price`           | O(n)      |O(1)        |
| `cheapest_after_discount` | O(n)      |O(1)         |
