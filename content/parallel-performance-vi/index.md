---
title: "Định luật Amdahl"
---

(sec-amdahls-law-vi)=
## Mục tiêu học tập

* Sử dụng Amdahl's Law để định lượng speedup cho thời gian thực thi chương trình, với một tối ưu hóa cụ thể.
* Sử dụng Amdahl's Law để giải thích các giới hạn của song song hóa vô hạn và nút thắt cổ chai vốn có của các thành phần không thể song song hóa.

::::{note} 🎥 Video bài giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/QS9b7UDSXr4
:width: 100%
:title: "[CS61C FA20] Lecture 36.1 - Amdahl's Law"
:::

::::

## Tại sao cần song song hóa?

Để tạo ra một máy tính tốt hơn và chạy ứng dụng nhanh hơn, chúng ta đã dành phần lớn thời gian để hiểu các nguyên tắc đằng sau việc xây dựng máy tính tốt hơn. Chúng ta đã thấy pipelining là một cách để tăng hiệu năng bằng cách xử lý nhiều instruction cùng lúc trong pipeline.

Pipelining là cách chính mà người ta cố gắng tăng hiệu năng bộ xử lý từ những năm 90 đến đầu những năm 2000, nơi chúng ta tiếp tục xây dựng các pipeline sâu hơn và đồng thời sử dụng điều đó để tăng tần số clock. Tuy nhiên, mỗi khi thế hệ bộ xử lý mới ra mắt, yêu cầu về năng lượng tiếp tục tăng vọt—thực sự không bền vững (@fig-power-density-pred-vi). Cuối cùng, Moore's Law cũng dần thoái trào.

:::{figure} images/power-density-prediction.png
:label: fig-power-density-pred-vi
:width: 80%
:alt: "Biểu đồ dự đoán mật độ công suất theo thời gian từ phân tích thời kỳ multicore từ 1970 đến 2010. Biểu đồ bao gồm các so sánh với các tham chiếu nhiệt khác, bao gồm bếp điện, lò phản ứng hạt nhân, và bề mặt mặt trời."

Biểu đồ dự đoán mật độ công suất. Nguồn: S. Borkar, Intel, khoảng năm 2000.
:::

:::{embed} #fig-great-idea-2
:::

Để duy trì trong giới hạn công suất hợp lý, người ta đã khám phá việc sử dụng **parallelism trong phần mềm và phần cứng.** Ngày nay, hầu hết các chương trình hiệu năng cao đều khai thác parallelism theo cách nào đó.

:::{warning} Định luật "đau lòng" của Amdahl

Trước khi tiếp tục, chúng ta lưu ý rằng **các chương trình xử lý song song** đã _khó phát triển hơn nhiều_ so với các chương trình tuần tự. **Các chương trình tuần tự** đơn giản và dễ phát triển hơn, vì vậy chúng ta _phải_ đạt được hiệu năng tốt hơn hoặc hiệu quả năng lượng tốt hơn từ việc theo đuổi giải pháp song song.

Trong phần này, chúng ta giới thiệu định luật "đau lòng" của Amdahl - một lần nữa đánh giá thời gian thực thi chương trình—lần này là _cải thiện_ thời gian thực thi với một tối ưu hóa (tức là "cải tiến" hoặc "nâng cao" chương trình).
:::

## Định luật Amdahl

Một cạm bẫy phổ biến khi các lập trình viên lần đầu bắt đầu theo đuổi hiệu năng (P&H 1.11):

> Cạm bẫy: Kỳ vọng rằng việc cải thiện một khía cạnh của máy tính sẽ tăng hiệu năng tổng thể theo tỷ lệ với mức độ cải thiện.

Điều này nhắc nhở chúng ta rằng cơ hội cải thiện bị ảnh hưởng bởi _phần thời gian_ mà sự kiện được cải thiện tiêu tốn.

**Amdahl's Law** là Phương trình @eq-amdahl-01-vi đơn giản sau:

```{math}
:label: eq-amdahl-01-vi
:enumerated: true

\text{Thời gian thực thi với cải tiến} = \frac{\text{Thời gian thực thi bị ảnh hưởng bởi cải tiến}}{\text{Mức độ cải tiến}} + \text{Thời gian thực thi không bị ảnh hưởng}
```

Chúng ta viết lại Amdahl's Law thành Phương trình @eq-amdahl-02-vi để nắm bắt **speedup** của một cải tiến, nâng cao, hoặc tối ưu hóa chương trình:

```{math}
:label: eq-amdahl-02-vi
:enumerated: true

\text{Speedup với nâng cao} &= \frac{\text{Thời gian thực thi trước nâng cao}}{\text{Thời gian thực thi sau nâng cao}} \\
```

