---
title: "Virtual Memory và Pages"
---

(sec-virtual-memory-vi)=
## Mục Tiêu Học Tập

* Giải thích hai động lực cho virtual memory.
* Định nghĩa các thuật ngữ virtual memory: virtual address space, physical address space, virtual page number, physical page number, page offset.
* Mô tả hai tính năng chính của virtual memory: address translation và paged memory.
* Giải thích tại sao cần protection giữa các processes để cho phép chia sẻ memory an toàn giữa các processes.

::::{note} 🎥 Video Bài Giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/GxVWKgQsNBU
:width: 100%
:title: "[CS61C FA20] Lecture 29.1 - Virtual Memory I: Virtual Memory Concepts"
:::

::::


::::{note} 🎥 Video Bài Giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/0VQu0e8A8e4
:width: 100%
:title: "[CS61C FA20] Lecture 29.4 - Virtual Memory I: Paged Memory"
:::

::::

:::{warning} Ôn lại memory hierarchy

Chúng ta đã định nghĩa memory hierarchy qua hai phần trước:

* [Registers và Memory](#sec-memory-hierarchy-early): Giả định CPU (với registers) truy cập memory (primary storage) trực tiếp.
* [Memory Hierarchy, Revisited](#sec-memory-hierarchy): Thêm caches vào hierarchy, giữa CPU và memory.

:::

Trong các phần trước, chúng ta đã thấy caches cung cấp truy cập nhanh đến các phần chương trình code và data được sử dụng gần đây. Main memory tương tự có thể hoạt động như một "cache" cho secondary storage, hoặc các tầng thấp hơn của memory hierarchy như disk (ngày nay là SSD). Khái niệm này là **virtual memory**: một phương tiện cho mỗi process[^process] *ảo tưởng* về việc truy cập toàn bộ memory address space mà nó có hoàn toàn cho riêng mình.

[^process]: Một process là một chương trình đang chạy.

Có hai thành phần cốt lõi của virtual memory được thảo luận trong phần này. Chúng ta sẽ định nghĩa các thuật ngữ khi đi qua.

* **Translation** giữa **virtual addresses** và **physical addresses**.
* **Pages** như một đơn vị memory trong cả virtual và physical address spaces.

## Động Lực

Có hai động lực chính cho virtual memory, được nghĩ ra vào những năm 1950 ([Wikipedia](https://en.wikipedia.org/wiki/Virtual_memory)). Về mặt lịch sử, Động lực 1 bên dưới quan trọng hơn. Memory đã trở nên tương đối rẻ, và Động lực 2 phù hợp hơn nhiều ngày nay. Chuyển đổi giữa các tab bên dưới.

:::::{tab-set}

::::{tab-item} Động lực 1: Giới hạn Memory
:sync: vm-motivation-1

Virtual memory loại bỏ gánh nặng lập trình của một lượng main memory nhỏ, hạn chế. Không có virtual memory, chúng ta gặp phải các tình huống như @fig-physical-mem-too-small.

:::{figure} images/physical-mem-too-small.png
:label: fig-physical-mem-too-small-vi
:width: 100%
Điều gì xảy ra nếu physical memory quá nhỏ?
:::

Trong @fig-physical-mem-too-small, main memory là 1 GiB = $2^{30}$ bytes, nhỏ hơn address space chương trình của RV32I (kiến trúc 32-bit, nghĩa là $2^{32}$ bytes = 4 GiB của addressable memory). Chúng ta xem xét một kịch bản nơi chúng ta ánh xạ mỗi $2^{30}$ bytes thấp hơn của address space lên $2^{30}$ bytes có sẵn của physical RAM. Tuy nhiên, truy cập đến các phần cao hơn của address space (địa chỉ trên `0x0FFFFFFF`) sẽ crash vì chúng tham chiếu đến các vị trí không tồn tại.
::::

::::{tab-item} Động lực 2: Chia sẻ Memory
:sync: vm-motivation-2

Virtual memory cho phép chia sẻ memory hiệu quả và an toàn giữa nhiều chương trình. Không có virtual memory, chúng ta gặp phải các tình huống như @fig-two-programs-same-mem.

:::{figure} images/two-programs-same-mem.png
:label: fig-two-programs-same-mem-vi
:width: 100%
:alt: "Sơ đồ của hai chương trình riêng biệt, Program 1 và Program 2, mỗi chương trình gửi một truy cập memory đến cùng địa chỉ 0x400 trong một physical memory dùng chung, minh họa rủi ro dữ liệu của một chương trình ghi đè lên dữ liệu của chương trình khác khi không có protection virtual memory."
Hai chương trình chia sẻ cùng memory như thế nào?

<!-- TODO make these diagrams better. kind of light coloring-->
:::

Nếu Program 1 lưu số dư tài khoản ngân hàng của bạn @ địa chỉ `0x400`, và Program 2 lưu điểm video game của bạn @ địa chỉ `0x400`, chúng ta có thể lạc quan hy vọng rằng đạt điểm cao 10000 sẽ đột nhiên ghi đè số dư tài khoản của bạn. Virtual memory cung cấp **protection và isolation** giữa các processes, để cả hai chương trình có thể đọc và ghi vào các địa chỉ chồng lấn mà không ảnh hưởng lẫn nhau. Mặc dù làm giàu nhanh nghe tuyệt vời, nếu tất cả processes có thể truy cập dữ liệu tại các địa chỉ dùng chung, chúng có thể làm hỏng các processes khác và gây crash.
::::

:::::

## Translation: Virtual Addresses và Physical Addresses

Phần này định nghĩa các thuật ngữ quan trọng cho virtual memory.

::::{warning} Giả định không có caches bây giờ

Virtual memory dễ hiểu hơn nhiều nếu chúng ta giả định không có caches trong memory hierarchy. Điều này có nghĩa là có nhiều nhất hai bản sao của data trong memory hierarchy: trong **main memory** (primary storage) và trên **disk** (secondary storage). Chúng ta sẽ đưa caches trở lại trong [phần sau](#sec-tlb-vi).

:::{figure} images/ignore-caches-in-hierarchy.png
:label: fig-ignore-caches-in-hierarchy-vi
:width: 70%
:alt: "Sơ đồ memory hierarchy đơn giản hóa cho thấy CPU kết nối trực tiếp với main memory và disk, không có lớp cache vẽ ở giữa, để đơn giản hóa thảo luận ban đầu về virtual memory."
Hiện tại, giả định chúng ta không có caches giữa CPU và memory.
:::

::::

Trong [phần trước](#sec-address-space), chúng ta đã định nghĩa **address space** là phạm vi giả định của các vị trí memory có thể địa chỉ hóa trên một máy cụ thể. Bây giờ, chúng ta cập nhật định nghĩa này để phân biệt giữa **virtual addresses** và **physical addresses**.

* **Virtual address space** là address space mà một chương trình sử dụng cho các memory access instructions (loads, stores, và instruction-fetching). Đó là tập hợp các địa chỉ mà chương trình người dùng biết về.
* **Physical address space** là tập hợp các địa chỉ ánh xạ đến các vị trí vật lý thực tế trong main memory.
* Chúng ta sẽ gọi main memory là **physical memory** để phân biệt với virtual memory.

Virtual memory có nghĩa là khi chạy, các chương trình 32-bit đều sử dụng cùng 4GiB address space (địa chỉ `0x00000000` đến `0xFFFFFFFF`), như trong @fig-illusion-of-virtual-address-space. Điều này có nghĩa là virtual addresses được sử dụng bởi các processes riêng biệt có thể xung đột và chồng lấn (ví dụ, ba processes riêng biệt có thể cố ghi vào virtual address `0x50000000`).

:::{figure} images/illusion-of-virtual-address-space.png
:label: fig-illusion-of-virtual-address-space-vi
:width: 70%
:alt: "Sơ đồ của nhiều processes 32-bit riêng biệt, mỗi cái được vẽ với virtual address space 0x00000000-đến-0xFFFFFFFF giống hệt nhau, minh họa rằng virtual addresses chồng lấn được sử dụng bởi các processes khác nhau là ảo tưởng được giải quyết bởi address translation."
Mỗi process 32-bit sử dụng **virtual addresses** để địa chỉ hóa một **virtual address space** 32-bit.
:::

**Address translation** hỗ trợ protection giữa các processes (Động lực 2). Khi một process cung cấp một virtual address, một "memory manager"[^memory-manager] dịch nó thành một **physical address**, sau đó có thể được sử dụng để truy cập dữ liệu tại một vị trí vật lý trong main memory. Theo cách này, virtual address `0x50000000` cho ba processes riêng biệt sẽ ánh xạ đến ba vị trí riêng biệt trong physical memory.

[^memory-manager]: Đám mây "memory manager" trong @fig-translate-to-physical-address được thực hiện với sự kết hợp của hardware (memory controller) và software (hệ điều hành). Chúng ta thảo luận thêm trong [phần tiếp theo](#sec-memory-manager-vi).

Address translation là chìa khóa để ánh xạ virtual address spaces từ các processes khác nhau đến singular physical address space được cung cấp bởi physical memory, như trong @fig-translate-to-physical-address.

:::{figure} images/translate-to-physical-address.png
:label: fig-translate-to-physical-address-vi
:width: 70%
**Physical addresses** được sử dụng cho **physical address space** có sẵn trên memory. Để processor truy cập một vị trí trong memory, một memory manager[^memory-manager] dịch virtual addresses thành physical addresses.
:::

(sec-paged-memory-vi)=
## Paged Memory

Để chạy các chương trình lớn hơn main memory (Động lực 1), hầu hết dữ liệu cần cho một chương trình phải sống ở đâu đó khác ngoài main memory. Address space cần để chạy một chương trình do đó được lưu trữ qua hai tầng của memory hierarchy: **main memory** và **disk**.

Nhớ lại phép tương tự không gian-thời gian của Jim Gray về [locality](#fig-3-locality). Truy cập disk chậm hơn bốn bậc độ lớn so với truy cập memory (1 ms vs. 100 ns). Bất kỳ triển khai virtual memory hợp lý nào cũng nên sử dụng main memory để lưu trữ dữ liệu có temporal hoặc spatial locality, sau đó fetch từ disk càng thường xuyên càng tốt. Hơn nữa, khi cần truy cập disk, một lượng dữ liệu đáng kể được chuyển để giảm các lần truy cập disk đắt đỏ lặp lại.

Khái niệm **paged memory** chiếm ưu thế. Một lần truy cập disk tải toàn bộ page vào memory. *Kích thước* của một page nên đủ lớn để khấu hao thời gian truy cập cao (ví dụ, lớn hơn nhiều so với các cache blocks ~128 B và words 4-8 B). Kích thước page điển hình dao động từ 4-16 KiB.

Có một page size trên mỗi hệ thống; page size này được sử dụng để chia cả physical memory và virtual memory thành các pages.

:::{figure} images/paged-memory.png
:label: fig-paged-memory-vi
:width: 70%
Virtual address space được chia thành các pages. Mỗi virtual page có một **virtual** page number, được đánh chỉ mục từ thấp đến cao.
:::

Các máy hive của course có 4 KiB pages, virtual address space 48-bit,[^why-48-bit] và physical address space 39-bit.[^why-39-bit]

```{code} bash
:label: code-hive-memory-vi

$ cat /proc/cpuinfo
processor	: 0
...
address sizes	: 39 bits physical, 48 bits virtual

$ getconf PAGESIZE
4096
```

Trên Apple M4 Chip:

```{code} bash
:label: code-m4-memory-vi
$ sysctl -a | grep virtual    
machdep.virtual_address_size: 47

$ getconf PAGESIZE
16384
```

[^why-39-bit]: Tại sao 39 bits physical? Dựa trên [thông số kỹ thuật Intel](https://www.intel.com/content/www/us/en/products/sku/129948/intel-core-i78700t-processor-12m-cache-up-to-4-00-ghz/specifications.html), các máy hive của course có 128 GiB memory, có nghĩa là physical addresses rộng 34-bit. Trong thực tế, physical address space không phải lúc nào cũng ánh xạ chính xác với lượng physical memory vì memory controller. Đọc thêm trên [Super User](https://superuser.com/questions/944080/why-does-my-cpu-only-support-32gb-ram-when-it-has-39-address-bits).

[^why-48-bit]: Tại sao 48 bits virtual? Các máy hive của course là Intel x86-64, có nghĩa là virtual addresses rộng 64-bit. Nói đơn giản 64-bit là rất lớn, và 48-bit là đủ tốt (address space 256 TiB). Khi sử dụng con trỏ 64-bit, CPU chỉ đọc 48 bits thấp hơn. Đọc thêm trên [StackOverflow](https://stackoverflow.com/questions/6716946/why-do-x86-64-systems-have-only-a-48-bit-virtual-address-space).

Memory translation ánh xạ một Virtual Page Number (VPN) đến một Physical Page Number (PPN). @fig-vpn-to-ppn minh họa việc dịch virtual addresses 32-bit thành physical addresses 48-bit, nơi page size là 4 KiB ($= 2^{12}$ B).

:::{figure} images/vpn-to-ppn.png
:label: fig-vpn-to-ppn-vi
:width: 80%
Mỗi VPN ánh xạ đến một PPN. Virtual pages và physical pages có cùng kích thước, nên page offset giống nhau.
:::

* Một virtual address được phân tách thành một **virtual page number (VPN)** và một **page offset**. Với virtual address 32-bit với 4 KiB pages, VPN là 20 bits trên và page offset là 12 bits dưới.
* Một physical address được phân tách thành một **physical page number (PPN)** và một **page offset**. Với physical address 48-bit với 4 KiB pages, PPN là 36 bits trên và page offset là 12 bits dưới.
* Như trong @fig-vpn-to-ppn, cơ chế address translation của virtual memory hoạt động bất kể physical memory nhỏ hơn _hay_ lớn hơn dung lượng virtual address space.

:::{hint} Kiểm tra Nhanh

Giả sử một máy 32-bit với 8GiB RAM và 16KiB pages.
Có bao nhiêu bits cho mỗi thứ sau?

1. Page offset
1. Virtual page number (VPN)
1. Physical page number (PPN)

:::

:::{note} Hiện Đáp Án
:class: dropdown

1. Page offset: = $\log_2$(16 KiB) = $\log_2(2^4 \times 2^{10})$ = 14 bits

1. VPN = 32 - 14 = 18 bits

1. PPN = $\log_2$(8 GiB) - 14 = $\log_2(2^3 \times 2^{30}) - 14$ = 33 - 14 = 19 bits

:::

:::{hint} Kiểm tra Nhanh

Giả sử chúng ta có virtual address space 32-bit với 16 GiB DRAM và 4 KiB pages. Đúng hay Sai?

1. Có $2^{32}$ / $2^{12}$ = $2^{20}$ Virtual Page Numbers.
2. Có $2^{4} \times 2^{30} / 2^{12} = 2^{22}$ Physical Page Numbers.
3. Virtual addresses là 32-bit, nơi 12 bits dưới được sử dụng để tham chiếu page offset.
4. Cả virtual page size và physical page size đều là 4 KiB.
:::

:::{note} Hiện Đáp Án
:class: dropdown

1. Đúng
1. Đúng
1. Đúng
1. Đúng
:::

:::{warning} Pages là đơn vị memory của virtual memory

Trên một máy cho trước, virtual pages và physical pages có **cùng kích thước**. Với một ánh xạ virtual-physical address cho trước, virtual page number và physical page numbers có thể khác nhau, nhưng virtual page offset và physical page offset **giống hệt nhau**.

:::

Chúng ta thảo luận về virtual-to-physical address translation này trong [phần tiếp theo](#sec-vm-address-translation-vi).
