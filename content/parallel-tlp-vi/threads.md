---
title: Thread
---

(sec-threads-vi)=
## Mục Tiêu Học Tập

- Định nghĩa thread, chương trình và tiến trình (process).
- Phân biệt giữa software thread và hardware thread.
- Giải thích cách (và tại sao!) hệ điều hành thực hiện context switch.
- Giải thích ở mức cao cách các bộ xử lý đơn core có thể chạy các chương trình đa luồng, và cách các bộ xử lý multicore có thể tăng tốc thực thi các chương trình như vậy.

::::{note .dropdown} 🎥 Video Bài Giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 33.3 - Thread-Level Parallelism I: Threads\""} https://www.youtube.com/embed/86m2GDIlcxA
:::
::::

Một **thread** (viết tắt của **luồng thực thi** - thread of execution) là một luồng lệnh đơn. Một **tiến trình** (process) là một thể hiện của một chương trình đang chạy. Một tiến trình được tạo thành từ việc thực thi của một thread đơn, hoặc nhiều thread, thực thi **đồng thời** (concurrently).

Thread là cách dễ dàng để mô tả/suy nghĩ về song song, nhưng việc triển khai của chúng khá phức tạp và nằm ngoài phạm vi của khóa học này. Tuy nhiên, chúng tôi mô tả một số chi tiết sẽ giúp bạn hiểu **mô hình thực thi thread**.

## Mô hình thực thi thread

(sec-thread-state-vi)=
### Trạng thái thread

Mỗi thread duy trì trạng thái như được hiển thị trong @fig-single-multi-thread-vi:

- Giá trị của các thanh ghi riêng (bao gồm con trỏ stack)
- Giá trị của bộ đếm chương trình (PC) riêng
- Bộ nhớ chia sẻ (heap, biến toàn cục) với các thread khác

