---
title: "\"Memory Manager\""
---

(sec-memory-manager-vi)=
## Mục Tiêu Học Tập

* Giải thích, ở mức high-level, vai trò của hệ điều hành trong address translation và xử lý page faults với context switches.
* Định nghĩa demand paging và giải thích trạng thái ban đầu của page tables trong một hệ thống sử dụng demand paging.

::::{note} 🎥 Video Bài Giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/jpMigarDfh4
:width: 100%
:title: "[CS61C FA20] Lecture 29.3 - Virtual Memory I: Memory Manager"
:::

::::

:::{hint} Về Hệ Điều Hành
:label: sec-os-overview-vi

**Hệ điều hành (OS)** có lẽ là phần mềm đơn lẻ lớn nhất trên hệ thống của bạn. Nó tải, quản lý và chạy các chương trình (tức là **processes**), cung cấp

1. Isolation giữa các processes, và
1. Interaction giữa các processes và thế giới bên ngoài qua I/O devices.

Hầu hết chi tiết của hệ điều hành (OS) nằm ngoài phạm vi của course này. Đây là các phần mô tả các chức năng OS chính bạn nên biết:

* [Loader](#sec-loader)
* [Heap Memory Management](#sec-heap-allocator)
* [Context Switches](#sec-context-switch)
* [Virtual Memory Management](#sec-memory-manager-vi)

Chúng tôi hy vọng phiên bản tương lai của course notes này sẽ thảo luận về hệ điều hành chi tiết hơn. Để tìm hiểu thêm về OS, vui lòng xem [CS 61C Spring 2025 slides](https://docs.google.com/presentation/d/1sh0iTDWdZiH3dxVoeOs4Yxb4Kt369x80Sj3Y7Nnluwk/edit?usp=drive_link) và [playlist YouTube CS 61C Fall 2020](https://youtube.com/playlist?list=PLnvUoC1Ghb7ziIlgNnQ24Gb6HBmLQO4T4&si=fJiBnfbzKuOouZ8F).

:::

:::{note} Văn bản từ [phần trước](#sec-memory-hierarchy)
```{embed} #block-hierarchy-management
```

:::

Virtual memory quản lý hai tầng của memory hierarchy được đại diện bởi main memory và disk. "Memory manager" thực hiện translation và quản lý dữ liệu và là sự kết hợp của hardware (trong CPU) và software (OS).

"Memory manager" đảm nhiệm một số trách nhiệm:

1. **Address translation.** Về mặt khái niệm, mỗi process được ánh xạ đến một phần của memory thông qua việc dịch virtual addresses thành physical addresses của nó. Các phần memory được sử dụng bởi một process không nhất thiết phải liền kề; trong thực tế, chúng được xen kẽ và phân tán khắp DRAM.
2. **Protection và isolation.** Mỗi process có phần "riêng tư" dành riêng của memory, được duy trì bởi các ánh xạ địa chỉ được lưu trữ trong page table riêng của nó. Các runtime errors xảy ra trong một process không làm hỏng memory của process khác; một chương trình người dùng bị ngăn không cho xâm phạm memory của OS và do đó làm crash hệ thống.
3. **Quản lý dữ liệu giữa memory và disk.** Disk thường lớn hơn nhiều so với DRAM. Memory manager tạo ảo tưởng về memory lớn hơn bằng cách swap ra các pages được chọn vào disk; các pages như vậy được chọn dựa trên một số metric về locality, ví dụ, most recently used.

## Page Fault Exceptions

Trong CPU, có hardware cho address translation: một [memory management unit](https://en.wikipedia.org/wiki/Memory_management_unit). Hardware unit này chia virtual address thành virtual page number và offset trong page và truy cập page table. Nếu page hiện không ở trong memory, hardware raise một **page fault exception**.[^os-exception]
Khi có page fault exception này, control được chuyển đến **page fault exception handler**—một procedure OS supervisor-level thực hiện các điều sau:

* Khởi tạo transfer giữa memory và disk.
  * Nếu hết memory, trước tiên chọn một page để thay thế trong memory.
  * Nếu cần, ghi outgoing page ra disk.
  * Tải requested page từ disk vào memory.
* Thực hiện một **context switch** để một user process khác có thể sử dụng CPU trong khi disk transfer xảy ra.
* Sau page fault, re-execute instruction.[^os-interrupt]

[^os-exception]: Một **exception** là một OS action gây ra bởi một sự kiện trong quá trình thực thi của current process. Khi một exception được kích hoạt, nó phải được xử lý ngay lập tức bởi OS. Các ví dụ exception bao gồm: illegal instructions, divide by zero, write protection violations (tức là, ghi vào protected page), và page faults. Trong trường hợp cuối, OS page fault exception handler thực hiện context switch. Trong các trường hợp khác, OS kill process.

[^os-interrupt]: Một **interrupt** là một OS action gây ra bởi một sự kiện bên ngoài chương trình đang chạy hiện tại. Khi một interrupt xảy ra, nó là asynchronous với current process, nghĩa là nó không cần được xử lý, nhưng nên được xử lý sớm. Các ví dụ exception bao gồm: nhấn phím, disk I/O. Một page fault kích hoạt một **exception**; ở mức high-level, OS đặt một timer vào khoảng một ngàn cycles và thực hiện context switch. Hết hạn timer kích hoạt một **interrupt**, trong đó context switch được thực hiện để switch back về original process để re-execute instruction.

:::{warning} Page faults cực kỳ đắt đỏ!

Khi có page fault, process không thể tiếp tục cho đến khi memory access hoàn thành. Nếu physical page không ở trong memory, page phải được fetch từ disk trước và tải vào memory (và page table phải được cập nhật), và _cuối cùng_ instruction có thể được re-execute để hoàn thành memory access thành công. Chi phí (thời gian) của disk access [^jim-gray] có nghĩa là page faults cực kỳ đắt đỏ—vào khoảng một triệu cycles.

**Context switches** khấu hao chi phí của page faults qua tất cả processes. Để giữ CPU bận, OS thực hiện context switch và chạy process khác—trong khi original process kích hoạt page fault "chờ". Sau đó, khi page trong câu hỏi cuối cùng được tải vào memory, OS thực hiện context switch khác quay lại original process.
:::

(sec-context-switch-process-vi)=
### Process Context Switches

Trước đó, chúng ta đã mô tả [_thread_ context switches](#sec-context-switch). Để switch giữa _processes_, cập nhật state như sau:

* Lưu state của outgoing process: register values, program counter, [page table base register](#block-ptbr), stack pointer, v.v.
* Tải state của incoming process.
* **Cập nhật virtual memory space đến incoming process.** Làm điều này bằng cách invalidating memory caches và [translation lookaside buffer](#block-tlb-flush).

Chúng ta không làm cái cuối này với thread context switches, vì các threads từ cùng process chia sẻ cùng virtual address space.

(sec-demand-paging-vi)=
## Demand Paging

Như đã đề cập trong [phần trước](#sec-loader), OS cũng thực hiện phần **load** của [CALL](#sec-call)—có nghĩa là, OS tải một chương trình vào một virtual address space mới và chạy nó. Khi bắt đầu process mới này, memory footprint của nó là gì? Dù thế nào, OS phải cấp phát đủ không gian trong memory cho một page table mới cho process này. Nhưng còn memory pages tương ứng với data và instructions thì sao?

Preloading nhiều pages cho mỗi process mới là lãng phí. Ví dụ, với các chương trình nhỏ như "Hello World", hầu hết pages không bao giờ được sử dụng, nên cấp phát toàn bộ virtual address space vào memory lúc khởi động (tức là, gán mỗi virtual page cho một physical page trong memory) có vẻ vô nghĩa.

Trong một hệ thống sử dụng **demand paging**,[^demand-paging] một process bắt đầu thực thi mà không có pages nào của nó trong physical memory. Nói cách khác, tất cả page table entries của nó đều invalid. Sau đó, khi một page thực sự được yêu cầu, tải page từ disk vào memory.

:::{figure} images/demand-paging.png
:label: fig-demand-paging-vi
:width: 100%
Abstraction VM của chúng ta cho phép một chương trình sử dụng toàn bộ virtual address space, nhưng một số chương trình chỉ sử dụng một lượng memory nhỏ. **Demand paging** có nghĩa là các processes mới có page tables bắt đầu với các entries đều invalid.
:::

Demand paging ngăn over-allocating memory cho một process (và do đó hỗ trợ chạy nhiều processes trên một lượng memory hạn chế), nhưng startup cost cao cho các processes mới.

[^demand-paging]: Đọc thêm trên Wikipedia về [demand paging](https://en.wikipedia.org/wiki/Demand_paging) và counterpart của nó, [anticipatory paging](https://en.wikipedia.org/wiki/Memory_paging#Anticipatory_paging).

[^jim-gray]: [Hình ảnh tương tự](#fig-3-locality) của Jim Gray để tham khảo.
