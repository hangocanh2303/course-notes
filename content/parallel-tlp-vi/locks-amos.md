---
title: Lock, Atomic Instruction
subtitle: Nội dung này không được kiểm tra
---

(sec-locks-vi)=
## Mục Tiêu Học Tập

- Giải thích tại sao lock cần thiết để triển khai đồng bộ hóa truy cập vào bộ nhớ/trạng thái chia sẻ.
- Sử dụng Bài Toán Triết Gia Ăn Tối để minh họa khi nào deadlock xảy ra.
- Mô tả hành vi của atomic instruction trong assembly, ví dụ: atomic memory operation.

::::{note .dropdown} 🎥 Video Bài Giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 34.4 - Thread-Level Parallelism II: Synchronization\""} https://www.youtube.com/embed/Eumrdr9Oqys
:::
::::

::::{note .dropdown} 🎥 Video Bài Giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 35.1 - Thread-Level Parallelism III: Hardware Synchronization\""} https://www.youtube.com/embed/tJ9dqPYGb4E
:::
::::

Thách thức cốt lõi của đồng bộ hóa là tranh chấp **tài nguyên chia sẻ**, ví dụ: một vị trí cụ thể trong bộ nhớ, thiết bị I/O, hoặc (nói chung) một số trạng thái. Critical section chỉ định các đoạn code phải được truy cập độc quyền bởi nhiều nhất một thread đơn tại bất kỳ thời điểm nào. Trong thực tế, truy cập độc quyền vào một đoạn lệnh assembly từ đó cho phép truy cập độc quyền vào trạng thái chia sẻ. Nhưng các lệnh assembly "truy cập độc quyền" này có thể trông như thế nào?

Trong phần này, chúng ta đầu tiên giới thiệu khái niệm **lock**[^spinlocks], là một cơ chế khái niệm để triển khai truy cập độc quyền vào trạng thái chia sẻ. Sau đó, chúng ta mô tả một số lệnh assembly **atomic** trong RISC-V.

