---
title: "Data Races, Critical Sections"
---

(sec-data-race-overall-vi)=
## Mục tiêu học tập

* Định nghĩa data race.
* Chỉ định critical sections trong OpenMP để đồng bộ hóa các thread.

::::{note} 🎥 Video bài giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/tJ9dqPYGb4E
:width: 100%
:title: "[CS61C FA20] Lecture 35.1 - Thread-Level Parallelism III: Hardware Synchronization"
:::
::::

<!-- TODO: find timestamps and break up this section.
atomic operations
RISC-V critical section
openMP critical section
openMP locks
openMP for loop
deadlock
openMP timing
-->

Như đã thảo luận [trước đó](#sec-thread-state-vi), các thread hoạt động theo mô hình shared memory, trong đó các thread khác nhau có thể đọc từ và ghi vào cùng các vị trí trong bộ nhớ.

Xem xét chương trình dưới đây. Các giá trị có thể của `x` sau khi chạy chương trình này với **bốn** OpenMP thread là gì?

```{code} c
:label: code-data-race-vi

#include <stdio.h>
#include <omp.h>
int main() {
  int x = 0;                        /* shared variable */
  #pragma omp parallel
  {
    x += 1;
  }
}
```

(sec-data-race-vi)=
## Data Race

Hai truy cập bộ nhớ tạo thành một **data race** nếu:

* Chúng từ các thread khác nhau đến cùng một vị trí;
* Ít nhất một trong số đó là ghi (write); và
* Chúng xảy ra liên tiếp nhau.

Trong mô hình thực thi đa luồng của chúng ta, các instruction từ các thread khác nhau có thực thi được **xen kẽ** (interleaved) theo thời gian, do đó gây ra data race.[^data-hazard-vi]

[^data-hazard-vi]: Data race **không** phải là [_data hazard_](#block-def-hazard-data-vi). Trong khi _data hazards_ xuất phát từ instruction-level parallelism trên kiến trúc bộ xử lý pipeline, **data races** có thể xảy ra ngay cả trên các bộ xử lý single-cycle. **Data races** xuất phát từ việc không xác định thứ tự thực thi instruction _giữa_ các thread—tức là, thread nào truy cập bộ nhớ trước.

Hãy dịch phần parallel của [code ví dụ](#code-data-race-vi) thành ba instruction RISC-V bên dưới. Với bốn OpenMP thread, có bốn bộ gồm ba instruction cần thực thi. Mỗi thread truy cập cùng một biến `x` trong bộ nhớ (shared) nhưng có bản sao riêng của thanh ghi `t0` được sử dụng trong phép tính số học, dẫn đến data race.


```{code} bash
lw t0 0(sp)   # x @ sp
addi t0 t0 1
sw t0 0(sp)
```

Vì có nhiều khả năng xen kẽ việc thực thi mười hai instruction này, giá trị cuối cùng của `x` không phải lúc nào cũng giống nhau.[^correctness-vi] Xem xét các trường hợp bên dưới.

[^correctness-vi]: Về mặt hình thức, một chương trình đa luồng chỉ được coi là đúng nếu BẤT KỲ sự xen kẽ nào của các thread đều cho cùng một kết quả. [Code ví dụ](#code-data-race-vi) của chúng ta là một chương trình không đúng. Cho những ai tò mò, có $8!/(2!)^4 = 2520$ thứ tự khác nhau có thể có của các cặp instruction load và store (hoặc 105 thứ tự nếu chúng ta coi rằng tất cả các thread là giống hệt nhau).

::::{tab-set}
:::{tab-item} Trường hợp 1

Trường hợp 1: Tất cả các thread chạy tuần tự.

| Thread | Instruction | Truy cập bộ nhớ `x` |
| :-- | :-- | :-- | 
| 1 | load | đọc `x`: 0 |
| 1 | store | ghi `x`: 1 |
| 2 | load | đọc `x`: 1 |
| 2 | store | ghi `x`: 2 |
| 3 | load | đọc `x`: 2 |
| 3 | store | ghi `x`: 3 |
| 4 | load | đọc `x`: 3 |
| 4 | store | ghi `x`: 4 |

Giá trị cuối cùng của `x`: 4
:::

:::{tab-item} Trường hợp 2

Trường hợp 2: Các thread xen kẽ "hoàn hảo".

| Thread | Instruction | Truy cập bộ nhớ `x` |
| :-- | :-- | :-- | 
| 1 | load | đọc `x`: 0 |
| 2 | load | đọc `x`: 0 |
| 3 | load | đọc `x`: 0 |
| 4 | load | đọc `x`: 0 |
| 1 | store | ghi `x`: 1 |
| 2 | store | ghi `x`: 1 |
| 3 | store | ghi `x`: 1 |
| 4 | store | ghi `x`: 1 |

Giá trị cuối cùng của `x`: 1
:::

:::{tab-item} Trường hợp 3

Trường hợp 3: Store của Thread 1 là cuối cùng.

| Thread | Instruction | Truy cập bộ nhớ `x` |
| :-- | :-- | :-- | 
| 1 | load | đọc `x`: 0 |
| 2 | load | đọc `x`: 0 |
| 2 | store | ghi `x`: 1 |
| 3 | load | đọc `x`: 1 |
| 3 | store | ghi `x`: 2 |
| 4 | load | đọc `x`: 2 |
| 4 | store | ghi `x`: 3 |
| 1 | store | ghi `x`: 1 |

Giá trị cuối cùng của `x`: 1
:::
::::

## Critical Sections trong OpenMP

Để đảm bảo tính đúng đắn của chương trình đa luồng, chúng ta thường cần **đồng bộ hóa** (synchronize) các thread, tức là phối hợp việc thực thi của chúng.
Thông thường nhất, chúng ta phải xác định khi nào một thread hoàn thành việc ghi để một thread khác có thể đọc an toàn.

:::{warning} Synchronization

Phần khó nhất của đa luồng là hiểu và duy trì tính đúng đắn của chương trình[^correctness-vi] bằng cách đồng bộ hóa các thread.

:::

Synchronization có thể được chỉ định trong các routine cấp người dùng, tức là trong các ngôn ngữ cấp cao hơn. Một **critical section** là một đoạn code phải được thực thi bởi một thread tại một thời điểm, từ đó thực thi synchronization. Khi một thread vào một critical section, nó có thể thực thi an toàn tất cả code trong critical section đó, biết rằng nó là thread _duy nhất_ có thể thực thi đoạn đó tại thời điểm đó.

Chúng ta thảo luận hai cấu trúc synchronization của OpenMP:

* `#pragma omp critical`: Tạo một critical section trong một đoạn code parallel. [OpenMP docs](https://www.openmp.org/spec-html/5.0/openmpsu89.html)
* `#pragma omp barrier`: Buộc tất cả các thread phải đợi cho đến khi tất cả các thread đã đạt đến barrier. [OpenMP docs](https://www.openmp.org/spec-html/5.0/openmpsu90.html)

Quay lại [code ví dụ](#code-data-race-vi) của chúng ta, chúng ta có thể chỉ định một critical section và ngăn chặn mọi data race:

```{code} c
:label: code-data-race-critical-vi

#include <stdio.h>
#include <omp.h>
int main() {
  int x = 0;                        /* shared variable */
  #pragma omp parallel
  {
    #pragma omp critical    
    {
      x += 1;
    }
  }
}
```

:::{warning} Định luật Amdahl

Lưu ý rằng một chương trình đúng là chương trình trong đó các thread thực thi một critical section nhất định một cách tuần tự. Tuy nhiên, trong [code đã sửa đổi](#code-data-race-critical-vi) của chúng ta, toàn bộ chương trình bây giờ là một critical section lớn! Chúng ta thực sự đã thiết kế một chương trình tuần tự. Nếu các critical section quá lớn, Định luật Amdahl sẽ cắt giảm mọi lợi ích về hiệu năng.

Cuối cùng, OpenMP hữu ích nhất cho worksharing, ví dụ với vòng lặp `for`. Có các lựa chọn tốt hơn cho các chương trình làm việc với lượng lớn shared memory.
:::

## Các ví dụ về Data Race

### OpenMP Hello World: Cộng


:::{hint} Kiểm tra nhanh

Giả sử chúng ta sửa đổi [OpenMP Hello World](#code-hello-world-openmp-vi) thành [code bên dưới](#code-hello-world-openmp-add-vi). Khi chúng ta chạy chương trình với 12 OpenMP thread, các giá trị của `x` có được in theo thứ tự không? Tại sao hoặc tại sao không?

:::

```{code} c
:linenos:
:label: code-hello-world-openmp-add-vi

#include <stdio.h>
#include <omp.h>
int main() {
  int x = 0;                        /* shared variable */
  #pragma omp parallel
  {
    int tid = omp_get_thread_num(); /* private variable */
    #pragma omp critical    
    {
      x++;
    }
    printf("Hello World from thread = %d, x = %d\n", tid, x);

    #pragma omp barrier
    if (tid == 0) {
      printf("Number of threads = %d\n", omp_get_num_threads());
    }
  }
}
```

:::{note} Hiện đáp án
:class: dropdown

Không; nó thay đổi. Một lần chạy output:

```{code} bash
Hello World from thread = 11, x = 10
Hello World from thread = 01, x = 1
Hello World from thread = 06, x = 11
Hello World from thread = 07, x = 7
Hello World from thread = 09, x = 8
Hello World from thread = 03, x = 9
Hello World from thread = 04, x = 5
Hello World from thread = 10, x = 3
Hello World from thread = 08, x = 2
Hello World from thread = 00, x = 12
Number of threads = 12
Hello World from thread = 02, x = 6
Hello World from thread = 05, x = 4
Final value of x: 12
```

Vì Dòng 10 nằm trong critical section, giá trị của `x` được cập nhật chính xác. Tuy nhiên, `printf` ở Dòng 12 _không_ thuộc critical section, và một thread có giá trị `x` lớn hơn có thể in trước một thread có giá trị nhỏ hơn.  

:::

:::{hint} Kiểm tra nhanh

Xem xét code DGEMM OpenMP đã thảo luận trong một [phần trước](#sec-dgemm-mimd-vi):

```{embed} #code-dgemm-openmp-vi
```

Tại sao không có critical section được chỉ định, mặc dù mỗi thread (work-sharing) cập nhật các phần tử của `C`?
:::

:::{note} Hiện đáp án
:class: dropdown

Đầu tiên, xem lại định nghĩa của [data race](#sec-data-race-vi). 

Xem xét tất cả các truy cập bộ nhớ trong vòng lặp trong cùng (tức là cho tất cả các giá trị của `j` và `k`), giả sử rằng hai thread khác nhau chạy các vòng lặp `i = 0` và `i = 1`, tương ứng. Dưới đây, chúng ta giải thích rằng không có truy cập bộ nhớ nào trong số này sẽ gây ra race:

* Biến `sum` được khai báo trong phần parallel; nó không được chia sẻ giữa các thread.
* Đọc phần tử $A_{ik}$: Không có data race, vì không có truy cập nào của thread là ghi.
* Đọc phần tử $B_{kj}$: Không có data race, vì không có truy cập nào của thread là ghi.
* Ghi phần tử $C_{ij}$: Không có data race. Mặc dù cả hai truy cập của thread đều là ghi, các phần tử $C_{0j}$ và $C_{1j}$ là khác nhau, nên các ghi là đến các vị trí khác nhau.[^cache-coherency-vi]

[^cache-coherency-vi]: Nếu cache nằm trong memory hierarchy, có khả năng là hai thread sẽ mỗi thread có bản sao riêng của cùng một block của `C` trong cache tương ứng của chúng. Vì vậy, mặc dù không có data race, các bản sao này sẽ "không đồng bộ". Đọc thêm về **cache coherency** trong [phần sau](#sec-cache-coherency-vi).

Chúng ta trình bày lập luận trên mà không mất tính tổng quát, nghĩa là nó áp dụng cho tất cả các cấu hình work-sharing có thể trong [code DGEMM OpenMP](#code-dgemm-openmp-vi)

:::
