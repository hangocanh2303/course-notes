---
title: "Kiến trúc SIMD"
---

(sec-simd-vi)=
## Mục tiêu học tập

* Giải thích cách phép cộng vector theo phần tử và phép nhân vector theo phần tử là các phép toán SIMD.
* Hiểu rằng các ISA SIMD là phần mở rộng của các ISA số nguyên/dấu phẩy động cơ bản.

::::{note} 🎥 Video bài giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/pSkO2Fi9Q0o
:width: 100%
:title: "[CS61C FA20] Lecture 32.4 - Flynn Taxonomy, SIMD Instructions: SIMD Architectures"
:::

::::

Trong phần này chúng ta thảo luận về **các lệnh SIMD** (Single-Instruction, Multiple Data), đôi khi được gọi là **vector instructions**. Mặc dù chúng ta sẽ không xây dựng một kiến trúc SIMD, chúng ta sẽ thấy cách một lập trình viên có thể sử dụng kiến trúc SIMD để cải thiện hiệu suất.

## Data-Level Parallelism

Các kiến trúc SIMD khai thác **Data-Level Parallelism** (DLP) với phép toán đồng thời trên nhiều luồng dữ liệu. Thay vì thực hiện phép toán trên một số tại một thời điểm, các lệnh SIMD thay vào đó thực hiện phép toán trên nhiều số cùng lúc, trong một chu kỳ xung nhịp duy nhất.

**Phép cộng SIMD**: @fig-simd-add-vi so sánh phép cộng SIMD với phép cộng scalar. Ở phía scalar, chúng ta lấy một lệnh `add` và áp dụng nó cho một cặp toán hạng, `A` và `B`. Ở phía SIMD, chúng ta thực hiện **phép cộng vector**: chúng ta vẫn lấy một lệnh `add`, nhưng bây giờ chúng ta thực hiện phép cộng vector, từng phần tử một, cho cả hai vector `A` và `B`. Với các **vector** tám phần tử trong @fig-simd-add-vi, phép cộng vector do đó thực hiện *một* phép cộng ("single instruction") trên *tám* cặp toán hạng ("multiple data").

:::{figure} images/simd-add.png
:label: fig-simd-add-vi
:width: 90%
:alt: "So sánh song song giữa phép cộng SIMD và scalar. Trái: tám lane song song được vẽ như các đoạn ghép cặp để một lệnh add cập nhật tám tổng độc lập cùng lúc. Phải: một phép add đơn hoạt động trên một toán hạng A và một B tạo ra một kết quả. Các nhãn và nhóm lane làm rõ rằng SIMD phân bổ chi phí decode và issue qua nhiều phần tử dữ liệu trong khi scalar phát hành một kết quả cho mỗi lệnh."

(trái) Phép cộng SIMD; (phải) Phép cộng Scalar.
:::

**Phép nhân SIMD**: Một phép toán vector phổ biến là nhân một vector hệ số `c` với một vector dữ liệu `x`, theo từng phần tử. Mặc dù điều này có thể được thực hiện ở chế độ scalar với các vòng lặp (@fig-simd-mul-vi), phép nhân vector sẽ lại tải một phép nhân và áp dụng nó cho nhiều cặp toán hạng trong các vector.

:::{figure} images/simd-mul.png
:label: fig-simd-mul-vi
:width: 90%
:alt: "Phần trên: các đoạn code ngắn trong Python, C, và Snap! minh họa các idiom nhân vector hóa. Phần dưới: sơ đồ với bốn lane toán hạng song song đưa vào các phép nhân theo phần tử hợp nhất thành một khối thanh ghi kết quả bốn phần tử rộng. Sự so sánh làm nổi bật rằng một phép nhân vector hóa ánh xạ đến nhiều tích scalar được thực thi cùng nhau."

(trái) Phép nhân SIMD; (phải) Phép nhân Scalar.
:::

:::{note} Cải thiện hiệu suất SIMD