Cuối cùng, chúng ta viết lại theo tỷ lệ của chương trình được tối ưu/bị ảnh hưởng bởi cải tiến $\text{frac}_{\text{optimized}}$ và hệ số speedup cho thành phần này của chương trình $\text{factor}_{\text{improvement}}$ để tạo ra Phương trình @eq-amdahl-03-vi:

```{math}
:label: eq-amdahl-03-vi
:enumerated: true

\text{Speedup với nâng cao} &= \dfrac{1}{\left(1 - \text{frac}_{\text{optimized}}\right) + \dfrac{\text{frac}_{\text{optimized}}}{\text{factor}_{\text{improvement}}}}
```

Amdahl's Law cho chúng ta biết rằng cải thiện tổng thể về thời gian thực thi chương trình không phải là tuyến tính.

## Ví dụ về Amdahl's Law

Thời gian thực thi của một phần ba chương trình có thể được tăng tốc theo hệ số 2, nhờ một cải tiến nào đó (ví dụ: multithreading và multicore).

:::{figure} images/amdahl-ex01.png
:label: fig-amdahl-ex01-vi
:width: 90%
:alt: "Hai hình chữ nhật so sánh thời gian thực thi chương trình có và không có cải tiến sử dụng Amdahl's Law. Trong hình chữ nhật trên, một phần ba của chương trình gốc được đánh dấu là phần có thể được tối ưu hóa với lập trình song song. Trong hình chữ nhật dưới, phần đó được hiển thị với speedup gấp đôi, dẫn đến tổng thời gian thực thi ngắn hơn."

Thời gian thực thi của một phần ba chương trình có thể được tăng tốc theo hệ số 2 nhờ một cải tiến nào đó.
:::

Speedup tổng thể của chương trình do cải tiến này có thể được tính bằng Amdahl's Law (Phương trình @eq-amdahl-03-vi). Ở đây, $\text{frac}_{\text{optimized}} = 1/3$ và $\text{factor}_{\text{improvement}} = 2$.

```{math}
\text{speedup} &= \dfrac{1}{2/3 + \frac{1/3}{2}} \\
&= 1.2
```

Bởi vì parallelism là một loại tối ưu hóa chương trình khác, các cải thiện hiệu năng _nhờ_ parallelism bị giới hạn bởi tỷ lệ xử lý phần mềm phải được thực thi tuần tự. Chúng ta minh họa giới hạn này bên dưới.

(sec-amdahl-quick-check-vi)=
::::{tip} Kiểm tra nhanh

Giả sử chúng ta có 128 processor có thể cải thiện thành phần có thể song song hóa của bất kỳ chương trình nào theo hệ số 128.
Nếu chúng ta muốn viết một chương trình đạt được **speedup 10 lần** từ kiến trúc song song này, phần S của chương trình có thể là tuần tự là bao nhiêu?

:::{figure} images/amdahl-ex02.png
:label: fig-amdahl-ex02-vi
:width: 90%
:alt: "Phương trình Amdahl's Law cho thấy speedup với cải tiến bằng nghịch đảo của tổng phần serial và phần parallel chia cho hệ số cải tiến. Phương trình biểu diễn tổng speedup chương trình với phần có thể song song hóa và speedup song song được chỉ định."

Giả sử một chương trình có thể được tối ưu hóa với parallelism, phần tuần tự của chương trình là $s = (1 - \text{fract}_{\text{optimized}})$.
:::

* **A.** 50%
* **B.** 15%
* **C.** 10%
* **D.** 9%
* **E.** Đáp án khác
::::

:::{note} Hiển thị đáp án
:class: dropdown

**D.** 9%.

