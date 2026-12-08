---
title: "Loop Unrolling, GCC"
---

(sec-dgemm-sequential-vi)=
## Mục tiêu học tập

* Giải thích tại sao loop unrolling giảm thời gian thực thi chương trình bằng cách giảm số lần branch do vòng lặp.
* Giải thích các từ khóa `register` và `inline` trong C.
* Sử dụng các cờ `gcc` để chỉ định tối ưu hóa chương trình. `gcc` không được kiểm tra rõ ràng trong khóa học này nhưng nên hữu ích.

Rất hấp dẫn khi nhảy thẳng vào song song hóa. Trước tiên, chúng ta thảo luận một vài tối ưu hóa đơn giản cho các chương trình tuần tự[^sequential-parallel-vi] hoạt động khá nhanh.

[^sequential-parallel-vi]: Chúng ta phân biệt các tối ưu hóa này, có thể được thực hiện cho các chương trình chạy trên bộ xử lý đơn nhân, với các tối ưu hóa song song yêu cầu phần cứng đặc biệt. Thêm chi tiết sau.

## Chi phí của các thao tác

Như một quy tắc chung, chi phí runtime của các thao tác cho các chương trình tuần tự có thể được chia thành nhiều loại:

1. **Thao tác I/O**: Cực kỳ chậm. Thao tác file từ đĩa mất rất nhiều thời gian! `print` và các thao tác I/O khác cũng tốn kém. Như một quy tắc lập trình chung khi kiểm tra thời gian thực thi chương trình, tránh in nhiều dữ liệu. Cũng tránh đọc lặp lại cùng một file.
2. **Thao tác bộ nhớ**: Mất khoảng 3-100 chu kỳ clock. RAM nhanh hơn đĩa, vì vậy loại này nhanh hơn khoảng 100 lần so với thao tác file. Tốc độ cơ bản cho thao tác bộ nhớ trong một kiến trúc có thể được cải thiện thông qua **caching**. Chúng ta thảo luận các kỹ thuật lập trình bên dưới.
3. **Branch và Jump** chậm hơn loại cuối cùng của chúng ta, thao tác số học, do control hazard và hơn thế nữa. Chúng ta thảo luận các kỹ thuật lập trình bên dưới.
4. **Thao tác số học** là các thao tác nhanh nhất và mất 1 chu kỳ lý tưởng (mặc dù một số thao tác, đặc biệt trên kiến trúc CISC, mất nhiều hơn).

:::{warning} Trên hết, tối ưu hóa truy cập bộ nhớ

Trong hầu hết các chương trình, thao tác bộ nhớ có thể sẽ chiếm phần lớn runtime. Vì vậy, giảm "footprint" của thao tác bộ nhớ thường sẽ có tác động lớn nhất đến runtime của chúng ta—ngay cả khi nó làm tăng số lượng instruction.
:::

## Từ khóa `register`

Chúng ta có thể lưu các giá trị thường dùng trong register. Từ khóa `register` có thể được sử dụng để yêu cầu rằng một biến C được đặt trong register, thay vì trên stack.

Khi được sử dụng, `register` thường dành cho bộ đếm vòng lặp và các **biến thường xuyên sử dụng** khác. Chuyển đổi giữa hai đoạn code bên dưới. Từ khóa `register` phải được sử dụng cho khai báo biến bên ngoài vòng lặp.

::::{tab-set}
:::{tab-item} Từ khóa Register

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

Chúng ta lưu ý rằng từ khóa `register` giống như một "gợi ý", có nghĩa là các trình biên dịch có thể chọn bỏ qua từ khóa này.[^cplusplus-vi] Tuy nhiên, tối ưu hóa này có thể đặc biệt có giá trị trên các hệ thống nhúng hoặc thậm chí kiến trúc x86, nơi register file nhỏ.[^x86-architecture-vi] Vì các CPU khác nhau có thể có register file khác nhau, tối ưu hóa này phụ thuộc vào kiến trúc.