* Thay vì fetch và decode cùng một lệnh nhiều lần, chúng ta fetch và decode lệnh chỉ một lần.
* Các phép toán vector (ví dụ: cộng theo phần tử, nhân theo phần tử) là độc lập giữa các luồng dữ liệu khác nhau. Trong @fig-simd-mul-vi, kết quả của việc nhân một cặp toán hạng sẽ không ảnh hưởng đến kết quả nhân một cặp toán hạng khác trong cùng một vector.
* Pipelining/concurrency trong truy cập bộ nhớ do spatial locality. Chúng ta có thể tải một khối dữ liệu từ memory hierarchy, thực hiện phép toán trên khối đó song song, rồi lưu khối đó trở lại memory hierarchy cùng một lúc.

:::

## Lịch sử kiến trúc SIMD

Các kiến trúc vector và kiến trúc SIMD[^vector-vs-simd] đã tồn tại từ lâu. Máy SIMD đầu tiên được ghi nhận là TX-2 tại MIT Lincoln Lab vào năm 1957. TX-2 có khả năng chạy dữ liệu 36-bit đầy đủ, chia thành hai toán hạng 17-bit, hoặc chia thành bốn toán hạng 9-bit.[^bits]

[^vector-vs-simd]: Các kiến trúc SIMD và kiến trúc vector là khác nhau, nhưng sự khác biệt nằm ngoài phạm vi của khóa học này. Đối với những ai tò mò, hầu hết các kiến trúc vector hiện đại hỗ trợ phép toán "reduce-add", tổng các phần tử của một vector thành một kết quả scalar. Các kiến trúc SIMD không hỗ trợ các phép toán kết quả scalar như vậy. Từ [Wikipedia](https://en.wikipedia.org/wiki/Vector_processor): "SIMD thuần túy (độ rộng cố định, không có predication) thường bị tuyên bố sai là 'vector' (vì SIMD xử lý dữ liệu mà tình cờ là các vector)."

[^bits]: Nhớ rằng, bytes/words chuẩn hóa chưa tồn tại vào thời đó.

:::::{grid} 2
::::{grid-item}
:::{figure} images/simd-ext.png
:label: fig-simd-ext-vi
:width: 100%
:alt: "Slide tổng hợp với timeline ngang của các hệ thống liên quan đến SIMD ban đầu (bao gồm các mốc MIT Lincoln Lab TX-2) bên cạnh một bảng nhỏ tóm tắt độ rộng thanh ghi hoặc các họ thanh ghi intrinsic cùng tồn tại với các hệ thống đó. Các dấu tick timeline và tiêu đề bảng đủ rõ ràng để truyền đạt sự tiến triển theo thời gian bên cạnh khả năng phần cứng."

Các phần mở rộng SIMD đầu tiên: MIT Lincoln Labs TX-2, 1957.
:::
::::

::::{grid-item}
:::{figure} images/simd-tx2.png
:label: fig-simd-tx2-vi
:width: 100%
:alt: "Ảnh đen trắng của phần cứng memory-bank TX-2 tại MIT Lincoln Laboratory: các hàng khung tủ, bó dây, và phần cứng chỉ báo điển hình của các máy cuối thập niên 1950. Hình ảnh làm nền cho cuộc thảo luận lịch sử về số học phân vùng sớm trong thiết bị vật lý thực."

Memory Bank của máy tính TX-2. MIT Lincoln Lab. [nguồn](https://www.billbuxton.com/Lincoln.html)
:::
::::
:::::

(sec-simd-intel-vi)=
## Các kiến trúc SIMD của Intel

Các kiến trúc SIMD được sử dụng thương mại rộng rãi khi chúng được giới thiệu trên máy tính Intel vào cuối thập niên 1990.[^intel] Vào thời điểm đó, nhiều người tiêu dùng đang chạy nhiều ứng dụng đa phương tiện hơn trên PC[^pc]. Các ứng dụng âm thanh và video này cần thiết các ứng dụng media, thường liên quan đến vector một chiều hoặc ma trận hai chiều.

Kết quả là, các kiến trúc SIMD đã được triển khai thực hiện các phép toán như trong @fig-simd-ops-vi. Các phép toán này sẽ có hai toán hạng nguồn trong các thanh ghi rộng, áp dụng phép toán lên các thanh ghi rộng này, rồi ghi kết quả vào thanh ghi rộng đích.

[^pc]: Personal Computers, không phải program counters.

[^intel]: Xem: Intel [Advanced Digital Media Boost](https://intelmicrotech.blogspot.com/2009/11/intel-advanced-digital-media-boost.html) từ 2009.

:::{figure} images/simd-ops.png
:label: fig-simd-ops-vi
:width: 100%
:alt: "Sơ đồ khối của một lệnh số học SIMD với bốn lane song song. Hai thanh ghi SIMD nguồn được đánh nhãn X3 đến X0 và Y3 đến Y0; mỗi lane đưa vào một bong bóng toán tử chuyên dụng (cộng, nhân, hoặc OP khác) được vẽ bên dưới các nguồn. Một thanh ghi SIMD đích bên phải thu thập các đầu ra lane X3 OP Y3 đến X0 OP Y0, nhấn mạnh ngữ nghĩa opcode giống hệt nhau qua các lane."

Các toán hạng SIMD: hai toán hạng thanh ghi SIMD nguồn, một thanh ghi SIMD đích. Nếu các thanh ghi nguồn đóng gói bốn giá trị có độ rộng bằng nhau, thì thanh ghi đích tương tự đóng gói bốn giá trị có cùng độ rộng.
:::

(sec-simd-intel-isa-vi)=
### Các ISA SIMD của Intel

Các kiến trúc tập lệnh (ISA) SIMD của Intel là **phần mở rộng** của kiến trúc Intel x86/x87 cơ bản. Việc đặt tên các phần mở rộng SIMD của Intel đã thay đổi theo chức năng. Vài năm một lần, có các lệnh mới, thanh ghi rộng hơn, và nhiều parallelism hơn.

@fig-intel-evolution-vi cho thấy các ISA SIMD khác nhau của Intel theo thời gian.

* MMX (Multimedia Extension) là phần mở rộng SIMD đầu tiên trên các thanh ghi 64-bit trong bộ xử lý Pentium 2 của Intel (1997).
* SSE (Streaming SIMD Extension) sử dụng các thanh ghi 128-bit và xuất hiện đầu tiên trong Pentium 3 và 4 (1999-2000).
* AVX (Advanced Vector Extension) sử dụng các thanh ghi 256-bit và xuất hiện đầu tiên vào năm 2011.
* AVX-512 sử dụng các thanh ghi 512-bit và được tìm thấy trong các bộ xử lý Intel gần đây nhất.

:::{figure} images/intel-evolution.png
:label: fig-intel-evolution-vi
:width: 90%
:alt: "Timeline ngang của các thế hệ ISA SIMD Intel từ MMX (1997, thanh ghi multimedia 64-bit) qua họ SSE (XMM 128-bit), AVX và AVX2 (YMM 256-bit), đến AVX-512 (ZMM 512-bit) trên các core gần đây. Các dấu tick hoặc chú thích ghi nhận các vector rộng hơn và các nhóm lệnh được thêm trong khi nhấn mạnh rằng các CPU mới hơn vẫn giữ việc decode cho các opcode SIMD cũ hơn để tương thích ngược."

Sự phát triển Intel x86 SIMD: Các phần mở rộng SIMD trên nền x86 và x87 ([floating point](https://en.wikipedia.org/wiki/X87)).
:::

Tất cả các bộ xử lý Intel đều tương thích ngược, nên ngay cả các phần mở rộng SIMD cũ hơn như MMX vẫn còn với chúng ta. Chúng ta sẽ thấy điều này làm phức tạp tài liệu cho [Intel intrinsics](#sec-intrinsics-vi).
