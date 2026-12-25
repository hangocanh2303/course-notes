---
title: Định luật Amdahl
---

(sec-amdahls-law-vi)=
## Mục tiêu học tập

- Áp dụng Định luật Amdahl để tính toán mức tăng tốc (speedup) khi tối ưu hóa một phần chương trình.
- Giải thích giới hạn của việc song song hóa và hiểu tại sao phần tuần tự là nút thắt cổ chai không thể vượt qua.

::::{note .dropdown} 🎥 Video bài giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 36.1 - Amdahl's Law\""} https://www.youtube.com/embed/QS9b7UDSXr4
:::
::::

## Tại sao cần song song hóa?

Để tạo ra máy tính nhanh hơn, chúng ta đã dành phần lớn thời gian tìm hiểu các nguyên lý đằng sau việc xây dựng bộ xử lý hiệu quả. Pipelining là một cách tăng hiệu năng bằng cách xử lý nhiều instruction đồng thời trong pipeline.

Từ những năm 90 đến đầu những năm 2000, pipelining là phương pháp chính để tăng hiệu năng bộ xử lý. Các nhà thiết kế liên tục xây dựng pipeline sâu hơn và tăng tần số clock. Tuy nhiên, mỗi thế hệ bộ xử lý mới lại đòi hỏi năng lượng ngày càng cao — điều này không bền vững (@fig-power-density-pred-vi). Cuối cùng, Định luật Moore cũng dần chậm lại.