Một cách tiếp cận là thử các lựa chọn cho đến khi chúng ta vượt quá speedup 10 lần mong muốn với cải tiến. Chúng ta thảo luận thêm [bên dưới](#sec-amdahl-quick-check-sol-02-vi)

:::

## Parallelism: Các giới hạn lý thuyết

Các ứng dụng hầu như **không bao giờ** có thể được song song hóa hoàn toàn; một số code sẽ luôn còn lại phải được thực thi tuần tự.

Như một phép so sánh, xét @fig-parallel-analogy-vi, nơi chúng ta cộng tác với một tập hợp vô hạn các bạn cùng lớp để viết báo cáo dự án. Song song, mỗi bạn cùng lớp có thể nghiên cứu và cập nhật tài liệu chung, nhờ công nghệ đám mây. Tuy nhiên, ngay cả khi tập hợp bạn cùng lớp tiến đến vô hạn, một phần của dự án chắc chắn sẽ cần chạy tuần tự trước và sau phần lớn song song hóa, ví dụ: để điều phối công việc song song, hoặc kiểm tra tính nhất quán và in báo cáo. Các phần tuần tự này cũng có thể tăng lên và cuối cùng vượt qua bất kỳ cải thiện hiệu năng nào từ song song hóa.

:::{figure} images/parallel-analogy.png
:label: fig-parallel-analogy-vi
:alt: "Phép so sánh quy trình cho các giới hạn của Amdahl: một hộp tuần tự đầu tiên dẫn đến ba làn song song nơi các nhân viên khác nhau lấy hoặc cập nhật tệp đồng thời, mỗi làn được gắn nhãn với tên nhân viên khác nhau; các mũi tên cong cho thấy tiến trình đồng thời. Ba làn hội tụ lại vào một hộp tuần tự cuối cùng đại diện cho công việc báo cáo hoặc tích hợp không thể chồng lấn, nhấn mạnh rằng các phân đoạn song song vẫn để lại các phần tuần tự ở đầu và cuối."

Giả định hợp lý: Ngay cả với song song hóa, một phần của chương trình sẽ cần chạy tuần tự, ví dụ: để điều phối công việc song song.
:::

Trong trường hợp đơn giản nhất, giả sử speedup song song hóa do $P$ processor là $\text{factor}_{\text{improvement}} = P$. Nếu chúng ta đặt $s$ là phần tuần tự của chương trình, thì speedup cuối cùng bị giới hạn bởi $s$:

```{math}
\text{Speedup}(P) &= \frac{\text{Thời gian chương trình gốc}}{\text{Thời gian chương trình song song hóa}} \\
&= \frac{1}{s + \dfrac{1 - s}{P}} \\
&\rightarrow \dfrac{1}{s} \text{ khi } P \rightarrow \infty 
```

Trong một thế giới hoàn hảo, khi hệ số speedup $P$ tiến đến vô hạn—nếu bạn có một triệu hoặc một nghìn tỷ processor—speedup vẫn không thể lớn hơn 1/s, được xác định bởi phần tuần tự.[^energy-vi]
Giới hạn lý thuyết này được minh họa trong @fig-amdahl-plot-vi.

[^energy-vi]: Năng lượng cũng sẽ là một hạn chế LỚN ở đây...!
:::{figure} images/amdahl-plot.png
:label: fig-amdahl-plot-vi
:width: 90%
:alt: "Biểu đồ Amdahl's Law về speedup có thể đạt được so với số lượng processor cho các phần serial khác nhau. Biểu đồ hiển thị đường xu hướng cho các chương trình với 50% phần song song, 75% phần song song, 90% phần song song, và 95% phần song song."

Biểu đồ Amdahl's Law: Speedup so với Số lượng Processor.
:::

(sec-amdahl-quick-check-sol-02-vi)=
::::{note} Hiển thị đáp án cho [Kiểm tra nhanh](#sec-amdahl-quick-check-vi), tiếp theo
:class: dropdown

Nếu chúng ta lấy một đường thẳng đứng tại 128 processor, chúng ta thấy rằng một chương trình 90% có thể song song hóa (ví dụ: 10% tuần tự) đạt được ít hơn speedup 10 lần, trong khi một chương trình 95% có thể song song hóa (ví dụ: 5% tuần tự) đạt được hơn speedup 16 lần.

:::{figure} images/amdahl-plot-annotated.png
:label: fig-amdahl-plot-annotated-vi
:width: 75%
:alt: "Biểu đồ speedup so với số lượng processor của Amdahl được chú thích, nêu bật rằng tất cả các đường xu hướng bắt đầu đạt giới hạn tiệm cận ổn định về speedup từ các phần chương trình không thể song song hóa khi đạt 128 processor."

Xét speedup được mô tả trong [Kiểm tra nhanh](#sec-amdahl-quick-check-vi).
:::

Lựa chọn **D** (9% tuần tự, hoặc 91% song song) là kết quả nằm giữa.

::::

Cuối cùng, parallelism trong phần cứng không giải quyết mọi thứ. Chúng ta sẽ cần lựa chọn, thiết kế và viết các tác vụ phần mềm thực sự tận dụng parallelism có sẵn trong kiến trúc. Tiếp theo phần tiếp theo!

<!-- Other exercises

Consider an enhancement which runs 20 times faster but which is only usable
25% of the time
Speedup w/ E = 1/(.75 + .25/20) = 1.31
What if its usable only 15% of the time?
Speedup w/ E = 1/(.85 + .15/20) = 1.17

Amdahl's Law tells us that to achieve linear speedup with 100 processors, none of the original computation can be scalar!
To get a speedup of 90 from 100 processors, the percentage of the original program that could be scalar would have to be 0.1% or less
Speedup w/ E = 1/(.001 + .999/100) = 90.99 -->
