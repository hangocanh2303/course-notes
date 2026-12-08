---
title: "Cache Coherence"
---

(sec-cache-coherency-vi)=
## Mục tiêu học tập

* Minh họa kiến trúc shared memory multiprocessor với cache.
* Định nghĩa cache coherence miss.

::::{note} 🎥 Video bài giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/zSONGMSsMgM
:width: 100%
:title: "[CS61C FA20] Lecture 35.2 - Thread-Level Parallelism III: Shared Memory and Caches"
:::

::::

::::{note} 🎥 Video bài giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/tf3rSHDsevM
:width: 100%
:title: "[CS61C FA20] Lecture 35.3 - Thread-Level Parallelism III: Cache Coherency"
:::

::::

## Shared memory multiprocessor (SMP)

Nhớ lại rằng trong [kiến trúc bộ xử lý đa lõi](#sec-mimd-vi) của chúng ta, chúng ta giả định mô hình shared memory để cho phép xử lý đa luồng. Mô hình này được gọi là **shared memory multiprocessor** (SMP), giả định một không gian địa chỉ vật lý duy nhất trên tất cả các bộ xử lý.[^sap-vi]

[^sap-vi]: Với không gian địa chỉ chung, một thuật ngữ chính xác hơn cho shared memory multiprocessor có thể là shared-_address_ multiprocessor. Bạn cũng có thể thấy thuật ngữ symmetric multiprocessor, nhưng chúng ta sẽ không đi sâu vào đó.

Với hiểu biết của chúng ta về [memory hierarchy](#fig-3-memory-hierarchy-vi) và phép so sánh không-thời gian của Jim Gray về [locality](#fig-3-locality-vi), bộ nhớ là nút thắt cổ chai về hiệu năng ngay cả với một bộ xử lý. Shared memory multiprocessor sử dụng cache để giảm băng thông trên bộ nhớ chính, như được thể hiện trong @fig-smp-vi.

:::{figure} images/smp.png
:label: fig-smp-vi
:width: 65%
:alt: "Sơ đồ shared memory multiprocessor: nhiều lõi hoặc socket kết nối qua bus đến bộ nhớ vật lý thống nhất và tùy chọn một shared last-level cache. Một không gian địa chỉ vật lý hiển thị cho tất cả các bộ xử lý."

Shared-memory Multiprocessor (SMP) với nhiều lõi và một bộ nhớ nhất quán duy nhất.
:::


Ghi chú về @fig-smp-vi:

* Mỗi CPU có cache riêng của nó, ví dụ, L1 cache.
* Tất cả các CPU giao tiếp với nhau và với bộ nhớ thông qua **bus** truyền thông.
* Một bank bộ nhớ (DRAM) được chia sẻ bởi tất cả các CPU.

## Vấn đề Cache Coherence

Trong một [phần khác](#sec-locks-vi), chúng ta thảo luận cách các thread chạy trên nhiều bộ xử lý có thể sử dụng lock để đồng bộ hóa việc truy cập dữ liệu chia sẻ giữa các bộ xử lý. Trong phần này, chúng ta thảo luận một vấn đề bổ sung phát sinh khi chúng ta đưa vào caching: **cache coherence**.

Xem xét ba ví dụ truy cập bộ nhớ trên hệ thống hai lõi. Giả sử word `20` ban đầu nằm trong bộ nhớ @ địa chỉ `0x5000`, và chúng ta thực hiện ba truy cập bộ nhớ:

1. CPU 1 **đọc** word @ địa chỉ `0x5000`.
1. CPU 2 **đọc** word @ địa chỉ `0x5000`.
1. CPU 1 **ghi** word `40` @ địa chỉ `0x5000`

@fig-cache-coherence-1-vi cho thấy rằng các truy cập 1 và 2, là các thao tác đọc, kích hoạt compulsory cache miss trong cả cache của CPU 1 và CPU 2. Hai cache phải yêu cầu block tương ứng từ bộ nhớ, thông qua bus truyền thông. Mỗi bộ xử lý nhận được một bản sao của block này (và do đó một bản sao của word @ địa chỉ `0x5000`) và lưu trữ block trong cache riêng của chúng.

:::{figure} images/cache-coherence-1.png
:label: fig-cache-coherence-1-vi
:width: 70%
:alt: "Mô tả trực quan của hệ thống SMP hai lõi. Sơ đồ hệ thống SMP minh họa nhiều lõi hoặc socket kết nối qua shared bus đến bộ nhớ vật lý thống nhất và đến I/O. Có bốn mũi tên có hướng giữa cache của mỗi CPU và đơn vị bộ nhớ chung để hiển thị truy cập bus cho hai truy cập bộ nhớ: (1) CPU 1 **đọc** word @ địa chỉ `0x5000`, và (2) CPU 2 **đọc** word @ địa chỉ `0x5000`. Một bộ mũi tên được gắn nhãn request (cache qua bus đến bộ nhớ); bộ còn lại được gắn nhãn response (bộ nhớ qua bus đến cache). Mỗi cache CPU có một bản sao của word `20` tại địa chỉ bộ nhớ `0x5000`."

CPU 1 và CPU 2 cả hai đều đọc word @ địa chỉ `0x5000`. Nếu cả hai cache đều cold, hai truy cập bộ nhớ này là compulsory cache miss, và giá trị phải được lấy từ shared memory qua shared bus.
:::

Vấn đề được tiết lộ với @fig-cache-coherence-2-vi, minh họa truy cập 3, là thao tác ghi. Khi CPU 1 thực hiện ghi, cache của CPU 1 đã được cập nhật, nhưng cache của CPU 2 bây giờ đã cũ (stale), và nó không biết điều đó.

:::{figure} images/cache-coherence-2.png
:label: fig-cache-coherence-2-vi
:width: 70%
:alt: "Hệ thống SMP hai lõi, tiếp tục. Tiếp theo, CPU 1 thực hiện ghi bộ nhớ word `40` @ địa chỉ `0x5000`. Bây giờ, cache của CPU 1 có bản sao của word `40` tại địa chỉ bộ nhớ `0x5000`, nhưng cache của CPU 2 vẫn có word `20` tại địa chỉ bộ nhớ `0x5000`."

CPU 1 thực hiện ghi bộ nhớ word `40` @ địa chỉ `0x5000`. Trong hệ thống không có cache coherence, CPU 1 và CPU 2 bây giờ có các bản sao khác nhau của cùng một vùng bộ nhớ.
:::

Truy cập cuối cùng trong ví dụ của chúng ta minh họa rằng hệ thống này **không cache coherent**. Từ [Wikipedia](https://en.wikipedia.org/wiki/Cache_coherence):

> Trong một hệ thống cache coherent, nếu nhiều client có bản sao cached của cùng một vùng tài nguyên shared memory, tất cả các bản sao đều giống nhau.

P&H định nghĩa cache coherence là khía cạnh xác định _những giá trị nào_ có thể được trả về bởi một thao tác đọc. Phải có cách thực thi "coherency" ngụ ý bởi cụm từ: "tất cả các bản sao đều giống nhau." Chúng ta làm điều này bằng cách sử dụng thêm một loại cache miss.

## Coherence Miss

:::{note} Ôn lại [cache misses](#sec-cache-misses-vi)

Cho đến nay, chúng ta đã thảo luận ba loại cache miss: compulsory miss, capacity miss, và conflict miss.
:::

Để thực thi cache coherence, chúng ta giới thiệu loại cache miss _thứ tư_: **coherence miss**, ví dụ, communication miss gây ra bởi việc ghi vào dữ liệu chia sẻ được thực hiện bởi các bộ xử lý khác.

Các miss như vậy thường là một phần của **cache coherence protocols**, là các phương tiện duy trì coherence cho nhiều bộ xử lý. Ví dụ, một protocol có thể đảm bảo rằng một bộ xử lý có "exclusive access" đến một mục dữ liệu bằng cách vô hiệu hóa các bản sao trong các cache khác khi ghi. Sau đó, một bộ xử lý đọc (hoặc ghi) vào một bản sao đã bị vô hiệu hóa sẽ miss trong cache; miss này được phân loại là coherence miss.

## Snooping Protocols

:::{warning} Phần này nằm ngoài phạm vi

Để biết thêm thông tin, đọc P&H 5.10.

:::

Một phiên bản của _write invalidate_ cache coherence protocol được mô tả ở trên là **snooping protocol**. Khi bất kỳ bộ xử lý nào truy cập bộ nhớ, sử dụng bus để "snoop"[^snoop-vi] và thông báo cho các bộ xử lý khác.

[^snoop-vi]: Từ [Merriam-Webster](https://www.merriam-webster.com/dictionary/snoop): nhìn hoặc dò xét đặc biệt theo cách lén lút hoặc can thiệp.

Mỗi cache controller "snoop" các transaction ghi trên bus chung.
Khi một bộ xử lý khác yêu cầu block trên bus, kiểm tra xem cache của chính mình có bản sao không.

* Nếu có bản sao, và yêu cầu là đọc, không làm gì.
* Nếu có bản sao và yêu cầu là ghi, thì vô hiệu hóa bản sao trong cache của chính mình.
* Nếu không có bản sao, không làm gì.

Snooping protocol này cho phép nhiều bộ xử lý có các bản sao của dữ liệu chỉ được đọc, và cho phép một bộ xử lý đang ghi có bản sao exclusive của dữ liệu (vì các bản sao khác bị vô hiệu hóa).

### Chi tiết

:::{warning} Phần này thực sự nằm ngoài phạm vi

Để biết thêm thông tin, hãy học một khóa kiến trúc máy tính nâng cao.

:::

**MOESI** là một cache coherence protocol đầy đủ mô tả các trạng thái trong các cache protocol khác: Modified Owned Exclusive Shared Invalid.

Cho mỗi block trong cache, theo dõi trạng thái:

* **Shared**: dữ liệu cập nhật, các cache khác có thể có bản sao
* **Modified**: dữ liệu cập nhật, đã thay đổi (dirty), không có cache nào khác có bản sao, OK để ghi, bộ nhớ không cập nhật (tức là, write back)
* **Invalid**: không có trong cache (từ trước: valid flag)

Hai cải tiến:

* **Exclusive**: dữ liệu cập nhật, không có cache nào khác có bản sao, OK để ghi, bộ nhớ cập nhật. Tránh ghi vào bộ nhớ nếu block bị thay thế, và cung cấp dữ liệu khi đọc thay vì đi đến bộ nhớ.

* **Owner**: dữ liệu cập nhật, các cache khác có thể có bản sao (chúng phải ở trạng thái Shared). Cache này là một trong số nhiều cache có bản sao hợp lệ của cache line, nhưng có quyền exclusive để thực hiện thay đổi. Nó phải broadcast những thay đổi đó đến tất cả các cache khác đang chia sẻ line. Việc giới thiệu trạng thái owned cho phép dirty sharing của dữ liệu, tức là, một modified cache block có thể được di chuyển xung quanh các cache khác nhau mà không cần cập nhật main memory. Cache line có thể được thay đổi sang trạng thái Modified sau khi vô hiệu hóa tất cả các bản sao shared, hoặc thay đổi sang trạng thái Shared bằng cách ghi các sửa đổi trở lại main memory. Các owned cache line phải phản hồi snoop request với dữ liệu.

UC Berkeley đã khám phá nhiều snooping[^snoopy-vi] protocol khác nhau; xem khóa kiến trúc máy tính nâng cao để biết thêm thông tin.

[^snoopy-vi]: Đôi khi bạn sẽ thấy snooping protocol được gọi là Snoopy Protocol và snooping bus được gọi là Snoopy Bus, giống như nhân vật [Peanuts](https://en.wikipedia.org/wiki/Peanuts). [nguồn](https://people.eecs.berkeley.edu/~pattrsn/252F96/Lecture18.pdf)
