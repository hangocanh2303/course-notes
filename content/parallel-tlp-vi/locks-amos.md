---
title: Lock và Atomic Instruction
subtitle: Nội dung này không nằm trong phạm vi kiểm tra
---

(sec-locks-vi)=
## Mục tiêu học tập

- Giải thích vì sao cần lock để đồng bộ hóa việc truy cập vào bộ nhớ/trạng thái dùng chung.
- Dùng Bài toán Triết gia ăn tối để minh họa khi nào deadlock xảy ra.
- Mô tả cách hoạt động của atomic instruction trong assembly, ví dụ: atomic memory operation.

::::{note .dropdown} 🎥 Video bài giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 34.4 - Thread-Level Parallelism II: Synchronization\""} https://www.youtube.com/embed/Eumrdr9Oqys
:::
::::

::::{note .dropdown} 🎥 Video bài giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 35.1 - Thread-Level Parallelism III: Hardware Synchronization\""} https://www.youtube.com/embed/tJ9dqPYGb4E
:::
::::

Bản chất của đồng bộ hóa là giải quyết tranh chấp **tài nguyên dùng chung** — có thể là một vị trí trong bộ nhớ, thiết bị I/O, hay bất kỳ trạng thái nào cần chia sẻ. Critical section (vùng mã quan trọng) là những đoạn code chỉ cho phép tối đa một thread truy cập tại một thời điểm. Nói cách khác, truy cập độc quyền vào một đoạn lệnh assembly giúp đảm bảo truy cập độc quyền vào trạng thái dùng chung. Vậy những lệnh assembly "độc quyền" này trông như thế nào?

Trong phần này, chúng ta sẽ tìm hiểu về **lock**[^spinlocks] — một cơ chế để đảm bảo truy cập độc quyền vào tài nguyên dùng chung. Sau đó, chúng ta sẽ xem xét một số **atomic instruction** trong RISC-V.

