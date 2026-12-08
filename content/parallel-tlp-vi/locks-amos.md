---
title: "Locks, Atomic Instructions"
subtitle: Nội dung này không được kiểm tra
---

(sec-locks-vi)=
## Mục tiêu học tập

* Giải thích tại sao lock cần thiết để triển khai synchronization của các truy cập đến shared memory/state.
* Sử dụng Dining Philosophers Problem để giải thích khi nào deadlock xảy ra.
* Mô tả hành vi của atomic instruction trong assembly, ví dụ, atomic memory operations.

::::{note} 🎥 Video bài giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/Eumrdr9Oqys
:width: 100%
:title: "[CS61C FA20] Lecture 34.4 - Thread-Level Parallelism II: Synchronization"
:::

::::

::::{note} 🎥 Video bài giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/tJ9dqPYGb4E
:width: 100%
:title: "[CS61C FA20] Lecture 35.1 - Thread-Level Parallelism III: Hardware Synchronization"
:::
::::

<!-- TODO: find timestamps and break up this section.
atomic operations
RISC-V critical section
openMP critical section
openMP locks
openMP for loop
deadlock
openMP timing
-->

Thách thức cốt lõi của synchronization là tranh chấp **shared resources**, ví dụ, một vị trí cụ thể trong bộ nhớ, một thiết bị I/O, hoặc (nói chung) một trạng thái nào đó. Critical section chỉ định các đoạn code phải được truy cập exclusive bởi nhiều nhất một thread tại bất kỳ thời điểm nào. Trong thực tế, việc truy cập exclusive này đến một đoạn assembly instruction từ đó cho phép truy cập exclusive đến shared state. Nhưng các "exclusive access" assembly instruction này trông như thế nào?

Trong phần này, chúng ta đầu tiên giới thiệu khái niệm **lock**[^spinlocks-vi], là cơ chế khái niệm để triển khai exclusive access đến shared state. Sau đó, chúng ta mô tả một số **atomic** assembly instruction trong RISC-V.