:::{figure #fig-single-multi-thread-vi width="90%" alt="\"Sơ đồ tiến trình so sánh song song: hộp tiến trình bên trái chứa một luồng thực thi với một stack đơn và ngữ cảnh thanh ghi; hộp tiến trình bên phải chứa nhiều thread, mỗi thread có vùng con trỏ stack riêng nhưng chia sẻ các segment code và heap. Chú thích làm nổi bật những gì được nhân đôi so với chia sẻ.\""} images/single-v-multi-thread.png
Tiến trình đơn luồng vs. tiến trình đa luồng.
:::

### Mô Hình Fork-Join

Chúng ta giả định rằng các tiến trình đa luồng chạy sử dụng **mô hình fork-join** trong @fig-fork-join-vi:

:::{figure #fig-fork-join-vi width="100%" alt="\"Dòng thời gian fork-join: một main thread tiến hành tuần tự, sau đó một điểm fork tỏa ra thành nhiều segment con song song thực thi đồng thời, mỗi segment có khoảng thời gian được gắn nhãn riêng, trước khi một rào cản join đồng bộ hóa lại tất cả các đường trở về một tiếp tục đơn lẻ trên main thread. Các đường đồng bộ hóa dọc đánh dấu các sự kiện fork và join.\""} images/fork-join-model.png
Mô hình fork-join theo thời gian với nhiều tác vụ song song từ main thread. **Trên**: Parallel Task I được tạo thành từ các thread đồng thời A, B, C; Task II được tạo thành từ A, B, C, và D; Task III được tạo thành từ A, B. **Dưới**: Main Thread fork thành ba thread cho Parallel Task I, sau đó join, sau đó fork thành bốn thread cho Parallel Task II, sau đó join, sau đó fork thành hai thread cho Parallel Task III, sau đó join và kết thúc thực thi.
:::

- "Main thread" thực thi tuần tự cho đến vùng tác vụ song song đầu tiên.
- **Fork**: Khi vùng tác vụ song song đầu tiên được gặp, main thread sau đó tạo một nhóm các subthread song song, thực thi cho đến khi hoàn thành.
- **Join**: Khi các subthread hoàn thành vùng tác vụ song song của chúng, chúng đồng bộ hóa và kết thúc, chỉ để lại main thread. Main thread sau đó thực thi tuần tự cho đến khi cần fork một vùng tác vụ song song khác.

::::{warning} Chương trình đa luồng có thể chạy trên cả hệ thống đơn core _và_ multicore!
Một thread đơn giản là một luồng lệnh đơn phải được thực thi tuần tự để thực hiện một số tác vụ. Cho đến bây giờ, chúng ta đã gọi đây là "chương trình" hoặc "tiến trình." Với định nghĩa trên, do đó có thể thực thi một chương trình đa luồng trên **cả kiến trúc multicore và đơn core.**

Xem lại thuật ngữ từ [phần trước](#sec-flynns-taxonomy):

:::{embed} #tab-hw-sw-parallelism
:::

Thread cho phép thực thi **đồng thời** (concurrent) các phần khác nhau của một tiến trình. Hệ thống multicore cho phép thực thi **song song** (parallel) nhiều thread.
::::

## Cảnh Báo về Thread

Từ Giáo sư Danh dự UC Berkeley Edward Lee:

> Mặc dù thread dường như là một bước nhỏ từ tính toán tuần tự, trên thực tế, chúng đại diện cho một bước nhảy vọt lớn. Chúng loại bỏ các thuộc tính thiết yếu và hấp dẫn nhất của tính toán tuần tự: khả năng hiểu, khả năng dự đoán và tính xác định. Thread, như một mô hình tính toán, có tính không xác định rất cao, và công việc của lập trình viên trở thành việc cắt tỉa sự không xác định đó.
>
> -- "The Problem with Threads." Edward Lee[^lee]

[^lee]: Edward A. Lee. "The Problem with Threads."
    [Technical Report No. UCB/EECS-2006-1](http://www.eecs.berkeley.edu/Pubs/TechRpts/2006/EECS-2006-1.html). Tháng 1 năm 2006.
    Xem thêm: _Computer_ 39, 5 (Tháng 5 năm 2006), 33–42. [DOI](https://doi.org/10.1109/MC.2006.180)

Như chúng ta sẽ thấy trong vài phần tiếp theo, lập trình mức thread là **khó**.

## Thực Thi Thread trên Phần Cứng

Chúng tôi rất xin lỗi,[^note-terminology] nhưng chúng tôi sẽ giới thiệu thêm một bộ thuật ngữ để mô tả cách threading hoạt động trong phần cứng:

- Một **software thread** là một trong các thread tạo thành một tiến trình đa luồng. Khi chúng ta nói một cách thông thường "thread," chúng ta thường đề cập đến software thread.
- Mỗi core cung cấp một (hoặc nhiều) **hardware thread** đang tích cực thực thi lệnh.
- Một **active thread** là một software thread hiện đang được ánh xạ tới một hardware thread và đang thực thi. Tất cả các software thread không active đều chờ cho đến khi chúng có thể thực thi.

[^note-terminology]: Từ [phần trước](#sec-flynns-taxonomy): "Vì sự thay đổi đột ngột trong thiết kế bộ xử lý hướng tới song song, có RẤT NHIỀU thuật ngữ liên quan chặt chẽ khi nói đến song song."

Một chương trình đặc biệt gọi là **Hệ Điều Hành** "ghép kênh"[^multiplex] nhiều software thread vào các hardware thread có sẵn. Với sự trợ giúp của OS, một CPU đơn core có thể thực thi "đồng thời" nhiều thread bằng cách chia sẻ thời gian bộ xử lý giữa các thread, như được hiển thị trong @fig-process-v-time-threads-vi.

[^multiplex]: **Ghép kênh** (multiplex) có nghĩa là kết hợp nhiều kênh thành một kênh chia sẻ (ví dụ: [MUX](#sec-mux)). Trong trường hợp này, hãy nghĩ về ghép kênh như một cách mà nhiều software thread có thể "chia sẻ thời gian" cùng một hardware thread.

:::{figure #fig-process-v-time-threads-vi width="40%" alt="\"Dòng thời gian xếp chồng so sánh một tiến trình chứa một thread đơn với một tiến trình khác được mở rộng thành nhiều luồng điều khiển. Các đường thời gian dọc hiển thị các bộ đếm chương trình tiến triển; phiên bản đa luồng nhân đôi các track con trỏ lệnh hoặc hiển thị các burst đồng thời bên trong một không gian địa chỉ.\""} images/process-v-time-threads.png
Tiến trình theo thời gian khi thực thi nhiều thread trên CPU đơn core.
:::

(sec-context-switch-vi)=
## Hệ Điều Hành: Chuyển Đổi Ngữ Cảnh Thread (Context Switch)

:::{embed} #sec-os-overview
:::

Trên hầu hết các máy tính hiện đại, số lượng active thread lớn hơn nhiều so với số lượng core có sẵn, vì vậy hầu hết các (software) thread đều nhàn rỗi tại bất kỳ thời điểm nào. Hệ điều hành chịu trách nhiệm (trong số các tác vụ khác) quản lý thread nào được chạy trên CPU nào thông qua một quá trình gọi là **chuyển đổi ngữ cảnh** (context switching).

Hệ điều hành thực hiện **thread context switch** vì hai lý do chính:

- Chuyển đổi các thread bị chặn (ví dụ: cache miss, nhập liệu người dùng, truy cập mạng, truy cập đĩa). Hệ điều hành chuyển sang thread khác để tránh làm chậm CPU trong một khoảng thời gian dài.
- Timer (ví dụ: chuyển active thread mỗi 1 ms). Hệ điều hành chuyển sang thread khác để cho phép nhiều thread thực thi đồng thời, ngay cả khi hardware thread bị giới hạn.

:::{note} Hệ điều hành cho phép đồng thời thread
Hệ điều hành sử dụng context switching để tạo ảo giác về nhiều thread active, thực thi đồng thời.
:::

Để chuyển sang một thread khác trong tiến trình, hệ điều hành thực hiện như sau:

1. Loại bỏ software thread cũ khỏi hardware thread bằng cách ngắt việc thực thi của nó. Lưu trạng thái của software thread cũ, ví dụ: giá trị thanh ghi (bao gồm giá trị PC) và con trỏ stack vào bộ nhớ. Vì các thread trong cùng một tiến trình chia sẻ bộ nhớ, chúng ta giữ lại bất kỳ bảng bộ nhớ nào.[^vm]
2. Bắt đầu thực thi một software thread khác. Tải trạng thái của nó vào các thanh ghi của hardware thread (bao gồm giá trị PC của thread). Sau đó, chạy hardware thread bằng cách đọc giá trị của PC (là địa chỉ của lệnh tiếp theo của thread mới active).

[^vm]: Chúng tôi sử dụng thuật ngữ "bảng bộ nhớ" một cách thông thường ở đây để chỉ tất cả thông tin bổ sung để tăng tốc truy cập bộ nhớ cần thiết cho tiến trình cụ thể này. Chúng tôi có nghĩa là cache và [bảng trang bộ nhớ ảo](#sec-virtual-memory).

Hệ điều hành cũng có thể thực hiện context switch để ghép kênh các tiến trình khác nhau. Chúng tôi để mô tả context switch tiến trình cho [phần sau](#sec-context-switch-process)

## Đa Luồng Phần Cứng (Hardware Multithreading)

Cho đến bây giờ chúng ta đã duy trì rằng **một core** có **một hardware thread** chạy trên nó. Một số kiến trúc có thể hỗ trợ **hardware multithreading** (đa luồng phần cứng)—khi chúng ta chạy _nhiều hardware thread_ trên cùng một core.

- **Logical CPU** (CPU logic): Thực tế là số lượng hardware thread.
- **Physical CPU** (CPU vật lý) là số lượng thực sự của hardware core, trong đó mỗi core có thể có nhiều logical CPU do multithreading.

Chip Intel sử dụng hardware multithreading[^intel], trong khi nhiều chip Apple hiện đại thì không. Lệnh `lscpu` bên dưới[^hive-lscpu] chạy trên máy hive của khóa học cho chúng ta biết rằng chúng ta có sáu physical core và hai thread mỗi core với tổng cộng 12 logical CPU.

```{code #code-hive-lscpu-vi} bash
$ lscpu
CPU(s):                   12
  On-line CPU(s) list:    0-11
Vendor ID:                GenuineIntel
  Model name:             Intel(R) Core(TM) 
                          i7-8700T CPU @ 2.40GHz
    CPU family:           6
    Model:                158
    Thread(s) per core:   2
    Core(s) per socket:   6
    Socket(s):            1
```

[^intel]: Intel sử dụng thêm một thuật ngữ khác để mô tả hardware multithreading: hyperthreading. Woo thuật ngữ!!

[^hive-lscpu]: `lscpu` cũng liệt kê các extension có sẵn trên máy này: `pu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp lm constant_tsc art arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc cpuid aperfmperf pni pclmulqdq dtes64 monitor ds_cpl vmx smx est tm2 ssse3 sdbg fma cx16 xtpr pdcm pcid sse4_1 sse4_2 x2a pic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm abm 3dnowprefetch cpuid_fault epb pti ssbd ibrs ibpb stibp tpr_shadow flexpriority ept vpid ept_ad fsgsbase tsc_adjust bmi1 avx2 smep bmi2 erms invpcid mpx rdseed adx smap clflushopt intel_pt xsaveopt xsavec xgetbv1 xsaves dtherm ida arat pln pts hwp hwp_notify hwp_act_window hwp_epp vnmimd_clear flush_l1d arch_capabilities ibpb_exit_to_user`

:::{warning} Hardware multithreading nằm ngoài phạm vi
Hardware multithreading nằm ngoài phạm vi của khóa học này. Chỉ cần biết rằng nó tồn tại để bạn có thể hiểu thông số kỹ thuật của máy tính của mình. Xem video bài giảng để biết thêm thông tin.
:::

::::{note .dropdown} 🎥 Video Bài Giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 33.4 - Thread-Level Parallelism I: Multithreading\""} https://www.youtube.com/embed/_ZL8Z81yI5w
:::
::::

Tóm tắt—mô hình hardware multithreading nằm trong @fig-hardware-multithreading-vi. Ở đây, mỗi core có thể chạy nhiều thread cùng lúc. Hai hardware thread chia sẻ tài nguyên như cache, đơn vị ALU, v.v., nhưng có trạng thái riêng biệt (PC, thanh ghi, v.v.) Thiết kế này tận dụng "Định Luật Moore" vì transistor rất nhiều.

:::{figure #fig-hardware-multithreading-vi width="70%" alt="\"Sơ đồ khối của một core phơi bày nhiều ngữ cảnh hardware thread với các PC và tệp thanh ghi riêng biệt trong khi chia sẻ các đơn vị thực thi và cache, minh họa sự chồng chéo kiểu simultaneous multithreading hoặc hyper-threading.\""} images/hardware-multithreading.png
Hardware multithreading: nhiều thread _active_ trong cùng một bộ xử lý.
:::

Hardware multithreading giảm overhead của context switch. Khi hardware thread active gặp cache miss, hardware thread khác có thể được swap vào nhanh chóng và chạy cho đến khi dữ liệu cho hardware thread ban đầu có sẵn.
