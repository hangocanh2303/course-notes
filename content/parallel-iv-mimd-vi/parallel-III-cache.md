---
title: Cache Coherency
subtitle: TODO
---

## Mục tiêu Học tập

- TODO
- TODO

::::{note .dropdown} 🎥 Video Bài giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 35.3 - Thread-Level Parallelism III: Cache Coherency\""} https://www.youtube.com/embed/tf3rSHDsevM
:::
::::

## Hình minh họa

<!-- TODO: Images below are missing from source repo
:::{figure} images/multiprocessor-cache.png
:label: fig-mp-cache-vi
:width: 65%
:alt: "Hệ thống bộ nhớ multiprocessor trong đó mỗi CPU có private cache thỏa mãn hầu hết các load cục bộ, cắt giảm lưu lượng trên bus chia sẻ hoặc interconnect đến DRAM. Các mũi tên read và write cho thấy các hit giữ lại on-chip trong khi các miss leo thang đến bộ nhớ."

Multi-processor Cache để giảm yêu cầu băng thông trên bộ nhớ chính.
:::

:::{figure} images/cache-incoherence-read-write.png
:label: fig-cache-inco-read-write-vi
:width: 65%
:alt: "Sơ đồ hai bộ xử lý với các private cache riêng biệt tham chiếu cùng địa chỉ bộ nhớ nhưng giữ các giá trị khác nhau sau các write không đồng bộ. Các mũi tên có hướng cho thấy đường dẫn read và write của mỗi CPU mà không có giao thức coherence đối chiếu các bản sao, dẫn đến thứ tự bộ nhớ toàn cục không nhất quán."

Luồng read/write của các cache incoherent giữa hai bộ xử lý.
:::

:::{figure} images/cache-incoherence-result.png
:label: fig-cache-inco-result-vi
:width: 65%
:alt: "Bảng kết quả minh họa các giá trị được quan sát bởi mỗi bộ xử lý sau các write xung đột khi các cache là incoherent: các read cũ có thể xảy ra, các bản sao phân kỳ trên mỗi core, và thiếu một thứ tự tuần tự duy nhất trừ khi software flush hoặc barrier được sử dụng."

Kết quả read/write với cache incoherence.
:::
-->

:::{figure #fig-moesi-vi width="90%" alt="\"Sơ đồ message-flow cho giao thức MOESI hiển thị các trạng thái cache line Modified, Owned, Exclusive, Shared, và Invalid, với các transition được gắn nhãn cho read miss, write hit, invalidation, và write-back giữa các bộ xử lý và bộ nhớ.\""} images/moesi.png
Giao thức MOESI Cache.
:::