[^spinlocks-vi]: Cụ thể, chúng ta sẽ mô tả một [spinlock](https://en.wikipedia.org/wiki/Spinlock). Xem khóa hệ điều hành để biết các synchronization primitive khác, như semaphore.

## Phép so sánh: Mua sữa

Bạn và bạn cùng phòng muốn thỏa thuận cách mua sữa. Cả hai sẽ sử dụng cùng một quy trình. Giả sử có một tủ lạnh chung.

**Cách tiếp cận 1**: Cách tiếp cận dưới đây sẽ không hoạt động. Ví dụ, điều gì xảy ra nếu bạn về nhà trong khi bạn cùng phòng đang đi mua sữa? Khi bạn mua sữa, bạn sẽ có hai hộp sữa trong tủ lạnh!

```{code} c
:label: code-milk-1-vi
if milk not in fridge:
  buy milk at store
  put milk in fridge
```

**Cách tiếp cận 2**: Bước tiếp theo hợp lý là để lại một ghi chú dán trên tủ lạnh khi chúng ta bước ra ngoài mua sữa. Ngay cả với hệ thống tin nhắn ghi chú chung này, chúng ta vẫn có thể gặp phải hai hộp sữa trong tủ lạnh. Nhấp vào các tab bên dưới để xem cách.

::::{tab-set}

:::{tab-item} Code

```{code} c
:label: code-milk-2-vi

if note not on fridge:
  if milk not in fridge:
    put note on fridge
    buy milk at store
    put milk in fridge
    take note off fridge
```

:::

:::{tab-item} Mẫu truy cập

| Bước | Bạn | Bạn cùng phòng |
| :--- | :--- | :--- |
| 1 | `if note not on fridge:` | |
| 2 | &nbsp;&nbsp;`if milk not in fridge:` | |
| 3 | | `if note not on fridge:`|
| 4 | | &nbsp;&nbsp;`if milk not in fridge:` |
| 5 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`put note on fridge` | |
| 6 | | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`put note on fridge` |
| 7 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`buy milk at store` | |
| 8 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`put milk in fridge` | |
| 9 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`take note off fridge` | |
| 10 | | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`buy milk at store` |
| 11 | | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`put milk in fridge` |
| 12 | | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`take note off fridge` |

:::
::::

Chúng ta có thể tiếp tục theo hướng này—thêm nhiều tin nhắn và ghi chú hơn—nhưng các giải pháp này không giải quyết vấn đề chính: rằng bạn cùng phòng có thể chen vào giữa việc bạn kiểm tra tủ lạnh và việc bạn mua sữa.

## Locks

Một giải pháp là sử dụng **lock** để cấp cho thread (ở đây, bạn hoặc bạn cùng phòng) exclusive access đến shared resource. Mỗi thread (vâng, bạn hoặc bạn cùng phòng) có thể cố gắng "acquire" lock, nhưng chỉ một thread có thể có lock tại một thời điểm.

Về mặt hình thức, có hai thao tác với lock:[^spinlock-vi]

* **Acquire**: Cố gắng acquire lock. Nếu thành công, tiếp tục. Nếu không, đợi một chút và thử lại sau.
* **Release**: Mở khóa lock và tiếp tục (chỉ hoạt động nếu chúng ta ban đầu có lock).

[^spinlock-vi]: Cụ thể, chúng ta sẽ mô tả một [spinlock](https://en.wikipedia.org/wiki/Spinlock). Xem khóa hệ điều hành để biết các synchronization primitive khác, như semaphore.

Bạn đã thấy khái niệm lock trước đó trong các cabin toilet công cộng. Một người vào cabin (shared resource) và khóa cửa ("acquire" lock). Những người khác đợi cho đến khi người đó mở khóa cửa ("release" lock) để chỉ ra rằng cabin có sẵn.

**Cách tiếp cận 3**: Với lock, chúng ta có thể triển khai thành công quy trình mua sữa trong đó có nhiều nhất một hộp sữa trong tủ lạnh tại bất kỳ thời điểm nào. Nhấp vào các tab bên dưới để xem cách.


::::{tab-set}

:::{tab-item} Code

```{code} c
:label: code-milk-3-vi

acquire fridgelock
  if milk not in fridge:
    buy milk at store
    put milk in fridge
release fridgelock
```

:::

:::{tab-item} Mẫu truy cập

| Bước | Bạn | Bạn cùng phòng |
| :--- | :--- | :--- |
| 1 | `acquire fridgelock` |
| 2 | | `acquire fridgelock // wait` |
| 3 | &nbsp;&nbsp;`if milk not in fridge:` | |
| 4 | &nbsp;&nbsp;&nbsp;&nbsp;`buy milk at store` | |
| 5 | &nbsp;&nbsp;&nbsp;&nbsp;`put milk in fridge` | |
| 6 | `release fridgelock` | |
| 7 | | &nbsp;&nbsp;`if milk not in fridge:` |
| 8 | | &nbsp;&nbsp;&nbsp;&nbsp;`buy milk at store` |
| 9 | | &nbsp;&nbsp;&nbsp;&nbsp;`put milk in fridge` |
| 10 | | `release fridgelock` |

:::
::::

### Deadlock

Việc giới thiệu lock tạo ra một vấn đề mới: **deadlock**. **Deadlock** là trạng thái hệ thống trong đó không có tiến trình nào có thể tiếp tục vì mọi thứ đều bị khóa chờ đợi thứ khác.

:::{figure} images/traffic-jam.jpg
:label: fig-traffic-jam-vi
:width: 60%
:alt: "Ảnh chụp hoặc sơ đồ nhìn từ trên không được cách điệu của các phương tiện bị kẹt tại ngã tư, mỗi làn đang chờ đợi làn khác trong một vòng lặp nên không xe nào có thể di chuyển—phản ánh circular wait trong locking. Chú thích liên kết phép so sánh hình ảnh với các thread giữ lock trong khi chờ đợi các thread khác."

Một deadlock kinh điển là kẹt xe, nơi không xe nào có thể di chuyển vì mỗi xe đều bị chặn bởi xe khác. Nguồn hình ảnh: [Reddit](https://www.reddit.com/r/pics/comments/6qulze/traffic_deadlock/)
:::

Một ví dụ CS kinh điển, **dining philosophers problem**, minh họa cách deadlock có thể xảy ra.[^djikstra-vi] Giả sử có một loại spaghetti đặc biệt phải được ăn bằng hai dĩa (một dĩa trái, một dĩa phải). Mỗi triết gia chỉ có thể suy nghĩ HOẶC ăn. 
Xem xét một đề xuất trong đó mỗi triết gia được hướng dẫn hành xử như sau:

[^djikstra-vi]: Dining Philosophers Problem được đặt ra lần đầu tiên bởi Edsger Dijkstra vào năm 1965. [Wikipedia](https://en.wikipedia.org/wiki/Dining_philosophers_problem)

:::::{grid} 2

::::{grid-item}

* suy nghĩ trừ khi dĩa trái có sẵn; khi có, nhặt nó lên;
* suy nghĩ trừ khi dĩa phải có sẵn; khi có, nhặt nó lên;
* khi cả hai dĩa đều được cầm, ăn trong một khoảng thời gian cố định;
* đặt dĩa trái xuống;
* đặt dĩa phải xuống;
* lặp lại từ đầu.
::::

:::::

::::{grid-item}

:::{figure} images/dining-philosophers.jpg
:label: fig-dining-philosophers-vi
:width: 60%
:alt: Một minh họa của dining philosophers problem.

Trong bài toán, mỗi triết gia có một bát spaghetti và có thể với tới hai dĩa ở hai bên của họ. [Wikipedia](https://commons.wikimedia.org/wiki/File:Dining_philosophers_diagram.jpg)
:::
::::

Thuật toán được đề xuất này có thể dẫn đến deadlock. Giả sử tất cả các triết gia nhặt dĩa trái của họ "cùng một lúc" (tức là, ngay sau nhau). Tất cả đều bị kẹt chờ đợi dĩa phải và sẽ bị kẹt suy nghĩ mãi mãi.

Để tránh deadlock trong các chương trình đa luồng, chúng ta phải đảm bảo rằng nhiều thread không thể xen kẽ nhiều truy cập shared memory theo cách "khóa chết" con đường phía trước, bởi vì một thread đã acquire một lock và đang chờ để acquire lock thứ hai, nhưng lock thứ hai đã được acquire bởi thread thứ hai đang chờ để acquire lock thứ nhất. 

:::{warning} Lock rất khó

Lock là **phương tiện** để triển khai synchronization của shared resource giữa các thread. Thay vì làm việc trực tiếp với lock, chúng tôi đề xuất chỉ định critical section trong ngôn ngữ cấp cao hơn. Mặc dù critical section không hoàn toàn ngăn chặn deadlock, chúng là một abstraction cấp cao hơn gom nhóm exclusive access đến shared state.

Cho những ai thực sự tò mò, OpenMP có lock directive. Xem [tài liệu OpenMP](https://www.openmp.org/spec-html/5.0/openmpse31.html). Hoặc học khóa Hệ điều hành!

:::

### Triển khai naïve: Lock

Với tập instruction hiện tại của chúng ta, bất kỳ triển khai lock nào vẫn có thể gây ra data race khi các thread xen kẽ.

Xem xét một "lock" trong shared memory @ `0x55550000`. Cho giá trị `0` tại địa chỉ này nghĩa là lock đã được mở khóa (open), và `1` nghĩa là lock đã bị khóa (closed). Giả sử chúng ta sử dụng thanh ghi `t0` để kiểm tra trạng thái lock, và chúng ta sử dụng `t1` để tạm thời lưu trữ immediate để ghi vào lock trong bộ nhớ.

Giả sử chúng ta viết các thủ tục `acquire` và `release` sử dụng assembly instruction RISC-V. Nhấp vào các tab bên dưới để xem cách cả hai thread có thể nghĩ rằng họ đã acquire được lock duy nhất:

::::{tab-set}

:::{tab-item} Code
```{code} bash
:label: code-lock-naive-vi

# acquire
      li   t1 1
try:  lw   t0 0(s0)
      bnez t0 try
lock: sw   t1 0(s0)

...
# release
      sw   x0 0(s0)

```
:::

:::{tab-item} Mẫu truy cập
| Bước | Thread 1 | Thread 2 |
| :--- | :--- | :--- |
| 1 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`li t1, 1` | |
| 2 | | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`li t1, 1` |
| 3 | &nbsp;&nbsp;`try: lw t0, 0(s0)` | |
| 4 | | &nbsp;&nbsp;`try: lw t0, 0(s0)` |
| 5 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bnez t0, try` | |
| 6 | | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bnez t0, try` |
| 7 | `lock: sw t1, 0(s0)` | |
| 8 | | `lock: sw t1, 0(s0)` |

Thật không may, triển khai `acquire` này về cơ bản tái tạo [Cách tiếp cận 2](#code-milk-2-vi) "ghi chú dán" từ phép so sánh sữa của chúng ta!
:::


::::


:::{warning} Xen kẽ truy cập bộ nhớ

Vấn đề xuất phát từ "khoảng trống" giữa hai truy cập bộ nhớ cần thiết để **acquire** lock:

* "Test": đọc bộ nhớ để kiểm tra trạng thái của lock với `lw`
* "Set": ghi bộ nhớ để cập nhật trạng thái của lock với `sw`

Bất kỳ triển khai lock hợp lý nào cũng phải ngăn chặn **bất kỳ truy cập xen kẽ nào** giữa các truy cập bộ nhớ này. Hai truy cập bộ nhớ phải xuất hiện như đã xảy ra **nguyên tử** (atomically).
:::

## Atomic Instructions

Để triển khai lock và các synchronization primitive khác, chúng ta cần hỗ trợ cấp thấp hơn ở cấp assembly. Hỗ trợ phần cứng này phải ngăn chặn kẻ xâm nhập (ví dụ, một thread khác) thay đổi các giá trị giữa các truy cập bộ nhớ cần thiết trong lock.[^nb-vi] RISC-V và các ISA khác hỗ trợ **atomic instruction** cho đọc bộ nhớ và ghi bộ nhớ.

[^nb-vi]: Lưu ý rằng hỗ trợ cấp assembly như vậy là cần thiết bất kể hệ thống là uniprocessor hay multicore, vì OS interrupt sẽ kích hoạt thread context switch.

**Atomic instruction** là các instruction mà tất cả các instruction khác phải dường như xảy ra hoàn toàn trước hoặc sau thao tác của atomic instruction.

Atomic instruction bề ngoài là các tổ hợp của các instruction hiện có, ví dụ, đọc và ghi vào một vị trí bộ nhớ duy nhất. Tuy nhiên, để triển khai đọc-ghi này _nguyên tử_, phần cứng phải được thiết kế để không cho phép bất kỳ truy cập nào khác đến vị trí bộ nhớ đó giữa thao tác đọc và ghi.

Đây là hai cách tiếp cận phổ biến để triển khai lock,[^spinlocks-vi] cả hai đều được hỗ trợ với RISC-V extension:

* Atomic instruction đơn: instruction đơn hoán đổi thanh ghi với bộ nhớ, ví dụ, `amoswap` hoặc compare-and-swap. [RISC-V Zaamo extension](https://github.com/riscv/riscv-zaamo-zalrsc)
* Cặp instruction có hiệu lực nguyên tử, ví dụ, load-reserved, store-conditional. [RISC-V Zalrsc extension](https://github.com/riscv/riscv-zaamo-zalrsc)

Việc triển khai các extension instruction này nằm ngoài phạm vi.

### (Zaamo) Triển khai Lock với Atomic Swap

Zaamo extension triển khai **atomic memory operations** (**AMOs**), thực hiện nguyên tử một thao tác trên operand trong bộ nhớ và đặt thanh ghi đích thành giá trị bộ nhớ ban đầu. 

RISC-V AMO là R-Type instruction với định dạng `amoinst rd rs2 (rs1)` thực hiện như sau:

* lấy giá trị được trỏ đến bởi `rs1` và load vào `rd`
* áp dụng thao tác cho giá trị đó với nội dung trong `rs2`
* store kết quả trở lại nơi `rs1` trỏ đến

RISC-V hỗ trợ các atomic instruction này với: swap, add, and/or/xor, min/max, min/max unsigned.

Triển khai AMO lock hoạt động như sau. Khi `acquire`, nếu trạng thái lock trước đó cũng là 1, thì thread khác có lock, nên chúng ta "spin" và thử lại cho đến khi trạng thái lock trước đó là 0.

```{code} bash
:label: code-lock-amo-vi

# acquire
        li             t0 1
try:    amoswap.w.aq   t0 t0 (s0)
        bnez           t0 try
locked: # already locked now

# release
unlock: amoswap.w.rl  x0 x0 (s0)
```

Code ở trên trông rất giống với [triển khai naïve](#code-lock-naive-vi) của chúng ta, nhưng bây giờ chúng ta sử dụng AMO thay cho `lw` và `sw`.

Một thao tác atomic memory swap đơn lẻ khó triển khai vì nó yêu cầu cả đọc và ghi bộ nhớ trong một instruction duy nhất.
Chúng ta biết từ việc xây dựng datapath rằng điều này không chỉ khó mà còn không hiệu quả, có khả năng dẫn đến hệ thống đồng hồ chậm hơn.

### (Zalrsc) Triển khai Lock với Load-Reserved/Store-Conditional

Một cách tiếp cận thay thế cho atomic instruction sử dụng một cặp instruction (một đọc, một ghi) có hiệu lực nguyên tử. Để làm vậy, chúng ta giả định một định nghĩa thành công khác. Nếu _cặp_ thực thi thành công, thì không có gì khác đã thay đổi giá trị giữa cặp instruction.

Chúng ta thảo luận một cặp atomic instruction phổ biến:

* `lr rd (rs1)`: Load reserved. Lấy giá trị được trỏ đến bởi `rs1` và load vào `rd`. Thêm reservation ở đâu đó.
* `sc rd rs2 (rs1)`: Store conditional.
  * Nếu reservation vẫn còn hợp lệ, store nội dung trong `rs2` vào vị trí được trỏ đến bởi `rs1`. Sau đó đặt trạng thái trong `rd` thành `0` (thành công).
  * Nếu reservation không hợp lệ (tức là, giá trị được trỏ đến bởi `rs1` đã thay đổi), không store gì và đặt trạng thái trong rd thành khác không (thất bại)

Triển khai load-reserved/store-conditional lock hoạt động như sau:

```{code} bash
# acquire
        li   t2  1
try:    lr   t1 (s1)
        bne  t1 x0 try
        sc   t0 t2 (s1)
        bnez t0 try
locked: # do nothing
...

# release
unlock: sw x0 0(s1)
```
