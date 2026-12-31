---
title: Ghép nối toàn bộ hệ thống
---

(sec-pipt-vi)=
## Mục tiêu học tập

- So sánh thuật ngữ giữa cache và virtual memory.
- Truy vết từng bước truy cập bộ nhớ trong hệ thống dùng physically indexed, physically tagged cache.
- Dùng công thức AMAT để thấy rõ tại sao page fault rate phải cực kỳ thấp.

::::{note .dropdown} 🎥 Video bài giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 30.4 - Virtual Memory II: VM Performance\""} https://www.youtube.com/embed/TO_oTALe3KM
:::
::::

Cuối cùng thì cũng đến lúc nhìn vào bức tranh toàn cảnh — toàn bộ memory hierarchy hoạt động cùng nhau. Hệ thống này mang lại hiệu năng như thế nào?

:::{figure #fig-memory-hierarchy-full-vi} images/memory-hierarchy-full.png
Toàn bộ memory hierarchy: từ CPU qua cache, đến main memory, rồi xuống disk.
:::

## So sánh Virtual Memory và Cache

Virtual memory và cache có nhiều điểm tương đồng nhưng cũng khác biệt đáng kể. Virtual memory ra đời từ thời bộ nhớ còn đắt đỏ và hạn chế; cache ra đời sau, nhằm tăng tốc độ truy cập. Dù vậy, cả hai đều là các tầng trong memory hierarchy.

Hãy nhìn memory hierarchy theo chiều ngang như @fig-memory-hierarchy-horizontal để so sánh.

:::{figure #fig-memory-hierarchy-horizontal-vi} images/memory-hierarchy-horizontal.png
Càng bên trái càng gần CPU và càng nhanh; càng bên phải càng xa và càng chậm.
:::

**Đơn vị bộ nhớ khác nhau:**

- **Cache** làm việc với _block_ (hay _line_) — thường 64B hoặc 128B trên [hệ thống hiện đại](#block-cache-size).
- **Virtual memory** làm việc với _page_ — thường 4–16 KiB trên [các](#code-hive-memory) [hệ thống](#code-m4-memory) hiện đại.

**Dữ liệu được sao chép qua các tầng.** Nhớ lại từ [phần trước](#sec-memory-hierarchy-copy):

:::{embed} #sec-memory-hierarchy-copy
:::

- **Cache** là bản sao nhanh của dữ liệu trong main memory.
- **Main memory** là bản sao "nhanh" của dữ liệu trên disk.

:::{figure #fig-memory-hierarchy-copy-vi} images/memory-hierarchy-copy.png
🙂 Một byte dữ liệu trong L1 cache cũng tồn tại trong L2 cache, trong main memory, và trên disk.
:::

Còn page table thì khác — nó **không chứa dữ liệu chương trình**. Page table chỉ lưu ánh xạ địa chỉ và hỗ trợ cơ chế [demand paging](#sec-demand-paging-vi).

:::{figure #fig-memory-hierarchy-pt-vi} images/memory-hierarchy-pt.png
Với demand paging, page chỉ được tải từ disk vào memory khi tiến trình thực sự cần. Page table theo dõi page nào đang ở đâu qua valid bit và physical page number.
:::

Bảng @tab-vm-vs-caches tóm tắt sự khác biệt:

:::{table #tab-vm-vs-caches-vi} So sánh cache và virtual memory.
| Đặc điểm            | Cache                                                  | Virtual Memory                      |
| :------------------ | :----------------------------------------------------- | :---------------------------------- |
| **Nằm giữa**        | CPU ↔ Memory                                           | Memory ↔ Disk                       |
| **Đơn vị**          | Block (\~64 byte)                                      | Page (\~4 KiB)                      |
| **Khi không có**    | Cache miss                                             | Page fault                          |
| **Cách đặt vị trí** | Direct-mapped, set associative, hoặc fully associative | "Fully associative" (OS quyết định) |
| **Thay thế entry**  | LRU hoặc random                                        | LRU (phổ biến), FIFO, hoặc random   |
| **Chính sách ghi**  | Write-through hoặc write-back                          | Luôn write-back                     |
:::

Bảng trên chưa nhắc đến TLB — cache riêng cho ánh xạ địa chỉ. Ta phân biệt bằng thuật ngữ: TLB hit, TLB miss.

## Cache dùng địa chỉ vật lý (PIPT)

Giờ ta muốn ghép tất cả lại: TLB, page table, memory cache, disk. Nhưng sắp xếp thế nào? Hãy suy nghĩ về các câu hỏi sau khi nhìn vào @fig-pipt-cloud:

- Cache có thể chứa dữ liệu của page chưa được tải vào memory không?
- Nên dịch địa chỉ trước hay sau khi truy cập cache?
- Thứ tự truy cập các thành phần là gì?

:::{figure #fig-pipt-cloud-vi width="100%"} images/pipt-cloud.png
Ghép nối tất cả: thứ tự truy cập ra sao? (Giả sử chỉ có một tầng cache)
:::

Có nhiều cách thiết kế, nhưng trong môn này ta dùng **physically indexed, physically tagged (PIPT) cache** — cache được đánh chỉ mục và gắn tag bằng địa chỉ vật lý.

Trong @fig-pipt: TLB dùng virtual page number làm tag.[^tlb-tio] Còn memory cache dùng địa chỉ vật lý cho cả tag lẫn index. Lưu ý: page offset và block offset có độ dài khác nhau vì block nhỏ hơn page nhiều.

[^tlb-tio]: Với TLB low-associativity, VPN được tách thành TLB tag và TLB index.

:::{figure #fig-pipt-vi width="100%"} images/pipt.png
Cấu trúc PIPT cache: dùng địa chỉ vật lý để đánh chỉ mục và so tag.
:::

Với PIPT cache, thứ tự truy cập như @fig-pipt-full:

1. **Dịch địa chỉ trước**: Chuyển địa chỉ ảo thành địa chỉ vật lý.
2. **Lấy dữ liệu sau**: Dùng địa chỉ vật lý để truy cập cache/memory.

:::{figure #fig-pipt-full-vi width="100%"} images/pipt-full.png
Với PIPT cache, phải dịch địa chỉ trước rồi mới truy cập cache. (Giả sử một tầng cache)
:::

:::{note} Chi tiết từng bước
Tiến trình yêu cầu dữ liệu tại địa chỉ ảo (VA).

**Bước 1 — Dịch địa chỉ:**

1. Tra **TLB** xem có ánh xạ sẵn không.
   - TLB hit → Có rồi, sang bước 2.
   - TLB miss → Phải làm **page table walk**: đọc page table trong memory.
     - Nếu entry hợp lệ → Lấy PPN, cập nhật TLB, sang bước 2.
     - Nếu entry không hợp lệ (**page fault**) → Tải page từ disk, cập nhật page table, cập nhật TLB, rồi sang bước 2.
2. Ghép PPN với offset để ra địa chỉ vật lý.

**Bước 2 — Lấy dữ liệu:**

1. Tra **cache** xem có dữ liệu không (dùng địa chỉ vật lý để tính tag và index).[^pipt]
   - Cache hit → Trả dữ liệu về, xong.
   - Cache miss → Đi vào memory.[^multi-level]
2. Đọc block từ **memory**, copy vào cache.
3. Trả dữ liệu về cho tiến trình.

[^pipt]: Tag và index thường lấy từ physical page number.

[^multi-level]: Nếu có nhiều tầng cache (L1, L2, L3...): miss ở tầng trên thì đi xuống tầng dưới; miss ở tầng cuối mới đi vào memory.
:::

## Hiệu năng: Page fault đắt đến mức nào?

:::{note} Nhắc lại AMAT
Xem lại công thức [Average Memory Access Time](#sec-amat) nếu cần.
:::

Bảng @tab-amat-cache-vm so sánh các chỉ số giữa cache và virtual memory:

:::{table #tab-amat-cache-vm-vi} So sánh chỉ số hiệu năng (bỏ qua TLB để đơn giản).
| Chỉ số       | Cache           | Virtual Memory   |
| :----------- | :-------------- | :--------------- |
| Đơn vị       | Block (32–64 B) | Page (4–16 KiB)  |
| Miss rate    | 1% – 20%        | 0,001%           |
| Hit time     | \~1 chu kỳ      | \~100 chu kỳ     |
| Miss penalty | \~100 chu kỳ    | \~5 triệu chu kỳ |
:::

Hãy tính AMAT cho một ví dụ cụ thể. Giả sử (không có TLB):

- L1 cache: hit time 1 chu kỳ, hit rate 95%
- L2 cache: hit time 10 chu kỳ, hit rate 60% (trong số các L1 miss)
- DRAM: 200 chu kỳ
- Disk: 20 triệu chu kỳ

(Với clock 2 GHz: 200 chu kỳ ≈ 100 ns, 20 triệu chu kỳ ≈ 10 ms)

**Trường hợp không có paging** (không bao giờ truy cập disk):

```{math}
\begin{aligned}
AMAT_{không} &= 1 + 0{,}05 \times (10 + 0{,}40 \times 200) \\
&= 1 + 0{,}05 \times 10 + 0{,}05 \times 0{,}40 \times 200 \\
&= 5{,}5 \text{ chu kỳ}
\end{aligned}
```

**Trường hợp có paging:** Gọi $ R $ là xác suất page có trong memory (không page fault). Khi đó $1-R\$ là xác suất page fault.

```{math}
\begin{aligned}
AMAT &= 5{,}5 + 0{,}05 \times 0{,}40 \times (1 - R) \times 20.000.000 \\
&= 5{,}5 + 400.000 \times (1 - R)
\end{aligned}
```

Ta đã nói miss rate của VM chỉ khoảng 0,001%. Con số này trông rất nhỏ, nhưng hãy xem AMAT thay đổi thế nào:

| $ R $ (hit rate) | Page fault rate | AMAT             |
| :--------------- | :-------------- | :--------------- |
| 99,9999%         | 0,0001%         | **5,9** chu kỳ   |
| 99,9%            | 0,1%            | **405** chu kỳ   |
| 99%              | 1%              | **4.006** chu kỳ |

Từ 5,9 lên 4.006 — **chậm đi gần 700 lần** chỉ vì page fault rate tăng từ 0,0001% lên 1%!

Qua phân tích này, ta thấy rõ: **page fault cực kỳ đắt đỏ**. Đó là lý do OS phải dùng các thuật toán phức tạp (LRU, v.v.) để quyết định page nào giữ lại, page nào đẩy ra disk — dù tốn công sức nhưng hoàn toàn xứng đáng.

---

Vậy là kết thúc hành trình khám phá memory hierarchy! Từ cache đến virtual memory, từ TLB đến page table — tất cả phối hợp với nhau để tạo nên ảo tưởng về một bộ nhớ vừa nhanh vừa lớn. Chúc mừng bạn đã đi đến đây! 🎉
