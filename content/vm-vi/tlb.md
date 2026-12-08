---
title: "Translation Lookaside Buffer"
short_title: "TLB"
---

(sec-tlb-vi)=
## Mục Tiêu Học Tập

* Xác định hai lần truy cập đến memory hierarchy systems trong các hệ thống virtual memory: address translation và data access.
* Mô tả TLB và cách sử dụng của nó. Liệt kê các tham số hợp lý cho TLB.
* Định nghĩa page table walk.
* So sánh hiệu năng address translation với TLB.

::::{note} 🎥 Video Bài Giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/FAonDF1VgUQ
:width: 100%
:title: "[CS61C FA20] Lecture 30.2 - Virtual Memory II: Translation Lookaside Buffers (TLB)"
:::

::::

::::{note} 🎥 Video Bài Giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/eVIsejli9hU
:width: 100%
:title: "[CS61C FA20] Lecture 30.3 - Virtual Memory II: TLBs in Datapath"
:::

::::


Xem xét [address translation](#block-address-translation-vi) đã thảo luận trong [phần trước](#sec-vm-address-translation-vi). Nếu chúng ta có page table 1-MiB và L1 cache 128-KiB, page table phải được lưu trong memory, không phải trong cache.

:::{warning} Truy cập memory hierarchy
:class: block-vm-two-mem-access-vi

Với virtual memory, một instruction load (hoặc store) đơn lẻ yêu cầu **hai lần truy cập** đến memory hierarchy:

1. **Address translation**. Dịch virtual address thành physical address bằng cách tra cứu physical page number tương ứng.

1. **Data access**: Đọc (hoặc ghi) physical page trong main memory.

**Thiết kế cho hiệu năng**: Một thiết kế tốt của hệ thống virtual memory nên nhanh (~1 clock cycle) và hiệu quả về không gian. Mỗi instruction/data access cần address translation.

:::

## Page Table Walks

Hiện tại, chúng ta phải thực hiện một **page table walk**, có nghĩa là chúng ta phải truy cập page table để lấy physical page number cho address translation.[^page-table-walk] Nhớ rằng page table của current process được đặt trong main memory. Vì page tables được đặt trong memory (@fig-page-table-process-access), chúng ta phải truy cập main memory **hai lần**. Điều này mất vài trăm cycles!

[^page-table-walk]: Thuật ngữ "walk" có ý nghĩa hơn với hierarchical page tables, nơi nhiều tầng page tables được truy cập trên mỗi address translation. Hierarchical page tables nằm ngoài phạm vi của course này.

:::{figure} images/page-table-process-access.png
:label: fig-page-table-process-access-vi
:width: 80%

Trong address translation, có thể có hai lần truy cập memory trên mỗi load hoặc store instruction.
:::

Để giảm thiểu performance penalty, chúng ta có hai tùy chọn để tăng tốc tận dụng **cache**:

1. **Address translation**: Sử dụng cache cho các page table entries được sử dụng thường xuyên hoặc gần đây.
1. **Data access**: Copy blocks từ main memory vào cache.

Để giải quyết cái sau, xem unit về [caches](#sec-cache-terminology) và [phần tiếp theo](#sec-pipt-vi). Để giải quyết cái trước, trong phần này chúng ta giới thiệu **translation lookaside buffer**.

## Translation Lookaside Buffer

**Translation lookaside buffer** (TLB), hoặc **translation buffer**, cache các address translations, tức là, các ánh xạ VPN-PPN. Nó thường là hardware riêng biệt với memory caches và (giống như memory caches) được lưu gần CPU.

Như được hiển thị trong @fig-tlb-page-table, TLB lưu một subset của address translations cho page table của current process. TLB tận dụng locality và lưu các translations được truy cập gần đây.

:::{figure} images/tlb-page-table.png
:label: fig-tlb-page-table-vi
:width: 100%
Translation Lookaside Buffer (TLB) lưu một subset của address translations.
:::

:::{hint} Kiểm tra Nhanh

**Đúng hay Sai?** TLB là một loại cache.

:::

:::{note} Hiện Giải Thích
:class: dropdown

**Đúng**. TLB (về mặt khái niệm) là cache vì nó lưu một **subset** của thông tin nằm trong tầng thấp hơn của memory hierarchy. Ở đây, thông tin TLB lưu là subset của VPN-PPN translations trong page table (không giống memory caches, lưu subset của data trong main memory).

:::

**TLB Reach** là số virtual addresses có thể được dịch ngay lập tức bởi TLB. Nói cách khác, nó là kích thước của virtual address space (rời nhau) lớn nhất có thể có thể được xác định bởi các entries cho trước trong TLB:

```{math}
\text{TLB reach} = \text{\# TLB entries} \times \text{Page size}
```

Nếu TLB "hits", thì không có page table walk xảy ra, có nghĩa là chúng ta tránh truy cập memory khi address translation. Thiết kế TLB phổ biến:

* 32-128 entries
* [Fully associative](#sec-fully-associative-policy), [^tlb-tio] tăng TLB reach bằng cách giảm thiểu các entries xung đột.
* FIFO hoặc random replacement policy

[^tlb-tio]: Trong course này, chúng ta sẽ giả định TLB là fully associative. Tuy nhiên, trong thực tế, một số thiết kế TLB là set associative. Trong các trường hợp này, Virtual Page Number được chia thành TLB tag và TLB index: cái sau được sử dụng để xác định index của set; cái trước được sử dụng để xác định way khớp trong set. Thiết kế TLB low-associativity này có thể hỗ trợ các optimizations khác trong address translation; xem P&H _Computer Architecture_ và các courses sau để biết chi tiết.

:::{warning} Một TLB cho mỗi core
:label: block-tlb-flush-vi

Chỉ có một TLB cho mỗi core ("the" TLB), nhưng có một page table cho mỗi process. Nhớ lại rằng nhiều processes có thể chạy đồng thời qua OS [context switches](#sec-context-switch). TLB có thể được sử dụng hiệu quả bởi các processes khác nhau như thế nào?

**Đơn giản**: Khi OS thực hiện context switch để chạy process khác, OS flushes tất cả TLB bằng cách invalidating các entries của nó. Cách tiếp cận này giữ TLB hardware đơn giản. Tuy nhiên, sau context switch, currently running process sẽ cần repopulate TLB, sẽ incur misses do address translation.

**Phức tạp hơn**: TLB cũng có thể theo dõi process ID (PID) tương ứng với mỗi TLB entry. Trong address translation, cả process ID và virtual page number phải được kiểm tra với các giá trị tương ứng trong TLB entry. Điều này làm phức tạp hardware. Tuy nhiên, ít TLB misses hơn có thể xảy ra khi process context switch, vì TLB không còn bị flushed.
:::

## Address Translation với TLB



Chúng ta bây giờ đã giới thiệu một loại "cache" vào hệ thống virtual memory: TLB. Hiệu quả này tăng tốc address translation, là cái đầu tiên trong hai lần truy cập memory hierarchy.

Hãy tập trung vào hiệu năng của address translation bằng cách xem xét kịch bản toy trong @fig-tlb-case0-setup. Lưu ý rằng **không có memory cache**, tức là tất cả data accesses phải đi đến memory.

:::{figure} images/tlb-case0-setup.png
:label: fig-tlb-case0-setup-vi

Memory hierarchy layout cho kịch bản này. Page tables và subset của pages cho cả hai processes (firefox và intellij) được lưu trong memory. Các pages khác ở trên disk. Có TLB. Không có memory cache.
:::

Firefox, currently active process, yêu cầu data @ địa chỉ `0x00004ABC`:

* Virtual page number (VPN) liên kết với virtual address này là `4`.
* Physical page number (PPN) là `0x8C121D`.
* Physical address của data là `0x8C121DABC` trên page với base address `0x8C121D000`.
* Data là màu cam (giả sử màu cam vừa trong, giả sử, một memory word).

Hãy so sánh ba trường hợp để dịch requested virtual address.[^tlb-case0] Chuyển đổi các tabs.

[^tlb-case0]: TLB trong kịch bản của chúng ta theo dõi PID tương ứng với mỗi TLB entry. Trong @fig-tlb-case1-tlb-hit và các hình liên quan, entry được tô xám có PID của intellij; các entries khác đều có PID của firefox (currently running process).

:::::{tab-set}

::::{tab-item} Trường hợp 1: TLB Hit
:sync: tlb-case1

1. Requested VPN ở trong TLB (ví dụ, nó được truy cập gần đây), nên chúng ta lấy PPN từ TLB entry và dịch resulting physical address.

Address translation chỉ truy cập TLB và gần như tức thì, [vào khoảng](#fig-3-locality) một clock cycle.

:::{figure} images/tlb-case1-tlb-hit.png
:label: fig-tlb-case1-tlb-hit-vi

Trường hợp 1 là kịch bản best-case: TLB hit. Vì corresponding physical page có sẵn trong TLB, không cần memory access cho address translation.
:::

::::

::::{tab-item} Trường hợp 2: TLB Miss, Page trong Memory
:sync: tlb-case2

1. Requested VPN không ở trong TLB, nên chúng ta thực hiện **page table walk** để truy cập page table của current process.
1. Page table entry cho VPN 4 được truy cập; nó valid, nên chúng ta lấy PPN từ page table entry và dịch resulting physical address.
1. Trước khi chuyển sang bước data access, cập nhật TLB. Page table entry cho VPN 4 được chèn vào TLB (thay thế một entry cũ hơn) và được đánh dấu với current process PID.

Address translation truy cập TLB và memory và do đó mất [vào khoảng](#fig-3-locality) một trăm clock cycles.

:::{figure} images/tlb-case2-tlb-miss.png
:label: fig-tlb-case2-tlb-miss-vi

Trường hợp 2 là kịch bản hơi tệ hơn: TLB miss. Tuy nhiên, vì physical page ở trong memory, page table entry là valid. Cần truy cập main memory cho address translation.

:::

:::{figure} images/tlb-case2-pt-walk.png
:label: fig-tlb-case2-pt-walk-vi

Trường hợp 2: Trước khi chuyển sang bước data access, cập nhật TLB với translation gần đây nhất (cái này).
:::

::::

::::{tab-item} Trường hợp 3: Page Fault
:sync: tlb-case3

1. Requested VPN không ở trong TLB, nên chúng ta thực hiện **page table walk** để truy cập page table của current process.
1. Page table entry cho VPN 4 được truy cập; nó **không valid**. Kích hoạt một **page fault exception**.
1. OS can thiệp và yêu cầu page từ disk. Nó cũng thực hiện context switch đến process khác trong khi process này chờ.
1. Page được tải từ disk vào physical page trong memory. Page table entry cho VPN 4 được cập nhật với PPN của physical page mới được cập nhật, và đánh dấu entry valid.
1. Page table entry cho VPN 4 được truy cập; nó valid, nên chúng ta lấy PPN từ page table entry và dịch resulting physical address.
1. Trước khi chuyển sang bước data access, cập nhật TLB. Page table entry cho VPN 4 được chèn vào TLB (thay thế một entry cũ hơn) và được đánh dấu với current process PID.[^detail]

[^detail]: Hãy tưởng tượng rằng trong context switch, process khác không cập nhật bất kỳ pages nào trong TLB. Điều này không chắc xảy ra, nhưng kịch bản toy của chúng ta được tạo ra để đơn giản.


Address translation truy cập TLB, memory, và disk và do đó mất [vào khoảng](#fig-3-locality) một ngàn clock cycles.


:::{figure} images/tlb-case3-page-fault.png
:label: fig-tlb-case3-page-fault-vi

Trường hợp 3 là kịch bản worst-case: Page fault. Physical page không ở trong memory, page table walk không yield page table entry valid, và cần disk access cho address translation.

:::

:::{figure} images/tlb-case3-update.png
:label: fig-tlb-case3-update-vi

Trường hợp 3: Khi disk được copy vào từ memory, corresponding page table entry sẽ được cập nhật với translation. Trước khi chuyển sang bước data access, cập nhật TLB với translation gần đây nhất (cái này).
:::
::::

:::::

:::{table} Ba trường hợp address translation.
:label: tab-address-translation-vm-vi

| Trường hợp | Hiệu năng | TLB | Page Table (trong Memory) | Disk |
| :-- | :--- | :--- | :--- | :--- |
| 1 | Tốt nhất (~1 cycle, TLB) | Hit ✅ | Không truy cập | Không truy cập |
| 2 | Tệ hơn (~100 cycles, memory) | Miss ❌ | Hit (Page Table Entry Valid) ✅ | Không truy cập |
| 3 | Tệ nhất (~1000 cycles, disk) | Miss ❌ | Miss (Page Fault) ❌ | Truy cập ✅ |

:::

:::{hint} Kiểm tra Nhanh

**Đúng hay Sai**: Khi TLB "hit", data chắc chắn ở trong main memory.

:::

:::{note} Hiện Đáp Án
:class: dropdown

**Đúng**. Nhớ: TLB cache các page table entries gần đây. Nếu entry valid trong TLB, nó **cũng phải** valid trong page table, và data do đó phải ở trong memory.

:::

Cuối cùng, hãy kết hợp tất cả lại bằng cách bao gồm memory caches để tăng tốc data access. Bắt đầu thôi!
