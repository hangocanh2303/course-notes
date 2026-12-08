---
title: "Thiết Kế Page Table"
---

(sec-page-table-vi)=
## Mục Tiêu Học Tập

* Mô tả thiết kế hệ thống virtual memory: placement policy, replacement policy, và write policy.
* Mô tả cách virtual memory triển khai protection.
* Mô tả các status bits được theo dõi cho page table entries.

::::{note} 🎥 Video Bài Giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/Rc73MpGzZuM
:width: 100%
:title: "[CS61C FA20] Lecture 29.5 - Virtual Memory I: Page Faults"
:::

::::

## Thiết Kế Hệ Thống Virtual Memory

Nhớ lại rằng khi chúng ta giới thiệu caches trong [phần trước](#sec-cache-terminology), chúng ta đã thảo luận rộng rãi về các design tradeoffs. Physical memory chỉ là một tầng khác của memory hierarchy—nơi bây giờ, memory là "cache" cho disk. Do đó chúng ta xem lại các câu hỏi thiết kế bên dưới, bây giờ cho hệ thống virtual memory:

(sec-vm-design-policy-vi)=
:::{note} Virtual Memory design policies

Chúng ta cập nhật các [câu hỏi thiết kế cache](#sec-cache-design-policy) bên dưới với thuật ngữ cho virtual memory.

1. **Placement policy**: Một {del}`block` _page_ có thể được đặt ở đâu trong {del}`the cache` _memory_? {del}`Cache entry` _Physical page number_ nào có thể được liên kết với {del}`block` _page_ này?
1. **Identification**: Một {del}`block` _page_ được tìm thấy như thế nào nếu nó ở trong {del}`the cache` _memory_? {del}`Identification is closely tied with placement policy.`
1. **Replacement policy**: {del}`Block` _Page_ nào nên được thay thế khi {del}`miss` _page fault_?
1. **Write policy**: Điều gì xảy ra khi ghi?
:::

:::{warning} Giảm thiểu page faults

Chúng ta có thể tính "miss rate" cho virtual memory: tỷ lệ page faults trên mỗi memory access. Chi phí đắt nhất của page fault là thời gian: chi phí của một lần disk access.

Mục tiêu tổng thể của thiết kế virtual memory là giảm thiểu page faults.

:::

:::{tip} Hãy Tự Thử

Ôn lại các design tradeoffs cho caches:

* [Associativity](#sec-cache-associativity) (placement policy)
* [Replacement policy](#tab-cache-replacement)
* [Write policy](#tab-cache-write)

Sau đó, mở rộng các giải thích bên dưới.

:::

:::{note} Page Placement Policy
:class: dropdown
Hầu hết các hệ thống virtual memory chọn giảm thiểu chi phí này và do đó cho phép pages được đặt _bất kỳ đâu_ trong main memory.

Sử dụng thuật ngữ của [cache associativity](#sec-cache-associativity), chiến lược page placement này là fully associative. Chi phí của policy này là tối thiểu so với chi phí của page fault vì (1) disk access chiếm ưu thế trong penalty thời gian, và (2) placement algorithm được xác định trong software, không phải hardware (xem ["memory manager"](#sec-memory-manager-vi)).

:::

:::{note} Page Identification
:class: dropdown

Vị trí của page được xác định bằng cách truy cập page table để lấy physical page number. Xem hai trường hợp được thảo luận trong phần này.
:::

:::{note} Page Replacement Policy
:class: dropdown
Hầu như tất cả các hệ thống virtual memory cố gắng thay thế page **least recently used (LRU)**[^lru] để tối đa hóa temporal locality. Như đã đề cập trước đó, hướng dẫn tổng thể là giảm thiểu page faults. So với chi phí của page fault, chi phí của software và hardware để duy trì dữ liệu cho các pages ít được sử dụng gần đây nhất là nhỏ.

[^lru]: Chính xác hơn, từ _Computer Architecture_, Appendix B: "nhiều processors cung cấp một _use bit_ hoặc _reference bit_, được set logic bất cứ khi nào một page được truy cập. ... Hệ điều hành định kỳ clears các use bits và sau đó ghi lại chúng để có thể xác định pages nào đã được touched trong một khoảng thời gian. Bằng cách theo dõi theo cách này, hệ điều hành có thể chọn một page nằm trong số những pages ít được referenced gần đây nhất."
:::

:::{note} Write Policy
:class: dropdown

Write strategy cho các hệ thống virtual memory luôn là **write-back**. Chúng ta có lẽ nghe như đĩa {del}`disk` hát lại vào thời điểm này, nhưng chỉ một lần nữa cho chắc: disk accesses rất _đắt_. Write-through policies, truy cập disk trên mỗi lần ghi, là không khả thi.

:::

## Chi Tiết Page Table

Trong phần này, chúng ta mở rộng về mô tả ngắn gọn của page table từ [phần trước](#sec-vm-address-translation-vi) về address translation:

:::{note} Page Tables, Tóm Tắt
:label: block-page-table-brief-vi

Một page table theo dõi các ánh xạ VPN-to-PPN cho một process cho trước. Có một page table cho mỗi process.

* Mỗi entry trong page table tương ứng với một virtual page number (VPN) cho process này.
* Nếu một page ở trong memory, entry là valid và có physical page number tương ứng. Nếu không, nó có thể có garbage, và truy cập entry này nên kích hoạt page fault.

Trong course này, số entries trong page table của một process tương đương với tổng số virtual pages cho process.[^hierarchical-pt]

[^hierarchical-pt]: Chúng ta giả định single-level page table hierarchy trong course này. Trong thực tế, multi-level (hierarchical) page tables được sử dụng để giảm kích thước page table. Đọc thêm trong [phần extra](#sec-hierarchical-page-table-vi).
:::

Xem xét layout page table trong @fig-page-table. Page table thực sự là "một mảng khổng lồ" với **một entry cho mỗi virtual page number**. Một entry **valid** có nghĩa là page ở trong memory, và mỗi entry valid có physical page number có thể được sử dụng để xây dựng physical address khi memory access. Mỗi entry cũng có status bits, chúng ta thảo luận bên dưới.

:::{figure} images/page-table.png
:label: fig-page-table-vi
:width: 65%
Mỗi process có một page table.
:::

:::{warning} Kích thước Page Table

Trong course này, số entries trong page table của một process tương đương với tổng số virtual pages cho process.

:::

:::{hint} Kiểm tra Nhanh

**Đúng hay Sai?** Một page table là một loại cache.

:::

:::{note} Hiện Đáp Án
:class: dropdown

**Sai**. Một page table là một lookup table, **không phải** cache.

Nhớ lại từ [phần trước](#sec-memory-hierarchy) rằng caches chứa **bản sao của một subset của data** từ một tầng thấp hơn của memory hierarchy. Page table không thỏa mãn định nghĩa này vì nhiều lý do.

* Một entry trong page table chứa một **address** translation; nó **không** chứa (program) data.
* Có một entry trong page table cho mỗi virtual page number. Page table là tập hợp các translations có thể; nó không phải là strict subset.

:::

:::{hint} Kiểm tra Nhanh

Giả sử một process có address space 32-bit. Nếu pages có kích thước 16 KiB, và page table entries là 4 B (tức là, để lưu physical page number và status bits):

1. Tổng kích thước của page table là bao nhiêu?
1. Nếu L1 cache là 128 KiB, page table có vừa trong cache không?

:::

:::{note} Hiện Đáp Án
:class: dropdown

1. Nếu pages có kích thước 16 KiB = $2^{4}2^{10}$ B, thì virtual page number và page offset chiếm 18 bits trên và 14 bits dưới, tương ứng, của virtual address.

    Giả định trong course này là có một page table entry cho mỗi virtual page number. Tổng kích thước page table sau đó là $2^{18} \cdot 4 B$ = $2^{20}$ B = 1 MiB.

1. Page table quá lớn, nên nó không thể vừa trong cache. Page table phải được lưu trong memory!
:::

:::{warning} Kích thước Page Table, Trong Thực Tế

Kích thước của page table có thể khá tốn kém. Trong ví dụ trước, page table 1 MiB sẽ chiếm 64 pages kích thước 16 KiB—ngay cả khi process chỉ mới bắt đầu và không có data pages nào được tải!

Trong thực tế, **multi-level (hierarchical) page tables** được sử dụng để giảm kích thước page table. Đọc thêm trong [phần extra](#sec-hierarchical-page-table-vi).
:::

## Triển Khai Protection với Virtual Memory

Mỗi running process có một page table dành riêng. Trong @fig-page-table-process-share, có ba processes đang chạy (hoặc đang chạy trên processor, hoặc đang chờ được chạy và hoàn thành). Mỗi process có một page table riêng, và mỗi page table entry valid ánh xạ một virtual page từ process đến một physical page trong memory.

:::{figure} images/page-table-process-share.png
:label: fig-page-table-process-share-vi
:width: 100%

Ba processes mỗi cái có một page table, nơi các entries valid trong page table ánh xạ đến các pages khác nhau trong physical memory. Processes có thể chia sẻ physical pages sử dụng cơ chế [write protection](#sec-vm-write-protection-vi).
:::

Nhớ rằng một động lực chính cho virtual memory là cho phép chia sẻ **an toàn** một main memory duy nhất bởi nhiều processes. Chúng ta highlight các cơ chế chính của memory protection:[^wiki]

1. Flexible placement policy của các hệ thống virtual memory có nghĩa là các physical pages được cấp phát cho một process không cần phải được cấp phát theo thứ tự trên memory. Ánh xạ được xác định có chủ đích bởi "memory manager" (tức là, [OS](#sec-memory-manager-vi)), tổ chức page tables sao cho tất cả virtual pages _không_ nên được chia sẻ giữa các processes được ánh xạ đến các physical pages rời nhau.
1. Chúng ta cũng thấy trong @fig-page-table-process-share rằng một số processes có thể chia sẻ physical pages. [Write protection bit](#sec-vm-write-protection-vi) (write access bit) trong page table entries có thể cho phép chia sẻ thông tin hạn chế giữa hai processes.
1. Các phần của physical memory có thể được đánh dấu là _protected_ address space, chỉ có thể truy cập bởi supervisor mode của [OS](#sec-memory-manager-vi). Page tables được đặt trong protected address space này để đảm bảo user processes không thể modify bất kỳ page tables nào (bao gồm cả của chính nó).

[^wiki]: Đọc thêm về memory protection trên [Wikipedia](https://en.wikipedia.org/wiki/Memory_protection).

:::{warning} Có một page table cho mỗi process
:label: block-ptbr-vi

Nhiều page tables có thể được lưu trong memory (trong protected address space), nhưng chỉ một process có thể chạy trên một core tại bất kỳ thời điểm nào. Để xác định page table hiện tại, CPU có một register đặc biệt gọi là **page table base register**[^rv-sptbr-satp] lưu starting physical address của page table của current process.

[^rv-sptbr-satp]: Trong các phiên bản trước của RISC-V, page table base register được gọi là SPTBR ("S" cho "Supervisor"). V1.10 cập nhật tên thành SATP (Supervisor Address Translation and Protection). Xem [Volume II: RISC-V Privileged ISA Specification](https://docs.riscv.org/reference/isa/priv/priv-preface.html).

:::

## Status Bits

Page table status bits (1) triển khai các lựa chọn khác nhau trong thiết kế virtual memory, và (2) cung cấp process isolation.

### Valid Bit

Page table entries theo dõi một **valid bit** để chỉ ra nếu page ở trong memory (DRAM) hay chỉ trên disk. Trên mỗi memory access, trước tiên kiểm tra page table entry có valid không.

* Nếu valid bit được **set** (on), thì page ở trong memory. Physical page number của entry có thể được đọc và sử dụng trong address translation.
* Nếu valid bit **không được set** (off), thì page ở trên disk. Một [page fault exception](#sec-memory-manager-vi) được kích hoạt. Sau một thời gian, page được copy từ disk vào memory. Vì page bây giờ ở trong physical memory, page table entry tương ứng (cho virtual page number của page) được cập nhật với physical page number và valid bit set.

### Dirty Bit

Các hệ thống Virtual triển khai write-back policy, và hầu hết làm như vậy bằng cách theo dõi dirty bit. Khi một page được thay thế, kiểm tra dirty bit trong page table entry của nó.

* Nếu dirty bit được **set**, ghi outgoing page back ra disk.
* Nếu dirty bit **không được set**, không thực hiện disk write.

Trong một hệ thống [demand paging](#sec-demand-paging-vi), page tables mới được tạo có tất cả valid bits unset (off).

(sec-vm-write-protection-vi)=
### Write Protection Bit

Address translation là một tính năng cho phép nhiều chương trình dễ dàng chia sẻ memory, ví dụ, nếu chúng có cùng `<stdlib.h>` library code. Để làm vậy, chỉ hai processes đến cùng physical page bằng cách set entry tương ứng trong mỗi page table.

Một ví dụ được hiển thị trong @fig-page-table-process-share. Entry đầu tiên trong orange page table và entry cuối trong green page table chia sẻ entries. Theo cách này, hai processes có thể có virtual page numbers khác nhau cho cùng physical page trong memory.

**Write protection bit**, còn được gọi là **write access bit**, có thể bảo vệ một page khỏi bị ghi. Điều này cho phép processes chia sẻ thông tin một cách hạn chế. Từ P&H 5.7: "Để cho phép process khác, ví dụ, P1, đọc một page thuộc sở hữu của process P2, P2 sẽ yêu cầu OS tạo một page table entry cho một virtual page trong address space của P1 trỏ đến cùng physical page mà P2 muốn chia sẻ. OS có thể sử dụng write protection bit để ngăn P1 ghi dữ liệu, nếu đó là mong muốn của P2." Các ứng dụng write-protection phổ biến là library code, system data, v.v.

Nếu một process vi phạm write protection policy bằng cách cố ghi vào protected page, một OS exception được kích hoạt. Đọc thêm về "memory manager" trong [phần này](#sec-memory-manager-vi).

(sec-hierarchical-page-table-vi)=
## Hierarchical Page Tables

:::{warning} Nội dung này không được kiểm tra

Xem video bài giảng bên dưới. Xem CS 152 và CS 162 để biết thêm chi tiết, hoặc các [Cornell CS4410 Summer 2017 lecture notes](https://www.cs.cornell.edu/courses/cs4410/2017su/):

* [Hierarchical page tables](https://www.cs.cornell.edu/courses/cs4410/2017su/lectures/lec11-pagetable.html), nơi chúng ta phân trang page table
* [Inverted page tables](https://www.cs.cornell.edu/courses/cs4410/2017su/lectures/lec12-ipt.html). Tên hơi không chính xác, nhưng mỗi entry tương ứng với một physical page location (và do đó kích thước của inverted page table là tổng số physical pages có thể trong memory). Hash virtual page number và process ID để xác định tập hợp physical pages có thể.
:::

::::{note} 🎥 Video Bài Giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/GProRp1gjj0
:width: 100%
:title: "[CS61C FA20] Lecture 30.1 - Virtual Memory II: Hierarchical Page Tables"
:::

::::
