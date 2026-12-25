---
title: Loop Unrolling và GCC
---

(sec-dgemm-sequential-vi)=
## Mục tiêu học tập

- Giải thích tại sao loop unrolling giảm thời gian chạy bằng cách giảm số lần branch trong vòng lặp.
- Hiểu các từ khóa `register` và `inline` trong C.
- Sử dụng các cờ tối ưu hóa của `gcc`. (Không kiểm tra trực tiếp trong khóa học nhưng rất hữu ích.)

Có thể bạn muốn nhảy ngay vào song song hóa, nhưng trước tiên, hãy xem qua một số tối ưu hóa đơn giản cho chương trình tuần tự[^sequential-parallel-vi] — những tối ưu hóa này khá hiệu quả.

[^sequential-parallel-vi]: Chúng ta phân biệt các tối ưu hóa này (có thể áp dụng cho chương trình chạy trên bộ xử lý đơn nhân) với các tối ưu hóa song song (yêu cầu phần cứng đặc biệt). Chi tiết ở phần sau.

## Chi phí của các thao tác

Quy tắc chung về chi phí runtime của các thao tác trong chương trình tuần tự:

1. **Thao tác I/O**: Cực kỳ chậm. Đọc/ghi file từ đĩa tốn rất nhiều thời gian! `print` và các thao tác I/O khác cũng đắt đỏ. Khi đo thời gian chạy, hãy tránh in nhiều dữ liệu. Cũng tránh đọc lặp lại cùng một file.
2. **Thao tác bộ nhớ**: Khoảng 3-100 chu kỳ clock. RAM nhanh hơn đĩa khoảng 100 lần. Tốc độ truy cập bộ nhớ có thể được cải thiện nhờ **caching**. Chi tiết ở phần dưới.
3. **Branch và Jump**: Chậm hơn thao tác số học do control hazard và các yếu tố khác. Chi tiết ở phần dưới.
4. **Thao tác số học**: Nhanh nhất, lý tưởng chỉ mất 1 chu kỳ (mặc dù một số thao tác, đặc biệt trên kiến trúc CISC, mất nhiều hơn).

:::{warning} Tối ưu hóa truy cập bộ nhớ là quan trọng nhất
Trong hầu hết chương trình, thao tác bộ nhớ chiếm phần lớn thời gian chạy. Vì vậy, giảm "footprint" của thao tác bộ nhớ thường có tác động lớn nhất — kể cả khi nó làm tăng số lượng instruction.
:::

## Từ khóa `register`

Ta có thể lưu các giá trị hay dùng vào register. Từ khóa `register` yêu cầu trình biên dịch đặt biến vào register thay vì trên stack.

`register` thường được dùng cho bộ đếm vòng lặp và các **biến truy cập thường xuyên**. So sánh hai đoạn code bên dưới. Từ khóa `register` phải được khai báo bên ngoài vòng lặp.

::::{tab-set}
:::{tab-item} Dùng từ khóa Register
```{code} c
register int limit = max/4;
register int i;
for (i = 0; i < limit; i++) {
    f(i);
}
```
:::

:::{tab-item} Code gốc
```{code} c
for (int i = 0; i < max/4; i++) {
    f(i);
}
```
:::
::::

Lưu ý: từ khóa `register` chỉ là "gợi ý" — trình biên dịch có thể bỏ qua.[^cplusplus-vi] Tuy nhiên, tối ưu hóa này đặc biệt có giá trị trên hệ thống nhúng hoặc kiến trúc x86, nơi register file nhỏ.[^x86-architecture-vi] Do các CPU khác nhau có register file khác nhau, tối ưu hóa này phụ thuộc vào kiến trúc.

