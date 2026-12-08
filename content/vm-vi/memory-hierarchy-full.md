---
title: "Kết Hợp Tất Cả"
---

(sec-pipt-vi)=
## Mục Tiêu Học Tập

* So sánh và đối chiếu thuật ngữ của caches và virtual memory.
* Truy theo các bước truy cập memory hierarchy khi chúng ta giả định physically indexed, physically tagged caches.
* Sử dụng AMAT để động viên tại sao thiết kế hệ thống cho page fault rate cực thấp lại quan trọng cho hiệu năng.

::::{note} 🎥 Video Bài Giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/TO_oTALe3KM
:width: 100%
:title: "[CS61C FA20] Lecture 30.4 - Virtual Memory II: VM Performance"
:::

::::

Cuối cùng, _cuối cùng_ chúng ta đã sẵn sàng xem xét truy cập đến full memory hierarchy. Memory hierarchy này cải thiện hiệu năng như thế nào?

:::{figure} images/memory-hierarchy-full.png
:label: fig-memory-hierarchy-full-vi

Full memory hierarchy. Bây giờ, chúng ta xem xét truy cập đến memory caches, main memory (primary storage), và disk (secondary storage).
:::

## Virtual Memory và Caches

Virtual memory và caches khó làm việc cùng nhau vì chúng không sử dụng cùng thuật ngữ, cũng không được triển khai tương tự. Virtual memory là khái niệm lịch sử được tạo ra từ hạn chế của memory nhỏ; khái niệm này có trước caches, được xây dựng để làm cho hiệu năng nhanh. Tuy nhiên, cả hai đều là các tầng trong memory hierarchy.

Để so sánh virtual memory với caches, hãy xem xét một cái nhìn ngang của memory hierarchy trong @fig-memory-hierarchy-horizontal.

:::{figure} images/memory-hierarchy-horizontal.png
:label: fig-memory-hierarchy-horizontal-vi

Các tầng của hierarchy bên trái gần CPU hơn và truy cập nhanh hơn; khi chúng ta di chuyển sang phải, các modules càng xa CPU và truy cập chậm hơn nhiều.
:::

**Thuật ngữ: Memory units**. Blocks, pages, words, bytes đều là các đơn vị trong memory hierarchy. Trong @fig-memory-hierarchy-horizontal ở trên:

* **Caches** copy _blocks_ (hoặc lines) từ main memory. Trên [hệ thống hiện đại](#block-cache-size), blocks là 64B hoặc 128B.
* **Memory** được tổ chức thành _pages_. Các pages này được copy từ disk. Trên [hệ thống](#code-hive-memory) [hiện đại](#code-m4-memory), pages là 4-16 KiB.

**Bản sao dữ liệu**. Nhớ những gì chúng ta đã học khi lần đầu khám phá các tầng khác của memory hierarchy trong [phần trước](#sec-memory-hierarchy-copy):

```{embed} #sec-memory-hierarchy-copy
```

* **Caches** là bản sao quick-access của data trong main memory.
* **Main memory** là bản sao "quick"-access của data trên disk.
* Trong @fig-memory-hierarchy-copy, 

:::{figure} images/memory-hierarchy-copy.png
:label: fig-memory-hierarchy-copy-vi

🙂 data trong L1 cache cũng có sẵn trong một block của L2 cache, trên physical page của main memory, và trên disk page.
:::

Nhớ lại từ [phần trước](#sec-page-table-vi), page tables **không có data**; chúng giúp dịch addresses và hỗ trợ [demand paging](#sec-demand-paging-vi). 

:::{figure} images/memory-hierarchy-pt.png
:label: fig-memory-hierarchy-pt-vi

Với demand paging, pages trên disk được tải vào memory chỉ khi cần bởi process. Vị trí của mỗi page được theo dõi bởi status bits trong page table—ở đây, valid bit trong mỗi page table entry, kết hợp với physical page number (nếu valid bit được set).
:::

So sánh đầy đủ của hai phần này của memory hierarchy trong @tab-vm-vs-caches.

:::{table} Thuật ngữ của virtual memory vs. caches.
:label: tab-vm-vs-caches-vi

| Tính năng | Caches | Virtual Memory |
| :--- | :--- | :--- |
| **Trong memory hierarchy** | Caches ↔ Memory | Memory ↔ Disk |
| **Memory unit** | Line hoặc Block (~64 bytes) | Page (~4096 bytes) |
| **Miss** | Cache Miss | Page Fault |
| **Associativity** | Direct-mapped, N-way set associative, fully associative | "Fully associative" (vị trí được xác định bởi OS) |
| **Replacement policy** | Least-recently-used (LRU) hoặc random | LRU (phổ biến nhất), FIFO, hoặc random |
| **Write policy** | Write-through hoặc write-back | Write-back |

:::

@tab-vm-vs-caches ở trên không bao gồm thuật ngữ cho TLB, là cache của chúng ta cho address translations. Để phân biệt misses trong TLB với những cái trong memory caches, chúng ta sử dụng thuật ngữ: TLB hit, TLB miss.

## Physically Indexed, Physically Tagged Caches

Chúng ta muốn kết hợp mọi thứ: memory caches, TLB, page tables, disks—đủ thứ! Nhưng thứ tự chúng ta đặt mọi thứ như thế nào? Xem xét các câu hỏi sau khi bạn nhìn vào @fig-pipt-cloud:

* Cache có thể giữ requested data nếu corresponding page không ở trong main memory không?
* Khi nào chúng ta nên dịch virtual addresses?
* Trên một memory reference, chúng ta nên truy cập cái gì trước?

:::{figure} images/pipt-cloud.png
:label: fig-pipt-cloud-vi
:width: 100%
Kết hợp tất cả: thứ tự chúng ta truy cập mọi thứ là gì? Kịch bản này giả định một tầng caches.
:::

Các thiết kế phức tạp hơn tồn tại, nhưng trong class này chúng ta giả định **physically indexed, physically tagged (PIPT) caches**. Trong @fig-pipt, fully associative TLB sử dụng virtual page number để xây dựng tag, [^tlb-tio]. Ngược lại, memory cache sử dụng physical address để xây dựng tag và index của nó, và cache được indexed qua physical index này. Lưu ý rằng page offset và block offsets có kích thước khác nhau, vì blocks nhỏ hơn pages.

[^tlb-tio]: Trong low-associativity TLBs, virtual page number được chia thành TLB tag và TLB index; sau đó, TLB được indexed bởi "virtual index" này.

:::{figure} images/pipt.png
:label: fig-pipt-vi
:width: 100%
Physically indexed, physically tagged caches.
:::

Thiết kế PIPT cache xác định thứ tự truy cập như trong @fig-pipt-full:

1. **Address translation**: Trước tiên dịch virtual address thành physical address.
2. **Data access**: Sử dụng physical address để truy cập data trong memory hierarchy.

:::{figure} images/pipt-full.png
:label: fig-pipt-full-vi
:width: 100%
Với PIPT caches, address translation xảy ra trước. Kịch bản memory này giả định một tầng caches.
:::

:::{note} Giải thích của @fig-pipt-full:

Một process yêu cầu data tại một virtual address (VA) cho trước.

**Address translation**: Dịch virtual address thành physical address.

1. Truy cập **translation lookaside buffer** (thực hiện bởi memory manager) để xem virtual page number tương ứng có được dịch gần đây không.
    * Khi TLB hit: (Xem bước tiếp theo.)
    * Khi TLB miss:
      * Thực hiện **page table walk** để truy cập page table trong memory.
      * Nếu có **page fault** vì corresponding page table entry invalid, tải page từ disk.
      * Tại một thời điểm nào đó, ghi correct address translation từ page table entry này vào TLB.
1. Xây dựng physical address sử dụng physical page number từ corresponding TLB entry.

**Data access**: Truy cập data tại physical address trong memory hierarchy và trả về cho process.

1. Truy cập **cache** để xem data với physical address này có phải là block trong cache không. Với set-associative và direct-mapped caches, chia physical address thành physical tag, physical index, và block offset.[^pipt]
    * Khi cache hit: (Xem bước tiếp theo.)
    * Khi cache miss: Đi đến memory. Xem footnote cho multi-level caches.[^multi-level]
1. Truy cập **memory** để copy block vào cache.
1. Trả về requested data cho process.

[^pipt]: Thường, physical index và tag bao gồm physical page number.

[^multi-level]: Nếu có nhiều levels của caches, coi tất cả như một phần của block "Cache" trong @fig-pipt-full và giả định chúng đều là physically indexed, physically tagged. Nếu có miss trong higher-level cache, đi đến lower level of cache. Nếu lowest-level cache miss, thì đi đến memory và lấy block cho lowest-level cache, sau đó copy block vào second-lowest-level cache, v.v.

:::

## Nhìn Lại AMAT: Ảnh Hưởng của Paging

:::{note} Ôn lại AMAT

Ôn lại phần của chúng ta về [Average Memory Access Time](#sec-amat).

:::

Ở mức high-level, xem @tab-amat-cache-vm.

:::{table} Memory hierarchy metrics (ôn lại [thuật ngữ](#tab-cache-terminology)): Hit rate, hit time, miss rate, và miss penalty. Chúng ta bỏ qua TLB để đơn giản trong việc tính AMAT, nhưng độc giả nâng cao có thể thử kết hợp nó.
:label: tab-amat-cache-vm-vi

| Tính năng | Cache | Virtual Memory |
| :-- | :-- | :-- |
| Đơn vị | Block (32-64 B) | Page (4-16 KiB) |
| Miss rate | 1% đến 20% | 0.001% |
| Hit time | ≈ 1 cycle | ≈ 100 cycles |
| Miss penalty | ≈ 100 cycles | ≈ 5M cycles |

:::

Hãy tính AMAT cho một ví dụ cụ thể. Giả sử chúng ta có các tham số sau (không có TLB):

* L1 cache: Hit time 1 cycle, hit rate 95%
* L2 cache: Hit time 10 cycles, hit rate 60% (của L1 misses)
* DRAM: Hit time 200 cycles, với một hit rate nào đó
* Disk: 20,000,000 clock cycles.

Lưu ý rằng với 2 GHz clock, 200 cycles là 100 ns, và 20,000,000 cycles là 10 ms.

Giả sử chúng ta chỉ có DRAM và không bao giờ truy cập disk. Average memory access time trong trường hợp này là $AMAT_{no}$ bên dưới:

```{math}
\begin{aligned}
AMAT_{no} &= 1 + 0.05 \times (\text{L1 miss penalty}) \\
&= 1 + 0.05 \times (10 + 0.40 \times (\text{L2 miss penalty})) \\
&= 1 + 0.05 \times 10 + 0.05 \times 0.40 \times 200 \\
&= 5.5 \text{ clock cycles}
\end{aligned}
```

Với paging, tức là, disk access, định nghĩa rate $R$ là "hit rate" của chúng ta đến memory. Tương đương, $1-R$ là probability của page fault. AMAT trở thành:

```{math}
\begin{aligned}
AMAT &= 1 + 0.05 \times 10 + 0.05 \times 0.40 \times (200 + (1 - R) \times 20,000,000) \\
&= AMAT_{no} + (0.05 \times 0.40 \times (1 - R) \times 20,000,000)
\end{aligned}
```

Factor thứ hai là performance cost tỉ lệ với hiệu năng của hệ thống demand paging. Chúng ta đã đề cập ở trên trong @tab-amat-cache-vm rằng miss rate cho VM là 0.001%. Đây là page fault rate, $1 - R$. $1 - R$ = 0.001% = 0.00001 có vẻ như một rate nhỏ, nhưng chúng ta có thể thấy nhanh chóng AMAT bùng nổ với rates cao hơn:

* $R = 99.9999\%$:
  $$ AMAT = 5.5+(0.02 \times (.000001) \times 20,000,000)
  = 5.9 \text{ cycles}$$
* $R = 99.9\%$:
  $$ AMAT = 5.5+(0.02 \times (.001) \times 20,000,000)
  = 405.5 \text{ cycles}$$
* $R = 99\%$:
  $$ AMAT = 5.5+(0.02 \times (.01) \times 20,000,000)
  = 4005.5 \text{ cycles}$$

Cái cuối trong số này chậm hơn khoảng 680 lần so với cái đầu tiên. Đó thực sự, thực sự, THỰC SỰ chậm...!

Với phân tích này, chúng tôi hy vọng đã thuyết phục bạn **tốn kém** thế nào page faults, và tại sao chuyển sang software với OS để xác định page placement và replacement trong memory rất đáng giá.

Đó kết thúc virtual memory và khám phá của chúng ta về memory hierarchy! Chúc mừng!!!