[^cplusplus-vi]: Thực tế, từ khóa `register` thực sự đã bị deprecated trong C++. Đọc thêm trên [Wikipedia](https://en.wikipedia.org/wiki/Register_(keyword))

[^x86-architecture-vi]: Có 16 tên register trong x86-64. Trong x86, hầu hết các biến được lưu trên stack (không giống RISC-V, có 32 register).

Việc sử dụng register thường được sử dụng ngầm bởi `gcc` khi các cờ tối ưu hóa được chỉ định, vì vậy kết quả từ tối ưu hóa này có thể không nhất quán. Thêm chi tiết sau.

## Loop Unrolling

Làm thế nào chúng ta có thể cố gắng giảm số lượng jump và branch trong một chương trình? Trong ví dụ nhân ma trận của chúng ta, chúng ta có thể thử **loop unrolling**, tăng số bước thực hiện mỗi lần lặp của vòng lặp để giảm tổng số branch.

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

:::{tab-item} Loop Unrolling với Function Inlining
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

Loop unrolling đã được thực hiện bởi một số trình biên dịch (bao gồm `gcc` ở mức tối ưu hóa `-O3`, vì vậy speedup có thể tối thiểu và khó dự đoán). Vì có nhiều instruction assembly hơn, file thực thi kết quả cũng có thể lớn hơn; nếu một vòng lặp quá lớn, chúng ta có thể vượt quá phạm vi của branch immediate và mất thêm thời gian cho runtime.

Cuối cùng, loop unrolling làm cho code khó đọc và sửa đổi hơn nhiều. Vì vậy, chỉ unroll code ở cuối (ví dụ: với biên dịch).

### Function Inlining

Một tối ưu hóa liên quan khác là **function inlining**, nơi chúng ta thay thế lời gọi hàm bằng thân của hàm đó. Lời gọi hàm yêu cầu một số thiết lập stack (ví dụ: cho calling convention), vì vậy inline các lời gọi hàm có thể cực kỳ hữu ích.

Chúng ta có thể sử dụng từ khóa `inline` để yêu cầu rõ ràng function inlining từ trình biên dịch (mặc dù như trước, trình biên dịch có thể chọn bỏ qua từ khóa này). Điều này có thể hữu ích nếu một hàm được khai báo cho mục đích trừu tượng hóa nhưng hiếm khi được sử dụng. Nhân đôi code instruction ở mức assembly sẽ tăng số lượng instruction assembly nhưng sẽ không làm phức tạp code cấp cao hơn.

## Cache blocking

Nhớ lại từ thảo luận của chúng ta về [cache](#sec-cache-terminology) khái niệm **spatial và temporal locality**: Truy cập bộ nhớ liền kề hoặc gần đây sẽ trung bình nhanh hơn truy cập bộ nhớ không liền kề. Nói chung, chúng ta muốn giảm thiểu cache miss và thực hiện càng nhiều tính toán trên dữ liệu có spatial và temporal locality càng tốt–_trước khi_ các cache block cần được thay thế bởi main memory.

Để làm điều đó, chúng ta tận dụng ý tưởng của **cache blocking**. Cache blocking là một tối ưu hóa chương trình quan trọng cho lập trình viên thực hiện, vì trình biên dịch (`gcc`) không biết ý định của chương trình—chỉ biết các instruction.

:::{note} Ôn lại cache blocking

Ôn lại [cache blocking](#sec-cache-blocking).
:::

## Cờ tối ưu hóa `gcc`

Cho đến nay, chúng ta đã tránh bất kỳ tối ưu hóa trình biên dịch nào bằng cách chỉ định tùy chọn `-O0` cho `gcc`:

```bash
gcc -g3 -std=c11 -Wall -O0 matmul.c run_matmul.c -o run_matmul
```

Chúng ta có thể chỉ định các mức tối ưu hóa khác nhau cho `gcc`. Từ [tài liệu GNU gcc](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html):

* `-O0`: Giảm thời gian biên dịch và làm cho debugging tạo ra kết quả mong đợi. Đây là mặc định (mặc dù xem `-Og` được đề xuất bên dưới).
* `-O1`: Tối ưu hóa. Biên dịch tối ưu hóa mất nhiều thời gian hơn một chút, và nhiều bộ nhớ hơn cho một hàm lớn. Với `-O1`, trình biên dịch cố gắng giảm kích thước code và thời gian thực thi, mà không thực hiện bất kỳ tối ưu hóa nào mất nhiều thời gian biên dịch.
* `-O2`: Tối ưu hóa nhiều hơn. GCC thực hiện gần như tất cả các tối ưu hóa được hỗ trợ không liên quan đến đánh đổi không gian-tốc độ. Tùy chọn này bật tất cả các cờ tối ưu hóa được chỉ định bởi `-O1` và tăng cả thời gian biên dịch và hiệu năng của code được tạo.
* `-O3`: Tối ưu hóa nhiều hơn nữa. `-O3` bật tất cả các tối ưu hóa được chỉ định bởi `-O2`. Các tối ưu hóa này có thể tối ưu hóa với chi phí số lượng instruction hoặc không gian.

:::{warning} `gcc` là chưa đủ!

GCC chỉ có thể tối ưu hóa dựa trên chương trình cấp cao được cung cấp. Nó không biết cách thay đổi "thuật toán" và kết hợp các tối ưu hóa như cache blocking, multithreading, v.v.

Nhiệm vụ của bạn với tư cách là lập trình viên do đó vẫn liên quan đến việc viết code tốt (1) giảm thiểu cache miss, và (2) song song hóa khi có thể.
:::

Chúng tôi khuyến khích bạn xem qua [tài liệu GNU gcc](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html) được liên kết. Chúng tôi đã lấy mẫu một vài tối ưu hóa thú vị bên dưới.

:::{note} Một số tối ưu hóa `-O1`
:class: dropdown

* `-fdelayed-branch`(được bật ở `-O1`, không ở `-Og`): Nếu được hỗ trợ cho máy đích, cố gắng sắp xếp lại instruction để khai thác các slot instruction có sẵn sau các instruction delayed branch.
* `-fcombine-stack-adjustments`: Theo dõi các điều chỉnh stack (push và pop) và tham chiếu bộ nhớ stack và sau đó cố gắng tìm cách kết hợp chúng.
* `-freorder-blocks`: Sắp xếp lại các basic block trong hàm được biên dịch để giảm số lượng branch được thực hiện và cải thiện code locality.
* `-finline-functions-called-once`: Hy vọng tự giải thích.
:::

:::{note} Một số tối ưu hóa `-O2`
:class: dropdown

* `-falign-functions`: Căn chỉnh đầu hàm đến lũy thừa của hai tiếp theo lớn hơn hoặc bằng n, bỏ qua tối đa m-1 byte. Điều này đảm bảo rằng ít nhất m byte đầu tiên của hàm có thể được lấy bởi CPU mà không vượt qua ranh giới căn chỉnh n-byte.
* `-finline-functions`: Xem xét tất cả các hàm để inline, ngay cả khi chúng không được khai báo inline. Trình biên dịch quyết định heuristic hàm nào đáng được tích hợp theo cách này.
* `-foptimize-strlen`: Tối ưu hóa các hàm chuỗi C tiêu chuẩn khác nhau (ví dụ: `strlen`, `strchr` hoặc `strcpy`) ... thành các thay thế nhanh hơn.
* `-foptimize-crc`: Phát hiện các vòng lặp tính CRC (thực hiện chia đa thức dài) và thay thế chúng bằng implementation nhanh hơn.

:::

:::{note} Một số tối ưu hóa `-O3`
:class: dropdown

* `-floop-interchange`: Thực hiện hoán đổi vòng lặp bên ngoài graphite. Cờ này có thể cải thiện hiệu năng cache trên loop nest và cho phép các tối ưu hóa vòng lặp tiếp theo, như vectorization, diễn ra.
* `-floop-unroll-and-jam`: Áp dụng các biến đổi unroll và jam trên các vòng lặp khả thi. Trong một loop nest, điều này unroll vòng lặp ngoài theo một hệ số nào đó và hợp nhất các vòng lặp trong kết quả thành nhiều vòng. Phiên bản unrolling của chúng tôi ([đọc thêm](https://dl.acm.org/doi/10.1145/3721145.3725778)).
:::

Có một tùy chọn debugging tuyệt vời gọi là `-Og` mà bạn nên sử dụng khi có thể. Từ tài liệu:

* `-Og`: Tối ưu hóa trong khi nhớ đến trải nghiệm debugging. `-Og` nên là mức tối ưu hóa được lựa chọn cho chu trình edit-compile-debug tiêu chuẩn, cung cấp sự cân bằng hợp lý giữa tối ưu hóa, biên dịch nhanh và trải nghiệm debugging đặc biệt cho code có chi phí trừu tượng hóa cao. ... `-Og` bật tất cả các cờ tối ưu hóa `-O1` ngoại trừ những cờ được biết là can thiệp rất nhiều vào debugging.


## Tối ưu hóa sớm

Các tối ưu hóa được thảo luận trong phần này hữu ích nhưng không phải lúc nào cũng dẫn đến code tốt.

Người đoạt giải Turing [Don Knuth](https://en.wikipedia.org/wiki/Donald_Knuth) có một câu nói tuyệt vời về những cạm bẫy (và lợi ích!) của lập trình hiệu quả, tốt:[^knuth-vi]

[^knuth-vi]: Donald E. Knuth. 1974. Structured Programming with go to Statements. ACM Comput. Surv. 6, 4 (Dec. 1974), 261–301. https://doi.org/10.1145/356635.356640

> Trí tuệ thông thường được chia sẻ bởi nhiều kỹ sư phần mềm ngày nay kêu gọi bỏ qua hiệu quả trong những việc nhỏ; nhưng tôi tin rằng đây đơn giản là phản ứng thái quá trước những lạm dụng mà họ thấy được thực hiện bởi các lập trình viên khôn vặt, những người không thể debug hoặc bảo trì các chương trình "đã tối ưu hóa" của họ.
> ...
> 
> Không có nghi ngờ gì rằng chén thánh của hiệu quả dẫn đến lạm dụng. Các lập trình viên lãng phí lượng thời gian khổng lồ suy nghĩ về, hoặc lo lắng về, tốc độ của các phần không quan trọng trong chương trình của họ, và những nỗ lực về hiệu quả này thực sự có tác động tiêu cực mạnh khi xem xét debugging và bảo trì. Chúng ta _nên_ quên về những hiệu quả nhỏ, nói, khoảng 97% thời gian: tối ưu hóa sớm là gốc rễ của mọi điều ác.
> 
> Tuy nhiên, chúng ta không nên bỏ lỡ cơ hội trong 3% quan trọng đó. Một lập trình viên giỏi sẽ không bị ru ngủ vào sự tự mãn bởi lý luận như vậy, anh ta sẽ khôn ngoan để xem xét code quan trọng; nhưng chỉ _sau khi_ code đó đã được xác định.

Do đó, chúng tôi khuyến khích các thực hành tốt nhất sau:

* Khi debugging chương trình, biên dịch với `-Og` để bạn có thể debug code của mình. Với nhiều tối ưu hóa hơn, ánh xạ giữa code cấp cao và assembly trở nên mờ hơn, và việc bước qua code trở nên khó hiểu hơn.
* Để loop unrolling và khai báo register cho trình biên dịch.
* Với `gcc`, sử dụng `-O2`. `-O3` thường làm quá nhiều.
* Từ khóa `inline` vẫn hữu ích. Function inlining yêu cầu biết tần suất hàm được đề cập sẽ được gọi.
* Truy cập bộ nhớ là một trong những thứ có giá trị nhất để tối ưu hóa, vì vậy hãy thiết kế thuật toán của bạn với hiểu biết tốt về truy cập cache, và tận dụng cache blocking khi cần.
