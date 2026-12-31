---
title: Trình quản lý bộ nhớ
---

(sec-memory-manager-vi)=
## Mục tiêu học tập

- Giải thích ở mức tổng quan vai trò của hệ điều hành trong việc dịch địa chỉ và xử lý page fault với context switch.
- Định nghĩa demand paging và giải thích trạng thái ban đầu của page table trong hệ thống dùng demand paging.

::::{note .dropdown} 🎥 Video bài giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 29.3 - Virtual Memory I: Memory Manager\""} https://www.youtube.com/embed/jpMigarDfh4
:::
::::

:::{hint #sec-os-overview-vi} Về Hệ điều hành
**Hệ điều hành (OS)** có lẽ là phần mềm đơn lẻ lớn nhất trên máy tính. Nó tải, quản lý và chạy các chương trình (tức các **tiến trình - process**), cung cấp:

1. **Cô lập** giữa các tiến trình, và
2. **Tương tác** giữa các tiến trình với thế giới bên ngoài qua các thiết bị I/O.

Phần lớn chi tiết về hệ điều hành nằm ngoài phạm vi khóa học này. Dưới đây là các chức năng OS chính bạn nên biết:

- [Loader](#sec-loader)
- [Quản lý bộ nhớ Heap](#sec-heap-allocator)
- [Context Switch](#sec-context-switch)
- [Quản lý bộ nhớ ảo](#sec-memory-manager-vi)

Hy vọng phiên bản tương lai của course notes sẽ có nội dung chi tiết hơn về OS. Để tìm hiểu thêm, xem [CS 61C Spring 2025 slides](https://docs.google.com/presentation/d/1sh0iTDWdZiH3dxVoeOs4Yxb4Kt369x80Sj3Y7Nnluwk/edit?usp=drive_link) và [playlist YouTube CS 61C Fall 2020](https://youtube.com/playlist?list=PLnvUoC1Ghb7ziIlgNnQ24Gb6HBmLQO4T4\&si=fJiBnfbzKuOouZ8F).
:::

::::{note} Văn bản từ [phần trước](#sec-memory-hierarchy)
:::{embed} #block-hierarchy-management
:::
::::

Virtual memory quản lý hai tầng của memory hierarchy: main memory và disk. "Trình quản lý bộ nhớ" (memory manager) thực hiện việc dịch địa chỉ và quản lý dữ liệu — đây là sự kết hợp của phần cứng (trong CPU) và phần mềm (OS).

Trình quản lý bộ nhớ đảm nhiệm các trách nhiệm sau:

1. **Dịch địa chỉ.** Mỗi tiến trình được ánh xạ đến một phần bộ nhớ thông qua việc dịch địa chỉ ảo thành địa chỉ vật lý. Các phần bộ nhớ dùng bởi một tiến trình không nhất thiết phải liền kề; thực tế, chúng được xen kẽ và phân tán khắp DRAM.

2. **Bảo vệ và cô lập.** Mỗi tiến trình có phần bộ nhớ "riêng tư" dành riêng, được duy trì bởi các ánh xạ địa chỉ trong page table của nó. Lỗi runtime trong một tiến trình không làm hỏng bộ nhớ của tiến trình khác; chương trình người dùng bị ngăn không cho xâm phạm bộ nhớ của OS, từ đó tránh làm crash hệ thống.

3. **Quản lý dữ liệu giữa bộ nhớ và disk.** Disk thường lớn hơn DRAM rất nhiều. Trình quản lý bộ nhớ tạo ảo tưởng về bộ nhớ lớn hơn bằng cách swap các page được chọn ra disk; các page được chọn dựa trên metric về locality, ví dụ: ít được sử dụng gần đây nhất.

## Page Fault Exception

Trong CPU có phần cứng cho việc dịch địa chỉ: [memory management unit](https://en.wikipedia.org/wiki/Memory_management_unit). Đơn vị phần cứng này chia địa chỉ ảo thành virtual page number và offset trong page, rồi truy cập page table. Nếu page hiện không có trong bộ nhớ, phần cứng phát sinh **page fault exception**.[^os-exception]

Khi có page fault exception, quyền điều khiển được chuyển cho **page fault exception handler** — một thủ tục OS cấp supervisor thực hiện các bước sau:

- Khởi tạo việc truyền dữ liệu giữa bộ nhớ và disk.
  - Nếu hết bộ nhớ, chọn một page để thay thế trước.
  - Nếu cần, ghi page đi ra disk.
  - Tải page được yêu cầu từ disk vào bộ nhớ.
- Thực hiện **context switch** để tiến trình khác có thể dùng CPU trong khi đang truyền dữ liệu với disk.
- Sau page fault, thực thi lại instruction.[^os-interrupt]

[^os-exception]: **Exception** là hành động của OS gây ra bởi một sự kiện trong quá trình thực thi của tiến trình hiện tại. Khi exception được kích hoạt, OS phải xử lý ngay. Ví dụ exception: lệnh không hợp lệ, chia cho 0, vi phạm write protection (ghi vào page được bảo vệ), và page fault. Trong trường hợp page fault, OS page fault exception handler thực hiện context switch. Trong các trường hợp khác, OS kết thúc tiến trình.

[^os-interrupt]: **Interrupt** là hành động của OS gây ra bởi một sự kiện bên ngoài chương trình đang chạy. Khi interrupt xảy ra, nó không đồng bộ với tiến trình hiện tại, nghĩa là không cần xử lý ngay nhưng nên xử lý sớm. Ví dụ interrupt: nhấn phím, I/O disk. Page fault kích hoạt **exception**; ở mức tổng quan, OS đặt timer khoảng một ngàn chu kỳ và thực hiện context switch. Hết timer kích hoạt **interrupt**, trong đó context switch được thực hiện để quay lại tiến trình ban đầu và thực thi lại instruction.

:::{warning} Page fault cực kỳ đắt đỏ!
Khi có page fault, tiến trình không thể tiếp tục cho đến khi truy cập bộ nhớ hoàn thành. Nếu physical page không có trong bộ nhớ, phải lấy page từ disk trước rồi tải vào bộ nhớ (và cập nhật page table), _cuối cùng_ instruction mới được thực thi lại. Chi phí (thời gian) của truy cập disk[^jim-gray] nghĩa là page fault cực kỳ đắt đỏ — khoảng một triệu chu kỳ.

**Context switch** khấu hao chi phí page fault cho tất cả các tiến trình. Để giữ CPU bận, OS thực hiện context switch và chạy tiến trình khác — trong khi tiến trình ban đầu "chờ đợi" page fault. Sau đó, khi page được tải vào bộ nhớ, OS thực hiện context switch khác để quay lại tiến trình ban đầu.
:::

(sec-context-switch-process-vi)=
### Context Switch giữa các tiến trình

Trước đó, ta đã mô tả [context switch của _thread_](#sec-context-switch). Để chuyển đổi giữa các _tiến trình_, cần cập nhật trạng thái như sau:

- Lưu trạng thái của tiến trình đi: giá trị các thanh ghi, program counter, [page table base register](#block-ptbr), stack pointer, v.v.
- Tải trạng thái của tiến trình đến.
- **Cập nhật không gian bộ nhớ ảo sang tiến trình đến.** Làm điều này bằng cách xóa (invalidate) memory cache và [translation lookaside buffer](#block-tlb-flush).

Ta không làm bước cuối này với context switch của thread, vì các thread từ cùng một tiến trình chia sẻ cùng không gian địa chỉ ảo.

(sec-demand-paging-vi)=
## Demand Paging

Như đã đề cập ở [phần trước](#sec-loader), OS cũng thực hiện phần **load** của [CALL](#sec-call) — tức OS tải một chương trình vào không gian địa chỉ ảo mới và chạy nó. Khi bắt đầu tiến trình mới, dung lượng bộ nhớ của nó là bao nhiêu? Dù sao, OS phải cấp phát đủ không gian cho page table mới. Nhưng còn các page chứa dữ liệu và instruction thì sao?

Tải trước nhiều page cho mỗi tiến trình mới là lãng phí. Ví dụ, với chương trình nhỏ như "Hello World", hầu hết các page không bao giờ được dùng, nên việc gán toàn bộ không gian địa chỉ ảo vào bộ nhớ lúc khởi động (tức gán mỗi virtual page cho một physical page) là vô nghĩa.

Trong hệ thống sử dụng **demand paging**,[^demand-paging] tiến trình bắt đầu thực thi mà không có page nào trong bộ nhớ vật lý. Nói cách khác, tất cả entry trong page table của nó đều invalid. Chỉ khi page thực sự được yêu cầu, mới tải page từ disk vào bộ nhớ.

:::{figure #fig-demand-paging-vi width="100%"} images/demand-paging.png
Trừu tượng VM cho phép chương trình sử dụng toàn bộ không gian địa chỉ ảo, nhưng nhiều chương trình chỉ dùng một lượng bộ nhớ nhỏ. **Demand paging** nghĩa là tiến trình mới có page table bắt đầu với tất cả entry đều invalid.
:::

Demand paging ngăn việc cấp phát quá nhiều bộ nhớ cho một tiến trình (và do đó hỗ trợ chạy nhiều tiến trình trên lượng bộ nhớ hạn chế), nhưng chi phí khởi động cao cho các tiến trình mới.

[^demand-paging]: Đọc thêm trên Wikipedia về [demand paging](https://en.wikipedia.org/wiki/Demand_paging) và phương pháp đối lập [anticipatory paging](https://en.wikipedia.org/wiki/Memory_paging#Anticipatory_paging).

[^jim-gray]: Xem [hình ảnh so sánh](#fig-3-locality) của Jim Gray để tham khảo.
