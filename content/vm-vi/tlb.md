---
title: Translation Lookaside Buffer
short_title: TLB
---

(sec-tlb-vi)=
## Mục tiêu học tập

- Hiểu rằng mỗi lần truy cập bộ nhớ trong hệ thống virtual memory gồm hai bước: dịch địa chỉ và lấy dữ liệu.
- Giải thích TLB là gì, hoạt động ra sao, và các thông số thiết kế phổ biến.
- Giải thích page table walk là gì.
- So sánh tốc độ dịch địa chỉ khi có và không có TLB.

::::{note .dropdown} 🎥 Video bài giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 30.2 - Virtual Memory II: Translation Lookaside Buffers (TLB)\""} https://www.youtube.com/embed/FAonDF1VgUQ
:::
::::

::::{note .dropdown} 🎥 Video bài giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 30.3 - Virtual Memory II: TLBs in Datapath\""} https://www.youtube.com/embed/eVIsejli9hU
:::
::::

Quay lại vấn đề [dịch địa chỉ](#block-address-translation-vi) đã bàn ở [phần trước](#sec-vm-address-translation-vi). Page table có thể lên tới 1 MiB, trong khi L1 cache chỉ có 128 KiB — rõ ràng page table không thể nằm gọn trong cache mà phải ở ngoài memory.

:::{warning .block-vm-two-mem-access-vi} Hai lần truy cập bộ nhớ
Với virtual memory, chỉ một lệnh load (hoặc store) thôi cũng đòi hỏi **hai lần** đi vào memory hierarchy:

1. **Dịch địa chỉ**: Tra cứu physical page number để chuyển địa chỉ ảo thành địa chỉ vật lý.

2. **Lấy dữ liệu**: Đọc (hoặc ghi) dữ liệu từ physical page trong main memory.

**Yêu cầu về hiệu năng**: Hệ thống virtual memory phải vừa nhanh (\~1 chu kỳ) vừa tiết kiệm bộ nhớ. Mỗi lần CPU cần instruction hay data đều phải qua bước dịch địa chỉ.
:::

## Page table walk

Với thiết kế hiện tại, mỗi lần dịch địa chỉ ta phải làm một việc gọi là **page table walk** — tức là đi vào memory để đọc page table và lấy physical page number.[^page-table-walk] Page table nằm trong main memory (@fig-page-table-process-access), nên ta phải truy cập main memory **hai lần** cho một lệnh load/store duy nhất. Tốn hàng trăm chu kỳ chỉ để đọc một giá trị!

[^page-table-walk]: Từ "walk" (đi bộ) có ý nghĩa rõ hơn khi dùng hierarchical page table — lúc đó phải "đi" qua nhiều tầng page table. Hierarchical page table nằm ngoài phạm vi môn học.

:::{figure #fig-page-table-process-access-vi width="80%"} images/page-table-process-access.png
Mỗi lệnh load/store có thể phải truy cập memory hai lần: một lần để dịch địa chỉ, một lần để lấy dữ liệu.
:::

Làm sao giảm được chi phí này? Dùng **cache**! Có hai chỗ cần tối ưu:

1. **Dịch địa chỉ**: Lưu lại các ánh xạ địa chỉ hay dùng để khỏi phải đọc page table mỗi lần.
2. **Lấy dữ liệu**: Copy dữ liệu từ main memory vào cache như bình thường.

Vấn đề thứ hai đã được giải quyết ở phần [cache](#sec-cache-terminology) và [phần tiếp theo](#sec-pipt-vi). Còn vấn đề thứ nhất — ta sẽ dùng một bộ nhớ đệm đặc biệt gọi là **Translation Lookaside Buffer**.

## Translation Lookaside Buffer là gì?

**Translation Lookaside Buffer** (TLB) là một bộ nhớ đệm chuyên lưu các ánh xạ địa chỉ (từ VPN sang PPN). Nó là phần cứng riêng, không phải memory cache, và được đặt ngay cạnh CPU để truy cập thật nhanh.

@fig-tlb-page-table minh họa: TLB chỉ giữ một phần nhỏ các ánh xạ từ page table của tiến trình đang chạy — cụ thể là những ánh xạ vừa được dùng gần đây (tận dụng locality).

:::{figure #fig-tlb-page-table-vi width="100%"} images/tlb-page-table.png
TLB lưu một phần nhỏ các ánh xạ địa chỉ từ page table.
:::

:::{hint} Kiểm tra nhanh
**Đúng hay Sai?** TLB là một loại cache.
:::

:::{note .dropdown} Giải thích
**Đúng**. TLB đúng là cache — nó lưu một **phần nhỏ** thông tin từ tầng thấp hơn của memory hierarchy. Chỉ khác là TLB lưu ánh xạ địa chỉ (VPN → PPN) thay vì lưu dữ liệu chương trình như memory cache.
:::

**TLB Reach** là tổng dung lượng bộ nhớ ảo mà TLB có thể "che phủ" — tức là số địa chỉ ảo có thể dịch ngay mà không cần đi vào memory:

```{math}
\text{TLB reach} = \text{Số entry trong TLB} \times \text{Kích thước page}
```

Khi TLB "hit", ta có ngay PPN mà không cần page table walk — tiết kiệm được một lần truy cập memory. Các thông số thiết kế TLB phổ biến:

- 32–128 entry
- [Fully associative](#sec-fully-associative-policy),[^tlb-tio] giúp tối đa hóa TLB reach và giảm xung đột
- Thay thế entry theo FIFO hoặc random

[^tlb-tio]: Trong môn này ta giả định TLB là fully associative. Thực tế một số TLB dùng set associative — khi đó VPN được tách thành TLB tag và TLB index để xác định set và way. Chi tiết xem trong P\&H _Computer Architecture_ hoặc các môn học sau.

:::{warning #block-tlb-flush-vi} Mỗi core chỉ có một TLB
Mỗi core có đúng một TLB, nhưng mỗi tiến trình lại có page table riêng. Vậy khi OS chuyển đổi giữa các tiến trình ([context switch](#sec-context-switch)), TLB xử lý thế nào?

**Cách đơn giản**: Mỗi lần chuyển tiến trình, OS xóa sạch TLB (đánh dấu tất cả entry là invalid). Hardware đơn giản, nhưng tiến trình mới phải "làm nóng" TLB từ đầu — ban đầu sẽ miss liên tục.

**Cách phức tạp hơn**: TLB lưu thêm process ID (PID) cho mỗi entry. Khi tra cứu, phải khớp cả VPN lẫn PID. Hardware phức tạp hơn, nhưng không cần xóa TLB khi chuyển tiến trình — các entry cũ vẫn dùng được nếu tiến trình đó chạy lại.
:::

## Ba kịch bản dịch địa chỉ

Giờ ta có TLB — một loại "cache" cho bước dịch địa chỉ. Hãy xem nó giúp ích thế nào qua kịch bản minh họa trong @fig-tlb-case0-setup. Lưu ý: **không có memory cache** — mọi truy cập dữ liệu đều đi thẳng vào memory.

:::{figure #fig-tlb-case0-setup-vi} images/tlb-case0-setup.png
Bố cục hệ thống: Page table và một số page của hai tiến trình (Firefox và IntelliJ) nằm trong memory; các page còn lại ở trên disk. Có TLB nhưng không có memory cache.
:::

Firefox đang chạy và cần dữ liệu tại địa chỉ `0x00004ABC`:

- Virtual page number (VPN) = `4`
- Physical page number (PPN) = `0x8C121D`
- Địa chỉ vật lý đầy đủ = `0x8C121DABC` (nằm trên page có địa chỉ gốc `0x8C121D000`)
- Dữ liệu cần lấy được tô màu cam (giả sử vừa một word)

Ta sẽ xem ba trường hợp có thể xảy ra.[^tlb-case0] Chuyển qua các tab để theo dõi.

[^tlb-case0]: TLB trong kịch bản này có lưu PID. Trong các hình minh họa, entry tô xám thuộc về IntelliJ; các entry còn lại thuộc về Firefox (tiến trình đang chạy).

:::::{tab-set}
::::{tab-item sync=tlb-case1} Trường hợp 1: TLB hit
VPN cần tìm có sẵn trong TLB (vì mới được dùng gần đây). Ta lấy luôn PPN từ TLB, ghép với offset để ra địa chỉ vật lý. Xong!

Chỉ mất [khoảng](#fig-3-locality) **1 chu kỳ** — nhanh như chớp.

:::{figure #fig-tlb-case1-tlb-hit-vi} images/tlb-case1-tlb-hit.png
Trường hợp lý tưởng: TLB hit. Có sẵn ánh xạ trong TLB nên không cần truy cập memory.
:::
::::

::::{tab-item sync=tlb-case2} Trường hợp 2: TLB miss, page có trong memory
VPN không có trong TLB. Phải làm **page table walk** — đi vào memory đọc page table.

May mắn là page table entry hợp lệ (page đang ở trong memory). Ta lấy PPN từ đó, xây dựng địa chỉ vật lý.

Trước khi lấy dữ liệu, nhớ cập nhật TLB: ghi entry mới (VPN 4 → PPN), gắn PID của tiến trình hiện tại, và loại bỏ một entry cũ nếu cần.

Mất [khoảng](#fig-3-locality) **100 chu kỳ** — chậm hơn nhiều, nhưng chấp nhận được.

:::{figure #fig-tlb-case2-tlb-miss-vi} images/tlb-case2-tlb-miss.png
TLB miss nhưng page có trong memory. Phải truy cập memory để đọc page table.
:::

:::{figure #fig-tlb-case2-pt-walk-vi} images/tlb-case2-pt-walk.png
Sau khi tìm được ánh xạ, cập nhật TLB để lần sau khỏi phải đi vào memory nữa.
:::
::::

::::{tab-item sync=tlb-case3} Trường hợp 3: Page fault
VPN không có trong TLB. Làm page table walk — nhưng page table entry **không hợp lệ**: page chưa có trong memory mà còn nằm trên disk!

Kích hoạt **page fault exception**. OS nhảy vào xử lý: yêu cầu tải page từ disk, đồng thời chuyển sang chạy tiến trình khác để CPU đỡ phí thời gian chờ.

Sau khi page được tải xong (có thể mất hàng triệu chu kỳ), OS cập nhật page table entry với PPN mới và đánh dấu hợp lệ. Tiến trình được đánh thức lại, lấy PPN từ page table, xây dựng địa chỉ vật lý.

Nhớ cập nhật TLB trước khi lấy dữ liệu.[^detail]

[^detail]: Ta giả sử tiến trình khác không làm thay đổi các entry liên quan trong TLB. Thực tế phức tạp hơn, nhưng đây là ví dụ đơn giản.

Mất [khoảng](#fig-3-locality) **1 triệu chu kỳ** — cực kỳ chậm, nên cần tránh bằng mọi giá.

:::{figure #fig-tlb-case3-page-fault-vi} images/tlb-case3-page-fault.png
Trường hợp tệ nhất: Page fault. Page chưa có trong memory, phải chờ tải từ disk.
:::

:::{figure #fig-tlb-case3-update-vi} images/tlb-case3-update.png
Sau khi page được tải vào memory, cập nhật page table rồi cập nhật TLB.
:::
::::
:::::

:::{table #tab-address-translation-vm-vi} Tóm tắt ba trường hợp dịch địa chỉ.
| Trường hợp | Thời gian                    | TLB    | Page Table     | Disk          |
| :--------- | :--------------------------- | :----- | :------------- | :------------ |
| 1          | \~1 chu kỳ (nhanh nhất)      | Hit ✅  | Không cần      | Không cần     |
| 2          | \~100 chu kỳ                 | Miss ❌ | Entry hợp lệ ✅ | Không cần     |
| 3          | \~1 triệu chu kỳ (chậm nhất) | Miss ❌ | Page fault ❌   | Phải truy cập |
:::

:::{hint} Kiểm tra nhanh
**Đúng hay Sai**: Nếu TLB hit thì dữ liệu chắc chắn có trong main memory.
:::

:::{note .dropdown} Đáp án
**Đúng**. TLB chỉ lưu các ánh xạ từ page table — và chỉ những entry hợp lệ (page đang trong memory) mới được đưa vào TLB. Nên nếu TLB hit, page chắc chắn đang ở trong memory.
:::

Giờ ta sẽ ghép nối tất cả lại — bao gồm cả memory cache để tăng tốc bước lấy dữ liệu. Tiếp tục nào!
