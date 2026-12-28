---
title: Kiến Trúc MIMD
---

(sec-mimd-vi)=
## Mục Tiêu Học Tập

- Nhận biết các thành phần chính của bộ xử lý multicore: các core thực thi luồng lệnh độc lập nhưng chia sẻ bộ nhớ.
- Biết rằng trong bộ xử lý multicore, các core có cache L1/L2 riêng biệt nhưng thường chia sẻ cache L3.
- Đưa ra các ví dụ về các hệ thống tính toán song song khác nhau, ví dụ: multicore, datacenter, siêu máy tính.

::::{note .dropdown} 🎥 Video Bài Giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 33.1 - Thread-Level Parallelism I: Parallel Computer Architectures\""} https://www.youtube.com/embed/iPRzpX4MKj8
:::
::::

::::{note .dropdown} 🎥 Video Bài Giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 33.2 - Thread-Level Parallelism I: Multicore\""} https://www.youtube.com/embed/Fern5BEcdlg
:::
::::

Một trong những mục tiêu của khóa học này là dạy bạn cách lập trình máy tính đủ tốt để tăng hiệu năng. Chúng tôi khuyến nghị xem lại [Quy Luật Sắt của Hiệu Năng Bộ Xử Lý](#sec-iron-law), trong đó xác định các thành phần khác nhau để giảm thời gian thực thi chương trình:

:::{embed} #eq-iron-law
:::

Để cải thiện hiệu năng, chúng ta có thể thiết kế kiến trúc như sau:

1. **Tăng tần số xung nhịp**, $ f_s $, từ đó giảm thời gian mỗi chu kỳ. Nếu bạn là một kỹ sư máy tính xây dựng hệ thống, điều đầu tiên bạn có thể làm để tăng hiệu năng là thay đổi "nhịp tim" bằng cách tăng tốc độ xung nhịp.

   Với công nghệ ngày nay, chúng ta đã đạt đến mức tối đa thực tế—khoảng 5GHz cho máy tính đa năng. Chúng ta về cơ bản đã dừng lại ở đó vì tản nhiệt công suất và **bức tường công suất** (power wall), tức là chúng ta đơn giản không thể giữ các chip này đủ mát để chạy nhanh hơn nhiều. Xem @fig-moores-multicore.

2. **Giảm CPI**, hoặc số chu kỳ mỗi lệnh. Vì chúng ta không thể tăng tốc độ hoàn thành các lệnh đơn lẻ, chúng ta xem xét việc hoàn thành nhiều lệnh trong cùng một chu kỳ. Chúng ta đã thảo luận ngắn gọn về **song song mức lệnh** (instruction-level parallelism)[^ilp]; trong đơn vị này, chúng ta cũng đã giới thiệu [kiến trúc SIMD](#sec-simd), nơi một lệnh hoạt động trên nhiều luồng dữ liệu. SIMD có thể được xem như một cách hoàn thành nhiều lệnh trong một chu kỳ.

3. **Thực hiện nhiều tác vụ đồng thời**. Ngoài quy luật sắt, chúng ta có thể tận dụng **nhiều CPU** để thực thi các tác vụ liên quan hoặc không liên quan (xem [bên dưới](#sec-task-plp-vi)).

4. **Làm tất cả những điều trên**: Tần số xung nhịp cao, SIMD, và nhiều tác vụ song song.

[^ilp]: Kiến trúc ILP: [Bộ xử lý superscalar](#sec-superscalar) có CPI < 1. Pipelining sẽ không tăng CPI nhưng sẽ tăng đáng kể tốc độ xung nhịp.

:::{figure #fig-moores-multicore-vi width="100%" alt="\"Biểu đồ chuỗi thời gian nhiều đường có tiêu đề 50 Năm Dữ Liệu Vi Xử Lý so sánh số lượng transistor, hiệu năng đơn luồng, tần số xung nhịp và số lượng core qua các thập kỷ, nguồn từ dữ liệu xu hướng vi xử lý của Karl Rupp.\""} images/moores-multicore.png
50 Năm Dữ Liệu Vi Xử Lý. Nguồn: [Karl Rupp: 42 Years of Microprocessor Trend Data](https://www.karlrupp.net/2018/02/42-years-of-microprocessor-trend-data/), 2018. [GitHub source](https://github.com/karlrupp/microprocessor-trend-data/tree/master/50yrs).
:::

Trong phần này, chúng ta thảo luận cách chia một chương trình đơn lẻ và dữ liệu của nó thành không gian song song. Chúng tôi giới thiệu hai khái niệm liên quan chặt chẽ:

- (Phần này) Các hệ thống **Multicore**, nơi một hệ thống có nhiều bộ xử lý (tức là **core**) có thể chạy đồng thời; và
- (Phần tiếp theo) **Nhiều thread**, tức là nơi một chương trình có nhiều luồng lệnh có thể chạy đồng thời.

Đừng vội vàng. Hãy tập trung vào **phần cứng** trước: multicore.

:::{embed} #fig-great-idea-new-school
:::

## Bộ Xử Lý Multicore

Trong khóa học này, chúng ta sẽ tập trung vào **máy multicore** có trong điện thoại, đồng hồ và máy tính của chúng ta. Một **bộ xử lý multicore** chứa nhiều bộ xử lý ("**core**") trong một mạch tích hợp đơn. Chip Apple A14 được sử dụng trong iPad và iPhone vào đầu những năm 2020 là một hệ thống multicore như vậy. Trong hình bên dưới, chúng ta thấy mỗi core được gắn nhãn là CPU (đơn vị xử lý trung tâm).

:::{embed} #fig-apple-a14
:::

(sec-task-plp-vi)=
### Các trường hợp sử dụng bộ xử lý multicore

Có hai cách sử dụng phổ biến của bộ xử lý multicore:

- **Phân chia công việc** của một tác vụ đơn lẻ giữa nhiều core. Ví dụ, mỗi core thực hiện một phần của phép nhân ma trận lớn. Chúng ta tập trung vào ứng dụng này trong khóa học này.
- **Song song mức job**, nơi các core làm việc trên các vấn đề không liên quan và có ít hoặc không có giao tiếp giữa các tiến trình chạy trên các core khác nhau. Ví dụ, các yêu cầu web HTTP được phân phối qua các core khác nhau, và một core chạy Google Slides trong khi core khác chạy Twitch.[^cs162]

[^cs162]: Để khám phá song song mức job (còn được gọi là **song song mức tiến trình**), hãy xem khóa học Hệ Điều Hành bậc cao của chúng tôi.

(sec-multiprocessor-vi)=
### Mô Hình Thực Thi Multicore

Có hai thành phần trong **mô hình thực thi multicore** (đôi khi được gọi là mô hình thực thi multiprocessor):

1. Mỗi bộ xử lý (core) thực thi một **luồng lệnh**, hoặc **thread**, độc lập với các bộ xử lý (core) khác. Chúng ta thảo luận về thread trong [phần sau](#sec-threads-vi).

   - Mỗi core có datapath riêng: PC, thanh ghi, ALU, v.v.
   - Mỗi core có bộ cache cấp cao riêng: cache L1 và L2.

2. **Mô hình bộ nhớ chia sẻ** (shared memory model): Tất cả các bộ xử lý (core) truy cập cùng một bộ nhớ chia sẻ. Chúng ta thảo luận về cache coherency trong [phần sau](#sec-cache-coherency-vi).

   - Tất cả các core chia sẻ bộ nhớ chính (DRAM) và đôi khi cache L3.
   - Ưu điểm: Các bộ xử lý (core) có thể phối hợp và giao tiếp bằng cách lưu trữ vào/tải từ các vị trí chung trong bộ nhớ chia sẻ. Cũng có thể chỉ có một đơn vị DRAM trên chip.
   - Nhược điểm: Giao tiếp giữa các bộ xử lý phải sử dụng phương tiện DRAM chậm hơn; nhớ lại [phép loại suy độ trễ](#fig-3-locality) của chúng ta, nút thắt cổ chai này giống như "đi đến Sacramento" trên mỗi giao tiếp liên core. Đồng bộ hóa giữa các core[^synchronization] áp đặt một số tuần tự hóa thực thi, và [Định Luật Amdahl](#sec-amdahls-law) cuối cùng sẽ là sự sụp đổ của bất kỳ hiệu năng multicore nào.

[^synchronization]: Đồng bộ hóa là khi nhiều luồng thực thi (thường trên các core khác nhau) cố gắng phối hợp cách đọc/ghi vào cùng một vị trí cùng lúc. Như chúng ta sẽ thấy trong [phần sau](#sec-data-race-vi), đồng bộ hóa áp đặt một số tuần tự hóa thực thi.

[^multicore-terminology]: (Chú thích chi tiết) Một vi xử lý là một bộ xử lý trên một mạch tích hợp đơn. Một multiprocessor là mô hình thực thi được mô tả [ở trên](#sec-multiprocessor-vi). Do đó, một **bộ xử lý multicore** thực sự nên được gọi là "vi xử lý multiprocessor", nhưng ngày nay hầu hết mọi người sử dụng thuật ngữ trước vì thuật ngữ sau có sự trùng lặp tên. Tại sao thuật ngữ multiprocessor lại khó hiểu như vậy? Bởi vì nhiều ý tưởng liên quan cho xử lý song song được theo đuổi đồng thời, và tất cả chúng hiện đang được sử dụng.

Mô hình này được minh họa trong @fig-multicore-model-vi. Processor 0 và Processor 1 là hai core trong bộ xử lý multicore hai core này.

:::{figure #fig-multicore-model-vi width="90%" alt="\"Cái nhìn gần hơn về sơ đồ bố trí bộ xử lý multicore: hai hoặc nhiều core được gắn nhãn, cache L1 riêng, cache cấp cuối chia sẻ hoặc tác nhân hệ thống, và các miền xung nhịp hoặc nguồn điện như các hộp đơn giản hóa. Các đường giao tiếp liên core minh họa các hardware thread chia sẻ silicon so với các chip riêng biệt.\""} images/multicore-model.png
Mô hình thực thi bộ xử lý multicore áp đặt mô hình bộ nhớ chia sẻ.
:::

:::{note .dropdown} Hiển thị Giải Thích @fig-multicore-model-vi
- Mỗi core có datapath riêng, cùng với đơn vị điều khiển riêng, bộ đếm chương trình riêng và tệp thanh ghi riêng. Do đó, mỗi core có thể hoạt động hoàn toàn tự chủ; một core có thể thực hiện `add` trong khi core khác thực hiện lệnh `sub` sử dụng các thanh ghi hoàn toàn riêng biệt.
- Hai core truy cập cùng một bộ nhớ (tức là chúng ta không tăng gấp đôi yêu cầu phần cứng bộ nhớ).[^vm] Đây là **mô hình bộ nhớ chia sẻ.**
- Hai core cũng truy cập cùng một giao diện I/O.

[^vm]: Chúng tôi không minh họa cache trong @fig-multicore-model-vi, nhưng mỗi core sẽ có cache L1 và L2 riêng. Chúng ta thảo luận về [bộ nhớ ảo](#sec-virtual-memory) trong phần sau.
:::

Chương này khám phá thiết kế của hệ thống multicore:

1. Nên hỗ trợ bao nhiêu bộ xử lý (core) trong multiprocessor này?

   - Phụ thuộc vào khối lượng công việc mục tiêu.
   - Hầu hết các hệ thống: Nhiều "core đơn tốt nhất có sẵn trong giới hạn"
   - Các hệ thống quan trọng về năng lượng (ví dụ: điện thoại): "một số core đơn tốt nhất có sẵn" và "một số core đơn tiết kiệm năng lượng nhất", cả hai trên cùng một chip. Chip Apple M4 cho MacBook 2026 được thiết kế theo cách này:[^apple-m4]

   ```{code} bash
   $ sysctl -a | grep "physicalcpu:"
   hw.perflevel0.physicalcpu: 4
   hw.perflevel1.physicalcpu: 6
   hw.physicalcpu: 10
   ```

2. Các bộ xử lý (core) khác nhau chia sẻ dữ liệu như thế nào? Qua multiprocessor bộ nhớ chia sẻ, như đã thảo luận [ở trên](#sec-multiprocessor-vi).

3. Các bộ xử lý (core) khác nhau phối hợp/giao tiếp như thế nào? Chúng ta sẽ thảo luận thêm khi chúng ta đề cập đến [đồng bộ hóa](#sec-locks-vi). Ở mức cao:

   - Các biến chia sẻ trong bộ nhớ và các lệnh load/store
   - Truy cập phối hợp vào dữ liệu chia sẻ thông qua các primitive đồng bộ hóa (ví dụ: lock) giới hạn truy cập cho một bộ xử lý tại một thời điểm

[^apple-m4]: Đọc thêm về các core hiệu năng và tiết kiệm của Apple trên [Wikipedia](https://en.wikipedia.org/wiki/Apple_M4) và thông cáo báo chí Apple 2024, ["Apple introduces M4 Pro and M4 Max"](https://www.apple.com/newsroom/2024/10/apple-introduces-m4-pro-and-m4-max/).

## Các Hệ Thống Tính Toán Song Song Khác

Song song tồn tại ở các quy mô khác nhau—ngoài các hệ thống multicore mà chúng ta thảo luận trong khóa học này.

Trong lịch sử, **các hệ thống tính toán song song** chủ yếu đề cập đến **các hệ thống tính toán phân tán** nơi nhiều máy được nối dây qua Ethernet để làm việc trên các phần của một công việc đã được chia trước. Ngày nay, các hệ thống tính toán phân tán đề cập đến **siêu máy tính** và **trung tâm dữ liệu** (datacenter). Loại trước là các rack server khổng lồ được tìm thấy trong các phòng thí nghiệm quốc gia và xử lý dữ liệu dấu phẩy động cho mô phỏng khí hậu, mạng nơ-ron và nhiều hơn nữa.[^savio] Loại sau là các hệ thống cung cấp năng lượng cho các framework điện toán đám mây của chúng ta ngày nay.

[^savio]: Đọc về [siêu máy tính Savio](https://research-it.berkeley.edu/services-projects/high-performance-computing-savio) tại UC Berkeley.

:::{figure #fig-datacenter-google-vi width="80%" alt="\"Bức ảnh nội thất rộng của lối đi trung tâm dữ liệu Google với các hàng rack server, khay cáp và đèn trần ở Council Bluffs, Iowa.\""} images/datacenter-google.jpg
Trung tâm dữ liệu Google, ở Council Bluffs, Iowa. [Google Europe Blog 2012](https://europe.googleblog.com/2012/10/googles-data-centres-inside-look.html), [Data Center Photo Gallery](https://datacenters.google/discover-more/photo-gallery/).
:::

Để tìm hiểu thêm về **tính toán quy mô kho hàng** (warehouse-scale computing), hãy xem các bài giảng bonus trong khóa học này.