:::{figure #fig-power-density-pred-vi width="80%" alt="\"Biểu đồ dự đoán mật độ công suất theo thời gian từ 1970 đến 2010. Biểu đồ so sánh với các nguồn nhiệt khác: bếp điện, lò phản ứng hạt nhân, và bề mặt Mặt Trời.\""} images/power-density-prediction.png
Biểu đồ dự đoán mật độ công suất. Nguồn: S. Borkar, Intel, khoảng năm 2000.
:::

:::{embed} #fig-great-idea-2
:::

Để duy trì mức tiêu thụ năng lượng hợp lý, người ta chuyển sang khai thác **parallelism (tính song song) trong cả phần mềm lẫn phần cứng.** Ngày nay, hầu hết các chương trình hiệu năng cao đều tận dụng parallelism theo cách nào đó.

:::{warning} Định luật "phũ phàng" của Amdahl
Trước khi tiếp tục, cần lưu ý rằng **chương trình song song** _khó phát triển hơn nhiều_ so với chương trình tuần tự. Chương trình tuần tự đơn giản và dễ viết hơn, nên chúng ta _phải_ đạt được hiệu năng tốt hơn hoặc tiết kiệm năng lượng hơn thì việc theo đuổi giải pháp song song mới có ý nghĩa.

Trong phần này, chúng ta giới thiệu Định luật Amdahl — một công cụ để đánh giá mức cải thiện thời gian chạy khi áp dụng một tối ưu hóa cụ thể.
:::

## Định luật Amdahl

Một cạm bẫy phổ biến khi các lập trình viên mới bắt đầu tối ưu hóa hiệu năng (P\&H 1.11):

> Cạm bẫy: Kỳ vọng rằng việc cải thiện một khía cạnh của máy tính sẽ tăng hiệu năng tổng thể theo tỷ lệ tương ứng.

Điều này nhắc nhở chúng ta rằng mức độ cải thiện phụ thuộc vào _tỷ lệ thời gian_ mà phần được cải thiện chiếm trong toàn bộ chương trình.

**Định luật Amdahl** được biểu diễn bằng Phương trình @eq-amdahl-01-vi:

```{math #eq-amdahl-01-vi enumerated=true}

\text{Thời gian chạy sau cải tiến} = \frac{\text{Thời gian của phần được cải tiến}}{\text{Hệ số cải tiến}} + \text{Thời gian của phần không đổi}
```

Chúng ta viết lại để tính **speedup** (mức tăng tốc) của một cải tiến:

```{math #eq-amdahl-02-vi enumerated=true}

\text{Speedup} &= \frac{\text{Thời gian chạy trước cải tiến}}{\text{Thời gian chạy sau cải tiến}} \\
```

Cuối cùng, nếu gọi $ \text{frac}_{\text{opt}} $ là tỷ lệ phần được tối ưu và $ \text{factor}_{\text{imp}} $ là hệ số tăng tốc cho phần đó, ta có Phương trình @eq-amdahl-03-vi:

```{math #eq-amdahl-03-vi enumerated=true}

\text{Speedup} &= \dfrac{1}{\left(1 - \text{frac}_{\text{opt}}\right) + \dfrac{\text{frac}_{\text{opt}}}{\text{factor}_{\text{imp}}}}
```

Định luật Amdahl cho thấy mức cải thiện tổng thể về thời gian chạy **không tuyến tính** với mức cải thiện của từng phần.

## Ví dụ về Định luật Amdahl

Giả sử 1/3 thời gian chạy của một chương trình có thể được tăng tốc gấp 2 lần nhờ một cải tiến nào đó (ví dụ: multithreading và multicore).

:::{figure #fig-amdahl-ex01-vi width="90%" alt="\"Hai hình chữ nhật so sánh thời gian chạy có và không có cải tiến. Hình trên: 1/3 chương trình có thể tối ưu. Hình dưới: phần đó được tăng tốc gấp đôi, dẫn đến tổng thời gian ngắn hơn.\""} images/amdahl-ex01.png
1/3 thời gian chạy của chương trình có thể được tăng tốc gấp 2 lần nhờ một cải tiến.
:::

Speedup tổng thể được tính bằng Định luật Amdahl (Phương trình @eq-amdahl-03-vi). Ở đây, $ \text{frac}_{\text{opt}} = 1/3 $ và $ \text{factor}_{\text{imp}} = 2 $.

```{math}
\text{speedup} &= \dfrac{1}{2/3 + \frac{1/3}{2}} \\
&= 1.2
```

Vì parallelism chỉ là một dạng tối ưu hóa, mức cải thiện _nhờ_ parallelism bị giới hạn bởi tỷ lệ phần phải chạy tuần tự. Chúng ta minh họa giới hạn này bên dưới.

(sec-amdahl-quick-check-vi)=
::::{tip} Bài tập nhanh
Giả sử ta có 128 processor có thể tăng tốc phần song song của bất kỳ chương trình nào lên 128 lần.
Nếu muốn chương trình đạt **speedup 10 lần** từ kiến trúc song song này, phần tuần tự S có thể chiếm tối đa bao nhiêu phần trăm?

:::{figure #fig-amdahl-ex02-vi width="90%" alt="\"Phương trình Amdahl's Law với phần serial và phần parallel. Phần tuần tự là $s = (1 - \text{frac}_{\text{opt}})$.\""} images/amdahl-ex02.png
Phần tuần tự của chương trình là $ s = (1 - \text{frac}_{\text{opt}}) $.
:::

- **A.** 50%
- **B.** 15%
- **C.** 10%
- **D.** 9%
- **E.** Đáp án khác
::::

:::{note .dropdown} Xem đáp án
**D.** 9%.

Một cách tiếp cận là thử từng đáp án cho đến khi speedup vượt quá 10 lần. Xem chi tiết [bên dưới](#sec-amdahl-quick-check-sol-02-vi).
:::

## Giới hạn lý thuyết của Parallelism

Trong thực tế, các ứng dụng **gần như không bao giờ** có thể song song hóa hoàn toàn — luôn có một phần code phải chạy tuần tự.

Để dễ hình dung, hãy xem @fig-parallel-analogy-vi: giả sử bạn hợp tác với vô số bạn cùng lớp để viết báo cáo nhóm. Mỗi người có thể nghiên cứu và cập nhật tài liệu chung song song nhờ công nghệ đám mây. Tuy nhiên, dù có bao nhiêu người tham gia, vẫn có những phần phải chạy tuần tự trước và sau phần song song — ví dụ: phân công công việc ban đầu, kiểm tra tính nhất quán, và in báo cáo cuối cùng. Những phần tuần tự này có thể tăng lên và cuối cùng triệt tiêu mọi lợi ích từ song song hóa.

:::{figure #fig-parallel-analogy-vi alt="\"Phép so sánh: hộp tuần tự đầu → ba làn song song (nhiều người cập nhật file đồng thời) → hộp tuần tự cuối (tổng hợp báo cáo). Nhấn mạnh rằng dù song song hóa, vẫn có phần tuần tự ở đầu và cuối.\""} images/parallel-analogy.png
Dù có song song hóa, một phần chương trình vẫn phải chạy tuần tự — ví dụ: để điều phối công việc song song.
:::

Trong trường hợp đơn giản, giả sử speedup nhờ $ P $ processor là $ \text{factor}_{\text{imp}} = P $. Nếu $ s $ là phần tuần tự, thì speedup cuối cùng bị giới hạn bởi $ s $:

```{math}
\text{Speedup}(P) &= \frac{\text{Thời gian chạy gốc}}{\text{Thời gian chạy song song}} \\
&= \frac{1}{s + \dfrac{1 - s}{P}} \\
&\rightarrow \dfrac{1}{s} \text{ khi } P \rightarrow \infty 
```

Trong một thế giới lý tưởng, khi số processor $ P $ tiến đến vô hạn — dù có hàng triệu hay hàng nghìn tỷ processor — speedup vẫn không thể vượt quá $1/s\$, bị giới hạn bởi phần tuần tự.[^energy-vi]
Giới hạn này được minh họa trong @fig-amdahl-plot-vi.

[^energy-vi]: Năng lượng cũng là một hạn chế LỚN ở đây...!

:::{figure #fig-amdahl-plot-vi width="90%" alt="\"Biểu đồ speedup theo số processor cho các tỷ lệ song song khác nhau: 50%, 75%, 90%, 95%. Speedup tiệm cận khi tăng số processor.\""} images/amdahl-plot.png
Biểu đồ Định luật Amdahl: Speedup theo số lượng processor.
:::

(sec-amdahl-quick-check-sol-02-vi)=
::::{note .dropdown} Đáp án bài tập nhanh (tiếp theo [ở trên](#sec-amdahl-quick-check-vi))
Nếu kẻ đường thẳng đứng tại 128 processor, ta thấy:

- Chương trình 90% song song (10% tuần tự) đạt speedup dưới 10 lần
- Chương trình 95% song song (5% tuần tự) đạt speedup hơn 16 lần

:::{figure #fig-amdahl-plot-annotated-vi width="75%" alt="\"Biểu đồ speedup theo số processor, chú thích tại 128 processor. Các đường xu hướng bắt đầu tiệm cận khi đạt 128 processor.\""} images/amdahl-plot-annotated.png
Phân tích speedup cho [bài tập nhanh](#sec-amdahl-quick-check-vi).
:::

Lựa chọn **D** (9% tuần tự, tương đương 91% song song) nằm giữa hai giá trị trên.
::::

Cuối cùng, parallelism trong phần cứng không giải quyết được mọi thứ. Chúng ta vẫn cần thiết kế và viết phần mềm biết tận dụng parallelism có sẵn trong kiến trúc. Tiếp theo sang phần tiếp theo!

<!-- Other exercises

Consider an enhancement which runs 20 times faster but which is only usable
25% of the time
Speedup w/ E = 1/(.75 + .25/20) = 1.31
What if its usable only 15% of the time?
Speedup w/ E = 1/(.85 + .15/20) = 1.17

Amdahl's Law tells us that to achieve linear speedup with 100 processors, none of the original computation can be scalar!
To get a speedup of 90 from 100 processors, the percentage of the original program that could be scalar would have to be 0.1% or less
Speedup w/ E = 1/(.001 + .999/100) = 90.99 -->