[^spinlocks]: Cụ thể, chúng ta sẽ mô tả [spinlock](https://en.wikipedia.org/wiki/Spinlock) (khóa quay). Xem khóa hệ điều hành để biết các primitive đồng bộ hóa khác, như semaphore (cờ hiệu).

## Phép Loại Suy: Mua Sữa

Bạn và bạn cùng phòng muốn thỏa thuận về cách mua sữa. Cả hai sẽ sử dụng cùng một quy trình. Giả sử có tủ lạnh chia sẻ.

**Cách tiếp cận 1**: Cách tiếp cận bên dưới sẽ không hoạt động. Ví dụ, nếu bạn về nhà trong khi bạn cùng phòng đang đi mua sữa? Một khi bạn mua sữa, bạn sẽ có hai hộp sữa trong tủ lạnh!

```{code #code-milk-1-vi} c
if milk not in fridge:
  buy milk at store
  put milk in fridge
```

**Cách tiếp cận 2**: Bước tiếp theo hợp lý là để lại sticky note trên tủ lạnh khi chúng ta bước ra để mua sữa. Ngay cả với hệ thống tin nhắn note chia sẻ này, chúng ta vẫn có thể gặp hai hộp sữa trong tủ lạnh. Click các tab bên dưới để xem cách.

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

:::{tab-item} Mẫu Truy Cập
| Bước | Bạn                          | Bạn cùng phòng               |
| :--- | :--------------------------- | :--------------------------- |
| 1    | `if note not on fridge:`     |                              |
| 2    |   `if milk not in fridge:`   |                              |
| 3    |                              | `if note not on fridge:`     |
| 4    |                              |   `if milk not in fridge:`   |
| 5    |       `put note on fridge`   |                              |
| 6    |                              |       `put note on fridge`   |
| 7    |       `buy milk at store`    |                              |
| 8    |       `put milk in fridge`   |                              |
| 9    |       `take note off fridge` |                              |
| 10   |                              |       `buy milk at store`    |
| 11   |                              |       `put milk in fridge`   |
| 12   |                              |       `take note off fridge` |
:::
::::

Chúng ta có thể tiếp tục theo con đường này—thêm nhiều tin nhắn và note hơn—nhưng các giải pháp này không giải quyết vấn đề chính: rằng bạn cùng phòng có thể chen vào giữa bạn kiểm tra tủ lạnh và bạn mua sữa.

## Lock

Một giải pháp là sử dụng **lock** để cấp cho thread (ở đây, bạn hoặc bạn cùng phòng) truy cập độc quyền vào tài nguyên chia sẻ. Mỗi thread (tốt, bạn hoặc bạn cùng phòng) có thể cố gắng "acquire" lock, nhưng chỉ một thread có thể có lock tại một thời điểm.

Chính thức, có hai thao tác với lock:\[^spinlock]

- **Acquire**: Cố gắng acquire lock. Nếu thành công, tiếp tục. Nếu không, chờ một chút và thử lại sau.
- **Release**: Mở khóa lock và tiếp tục (chỉ hoạt động nếu chúng ta ban đầu có lock).

Bạn đã thấy khái niệm lock trước đây trong các cabin toilet công cộng. Một người vào cabin (tài nguyên chia sẻ) và khóa cửa ("acquire" lock). Những người khác chờ cho đến khi người đó mở khóa cửa ("release" lock) để chỉ ra cabin có sẵn.

**Cách tiếp cận 3**: Với lock, chúng ta có thể triển khai thành công quy trình mua sữa trong đó có nhiều nhất một hộp sữa trong tủ lạnh tại bất kỳ thời điểm nào. Click các tab bên dưới để xem cách.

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

:::{tab-item} Mẫu Truy Cập
| Bước | Bạn                        | Bạn cùng phòng               |
| :--- | :------------------------- | :--------------------------- |
| 1    | `acquire fridgelock`       |                              |
| 2    |                            | `acquire fridgelock // wait` |
| 3    |   `if milk not in fridge:` |                              |
| 4    |     `buy milk at store`    |                              |
| 5    |     `put milk in fridge`   |                              |
| 6    | `release fridgelock`       |                              |
| 7    |                            |   `if milk not in fridge:`   |
| 8    |                            |     `buy milk at store`      |
| 9    |                            |     `put milk in fridge`     |
| 10   |                            | `release fridgelock`         |
:::
::::

### Deadlock (Tình Trạng Bế Tắc)

Giới thiệu lock giới thiệu một vấn đề mới: **deadlock** (tình trạng bế tắc). **Deadlock** là trạng thái hệ thống trong đó không có tiến triển nào có thể vì mọi thứ đều bị khóa chờ thứ khác.

:::{figure #fig-traffic-jam-vi width="60%" alt="\"Bức ảnh hoặc sơ đồ trên không cách điệu của các phương tiện bị kẹt tại một ngã tư, mỗi làn chờ làn khác trong một chu kỳ nên không xe nào có thể tiến—phản chiếu circular wait trong locking. Chú thích liên kết phép ẩn dụ hình ảnh với các thread giữ lock trong khi chờ các đối tác.\""} images/traffic-jam.jpg
Một deadlock kinh điển là kẹt xe, nơi không xe nào có thể di chuyển vì mọi xe đều bị chặn bởi xe khác. Nguồn hình ảnh: [Reddit](https://www.reddit.com/r/pics/comments/6qulze/traffic_deadlock/)
:::

Một ví dụ CS kinh điển, **bài toán triết gia ăn tối** (dining philosophers problem), minh họa cách deadlock có thể xảy ra.[^djikstra] Giả sử có một loại mì spaghetti đặc biệt phải được ăn bằng hai dĩa (một dĩa trái, một dĩa phải). Mỗi triết gia chỉ có thể suy nghĩ HOẶC ăn.
Xem xét một đề xuất trong đó mỗi triết gia được hướng dẫn hành xử như sau:

[^djikstra]: Bài Toán Triết Gia Ăn Tối được đặt ra lần đầu bởi Edsger Dijkstra năm 1965. [Wikipedia](https://en.wikipedia.org/wiki/Dining_philosophers_problem)

::::{grid} 2
:::{grid-item}
- suy nghĩ trừ khi dĩa trái có sẵn; khi có sẵn, nhặt lên;
- suy nghĩ trừ khi dĩa phải có sẵn; khi có sẵn, nhặt lên;
- khi cả hai dĩa được giữ, ăn trong một khoảng thời gian cố định;
- đặt dĩa trái xuống;
- đặt dĩa phải xuống;
- lặp lại từ đầu.
:::
::::

::::{grid-item}
:::{figure #fig-dining-philosophers-vi width="60%" alt="Một minh họa của bài toán triết gia ăn tối."} images/dining-philosophers.jpg
Trong bài toán, mỗi triết gia có một bát mì spaghetti và có thể với lấy hai dĩa ở hai bên. [Wikipedia](https://commons.wikimedia.org/wiki/File:Dining_philosophers_diagram.jpg)
:::
::::

Thuật toán đề xuất này có thể dẫn đến deadlock. Giả sử tất cả các triết gia nhặt dĩa trái của họ "cùng lúc" (tức là, ngay sau nhau). Tất cả đều bị kẹt chờ dĩa phải và sẽ bị kẹt suy nghĩ mãi mãi.

Để tránh deadlock trong các chương trình đa luồng, chúng ta phải đảm bảo rằng nhiều thread không thể đan xen nhiều truy cập bộ nhớ chia sẻ theo cách "khóa chặt" một cách tiến về phía trước, vì một thread đã acquire một lock và đang chờ acquire lock thứ hai, nhưng lock thứ hai đã được acquire bởi thread thứ hai đang chờ acquire lock đầu tiên.

:::{warning} Lock rất khó
Lock là **phương tiện** để triển khai đồng bộ hóa tài nguyên chia sẻ qua các thread. Thay vì làm việc trực tiếp với lock, chúng tôi đề xuất chỉ định critical section trong ngôn ngữ cấp cao. Trong khi critical section không hoàn toàn ngăn chặn deadlock, chúng là một trừu tượng cấp cao hơn gom cụm truy cập độc quyền vào trạng thái chia sẻ.

Với những ai thực sự tò mò, OpenMP có chỉ thị lock. Xem [tài liệu OpenMP](https://www.openmp.org/spec-html/5.0/openmpse31.html). Hoặc học khóa Hệ Điều Hành!
:::

### Triển Khai Naive: Lock

Với bộ lệnh hiện tại của chúng ta, bất kỳ triển khai lock nào vẫn có thể gây ra data race khi các thread được đan xen.

Xem xét một "lock" trong bộ nhớ chia sẻ @ `0x55550000`. Cho giá trị `0` tại địa chỉ này có nghĩa là lock được mở khóa (open), và `1` có nghĩa là lock được khóa (closed). Giả sử chúng ta sử dụng thanh ghi `t0` để kiểm tra trạng thái lock, và chúng ta sử dụng `t1` để tạm lưu immediate để ghi vào lock trong bộ nhớ.

Giả sử chúng ta viết các thủ tục `acquire` và `release` sử dụng lệnh assembly RISC-V. Click các tab bên dưới để xem cách cả hai thread có thể nghĩ rằng họ đã acquire lock duy nhất:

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

:::{tab-item} Mẫu Truy Cập
| Bước | Thread 1                   | Thread 2                   |
| :--- | :------------------------- | :------------------------- |
| 1    |             `li t1, 1`     |                            |
| 2    |                            |             `li t1, 1`     |
| 3    |   `try: lw t0, 0(s0)`      |                            |
| 4    |                            |   `try: lw t0, 0(s0)`      |
| 5    |             `bnez t0, try` |                            |
| 6    |                            |             `bnez t0, try` |
| 7    | `lock: sw t1, 0(s0)`       |                            |
| 8    |                            | `lock: sw t1, 0(s0)`       |

Thật không may, triển khai `acquire` này về cơ bản tái tạo [Cách tiếp cận 2](#code-milk-2-vi) "sticky note" từ phép loại suy sữa của chúng ta!
:::
::::

:::{warning} Đan xen truy cập bộ nhớ
Vấn đề xuất phát từ "khoảng trống" giữa hai truy cập bộ nhớ cần thiết để **acquire** lock:

- "Test": đọc bộ nhớ để kiểm tra trạng thái của lock với `lw`
- "Set": ghi bộ nhớ để cập nhật trạng thái của lock với `sw`

Bất kỳ triển khai lock hợp lý nào phải ngăn chặn **bất kỳ truy cập đan xen nào** giữa các truy cập bộ nhớ này. Hai truy cập bộ nhớ phải xuất hiện đã xảy ra **nguyên tử** (atomically).
:::

## Lệnh Nguyên Tử (Atomic Instruction)

Để triển khai lock và các primitive đồng bộ hóa khác, chúng ta cần hỗ trợ cấp thấp hơn ở mức assembly. Hỗ trợ phần cứng này phải ngăn chặn kẻ xâm nhập (ví dụ: thread khác) thay đổi giá trị giữa các truy cập bộ nhớ cần thiết trong lock.[^nb] RISC-V và các ISA khác hỗ trợ **atomic instruction** (lệnh nguyên tử) cho đọc bộ nhớ và ghi bộ nhớ.

[^nb]: Lưu ý rằng hỗ trợ cấp assembly như vậy bất kể hệ thống là uniprocessor hay multicore, vì ngắt hệ điều hành sẽ kích hoạt chuyển đổi ngữ cảnh thread.

**Atomic instruction** (lệnh nguyên tử) là các lệnh trong đó tất cả các lệnh khác phải dường như xảy ra hoàn toàn trước hoặc sau thao tác của atomic instruction.

Atomic instruction bề ngoài là các composite của các lệnh hiện có, ví dụ: đọc và ghi vào một vị trí bộ nhớ đơn. Tuy nhiên, để triển khai đọc-ghi này _nguyên tử_, phần cứng phải được thiết kế để không cho phép bất kỳ truy cập nào khác vào vị trí bộ nhớ đó giữa đọc và ghi đó.

Đây là hai cách tiếp cận phổ biến để triển khai lock,[^spinlocks] cả hai đều được hỗ trợ với RISC-V extension:

- Atomic instruction đơn: lệnh đơn swap thanh ghi với bộ nhớ, ví dụ: `amoswap` hoặc compare-and-swap (so sánh và hoán đổi). [RISC-V Zaamo extension](https://github.com/riscv/riscv-zaamo-zalrsc)
- Cặp lệnh thực sự atomic, ví dụ: load-reserved (nạp có bảo lưu), store-conditional (lưu có điều kiện). [RISC-V Zalrsc extension](https://github.com/riscv/riscv-zaamo-zalrsc)

Việc triển khai các lệnh extension này nằm ngoài phạm vi.

### (Zaamo) Triển Khai Lock với Atomic Swap

Extension Zaamo triển khai **atomic memory operation** (**AMO** - thao tác bộ nhớ nguyên tử), thực hiện nguyên tử một thao tác trên một operand trong bộ nhớ và đặt thanh ghi đích thành giá trị bộ nhớ ban đầu.

RISC-V AMO là lệnh R-Type với định dạng `amoinst rd rs2 (rs1)` thực hiện như sau:

- lấy giá trị được trỏ bởi `rs1` và load vào `rd`
- áp dụng thao tác cho giá trị đó với nội dung trong `rs2`
- store kết quả trở lại nơi `rs1` được trỏ

RISC-V hỗ trợ các atomic instruction với: swap, add, and/or/xor, min/max, min/max unsigned.

Triển khai lock AMO hoạt động như sau. Khi `acquire`, nếu trạng thái lock trước đó cũng là 1, thì thread khác có lock, nên chúng ta "spin" và thử lại cho đến khi trạng thái lock trước đó là 0.

```{code #code-lock-amo-vi} bash
# acquire
        li             t0 1
try:    amoswap.w.aq   t0 t0 (s0)
        bnez           t0 try
locked: # already locked now

# release
unlock: amoswap.w.rl  x0 x0 (s0)
```

Code trên trông rất giống với [triển khai naive](#code-lock-naive-vi) của chúng ta, nhưng bây giờ chúng ta sử dụng AMO thay cho `lw` và `sw`.

Một thao tác atomic memory swap đơn khó triển khai vì nó yêu cầu cả đọc bộ nhớ và ghi trong một lệnh đơn.
Chúng ta biết từ việc xây dựng datapath rằng điều này không chỉ khó mà còn không hiệu quả, có thể dẫn đến hệ thống xung nhịp chậm hơn.

### (Zalrsc) Triển Khai Lock với Load-Reserved/Store-Conditional

Cách tiếp cận thay thế cho atomic instruction sử dụng một cặp lệnh (một đọc, một ghi) thực sự atomic. Để làm như vậy, chúng ta giả định một định nghĩa thành công khác. Nếu _cặp_ thực thi thành công, thì không có gì khác đã thay đổi giá trị giữa các cặp lệnh.

Chúng ta thảo luận một cặp atomic instruction phổ biến:

- `lr rd (rs1)`: Load reserved. Lấy giá trị được trỏ bởi `rs1` và load vào `rd`. Thêm reservation ở đâu đó.
- `sc rd rs2 (rs1)`: Store conditional.
  - Nếu reservation vẫn hợp lệ, store nội dung trong `rs2` vào vị trí được trỏ bởi `rs1`. Sau đó đặt trạng thái trong `rd` thành `0` (thành công).
  - Nếu reservation không hợp lệ (tức là, giá trị được trỏ bởi `rs1` đã thay đổi), không store gì và đặt trạng thái trong rd thành khác không (thất bại)

Triển khai lock load-reserved/store-conditional hoạt động như sau:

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
