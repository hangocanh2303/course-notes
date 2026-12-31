---
title: Thiết kế Page Table
---

(sec-page-table-vi)=
## Mục tiêu học tập

- Mô tả thiết kế hệ thống virtual memory: placement policy, replacement policy, và write policy.
- Mô tả cách virtual memory thực hiện bảo vệ (protection).
- Mô tả các status bit trong page table entry.

::::{note .dropdown} 🎥 Video bài giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 29.5 - Virtual Memory I: Page Faults\""} https://www.youtube.com/embed/Rc73MpGzZuM
:::
::::

## Thiết kế hệ thống Virtual Memory

Nhớ lại khi giới thiệu cache ở [phần trước](#sec-cache-terminology), ta đã thảo luận nhiều về các trade-off trong thiết kế. Bộ nhớ vật lý chỉ là một tầng khác của memory hierarchy — ở đây, memory đóng vai trò "cache" cho disk. Vì vậy ta xem lại các câu hỏi thiết kế, giờ áp dụng cho hệ thống virtual memory:

(sec-vm-design-policy-vi)=
:::{note} Các chính sách thiết kế Virtual Memory
Cập nhật các [câu hỏi thiết kế cache](#sec-cache-design-policy) với thuật ngữ virtual memory:

1. **Placement policy**: Một _page_ có thể được đặt ở đâu trong _memory_? _Physical page number_ nào có thể được gán cho page này?
2. **Identification**: Làm sao tìm một _page_ nếu nó đang trong _memory_?
3. **Replacement policy**: _Page_ nào nên bị thay thế khi có _page fault_?
4. **Write policy**: Điều gì xảy ra khi ghi?
:::

:::{warning} Giảm thiểu page fault
Ta có thể tính "miss rate" cho virtual memory: tỷ lệ page fault trên mỗi lần truy cập bộ nhớ. Chi phí đắt nhất của page fault là thời gian: thời gian truy cập disk.

Mục tiêu của thiết kế virtual memory là **giảm thiểu page fault**.
:::

:::{tip} Hãy tự thử
Ôn lại các trade-off thiết kế cache:

- [Associativity](#sec-cache-associativity) (placement policy)
- [Replacement policy](#tab-cache-replacement)
- [Write policy](#tab-cache-write)

Sau đó xem các giải thích bên dưới.
:::

:::{note .dropdown} Page Placement Policy
Hầu hết các hệ thống virtual memory chọn giảm thiểu chi phí page fault bằng cách cho phép page được đặt _bất kỳ đâu_ trong main memory.

Dùng thuật ngữ [cache associativity](#sec-cache-associativity), chiến lược này là fully associative. Chi phí của policy này không đáng kể so với chi phí page fault vì (1) thời gian truy cập disk chiếm phần lớn, và (2) thuật toán placement được thực hiện bằng software, không phải hardware (xem ["trình quản lý bộ nhớ"](#sec-memory-manager-vi)).
:::

:::{note .dropdown} Page Identification
Vị trí của page được xác định bằng cách truy cập page table để lấy physical page number. Xem hai trường hợp đã thảo luận ở phần trước.
:::

:::{note .dropdown} Page Replacement Policy
Hầu như tất cả hệ thống virtual memory đều cố thay thế page **ít được sử dụng gần đây nhất** (least recently used - LRU)[^lru] để tận dụng temporal locality. Mục tiêu là giảm thiểu page fault. So với chi phí page fault, chi phí phần cứng và phần mềm để theo dõi các page ít được dùng là rất nhỏ.

[^lru]: Chính xác hơn, theo _Computer Architecture_, Appendix B: "nhiều bộ xử lý cung cấp _use bit_ hoặc _reference bit_, được set logic mỗi khi page được truy cập. ... Hệ điều hành định kỳ xóa các use bit rồi ghi lại để xác định page nào đã được chạm trong một khoảng thời gian. Bằng cách này, hệ điều hành có thể chọn page nằm trong số những page ít được tham chiếu gần đây nhất."
:::

:::{note .dropdown} Write Policy
Chiến lược ghi cho các hệ thống virtual memory luôn là **write-back**. Lý do vẫn như trước: truy cập disk rất _đắt_. Write-through policy (ghi disk mỗi lần ghi) là không khả thi.
:::

## Chi tiết Page Table

Ở phần này, ta mở rộng mô tả ngắn gọn về page table từ [phần trước](#sec-vm-address-translation-vi):

:::{note #block-page-table-brief-vi} Page Table - Tóm tắt
Page table theo dõi các ánh xạ VPN-to-PPN cho một tiến trình. Mỗi tiến trình có một page table riêng.

- Mỗi entry trong page table tương ứng với một virtual page number (VPN) của tiến trình đó.
- Nếu page đang trong memory, entry hợp lệ (valid) và chứa physical page number. Nếu không, entry có thể chứa rác, và truy cập entry này sẽ kích hoạt page fault.

Trong course này, số entry trong page table của một tiến trình bằng tổng số virtual page của tiến trình đó.[^hierarchical-pt]

[^hierarchical-pt]: Ta giả định page table một cấp (single-level) trong course này. Thực tế, multi-level (hierarchical) page table được dùng để giảm kích thước page table. Đọc thêm ở [phần mở rộng](#sec-hierarchical-page-table-vi).
:::

Xem layout page table trong @fig-page-table. Page table thực chất là "một mảng khổng lồ" với **một entry cho mỗi virtual page number**. Entry **hợp lệ** (valid) nghĩa là page đang trong memory, và mỗi entry hợp lệ chứa physical page number để xây dựng địa chỉ vật lý. Mỗi entry cũng có các status bit, ta sẽ thảo luận bên dưới.

:::{figure #fig-page-table-vi width="65%"} images/page-table.png
Mỗi tiến trình có một page table.
:::

:::{warning} Kích thước Page Table
Trong course này, số entry trong page table của một tiến trình bằng tổng số virtual page của tiến trình đó.
:::

:::{hint} Kiểm tra nhanh
**Đúng hay Sai?** Page table là một loại cache.
:::

:::{note .dropdown} Đáp án
**Sai**. Page table là bảng tra cứu (lookup table), **không phải** cache.

Nhớ lại từ [phần trước](#sec-memory-hierarchy): cache chứa **bản sao của một subset dữ liệu** từ tầng thấp hơn của memory hierarchy. Page table không thỏa mãn định nghĩa này vì:

- Entry trong page table chứa **ánh xạ địa chỉ**; nó **không** chứa dữ liệu chương trình.
- Có một entry cho mỗi virtual page number. Page table là tập hợp đầy đủ các ánh xạ có thể, không phải một subset.
:::

:::{hint} Kiểm tra nhanh
Giả sử tiến trình có không gian địa chỉ 32-bit. Nếu page có kích thước 16 KiB, và mỗi page table entry là 4 B (để lưu physical page number và status bit):

1. Tổng kích thước của page table là bao nhiêu?
2. Nếu L1 cache là 128 KiB, page table có vừa trong cache không?
:::

:::{note .dropdown} Đáp án
1. Nếu page có kích thước 16 KiB = $2^{4} \times 2^{10}\$ B, thì virtual page number và page offset chiếm 18 bit trên và 14 bit dưới của địa chỉ ảo.

   Giả định trong course này: có một page table entry cho mỗi virtual page number. Tổng kích thước page table là $2^{18} \times 4$ B = $2^{20}\$ B = 1 MiB.

2. Page table quá lớn, không vừa trong cache. Page table phải được lưu trong memory!
:::

:::{warning} Kích thước Page Table trong thực tế
Kích thước page table có thể khá tốn kém. Trong ví dụ trên, page table 1 MiB sẽ chiếm 64 page (mỗi page 16 KiB) — ngay cả khi tiến trình mới bắt đầu và chưa tải page dữ liệu nào!

Thực tế, **multi-level (hierarchical) page table** được dùng để giảm kích thước. Đọc thêm ở [phần mở rộng](#sec-hierarchical-page-table-vi).
:::

## Bảo vệ bằng Virtual Memory

Mỗi tiến trình đang chạy có page table riêng. Trong @fig-page-table-process-share, có ba tiến trình đang chạy (hoặc đang chạy trên processor, hoặc đang chờ được chạy). Mỗi tiến trình có page table riêng, và mỗi entry hợp lệ ánh xạ virtual page của tiến trình đến physical page trong memory.

:::{figure #fig-page-table-process-share-vi width="100%"} images/page-table-process-share.png
Ba tiến trình, mỗi cái có một page table. Các entry hợp lệ ánh xạ đến các page khác nhau trong bộ nhớ vật lý. Các tiến trình có thể chia sẻ physical page qua cơ chế [write protection](#sec-vm-write-protection-vi).
:::

Nhớ rằng một động lực chính của virtual memory là cho phép nhiều tiến trình chia sẻ **an toàn** một main memory duy nhất. Dưới đây là các cơ chế bảo vệ bộ nhớ chính:[^wiki]

1. Chính sách placement linh hoạt của virtual memory nghĩa là các physical page được cấp cho một tiến trình không cần phải liền kề. Ánh xạ được xác định có chủ đích bởi "trình quản lý bộ nhớ" (tức [OS](#sec-memory-manager-vi)), tổ chức page table sao cho các virtual page _không_ nên được chia sẻ giữa các tiến trình được ánh xạ đến các physical page rời nhau.
2. Ta cũng thấy trong @fig-page-table-process-share rằng một số tiến trình có thể chia sẻ physical page. [Write protection bit](#sec-vm-write-protection-vi) trong page table entry cho phép chia sẻ thông tin có kiểm soát giữa hai tiến trình.
3. Một số phần của bộ nhớ vật lý được đánh dấu là _protected_ (vùng bảo vệ), chỉ có thể truy cập bởi supervisor mode của [OS](#sec-memory-manager-vi). Page table được đặt trong vùng này để đảm bảo tiến trình người dùng không thể sửa đổi bất kỳ page table nào (kể cả của chính nó).

[^wiki]: Đọc thêm về memory protection trên [Wikipedia](https://en.wikipedia.org/wiki/Memory_protection).

:::{warning #block-ptbr-vi} Mỗi tiến trình có một page table
Nhiều page table có thể được lưu trong memory (trong vùng protected), nhưng chỉ một tiến trình có thể chạy trên một core tại một thời điểm. Để xác định page table hiện tại, CPU có một thanh ghi đặc biệt gọi là **page table base register**[^rv-sptbr-satp] lưu địa chỉ vật lý bắt đầu của page table của tiến trình hiện tại.

[^rv-sptbr-satp]: Trong các phiên bản RISC-V trước, thanh ghi này gọi là SPTBR ("S" cho "Supervisor"). Phiên bản 1.10 đổi tên thành SATP (Supervisor Address Translation and Protection). Xem [Volume II: RISC-V Privileged ISA Specification](https://docs.riscv.org/reference/isa/priv/priv-preface.html).
:::

## Status Bit

Các status bit trong page table (1) hỗ trợ các lựa chọn thiết kế virtual memory, và (2) cung cấp cô lập giữa các tiến trình.

### Valid Bit

Page table entry theo dõi **valid bit** để chỉ ra page đang trong memory (DRAM) hay chỉ trên disk. Mỗi lần truy cập bộ nhớ, trước tiên kiểm tra page table entry có hợp lệ không.

- Nếu valid bit được **set** (bật), page đang trong memory. Physical page number trong entry có thể được đọc và dùng để dịch địa chỉ.
- Nếu valid bit **không được set** (tắt), page đang trên disk. Kích hoạt [page fault exception](#sec-memory-manager-vi). Sau một thời gian, page được copy từ disk vào memory. Lúc này, page table entry tương ứng được cập nhật với physical page number và valid bit được set.

### Dirty Bit

Các hệ thống virtual memory dùng write-back policy, và hầu hết theo dõi dirty bit. Khi một page bị thay thế, kiểm tra dirty bit trong page table entry của nó.

- Nếu dirty bit được **set**, ghi page ra disk trước khi thay thế.
- Nếu dirty bit **không được set**, không cần ghi disk.

Trong hệ thống [demand paging](#sec-demand-paging-vi), page table mới được tạo có tất cả valid bit đều tắt (off).

(sec-vm-write-protection-vi)=
### Write Protection Bit

Dịch địa chỉ cho phép nhiều chương trình dễ dàng chia sẻ memory, ví dụ: nếu chúng có cùng `<stdlib.h>` library code. Để làm vậy, chỉ cần trỏ hai tiến trình đến cùng physical page bằng cách set entry tương ứng trong mỗi page table.

Ví dụ được thấy trong @fig-page-table-process-share. Entry đầu tiên trong page table màu cam và entry cuối trong page table màu xanh cùng trỏ đến một physical page. Như vậy, hai tiến trình có thể có virtual page number khác nhau cho cùng một physical page.

**Write protection bit** (hay **write access bit**) có thể bảo vệ page khỏi bị ghi. Điều này cho phép các tiến trình chia sẻ thông tin có kiểm soát. Theo P\&H 5.7: "Để cho phép tiến trình khác, ví dụ P1, đọc một page thuộc sở hữu của tiến trình P2, P2 sẽ yêu cầu OS tạo một page table entry cho một virtual page trong không gian địa chỉ của P1 trỏ đến cùng physical page mà P2 muốn chia sẻ. OS có thể dùng write protection bit để ngăn P1 ghi dữ liệu, nếu P2 muốn vậy." Các ứng dụng phổ biến của write protection là library code, dữ liệu hệ thống, v.v.

Nếu một tiến trình vi phạm write protection bằng cách cố ghi vào page được bảo vệ, OS exception được kích hoạt. Đọc thêm về "trình quản lý bộ nhớ" ở [phần này](#sec-memory-manager-vi).

(sec-hierarchical-page-table-vi)=
## Hierarchical Page Table

:::{warning} Nội dung này không nằm trong phạm vi kiểm tra
Xem video bài giảng bên dưới. Xem CS 152 và CS 162 để biết chi tiết, hoặc [Cornell CS4410 Summer 2017 lecture notes](https://www.cs.cornell.edu/courses/cs4410/2017su/):

- [Hierarchical page table](https://www.cs.cornell.edu/courses/cs4410/2017su/lectures/lec11-pagetable.html): phân trang page table
- [Inverted page table](https://www.cs.cornell.edu/courses/cs4410/2017su/lectures/lec12-ipt.html): mỗi entry tương ứng với một physical page (nên kích thước inverted page table bằng tổng số physical page trong memory). Hash virtual page number và process ID để xác định tập physical page có thể.
:::

::::{note .dropdown} 🎥 Video bài giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 30.1 - Virtual Memory II: Hierarchical Page Tables\""} https://www.youtube.com/embed/GProRp1gjj0
:::
::::