[^spinlocks]: Cụ thể là [spinlock](https://en.wikipedia.org/wiki/Spinlock) (khóa quay). Các cơ chế đồng bộ khác như semaphore sẽ được học trong môn Hệ điều hành.

## Ví dụ minh họa: Mua sữa

Bạn và bạn cùng phòng cần thống nhất cách mua sữa sao cho không ai mua thừa. Cả hai dùng chung một tủ lạnh.

**Cách 1**: Cách đơn giản nhất không hiệu quả. Nếu bạn về nhà đúng lúc bạn cùng phòng đang đi mua sữa thì sao? Kết quả: hai hộp sữa trong tủ!

```{code #code-milk-1-vi} c
if milk not in fridge:
  buy milk at store
  put milk in fridge
```

**Cách 2**: Ý tưởng tiếp theo là dán note lên tủ lạnh trước khi đi mua. Nhưng vẫn có thể xảy ra tình huống hai hộp sữa. Xem tab bên dưới để hiểu tại sao.

::::{tab-set}
:::{tab-item} Code
```{code #code-milk-2-vi} c
if note not on fridge:
  if milk not in fridge:
    put note on fridge
    buy milk at store
    put milk in fridge
    take note off fridge
```
:::

:::{tab-item} Thứ tự thực thi
| Bước | Bạn                      | Bạn cùng phòng           |
| :--- | :----------------------- | :----------------------- |
| 1    | `if note not on fridge:` |                          |
| 2    | `if milk not in fridge:` |                          |
| 3    |                          | `if note not on fridge:` |
| 4    |                          | `if milk not in fridge:` |
| 5    | `put note on fridge`     |                          |
| 6    |                          | `put note on fridge`     |
| 7    | `buy milk at store`      |                          |
| 8    | `put milk in fridge`     |                          |
| 9    | `take note off fridge`   |                          |
| 10   |                          | `buy milk at store`      |
| 11   |                          | `put milk in fridge`     |
| 12   |                          | `take note off fridge`   |
:::
::::

Có thể tiếp tục thêm note, thêm điều kiện, nhưng vẫn không giải quyết được vấn đề gốc: bạn cùng phòng có thể xen vào giữa lúc bạn kiểm tra tủ lạnh và lúc bạn mua sữa.

## Lock

Giải pháp là dùng **lock** để cấp quyền truy cập độc quyền cho một thread (ở đây là bạn hoặc bạn cùng phòng). Nhiều thread có thể cố gắng lấy lock, nhưng chỉ một thread được giữ lock tại một thời điểm.

Lock có hai thao tác:\[^spinlock]

- **Acquire**: Cố gắng lấy lock. Nếu được thì tiếp tục, không thì đợi rồi thử lại.
- **Release**: Trả lock (chỉ có tác dụng nếu ta đang giữ lock).

Khái niệm lock quen thuộc như cabin toilet công cộng vậy. Một người vào cabin (tài nguyên dùng chung) rồi khóa cửa ("acquire" lock). Người khác phải đợi đến khi người đó mở khóa ("release" lock) mới vào được.

**Cách 3**: Với lock, ta có thể đảm bảo không bao giờ có quá một hộp sữa trong tủ lạnh:

::::{tab-set}
:::{tab-item} Code
```{code #code-milk-3-vi} c
acquire fridgelock
  if milk not in fridge:
    buy milk at store
    put milk in fridge
release fridgelock
```
:::

:::{tab-item} Thứ tự thực thi
| Bước | Bạn                      | Bạn cùng phòng              |
| :--- | :----------------------- | :-------------------------- |
| 1    | `acquire fridgelock`     |                             |
| 2    |                          | `acquire fridgelock // đợi` |
| 3    | `if milk not in fridge:` |                             |
| 4    | `buy milk at store`      |                             |
| 5    | `put milk in fridge`     |                             |
| 6    | `release fridgelock`     |                             |
| 7    |                          | `if milk not in fridge:`    |
| 8    |                          | `buy milk at store`         |
| 9    |                          | `put milk in fridge`        |
| 10   |                          | `release fridgelock`        |
:::
::::

### Deadlock (bế tắc)

Lock mang lại một vấn đề mới: **deadlock** (bế tắc). Đây là trạng thái mà hệ thống không thể tiến triển vì mọi thứ đều đang chờ nhau.

:::{figure #fig-traffic-jam-vi width="60%" alt="\"Hình chụp từ trên cao các xe bị kẹt tại ngã tư, mỗi làn chờ làn khác tạo thành vòng tròn — không xe nào nhúc nhích được. Đây chính là minh họa cho circular wait trong locking.\""} images/traffic-jam.jpg
Ví dụ kinh điển về deadlock là kẹt xe — không xe nào di chuyển được vì mỗi xe đều bị xe khác chặn. Nguồn: [Reddit](https://www.reddit.com/r/pics/comments/6qulze/traffic_deadlock/)
:::

Một ví dụ nổi tiếng trong khoa học máy tính là **bài toán triết gia ăn tối** (dining philosophers problem).[^djikstra] Giả sử có loại mì spaghetti đặc biệt phải ăn bằng hai nĩa (một trái, một phải). Mỗi triết gia chỉ có thể hoặc suy nghĩ hoặc ăn.

Xét giải pháp sau cho mỗi triết gia:

[^djikstra]: Bài toán này do Edsger Dijkstra đề xuất năm 1965. [Wikipedia](https://en.wikipedia.org/wiki/Dining_philosophers_problem)

::::{grid} 2
:::{grid-item}
- Suy nghĩ cho đến khi nĩa trái rảnh, rồi nhặt lên
- Suy nghĩ cho đến khi nĩa phải rảnh, rồi nhặt lên
- Khi có cả hai nĩa thì ăn một lúc
- Đặt nĩa trái xuống
- Đặt nĩa phải xuống
- Lặp lại từ đầu
:::
::::

::::{grid-item}
:::{figure #fig-dining-philosophers-vi width="60%" alt="Minh họa bài toán triết gia ăn tối."} images/dining-philosophers.jpg
Mỗi triết gia có một bát mì và có thể với lấy hai nĩa ở hai bên. [Wikipedia](https://commons.wikimedia.org/wiki/File:Dining_philosophers_diagram.jpg)
:::
::::

Giải pháp này có thể dẫn đến deadlock. Giả sử tất cả triết gia đồng loạt nhặt nĩa trái. Lúc này ai cũng đang chờ nĩa phải — và sẽ chờ mãi mãi.

Để tránh deadlock trong chương trình đa luồng, ta phải đảm bảo các thread không thể đan xen các thao tác bộ nhớ theo cách tạo ra vòng chờ: thread A giữ lock 1 và chờ lock 2, trong khi thread B giữ lock 2 và chờ lock 1.

:::{warning} Lock rất khó dùng đúng
Lock là **công cụ** để đồng bộ hóa tài nguyên dùng chung giữa các thread. Thay vì làm việc trực tiếp với lock, nên dùng các trừu tượng cấp cao hơn như critical section. Dù critical section không loại bỏ hoàn toàn deadlock, nhưng nó giúp gom các thao tác độc quyền vào một chỗ, dễ quản lý hơn.

Nếu tò mò, OpenMP có hỗ trợ lock. Xem [tài liệu OpenMP](https://www.openmp.org/spec-html/5.0/openmpse31.html). Hoặc học môn Hệ điều hành!
:::

### Cách cài đặt ngây thơ

Với tập lệnh hiện tại, bất kỳ cách cài đặt lock nào vẫn có thể gây ra data race khi các thread đan xen nhau.

Xét một "lock" trong bộ nhớ dùng chung tại địa chỉ `0x55550000`. Giá trị `0` nghĩa là lock đang mở, `1` nghĩa là lock đang khóa. Ta dùng `t0` để kiểm tra trạng thái lock, và `t1` để lưu giá trị cần ghi.

Thử viết `acquire` và `release` bằng assembly RISC-V. Xem tab bên dưới để thấy cách cả hai thread đều có thể nghĩ mình đã lấy được lock:

::::{tab-set}
:::{tab-item} Code
```{code #code-lock-naive-vi} bash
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

:::{tab-item} Thứ tự thực thi
| Bước | Thread 1             | Thread 2             |
| :--- | :------------------- | :------------------- |
| 1    | `li t1, 1`           |                      |
| 2    |                      | `li t1, 1`           |
| 3    | `try: lw t0, 0(s0)`  |                      |
| 4    |                      | `try: lw t0, 0(s0)`  |
| 5    | `bnez t0, try`       |                      |
| 6    |                      | `bnez t0, try`       |
| 7    | `lock: sw t1, 0(s0)` |                      |
| 8    |                      | `lock: sw t1, 0(s0)` |

Cách cài đặt `acquire` này về cơ bản lặp lại vấn đề của [Cách 2](#code-milk-2-vi) "dán note" ở ví dụ mua sữa!
:::
::::

:::{warning} Vấn đề đan xen bộ nhớ
Lỗi nằm ở "khoảng trống" giữa hai thao tác bộ nhớ cần thiết để **acquire** lock:

- "Test": đọc bộ nhớ để kiểm tra trạng thái lock (`lw`)
- "Set": ghi bộ nhớ để cập nhật trạng thái lock (`sw`)

Một cách cài đặt lock đúng phải ngăn chặn **mọi thao tác xen vào** giữa hai bước này. Hai thao tác bộ nhớ phải thực hiện **nguyên tử** (atomically) — như thể xảy ra cùng lúc, không thể chia cắt.
:::

## Atomic Instruction (lệnh nguyên tử)

Để cài đặt lock và các cơ chế đồng bộ khác, ta cần hỗ trợ từ phần cứng ở mức assembly. Phần cứng phải ngăn thread khác thay đổi giá trị giữa các thao tác bộ nhớ của lock.[^nb] RISC-V và các ISA khác hỗ trợ **atomic instruction** cho việc đọc-ghi bộ nhớ.

[^nb]: Hỗ trợ này cần thiết dù hệ thống có một hay nhiều CPU, vì ngắt hệ điều hành có thể gây chuyển đổi thread bất cứ lúc nào.

**Atomic instruction** là lệnh mà tất cả lệnh khác phải hoàn thành hoàn toàn trước hoặc sau nó — không có chuyện xen ngang.

Atomic instruction trông như tổ hợp của các lệnh thông thường, ví dụ: đọc rồi ghi vào cùng một địa chỉ. Nhưng để thực hiện đọc-ghi này một cách _nguyên tử_, phần cứng phải được thiết kế để không cho phép bất kỳ truy cập nào khác vào địa chỉ đó trong khoảng giữa.

Có hai cách tiếp cận phổ biến để cài đặt lock,[^spinlocks] cả hai đều được RISC-V extension hỗ trợ:

- Atomic instruction đơn: một lệnh hoán đổi thanh ghi với bộ nhớ, ví dụ `amoswap` hoặc compare-and-swap. [RISC-V Zaamo extension](https://github.com/riscv/riscv-zaamo-zalrsc)
- Cặp lệnh atomic: load-reserved và store-conditional. [RISC-V Zalrsc extension](https://github.com/riscv/riscv-zaamo-zalrsc)

Chi tiết cài đặt các extension này nằm ngoài phạm vi bài học.

### (Zaamo) Cài đặt lock với Atomic Swap

Extension Zaamo cung cấp **atomic memory operation** (**AMO**) — thực hiện nguyên tử một phép toán trên một giá trị trong bộ nhớ, đồng thời trả về giá trị ban đầu vào thanh ghi đích.

Lệnh AMO trong RISC-V là R-Type với dạng `amoinst rd rs2 (rs1)`:

- Lấy giá trị tại địa chỉ trong `rs1` và load vào `rd`
- Thực hiện phép toán giữa giá trị đó với `rs2`
- Store kết quả trở lại địa chỉ trong `rs1`

RISC-V hỗ trợ AMO với các phép: swap, add, and/or/xor, min/max, min/max unsigned.

Cài đặt lock dùng AMO hoạt động như sau. Khi `acquire`, nếu giá trị cũ của lock là 1 thì thread khác đang giữ lock, ta phải "quay" (spin) và thử lại cho đến khi giá trị cũ là 0.

```{code #code-lock-amo-vi} bash
# acquire
        li             t0 1
try:    amoswap.w.aq   t0 t0 (s0)
        bnez           t0 try
locked: # đã khóa thành công

# release
unlock: amoswap.w.rl  x0 x0 (s0)
```

Code này trông giống [cách cài đặt ngây thơ](#code-lock-naive-vi), nhưng bây giờ dùng AMO thay cho `lw` và `sw` riêng lẻ.

Atomic swap khó cài đặt vì nó yêu cầu cả đọc và ghi bộ nhớ trong một lệnh đơn. Từ kiến thức xây dựng datapath, ta biết điều này không chỉ khó mà còn kém hiệu quả, có thể làm chậm xung nhịp hệ thống.

### (Zalrsc) Cài đặt lock với Load-Reserved/Store-Conditional

Cách tiếp cận khác dùng một cặp lệnh (một đọc, một ghi) mà về tổng thể là atomic. Ý tưởng: nếu _cặp lệnh_ thực thi thành công, nghĩa là không có gì khác đã thay đổi giá trị trong khoảng giữa.

Cặp atomic instruction phổ biến:

- `lr rd (rs1)`: **Load reserved** (nạp có đặt chỗ). Lấy giá trị tại địa chỉ trong `rs1` và load vào `rd`. Đồng thời đánh dấu "đặt chỗ" cho địa chỉ này.
- `sc rd rs2 (rs1)`: **Store conditional** (ghi có điều kiện).
  - Nếu "đặt chỗ" vẫn còn hiệu lực, ghi giá trị `rs2` vào địa chỉ trong `rs1`, rồi đặt `rd = 0` (thành công).
  - Nếu "đặt chỗ" đã bị hủy (tức là ai đó đã ghi vào địa chỉ đó), không ghi gì cả, đặt `rd ≠ 0` (thất bại).

Cài đặt lock dùng load-reserved/store-conditional:

```{code} bash
# acquire
        li   t2  1
try:    lr   t1 (s1)
        bne  t1 x0 try
        sc   t0 t2 (s1)
        bnez t0 try
locked: # đã khóa thành công
...

# release
unlock: sw x0 0(s1)
```
