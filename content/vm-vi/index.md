---
title: Virtual Memory và Page
---

(sec-virtual-memory-vi)=
## Mục tiêu học tập

- Giải thích hai lý do ra đời của virtual memory.
- Định nghĩa các thuật ngữ: virtual address space, physical address space, virtual page number, physical page number, page offset.
- Mô tả hai tính năng chính của virtual memory: dịch địa chỉ (address translation) và phân trang bộ nhớ (paged memory).
- Giải thích vì sao cần bảo vệ (protection) giữa các tiến trình để cho phép chia sẻ bộ nhớ an toàn.

::::{note .dropdown} 🎥 Video bài giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 29.1 - Virtual Memory I: Virtual Memory Concepts\""} https://www.youtube.com/embed/GxVWKgQsNBU
:::
::::

::::{note .dropdown} 🎥 Video bài giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 29.4 - Virtual Memory I: Paged Memory\""} https://www.youtube.com/embed/0VQu0e8A8e4
:::
::::

:::{warning} Ôn lại memory hierarchy
Chúng ta đã định nghĩa memory hierarchy qua hai phần trước:

- [Registers và Memory](#sec-memory-hierarchy-early): Giả định CPU (với registers) truy cập memory (primary storage) trực tiếp.
- [Memory Hierarchy, Revisited](#sec-memory-hierarchy): Thêm cache vào giữa CPU và memory.
:::

Ở các phần trước, ta đã thấy cache giúp truy cập nhanh đến code và data được dùng gần đây. Tương tự, main memory cũng có thể đóng vai trò "cache" cho secondary storage (tức disk, ngày nay thường là SSD). Đây chính là ý tưởng của **virtual memory**: tạo cho mỗi tiến trình (process)[^process] _ảo tưởng_ rằng nó sở hữu toàn bộ không gian địa chỉ bộ nhớ cho riêng mình.

[^process]: Tiến trình (process) là một chương trình đang chạy.

Virtual memory có hai thành phần cốt lõi:

- **Dịch địa chỉ** (translation) giữa **địa chỉ ảo** (virtual address) và **địa chỉ vật lý** (physical address).
- **Page** là đơn vị bộ nhớ trong cả không gian địa chỉ ảo lẫn vật lý.

## Động lực

Virtual memory được phát minh vào những năm 1950 ([Wikipedia](https://en.wikipedia.org/wiki/Virtual_memory)) với hai động lực chính. Về mặt lịch sử, Động lực 1 quan trọng hơn vì bộ nhớ khi đó rất đắt. Ngày nay bộ nhớ đã rẻ hơn nhiều, nên Động lực 2 trở nên phù hợp hơn.

:::::{tab-set}
::::{tab-item sync=vm-motivation-1} Động lực 1: Bộ nhớ có hạn
Virtual memory giải phóng lập trình viên khỏi gánh nặng quản lý bộ nhớ nhỏ. Không có virtual memory, ta sẽ gặp tình huống như @fig-physical-mem-too-small.

:::{figure #fig-physical-mem-too-small-vi width="100%"} images/physical-mem-too-small.png
Điều gì xảy ra nếu bộ nhớ vật lý quá nhỏ?
:::

Trong @fig-physical-mem-too-small, main memory chỉ có 1 GiB = $2^{30}$ byte, nhỏ hơn không gian địa chỉ của RV32I (kiến trúc 32-bit, tức $2^{32}$ byte = 4 GiB). Nếu ta ánh xạ $2^{30}$ byte thấp của không gian địa chỉ lên $2^{30}$ byte RAM có sẵn, thì mọi truy cập đến địa chỉ cao hơn `0x0FFFFFFF` sẽ crash vì các vị trí đó không tồn tại.
::::

::::{tab-item sync=vm-motivation-2} Động lực 2: Chia sẻ bộ nhớ
Virtual memory cho phép nhiều chương trình chia sẻ bộ nhớ một cách an toàn và hiệu quả. Không có virtual memory, ta sẽ gặp tình huống như @fig-two-programs-same-mem.

:::{figure #fig-two-programs-same-mem-vi width="100%" alt="\"Sơ đồ hai chương trình riêng biệt cùng truy cập địa chỉ 0x400 trong bộ nhớ vật lý dùng chung — minh họa rủi ro dữ liệu của chương trình này ghi đè lên dữ liệu của chương trình kia khi không có protection.\""} images/two-programs-same-mem.png
Hai chương trình chia sẻ cùng bộ nhớ như thế nào?
:::

Nếu Program 1 lưu số dư tài khoản ngân hàng tại địa chỉ `0x400`, còn Program 2 lưu điểm game cũng tại `0x400`, thì khi đạt điểm cao 10000, bạn có thể bất ngờ... trở nên giàu có! Nhưng thực tế điều này là thảm họa: nếu mọi tiến trình đều có thể truy cập dữ liệu tại cùng địa chỉ, chúng sẽ làm hỏng nhau và gây crash. Virtual memory cung cấp **bảo vệ và cô lập** giữa các tiến trình, để cả hai chương trình có thể đọc/ghi vào các địa chỉ trùng nhau mà không ảnh hưởng lẫn nhau.
::::
:::::

## Dịch địa chỉ: Virtual Address và Physical Address

Phần này định nghĩa các thuật ngữ quan trọng của virtual memory.

::::{warning} Tạm bỏ qua cache
Virtual memory dễ hiểu hơn nhiều nếu ta giả định không có cache. Điều này nghĩa là dữ liệu chỉ có nhiều nhất hai bản sao: trong **main memory** (primary storage) và trên **disk** (secondary storage). Ta sẽ đưa cache trở lại ở [phần sau](#sec-tlb-vi).

:::{figure #fig-ignore-caches-in-hierarchy-vi width="70%" alt="\"Sơ đồ memory hierarchy đơn giản: CPU kết nối trực tiếp với main memory và disk, không có cache.\""} images/ignore-caches-in-hierarchy.png
Hiện tại, giả định không có cache giữa CPU và memory.
:::
::::

Ở [phần trước](#sec-address-space), ta đã định nghĩa **không gian địa chỉ** (address space) là phạm vi các vị trí bộ nhớ có thể địa chỉ hóa được. Bây giờ ta phân biệt giữa **địa chỉ ảo** và **địa chỉ vật lý**:

- **Virtual address space** là không gian địa chỉ mà chương trình sử dụng cho các lệnh truy cập bộ nhớ (load, store, và fetch instruction). Đây là tập địa chỉ mà chương trình người dùng "nhìn thấy".
- **Physical address space** là tập địa chỉ ánh xạ đến các vị trí thực trong main memory.
- Ta gọi main memory là **bộ nhớ vật lý** (physical memory) để phân biệt với virtual memory.

Với virtual memory, khi chạy, các chương trình 32-bit đều sử dụng cùng không gian địa chỉ 4 GiB (từ `0x00000000` đến `0xFFFFFFFF`), như trong @fig-illusion-of-virtual-address-space. Điều này nghĩa là các địa chỉ ảo của các tiến trình khác nhau có thể trùng nhau (ví dụ: ba tiến trình riêng biệt đều có thể ghi vào địa chỉ ảo `0x50000000`).

:::{figure #fig-illusion-of-virtual-address-space-vi width="70%" alt="\"Sơ đồ nhiều tiến trình 32-bit, mỗi cái có không gian địa chỉ ảo 0x00000000–0xFFFFFFFF giống hệt nhau — minh họa rằng địa chỉ ảo trùng nhau là ảo tưởng được giải quyết bởi address translation.\""} images/illusion-of-virtual-address-space.png
Mỗi tiến trình 32-bit sử dụng **địa chỉ ảo** để truy cập **không gian địa chỉ ảo** 32-bit.
:::

**Dịch địa chỉ** (address translation) hỗ trợ bảo vệ giữa các tiến trình (Động lực 2). Khi một tiến trình cung cấp địa chỉ ảo, "trình quản lý bộ nhớ"[^memory-manager] sẽ dịch nó thành **địa chỉ vật lý**, rồi mới truy cập dữ liệu tại vị trí đó trong main memory. Như vậy, địa chỉ ảo `0x50000000` của ba tiến trình khác nhau sẽ được ánh xạ đến ba vị trí khác nhau trong bộ nhớ vật lý.

[^memory-manager]: "Trình quản lý bộ nhớ" trong @fig-translate-to-physical-address được thực hiện bằng sự kết hợp của phần cứng (memory controller) và phần mềm (hệ điều hành). Chi tiết ở [phần tiếp theo](#sec-memory-manager-vi).

Dịch địa chỉ là chìa khóa để ánh xạ các không gian địa chỉ ảo từ nhiều tiến trình khác nhau đến một không gian địa chỉ vật lý duy nhất, như trong @fig-translate-to-physical-address.

:::{figure #fig-translate-to-physical-address-vi width="70%"} images/translate-to-physical-address.png
**Địa chỉ vật lý** được dùng để truy cập **không gian địa chỉ vật lý** trên memory. Để CPU truy cập một vị trí trong memory, trình quản lý bộ nhớ[^memory-manager] dịch địa chỉ ảo thành địa chỉ vật lý.
:::

(sec-paged-memory-vi)=
## Phân trang bộ nhớ (Paged Memory)

Để chạy các chương trình lớn hơn main memory (Động lực 1), phần lớn dữ liệu của chương trình phải nằm ở đâu đó ngoài main memory. Không gian địa chỉ của chương trình do đó được lưu trữ trên hai tầng của memory hierarchy: **main memory** và **disk**.

Nhớ lại phép so sánh không gian-thời gian của Jim Gray về [locality](#fig-3-locality): truy cập disk chậm hơn truy cập memory bốn bậc độ lớn (1 ms so với 100 ns). Bất kỳ thiết kế virtual memory hợp lý nào cũng phải dùng main memory để lưu dữ liệu có temporal hoặc spatial locality, và hạn chế tối đa việc truy cập disk. Hơn nữa, mỗi lần cần truy cập disk, ta nên chuyển một lượng dữ liệu đủ lớn để tránh phải truy cập disk nhiều lần.

Từ đó ra đời khái niệm **paged memory** (bộ nhớ phân trang). Mỗi lần truy cập disk sẽ tải toàn bộ một page vào memory. _Kích thước_ của page phải đủ lớn để khấu hao thời gian truy cập cao (ví dụ: lớn hơn nhiều so với cache block \~128 B hay word 4–8 B). Kích thước page điển hình từ 4–16 KiB.

Mỗi hệ thống có một page size cố định, dùng để chia cả bộ nhớ vật lý lẫn bộ nhớ ảo thành các page.

:::{figure #fig-paged-memory-vi width="70%"} images/paged-memory.png
Không gian địa chỉ ảo được chia thành các page. Mỗi virtual page có một **virtual page number**, đánh số từ thấp đến cao.
:::

Các máy hive của course có page 4 KiB, không gian địa chỉ ảo 48-bit,[^why-48-bit] và không gian địa chỉ vật lý 39-bit.[^why-39-bit]

```{code #code-hive-memory-vi} bash
$ cat /proc/cpuinfo
processor	: 0
...
address sizes	: 39 bits physical, 48 bits virtual

$ getconf PAGESIZE
4096
```

Trên Apple M4 Chip:

```{code #code-m4-memory-vi} bash
$ sysctl -a | grep virtual    
machdep.virtual_address_size: 47

$ getconf PAGESIZE
16384
```

[^why-39-bit]: Tại sao 39 bit vật lý? Theo [thông số Intel](https://www.intel.com/content/www/us/en/products/sku/129948/intel-core-i78700t-processor-12m-cache-up-to-4-00-ghz/specifications.html), các máy hive có 128 GiB RAM, tức cần 34 bit để địa chỉ hóa. Thực tế không gian địa chỉ vật lý không nhất thiết khớp chính xác với lượng RAM vì memory controller. Đọc thêm trên [Super User](https://superuser.com/questions/944080/why-does-my-cpu-only-support-32gb-ram-when-it-has-39-address-bits).

[^why-48-bit]: Tại sao 48 bit ảo? Các máy hive là Intel x86-64, nghĩa là địa chỉ ảo rộng 64 bit. Nhưng 64 bit là quá lớn, 48 bit là đủ (256 TiB). Khi dùng con trỏ 64-bit, CPU chỉ đọc 48 bit thấp. Đọc thêm trên [StackOverflow](https://stackoverflow.com/questions/6716946/why-do-x86-64-systems-have-only-a-48-bit-virtual-address-space).

Dịch địa chỉ ánh xạ Virtual Page Number (VPN) sang Physical Page Number (PPN). @fig-vpn-to-ppn minh họa việc dịch địa chỉ ảo 32-bit thành địa chỉ vật lý 48-bit, với page size 4 KiB ($ = 2^{12} $ byte).

:::{figure #fig-vpn-to-ppn-vi width="80%"} images/vpn-to-ppn.png
Mỗi VPN ánh xạ đến một PPN. Virtual page và physical page có cùng kích thước, nên page offset giữ nguyên.
:::

- Một địa chỉ ảo gồm **virtual page number (VPN)** và **page offset**. Với địa chỉ ảo 32-bit và page 4 KiB: VPN là 20 bit trên, page offset là 12 bit dưới.
- Một địa chỉ vật lý gồm **physical page number (PPN)** và **page offset**. Với địa chỉ vật lý 48-bit và page 4 KiB: PPN là 36 bit trên, page offset là 12 bit dưới.
- Như @fig-vpn-to-ppn cho thấy, cơ chế dịch địa chỉ hoạt động bất kể bộ nhớ vật lý nhỏ hơn _hay_ lớn hơn không gian địa chỉ ảo.

:::{hint} Kiểm tra nhanh
Giả sử máy 32-bit với 8 GiB RAM và page 16 KiB. Mỗi thành phần sau có bao nhiêu bit?

1. Page offset
2. Virtual page number (VPN)
3. Physical page number (PPN)
:::

:::{note .dropdown} Đáp án
1. Page offset = $ \log_2(\text{16 KiB}) $ = $ \log_2(2^4 \times 2^{10}) $ = 14 bit

2. VPN = 32 − 14 = 18 bit

3. PPN = $ \log_2(\text{8 GiB}) $ − 14 = $ \log_2(2^3 \times 2^{30}) $ − 14 = 33 − 14 = 19 bit
:::

:::{hint} Kiểm tra nhanh
Giả sử không gian địa chỉ ảo 32-bit với 16 GiB DRAM và page 4 KiB. Đúng hay Sai?

1. Có $2^{32} / 2^{12} = 2^{20}$ Virtual Page Number.
2. Có $2^{4} \times 2^{30} / 2^{12} = 2^{22}$ Physical Page Number.
3. Địa chỉ ảo là 32-bit, trong đó 12 bit dưới dùng cho page offset.
4. Virtual page size và physical page size đều là 4 KiB.
:::

:::{note .dropdown} Đáp án
1. Đúng
2. Đúng
3. Đúng
4. Đúng
:::

:::{warning} Page là đơn vị bộ nhớ của virtual memory
Trên một máy, virtual page và physical page có **cùng kích thước**. Với một ánh xạ virtual-physical cho trước, virtual page number và physical page number có thể khác nhau, nhưng page offset thì **giống hệt**.
:::

Chúng ta sẽ thảo luận chi tiết về dịch địa chỉ ở [phần tiếp theo](#sec-vm-address-translation-vi).
