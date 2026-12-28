---
title: Trình quản lý bộ nhớ
---

(sec-memory-manager-vi)=
## Mục Tiêu Học Tập

- Giải thích ở mức tổng quan vai trò của hệ điều hành trong việc dịch địa chỉ (address translation) và xử lý page fault với context switch.
- Định nghĩa demand paging và giải thích trạng thái ban đầu của page table trong một hệ thống sử dụng demand paging.

::::{note .dropdown} 🎥 Video Bài Giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 29.3 - Virtual Memory I: Memory Manager\""} https://www.youtube.com/embed/jpMigarDfh4
:::
::::

:::{hint #sec-os-overview-vi} Về Hệ Điều Hành
**Hệ điều hành (OS)** có lẽ là phần mềm đơn lẻ lớn nhất trên hệ thống của bạn. Nó tải, quản lý và chạy các chương trình (tức là các **tiến trình - process**), cung cấp:

1. **Cô lập** giữa các tiến trình, và
2. **Tương tác** giữa các tiến trình và thế giới bên ngoài qua các thiết bị I/O.

Hầu hết chi tiết của hệ điều hành nằm ngoài phạm vi của khóa học này. Đây là các phần mô tả các chức năng OS chính bạn nên biết:

- [Loader](#sec-loader)
- [Quản lý bộ nhớ Heap](#sec-heap-allocator)
- [Context Switch](#sec-context-switch)
- [Quản lý bộ nhớ ảo](#sec-memory-manager-vi)

Chúng tôi hy vọng phiên bản tương lai của course notes này sẽ thảo luận về hệ điều hành chi tiết hơn. Để tìm hiểu thêm về OS, vui lòng xem [CS 61C Spring 2025 slides](https://docs.google.com/presentation/d/1sh0iTDWdZiH3dxVoeOs4Yxb4Kt369x80Sj3Y7Nnluwk/edit?usp=drive_link) và [playlist YouTube CS 61C Fall 2020](https://youtube.com/playlist?list=PLnvUoC1Ghb7ziIlgNnQ24Gb6HBmLQO4T4\&si=fJiBnfbzKuOouZ8F).
:::

::::{note} Văn bản từ [phần trước](#sec-memory-hierarchy)
:::{embed} #block-hierarchy-management
:::
::::

Bộ nhớ ảo (virtual memory) quản lý hai tầng của memory hierarchy: main memory và disk. "Trình quản lý bộ nhớ" (memory manager) thực hiện việc dịch địa chỉ và quản lý dữ liệu — đây là sự kết hợp của phần cứng (trong CPU) và phần mềm (OS).

"Trình quản lý bộ nhớ" đảm nhiệm các trách nhiệm sau:

1. **Dịch địa chỉ (Address translation).** Về mặt khái niệm, mỗi tiến trình được ánh xạ đến một phần của bộ nhớ thông qua việc dịch địa chỉ ảo (virtual address) thành địa chỉ vật lý (physical address). Các phần bộ nhớ được sử dụng bởi một tiến trình không nhất thiết phải liền kề; trong thực tế, chúng được xen kẽ và phân tán khắp DRAM.

2. **Bảo vệ và cô lập (Protection và isolation).** Mỗi tiến trình có phần bộ nhớ "riêng tư" dành riêng, được duy trì bởi các ánh xạ địa chỉ trong page table riêng của nó. Các lỗi runtime xảy ra trong một tiến trình không làm hỏng bộ nhớ của tiến trình khác; chương trình người dùng bị ngăn không cho xâm phạm bộ nhớ của OS, từ đó tránh làm crash hệ thống.

3. **Quản lý dữ liệu giữa bộ nhớ và đĩa.** Đĩa thường lớn hơn nhiều so với DRAM. Trình quản lý bộ nhớ tạo ảo tưởng về bộ nhớ lớn hơn bằng cách swap các page được chọn ra đĩa; các page này được chọn dựa trên một metric về locality, ví dụ: most recently used (ít được sử dụng gần đây nhất).

## Page Fault Exception

Trong CPU có phần cứng cho việc dịch địa chỉ: [memory management unit](https://en.wikipedia.org/wiki/Memory_management_unit). Đơn vị phần cứng này chia địa chỉ ảo thành virtual page number và offset trong page, rồi truy cập page table. Nếu page hiện không ở trong bộ nhớ, phần cứng phát sinh một **page fault exception**.[^os-exception]

Khi có page fault exception, quyền điều khiển được chuyển đến **page fault exception handler** — một thủ tục OS cấp supervisor thực hiện các bước sau:

- Khởi tạo việc truyền dữ liệu giữa bộ nhớ và đĩa.
  - Nếu hết bộ nhớ, trước tiên chọn một page để thay thế.
  - Nếu cần, ghi page đi ra đĩa.
  - Tải page được yêu cầu từ đĩa vào bộ nhớ.
- Thực hiện **context switch** để một tiến trình người dùng khác có thể sử dụng CPU trong khi truyền dữ liệu với đĩa.
- Sau page fault, thực thi lại instruction.[^os-interrupt]

[^os-exception]: Một **exception** là hành động của OS gây ra bởi một sự kiện trong quá trình thực thi của tiến trình hiện tại. Khi exception được kích hoạt, nó phải được xử lý ngay lập tức bởi OS. Các ví dụ exception bao gồm: lệnh không hợp lệ, chia cho 0, vi phạm bảo vệ ghi (ghi vào page được bảo vệ), và page fault. Trong trường hợp cuối, OS page fault exception handler thực hiện context switch. Trong các trường hợp khác, OS kết thúc tiến trình.

[^os-interrupt]: Một **interrupt** là hành động của OS gây ra bởi một sự kiện bên ngoài chương trình đang chạy. Khi interrupt xảy ra, nó là bất đồng bộ với tiến trình hiện tại, nghĩa là không cần được xử lý ngay nhưng nên được xử lý sớm. Các ví dụ interrupt bao gồm: nhấn phím, I/O đĩa. Page fault kích hoạt một **exception**; ở mức tổng quan, OS đặt timer khoảng một ngàn chu kỳ và thực hiện context switch. Hết timer kích hoạt một **interrupt**, trong đó context switch được thực hiện để quay lại tiến trình ban đầu và thực thi lại instruction.

:::{warning} Page fault cực kỳ đắt đỏ!
Khi có page fault, tiến trình không thể tiếp tục cho đến khi truy cập bộ nhớ hoàn thành. Nếu physical page không ở trong bộ nhớ, page phải được lấy từ đĩa trước rồi tải vào bộ nhớ (và page table phải được cập nhật), và _cuối cùng_ instruction mới có thể được thực thi lại để hoàn thành truy cập bộ nhớ thành công. Chi phí (thời gian) của truy cập đĩa[^jim-gray] nghĩa là page fault cực kỳ đắt đỏ — vào khoảng một triệu chu kỳ.

**Context switch** khấu hao chi phí của page fault qua tất cả các tiến trình. Để giữ CPU bận, OS thực hiện context switch và chạy tiến trình khác — trong khi tiến trình ban đầu kích hoạt page fault "chờ đợi". Sau đó, khi page cuối cùng được tải vào bộ nhớ, OS thực hiện context switch khác để quay lại tiến trình ban đầu.
:::

(sec-context-switch-process-vi)=
### Context Switch giữa các tiến trình

Trước đó, chúng ta đã mô tả [context switch của _thread_](#sec-context-switch). Để chuyển đổi giữa các _tiến trình_, cập nhật trạng thái như sau:

- Lưu trạng thái của tiến trình đi: giá trị các thanh ghi, program counter, [page table base register](#block-ptbr), stack pointer, v.v.
- Tải trạng thái của tiến trình đến.
- **Cập nhật không gian bộ nhớ ảo sang tiến trình đến.** Làm điều này bằng cách vô hiệu hóa (invalidate) memory cache và [translation lookaside buffer](#block-tlb-flush).

Chúng ta không làm bước cuối này với context switch của thread, vì các thread từ cùng một tiến trình chia sẻ cùng không gian địa chỉ ảo.

(sec-demand-paging-vi)=
## Demand Paging

Như đã đề cập trong [phần trước](#sec-loader), OS cũng thực hiện phần **load** của [CALL](#sec-call) — nghĩa là OS tải một chương trình vào một không gian địa chỉ ảo mới và chạy nó. Khi bắt đầu tiến trình mới này, dung lượng bộ nhớ của nó là bao nhiêu? Dù sao, OS phải cấp phát đủ không gian trong bộ nhớ cho một page table mới cho tiến trình này. Nhưng còn các memory page tương ứng với dữ liệu và instruction thì sao?

Tải trước nhiều page cho mỗi tiến trình mới là lãng phí. Ví dụ, với các chương trình nhỏ như "Hello World", hầu hết các page không bao giờ được sử dụng, nên việc cấp phát toàn bộ không gian địa chỉ ảo vào bộ nhớ lúc khởi động (tức là gán mỗi virtual page cho một physical page trong bộ nhớ) có vẻ vô nghĩa.

Trong một hệ thống sử dụng **demand paging**,[^demand-paging] một tiến trình bắt đầu thực thi mà không có page nào của nó trong bộ nhớ vật lý. Nói cách khác, tất cả các entry trong page table của nó đều invalid. Sau đó, khi một page thực sự được yêu cầu, mới tải page từ đĩa vào bộ nhớ.

:::{figure #fig-demand-paging-vi width="100%"} images/demand-paging.png
Trừu tượng hóa VM cho phép một chương trình sử dụng toàn bộ không gian địa chỉ ảo, nhưng một số chương trình chỉ sử dụng một lượng bộ nhớ nhỏ. **Demand paging** nghĩa là các tiến trình mới có page table bắt đầu với tất cả các entry đều invalid.
:::

Demand paging ngăn việc cấp phát quá nhiều bộ nhớ cho một tiến trình (và do đó hỗ trợ chạy nhiều tiến trình trên lượng bộ nhớ hạn chế), nhưng chi phí khởi động cao cho các tiến trình mới.

[^demand-paging]: Đọc thêm trên Wikipedia về [demand paging](https://en.wikipedia.org/wiki/Demand_paging) và phương pháp đối lập của nó, [anticipatory paging](https://en.wikipedia.org/wiki/Memory_paging#Anticipatory_paging).

[^jim-gray]: Xem [hình ảnh tương tự](#fig-3-locality) của Jim Gray để tham khảo.