[^cplusplus-vi]: Thực tế, từ khóa `register` đã bị deprecated trong C++. Xem thêm trên [Wikipedia](https://en.wikipedia.org/wiki/Register_\(keyword\)).

[^x86-architecture-vi]: x86-64 có 16 register. Trong x86, hầu hết biến được lưu trên stack (không giống RISC-V với 32 register).

Việc dùng register thường được `gcc` tự động thực hiện khi bật cờ tối ưu hóa, nên kết quả có thể không nhất quán. Chi tiết ở phần sau.

## Loop Unrolling

Làm sao giảm số lần jump và branch trong chương trình? Với nhân ma trận, ta có thể dùng **loop unrolling** — tăng khối lượng công việc mỗi lần lặp để giảm tổng số branch.

::::{tab-set}
:::{tab-item} Loop Unrolling
```{code} c
int i = 0;
for (; i < max/4*4; i+=4) {
    arr[i] = f(i);
    arr[i+1] = f(i+1);
    arr[i+2] = f(i+2);
    arr[i+3] = f(i+3);
}

for (; i < max; i++) {
    arr[i] = i * i;
}
```
:::

:::{tab-item} Loop Unrolling + Function Inlining
```{code} c
int i = 0;
for (; i < max/4*4; i+=4) {
    arr[i] = i * i;
    arr[i+1] = (i+1) * (i+1);
    arr[i+2] = (i+2) * (i+2);
    arr[i+3] = (i+3) * (i+3);
}

for (; i < max; i++) {
    arr[i] = i * i;
}
```
:::

:::{tab-item} Code gốc
```{code} c
int f(int i) {return i*i;}
for (int i = 0; i < max; i++) {
    arr[i] = f(i);
}
```
:::
::::

Loop unrolling đã được một số trình biên dịch tự động thực hiện (bao gồm `gcc` ở mức `-O3`), nên speedup có thể không đáng kể và khó dự đoán. Do có nhiều instruction assembly hơn, file thực thi có thể lớn hơn; nếu vòng lặp quá lớn, có thể vượt quá phạm vi của branch immediate và làm tăng thời gian chạy.

Ngoài ra, loop unrolling làm code khó đọc và khó sửa đổi hơn. Vì vậy, chỉ nên unroll code ở giai đoạn cuối (ví dụ: khi biên dịch).

### Function Inlining

Một tối ưu hóa liên quan là **function inlining** — thay thế lời gọi hàm bằng thân hàm đó. Lời gọi hàm cần thiết lập stack (theo calling convention), nên inline có thể rất hiệu quả.

Ta có thể dùng từ khóa `inline` để yêu cầu function inlining từ trình biên dịch (mặc dù trình biên dịch có thể bỏ qua). Điều này hữu ích nếu một hàm được khai báo cho mục đích trừu tượng hóa nhưng hiếm khi được gọi. Việc nhân đôi code instruction ở mức assembly sẽ tăng số lượng instruction nhưng không làm phức tạp code cấp cao.

## Cache Blocking

Nhớ lại từ [phần cache](#sec-cache-terminology) về **spatial và temporal locality**: truy cập bộ nhớ liền kề hoặc gần đây sẽ nhanh hơn trung bình. Nói chung, ta muốn giảm thiểu cache miss và thực hiện càng nhiều tính toán trên dữ liệu có locality _trước khi_ các cache block bị thay thế bởi main memory.

Để làm điều đó, ta tận dụng **cache blocking**. Đây là một tối ưu hóa quan trọng mà lập trình viên phải tự thực hiện, vì trình biên dịch (`gcc`) không biết ý định của chương trình — nó chỉ biết các instruction.

:::{note} Ôn lại cache blocking
Xem lại [cache blocking](#sec-cache-blocking).
:::

## Cờ tối ưu hóa của `gcc`

Cho đến nay, ta đã tắt tối ưu hóa của trình biên dịch bằng `-O0`:

```bash
gcc -g3 -std=c11 -Wall -O0 matmul.c run_matmul.c -o run_matmul
```

Ta có thể chỉ định các mức tối ưu hóa khác nhau. Từ [tài liệu GNU gcc](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html):

- `-O0`: Giảm thời gian biên dịch và debug cho kết quả như mong đợi. Đây là mặc định (xem `-Og` được đề xuất bên dưới).
- `-O1`: Tối ưu hóa cơ bản. Biên dịch mất thêm chút thời gian và bộ nhớ. Trình biên dịch cố giảm kích thước code và thời gian chạy, nhưng không thực hiện tối ưu hóa tốn nhiều thời gian biên dịch.
- `-O2`: Tối ưu hóa nhiều hơn. GCC thực hiện gần như tất cả các tối ưu hóa không liên quan đến đánh đổi không gian-tốc độ. Bật tất cả cờ của `-O1` và tăng cả thời gian biên dịch lẫn hiệu năng code.
- `-O3`: Tối ưu hóa tích cực. Bật tất cả cờ của `-O2`. Các tối ưu hóa này có thể tăng số lượng instruction hoặc kích thước code.

:::{warning} `gcc` là chưa đủ!
GCC chỉ có thể tối ưu hóa dựa trên code được cung cấp. Nó không biết cách thay đổi "thuật toán" và kết hợp các tối ưu hóa như cache blocking, multithreading, v.v.

Nhiệm vụ của lập trình viên là viết code (1) giảm thiểu cache miss, và (2) song song hóa khi có thể.
:::

Bạn nên xem qua [tài liệu GNU gcc](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html). Dưới đây là một số tối ưu hóa thú vị.

:::{note .dropdown} Một số tối ưu hóa `-O1`
- `-fdelayed-branch` (bật ở `-O1`, không ở `-Og`): Nếu được hỗ trợ, cố gắng sắp xếp lại instruction để tận dụng delay slot sau instruction delayed branch.
- `-fcombine-stack-adjustments`: Theo dõi các điều chỉnh stack (push/pop) và tham chiếu bộ nhớ stack, rồi cố gắng kết hợp chúng.
- `-freorder-blocks`: Sắp xếp lại các basic block trong hàm để giảm số branch và cải thiện locality.
- `-finline-functions-called-once`: Tự giải thích.
:::

:::{note .dropdown} Một số tối ưu hóa `-O2`
- `-falign-functions`: Căn chỉnh đầu hàm theo lũy thừa của 2 để CPU có thể fetch ít nhất m byte đầu tiên mà không vượt qua ranh giới căn chỉnh.
- `-finline-functions`: Xem xét tất cả các hàm để inline, kể cả khi không khai báo inline. Trình biên dịch dùng heuristic để quyết định hàm nào đáng inline.
- `-foptimize-strlen`: Tối ưu hóa các hàm chuỗi C (`strlen`, `strchr`, `strcpy`) thành các phiên bản nhanh hơn.
- `-foptimize-crc`: Phát hiện các vòng lặp tính CRC và thay bằng implementation nhanh hơn.
:::

:::{note .dropdown} Một số tối ưu hóa `-O3`
- `-floop-interchange`: Hoán đổi vòng lặp ngoài để cải thiện cache performance và cho phép vectorization.
- `-floop-unroll-and-jam`: Unroll vòng lặp ngoài và hợp nhất các vòng lặp trong. Xem [bài báo này](https://dl.acm.org/doi/10.1145/3721145.3725778) để biết thêm.
:::

Có một tùy chọn debug tuyệt vời là `-Og`:

- `-Og`: Tối ưu hóa nhưng vẫn giữ trải nghiệm debug tốt. Đây nên là mức tối ưu hóa cho chu trình edit-compile-debug thông thường, cân bằng giữa tối ưu hóa, biên dịch nhanh, và trải nghiệm debug, đặc biệt cho code có chi phí trừu tượng hóa cao. Bật tất cả cờ `-O1` trừ những cờ ảnh hưởng nhiều đến debug.

## Tối ưu hóa sớm là gốc rễ của mọi rắc rối

Các tối ưu hóa trong phần này hữu ích nhưng không phải lúc nào cũng tạo ra code tốt.

Người đoạt giải Turing [Don Knuth](https://en.wikipedia.org/wiki/Donald_Knuth) có một câu nói nổi tiếng về cạm bẫy (và lợi ích!) của việc viết code hiệu quả:[^knuth-vi]

[^knuth-vi]: Donald E. Knuth. 1974. Structured Programming with go to Statements. ACM Comput. Surv. 6, 4 (Dec. 1974), 261–301. <https://doi.org/10.1145/356635.356640>

> Trí tuệ thông thường của nhiều kỹ sư phần mềm ngày nay kêu gọi bỏ qua hiệu quả trong những việc nhỏ; nhưng tôi tin đây chỉ là phản ứng thái quá trước những lạm dụng mà họ thấy từ các lập trình viên khôn vặt — những người không thể debug hoặc bảo trì chương trình "đã tối ưu hóa" của mình.
> ...
>
> Chắc chắn việc theo đuổi hiệu quả có thể dẫn đến lạm dụng. Các lập trình viên lãng phí lượng thời gian khổng lồ suy nghĩ về tốc độ của các phần không quan trọng trong chương trình, và những nỗ lực này thực sự có tác động tiêu cực khi xét đến debug và bảo trì. Chúng ta _nên_ quên đi những hiệu quả nhỏ, khoảng 97% thời gian: **tối ưu hóa sớm là gốc rễ của mọi rắc rối**.
>
> Tuy nhiên, không nên bỏ lỡ cơ hội trong 3% quan trọng đó. Một lập trình viên giỏi sẽ không tự ru ngủ bằng lập luận như vậy; anh ta sẽ khôn ngoan xem xét code quan trọng — nhưng chỉ _sau khi_ đã xác định được code nào là quan trọng.

Vì vậy, chúng tôi khuyến nghị các thực hành tốt sau:

- Khi debug, biên dịch với `-Og` để debug dễ hơn. Với tối ưu hóa cao, ánh xạ giữa code cấp cao và assembly trở nên mờ hơn, và việc bước qua code trở nên khó hiểu.
- Để loop unrolling và khai báo register cho trình biên dịch.
- Với `gcc`, dùng `-O2`. `-O3` thường làm quá nhiều.
- Từ khóa `inline` vẫn hữu ích. Function inlining cần biết tần suất hàm được gọi.
- Truy cập bộ nhớ là một trong những thứ đáng tối ưu hóa nhất, nên hãy thiết kế thuật toán với hiểu biết về cache, và tận dụng cache blocking khi cần.
