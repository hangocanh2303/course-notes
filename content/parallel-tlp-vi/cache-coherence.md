---
title: Cache Coherence
---

(sec-cache-coherency-vi)=
## Mục Tiêu Học Tập

- Minh họa kiến trúc multiprocessor bộ nhớ chia sẻ với cache.
- Định nghĩa cache coherence miss.

::::{note .dropdown} 🎥 Video Bài Giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 35.2 - Thread-Level Parallelism III: Shared Memory and Caches\""} https://www.youtube.com/embed/zSONGMSsMgM
:::
::::

::::{note .dropdown} 🎥 Video Bài Giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 35.3 - Thread-Level Parallelism III: Cache Coherency\""} https://www.youtube.com/embed/tf3rSHDsevM
:::
::::

## Bộ Xử Lý Đa Nhân Bộ Nhớ Chia Sẻ (SMP)

Nhớ lại rằng trong [kiến trúc bộ xử lý multicore](#sec-mimd) của chúng ta, chúng ta giả định mô hình bộ nhớ chia sẻ để cho phép xử lý đa luồng. Mô hình này được gọi là **shared memory multiprocessor** (SMP - bộ xử lý đa nhân bộ nhớ chia sẻ), giả định một không gian địa chỉ vật lý duy nhất qua tất cả các bộ xử lý.[^sap]

[^sap]: Với không gian địa chỉ chia sẻ, một thuật ngữ chính xác hơn cho shared memory multiprocessor có thể là shared-_address_ multiprocessor (bộ xử lý đa nhân địa chỉ chia sẻ). Bạn cũng có thể thấy thuật ngữ symmetric multiprocessor (bộ xử lý đa nhân đối xứng), nhưng chúng ta lạc đề.

Với sự hiểu biết của chúng ta về [phân cấp bộ nhớ](#fig-3-memory-hierarchy) và phép loại suy không gian-thời gian của Jim Gray về [tính cục bộ](#fig-3-locality), bộ nhớ là nút thắt cổ chai hiệu năng ngay cả với một bộ xử lý. Shared memory multiprocessor sử dụng cache để giảm băng thông trên bộ nhớ chính, như được hiển thị trong @fig-smp.

:::{figure #fig-smp-vi width="65%" alt="\"Sơ đồ shared memory multiprocessor: nhiều core hoặc socket kết nối qua bus đến bộ nhớ vật lý thống nhất và tùy chọn cache cấp cuối chia sẻ. Một không gian địa chỉ vật lý nhìn thấy được cho tất cả các bộ xử lý.\""} images/smp.png
Bộ Xử Lý Đa Nhân Bộ Nhớ Chia Sẻ (SMP) với nhiều core và một bộ nhớ nhất quán, đơn.
:::

Ghi chú về @fig-smp-vi:

- Mỗi CPU có cache riêng của nó, ví dụ: cache L1.
- Tất cả các CPU giao tiếp với nhau và bộ nhớ thông qua **bus** giao tiếp.
- Một ngân hàng bộ nhớ (DRAM) được chia sẻ bởi tất cả các CPU.

## Vấn Đề Cache Coherence

Trong [phần khác](#sec-locks), chúng ta thảo luận cách các thread chạy trên nhiều bộ xử lý có thể sử dụng lock để đồng bộ hóa truy cập vào dữ liệu chia sẻ qua các bộ xử lý. Trong phần này, chúng ta thảo luận một vấn đề bổ sung phát sinh khi chúng ta giới thiệu caching: **cache coherence**.

Xem xét ba ví dụ truy cập bộ nhớ trên hệ thống hai core. Giả sử word `20` ban đầu nằm trong bộ nhớ @ địa chỉ `0x5000`, và chúng ta thực hiện ba truy cập bộ nhớ:

1. CPU 1 **đọc** word @ địa chỉ `0x5000`.
2. CPU 2 **đọc** word @ địa chỉ `0x5000`.
3. CPU 1 **ghi** word `40` @ địa chỉ `0x5000`

@fig-cache-coherence-1 cho thấy các truy cập 1 và 2, là các lần đọc, kích hoạt compulsory cache miss trong cả cache của CPU 1 và CPU 2. Hai cache phải yêu cầu block tương ứng từ bộ nhớ, qua bus giao tiếp. Mỗi bộ xử lý nhận một bản sao của block này (và do đó một bản sao của word @ địa chỉ `0x5000`) và lưu block trên cache riêng của chúng.

:::{figure #fig-cache-coherence-1-vi width="70%" alt="\"Mô tả trực quan của hệ thống SMP hai core. Sơ đồ hệ thống SMP minh họa nhiều core hoặc socket kết nối qua bus chia sẻ đến bộ nhớ vật lý thống nhất và đến I/O. Có bốn mũi tên có hướng giữa cache của mỗi CPU và đơn vị bộ nhớ chia sẻ để hiển thị truy cập bus cho hai truy cập bộ nhớ: (1) CPU 1 đọc word @ địa chỉ 0x5000, và (2) CPU 2 đọc word @ địa chỉ 0x5000. Một bộ mũi tên được gắn nhãn request (cache qua bus đến bộ nhớ); bộ khác được gắn nhãn response (bộ nhớ qua bus đến cache). Mỗi cache CPU có một bản sao của word 20 tại địa chỉ bộ nhớ 0x5000.\""} images/cache-coherence-1.png
CPU 1 và CPU 2 đều đọc một word @ địa chỉ `0x5000`. Nếu cả hai cache đều cold, hai truy cập bộ nhớ này là compulsory cache miss, và giá trị phải được lấy từ bộ nhớ chia sẻ qua bus chia sẻ.
:::

Vấn đề được tiết lộ với @fig-cache-coherence-2, minh họa truy cập 3, là một lần ghi. Khi CPU 1 thực hiện một lần ghi, cache của CPU 1 đã cập nhật, nhưng cache của CPU 2 bây giờ đã lỗi thời, và nó không biết.

:::{figure #fig-cache-coherence-2-vi width="70%" alt="\"Hệ thống SMP hai core, tiếp tục. Tiếp theo, CPU 1 thực hiện ghi bộ nhớ word 40 @ địa chỉ 0x5000. Bây giờ, cache của CPU 1 có bản sao của word 40 tại địa chỉ bộ nhớ 0x5000, nhưng cache của CPU 2 vẫn có word 20 tại địa chỉ bộ nhớ 0x5000.\""} images/cache-coherence-2.png
CPU 1 thực hiện ghi bộ nhớ word `40` @ địa chỉ `0x5000`. Trong hệ thống không cache coherent, CPU 1 và CPU 2 bây giờ có các bản sao khác nhau của cùng một vùng bộ nhớ.
:::

Truy cập cuối cùng trong ví dụ của chúng ta minh họa rằng hệ thống này **không cache coherent**. Từ [Wikipedia](https://en.wikipedia.org/wiki/Cache_coherence):

> Trong hệ thống cache coherent, nếu nhiều client có bản sao cache của cùng một vùng tài nguyên bộ nhớ chia sẻ, tất cả các bản sao đều giống nhau.

P\&H định nghĩa cache coherence là khía cạnh xác định _những giá trị nào_ có thể được trả về bởi một lần đọc. Phải có cách áp đặt "coherency" được ngụ ý bởi cụm từ: "tất cả các bản sao đều giống nhau." Chúng ta làm điều đó sử dụng một loại cache miss bổ sung.

## Cache Coherence Miss

:::{note} Xem lại [cache miss](#sec-cache-misses)
Cho đến nay, chúng ta đã thảo luận ba loại cache miss: compulsory miss (miss bắt buộc), capacity miss (miss dung lượng), và conflict miss (miss xung đột).
:::

Để áp đặt cache coherence, chúng ta giới thiệu loại cache miss _thứ tư_: **coherence miss** (miss nhất quán), ví dụ: communication miss (miss giao tiếp) do các lần ghi vào dữ liệu chia sẻ được thực hiện bởi các bộ xử lý khác.

Các miss như vậy thường là một phần của **cache coherence protocol** (giao thức nhất quán cache), là các phương tiện duy trì tính nhất quán cho nhiều bộ xử lý. Ví dụ, một protocol có thể đảm bảo rằng một bộ xử lý có "quyền truy cập độc quyền" vào một mục dữ liệu bằng cách vô hiệu hóa các bản sao trong các cache khác khi ghi. Sau đó, một bộ xử lý đọc (hoặc ghi) vào một bản sao bị vô hiệu hóa sau đó miss trong cache; miss này được phân loại là coherence miss.

## Giao Thức Snooping (Snooping Protocol)

:::{warning} Phần này nằm ngoài phạm vi
Để biết thêm thông tin, đọc P\&H 5.10.
:::

Một phiên bản của cache coherence protocol _write invalidate_ (vô hiệu hóa khi ghi) được mô tả ở trên là **snooping protocol** (giao thức nghe lén). Khi bất kỳ bộ xử lý nào truy cập bộ nhớ, sử dụng bus để "snoop"[^snoop] (nghe lén) và thông báo cho các bộ xử lý khác.

[^snoop]: Từ [Merriam-Webster](https://www.merriam-webster.com/dictionary/snoop): để nhìn hoặc tọc mạch đặc biệt theo cách lén lút hoặc can thiệp.

Mỗi bộ điều khiển cache "snoop" các giao dịch ghi trên bus chung.
Khi yêu cầu block của bộ xử lý khác đến bus, kiểm tra xem cache của chính mình có bản sao không.

- Nếu bản sao tồn tại, và yêu cầu là đọc, không làm gì.
- Nếu bản sao tồn tại và yêu cầu là ghi, thì vô hiệu hóa bản sao cache của chính mình.
- Nếu bản sao không tồn tại, không làm gì.

Snooping protocol này cho phép nhiều bộ xử lý có bản sao của dữ liệu chỉ được đọc, và cho phép một bộ xử lý đang ghi có bản sao độc quyền của dữ liệu (vì các bản sao khác bị vô hiệu hóa).

### Chi Tiết

:::{warning} Phần này thực sự nằm ngoài phạm vi
Để biết thêm thông tin, hãy học khóa kiến trúc máy tính nâng cao.
:::

**MOESI** là một cache coherence protocol đầy đủ mô tả các trạng thái trong các cache protocol khác: Modified (Đã sửa đổi) Owned (Sở hữu) Exclusive (Độc quyền) Shared (Chia sẻ) Invalid (Không hợp lệ).

Cho mỗi block trong cache, theo dõi trạng thái:

- **Shared** (Chia sẻ): dữ liệu cập nhật, các cache khác có thể có bản sao
- **Modified** (Đã sửa đổi): dữ liệu cập nhật, đã thay đổi (dirty), không có cache khác có bản sao, OK để ghi, bộ nhớ lỗi thời (nghĩa là write back)
- **Invalid** (Không hợp lệ): không trong cache (từ trước: valid flag)

Hai cải tiến:

- **Exclusive** (Độc quyền): dữ liệu cập nhật, không có cache khác có bản sao, OK để ghi, bộ nhớ cập nhật. Tránh ghi vào bộ nhớ nếu block bị thay thế, và cung cấp dữ liệu khi đọc thay vì đi đến bộ nhớ.

- **Owner** (Sở hữu): dữ liệu cập nhật, các cache khác có thể có bản sao (chúng phải ở trạng thái Shared). Cache này là một trong số nhiều cache có bản sao hợp lệ của cache line, nhưng có quyền độc quyền để thực hiện thay đổi. Nó phải broadcast những thay đổi đó cho tất cả các cache khác chia sẻ line. Việc giới thiệu trạng thái owned cho phép chia sẻ dirty của dữ liệu, nghĩa là một modified cache block có thể được di chuyển xung quanh các cache khác nhau mà không cập nhật bộ nhớ chính. Cache line có thể được thay đổi sang trạng thái Modified sau khi vô hiệu hóa tất cả các bản sao shared, hoặc thay đổi sang trạng thái Shared bằng cách ghi các sửa đổi trở lại bộ nhớ chính. Các owned cache line phải phản hồi snoop request với dữ liệu.

UC Berkeley đã khám phá các snooping[^snoopy] protocol khác nhau; xem khóa học kiến trúc máy tính nâng cao để biết thêm thông tin.

[^snoopy]: Đôi khi bạn sẽ thấy snooping protocol được gọi là Snoopy Protocol và snooping bus được gọi là Snoopy Bus, như nhân vật [Peanuts](https://en.wikipedia.org/wiki/Peanuts). [nguồn](https://people.eecs.berkeley.edu/~pattrsn/252F96/Lecture18.pdf)
