---
title: "Tóm Tắt Precheck"
---

## Để Ôn Tập$\dots$

### 4. Cache Misses
Để đánh giá hiệu năng cache và hit rate, đặc biệt khi xác định cấu hình cache hiện tại hiệu quả như thế nào, việc phân tích các miss xảy ra và điều chỉnh phù hợp là rất hữu ích. Dưới đây, chúng ta phân loại cache miss thành hai loại:

1. **Compulsory (Bắt buộc)**: Miss phải xảy ra khi bạn đưa một block nhất định vào lần đầu tiên, do đó gọi là "compulsory". Compulsory miss là các lần truy cập cache sẽ không bao giờ hit bất kể thiết kế cache như thế nào.

2. **Noncompulsory (Không bắt buộc)**: Cache miss xảy ra sau khi dữ liệu đã được đưa vào cache và sau đó bị evict. Nếu miss có thể được giảm thiểu bằng cách tăng kích thước cache hoặc associativity, thì miss được coi là noncompulsory.

### 5. Cache Associativity
Direct-Mapped cache—nơi mỗi block của memory ánh xạ đến chính xác một slot trong cache của chúng ta—tốt cho tìm kiếm nhanh, phần cứng đơn giản, và thay thế nhanh, nhưng không tốt cho spatial locality!

Đây là lúc chúng ta đưa associativity vào vấn đề. Associativity là số slot mà một memory block có thể ánh xạ đến trong cache của chúng ta. Do đó, Fully-Associative cache có associativity cao nhất, nghĩa là một memory block có thể ánh xạ đến bất kỳ cache block nào. Direct-Mapped cache của chúng ta, ngược lại, có ít nhất (chỉ là 1-way set associative) vì một memory block chỉ có thể ánh xạ đến một cache block duy nhất.

Với N-way set associative cache, các mối quan hệ sau là đúng:

$$\text{Number of Blocks} = N \times \text{Number of Sets}$$

$$\text{Index bits} = \log_2(\text{Number of Sets})$$

**Ví dụ:** Với 2-way set associative cache có 4 index bits, sẽ có $2^4 = 16$ sets cho $2 \times 16 = 32$ blocks trong cache.

### 7. Write Policies
Các store instruction ghi vào memory làm thay đổi dữ liệu. Với cache, chúng ta cần đảm bảo rằng main memory cuối cùng sẽ đồng bộ với cache nếu chúng ta đang thay đổi các giá trị. Tồn tại hai write policy phổ biến với các đánh đổi khác nhau:

* **Write-through**: Ghi vào cache và memory cùng lúc sao cho dữ liệu trong cache và main memory luôn đồng bộ.
  - Đơn giản để triển khai nhưng…
  - Nhiều write vào memory hơn ⇒ AMAT dài hơn

* **Write-back**: Chỉ ghi dữ liệu vào cache và theo dõi các "dirty" block bằng cách đặt dirty bit thành 1. Khi dirty block bị evict, ghi các thay đổi trở lại memory.
  - Khó triển khai hơn nhưng…
  - Ít write vào main memory hơn ⇒ AMAT ngắn hơn

Điều gì xảy ra khi chúng ta có nhiều cache đồng thời đọc và ghi từ/đến main memory? Học CS152 để tìm hiểu về cache coherency và consistency!
