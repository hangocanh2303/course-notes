---
title: Data Race, Critical Section
---

(sec-data-race-overall-vi)=
## Mục Tiêu Học Tập

- Định nghĩa data race.
- Chỉ định critical section trong OpenMP để đồng bộ hóa các thread.

::::{note .dropdown} 🎥 Video Bài Giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 35.1 - Thread-Level Parallelism III: Hardware Synchronization\""} https://www.youtube.com/embed/tJ9dqPYGb4E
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

Như đã thảo luận [trước đó](#sec-thread-state), các thread hoạt động dưới mô hình bộ nhớ chia sẻ, nơi các thread khác nhau có thể đọc từ và ghi vào cùng các vị trí trong bộ nhớ.

Xem xét chương trình bên dưới. Các giá trị có thể của `x` sau khi chạy chương trình này với **bốn** OpenMP thread là gì?

```{code #code-data-race-vi} c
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

- Chúng từ các thread khác nhau đến cùng một vị trí;
- Ít nhất một là ghi; và
- Chúng xảy ra lần lượt sau nhau.

Trong mô hình thực thi đa luồng của chúng ta, các lệnh từ các thread khác nhau có việc thực thi của chúng **đan xen** theo thời gian, từ đó gây ra data race.[^data-hazard]

[^data-hazard]: Một data race **không phải** là một [_data hazard_](#block-def-hazard-data). Trong khi _data hazard_ xuất phát từ instruction-level parallelism trên kiến trúc bộ xử lý pipeline, **data race** có thể xảy ra ngay cả trên bộ xử lý single-cycle. **Data race** xuất phát từ việc không xác định thứ tự thực thi lệnh _giữa_ các thread—nghĩa là thread nào truy cập bộ nhớ trước.

Hãy dịch phần song song của [code ví dụ](#code-data-race-vi) của chúng ta thành ba lệnh RISC-V bên dưới. Với bốn OpenMP thread, có bốn bộ ba lệnh để thực thi. Mỗi thread truy cập cùng một biến `x` trong bộ nhớ (chia sẻ) nhưng có bản sao riêng của thanh ghi `t0` được sử dụng trong số học, dẫn đến data race.

```{code} bash
lw t0 0(sp)   # x @ sp
addi t0 t0 1
sw t0 0(sp)
```

Vì có nhiều khả năng đan xen việc thực thi của mười hai lệnh này, giá trị cuối cùng của `x` không phải lúc nào cũng giống nhau.[^correctness] Xem xét các trường hợp bên dưới.

[^correctness]: Chính thức, một chương trình đa luồng chỉ được coi là đúng nếu BẤT KỲ sự đan xen nào của các thread đều cho cùng kết quả. [Code ví dụ](#code-data-race-vi) của chúng ta là một chương trình không đúng. Với những người tò mò, có $8!/(2!)^4 = 2520\$ thứ tự khác nhau có thể của các cặp lệnh load và store (hoặc 105 thứ tự nếu chúng ta xem xét rằng tất cả các thread là giống hệt nhau).

::::{tab-set}
:::{tab-item} Trường hợp 1
Trường hợp 1: Tất cả các thread chạy tuần tự.

| Thread | Lệnh  | Truy cập bộ nhớ `x` |
| :----- | :---- | :------------------ |
| 1      | load  | đọc `x`: 0          |
| 1      | store | ghi `x`: 1          |
| 2      | load  | đọc `x`: 1          |
| 2      | store | ghi `x`: 2          |
| 3      | load  | đọc `x`: 2          |
| 3      | store | ghi `x`: 3          |
| 4      | load  | đọc `x`: 3          |
| 4      | store | ghi `x`: 4          |

Giá trị cuối cùng của `x`: 4
:::

:::{tab-item} Trường hợp 2
Trường hợp 2: Các thread đan xen "hoàn hảo".

| Thread | Lệnh  | Truy cập bộ nhớ `x` |
| :----- | :---- | :------------------ |
| 1      | load  | đọc `x`: 0          |
| 2      | load  | đọc `x`: 0          |
| 3      | load  | đọc `x`: 0          |
| 4      | load  | đọc `x`: 0          |
| 1      | store | ghi `x`: 1          |
| 2      | store | ghi `x`: 1          |
| 3      | store | ghi `x`: 1          |
| 4      | store | ghi `x`: 1          |

Giá trị cuối cùng của `x`: 1
:::

:::{tab-item} Trường hợp 3
Trường hợp 3: Store của Thread 1 là cuối cùng.

| Thread | Lệnh  | Truy cập bộ nhớ `x` |
| :----- | :---- | :------------------ |
| 1      | load  | đọc `x`: 0          |
| 2      | load  | đọc `x`: 0          |
| 2      | store | ghi `x`: 1          |
| 3      | load  | đọc `x`: 1          |
| 3      | store | ghi `x`: 2          |
| 4      | load  | đọc `x`: 2          |
| 4      | store | ghi `x`: 3          |
| 1      | store | ghi `x`: 1          |

Giá trị cuối cùng của `x`: 1
:::
::::

## Critical Section trong OpenMP

Để áp đặt tính đúng đắn của chương trình đa luồng, chúng ta thường cần **đồng bộ hóa** các thread, nghĩa là phối hợp việc thực thi của chúng.
Thông thường nhất, chúng ta phải xác định khi một thread ghi xong để an toàn cho thread khác đọc.

:::{warning} Đồng bộ hóa
Phần khó nhất của đa luồng là hiểu và duy trì tính đúng đắn của chương trình[^correctness] bằng cách đồng bộ hóa các thread.
:::

Đồng bộ hóa có thể được chỉ định trong các routine cấp người dùng, nghĩa là trong các ngôn ngữ cấp cao. Một **critical section** (vùng tới hạn) là một đoạn code phải được thực thi bởi một thread đơn tại một thời điểm, từ đó áp đặt đồng bộ hóa. Một khi một thread vào critical section, nó có thể an toàn thực thi tất cả code trong critical section đó, biết rằng nó là thread _duy nhất_ có thể thực thi phần đó tại thời điểm đó.

Chúng ta thảo luận hai cấu trúc đồng bộ hóa OpenMP:

- `#pragma omp critical`: Tạo một critical section trong đoạn code song song. [Tài liệu OpenMP](https://www.openmp.org/spec-html/5.0/openmpsu89.html)
- `#pragma omp barrier`: Buộc tất cả các thread chờ cho đến khi tất cả các thread đã đến rào cản. [Tài liệu OpenMP](https://www.openmp.org/spec-html/5.0/openmpsu90.html)

Quay lại [code ví dụ](#code-data-race-vi) của chúng ta, chúng ta có thể chỉ định một critical section và ngăn chặn bất kỳ data race nào:

```{code #code-data-race-critical-vi} c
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
Lưu ý rằng một chương trình đúng là chương trình trong đó các thread thực thi một critical section nhất định tuần tự. Tuy nhiên, trong [code đã sửa đổi](#code-data-race-critical-vi) của chúng ta, toàn bộ chương trình bây giờ là một critical section lớn! Chúng ta thực sự đã thiết kế một chương trình tuần tự. Nếu critical section quá lớn, Định luật Amdahl cắt giảm bất kỳ cải thiện hiệu năng nào.

Cuối cùng, OpenMP hữu ích nhất cho worksharing, ví dụ: với vòng lặp `for`. Có các tùy chọn tốt hơn cho các chương trình làm việc trên lượng lớn bộ nhớ chia sẻ.
:::

## Ví Dụ Data Race

### OpenMP Hello World: Cộng (Add)

:::{hint} Kiểm Tra Nhanh
Giả sử chúng ta sửa đổi [OpenMP Hello World](#code-hello-world-openmp) thành [code bên dưới](#code-hello-world-openmp-add-vi). Khi chúng ta chạy chương trình với 12 OpenMP thread, các giá trị của `x` có được in theo thứ tự không? Tại sao hoặc tại sao không?
:::

```{code #code-hello-world-openmp-add-vi} c
:linenos:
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

:::{note .dropdown} Hiển thị Đáp án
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

Vì Dòng 10 nằm trong critical section, giá trị của `x` được cập nhật đúng. Tuy nhiên, `printf` của Dòng 12 _không_ nằm trong critical section, và một thread với giá trị `x` lớn hơn có thể in trước một thread với giá trị nhỏ hơn.
:::

::::{hint} Kiểm Tra Nhanh
Xem xét code DGEMM OpenMP được thảo luận trong [phần trước](#sec-dgemm-mimd):

:::{embed} #code-dgemm-openmp
:::

Tại sao không có critical section được chỉ định, mặc dù mỗi (work-sharing) thread cập nhật các phần tử của `C`?
::::

:::{note .dropdown} Hiển thị Đáp án
Đầu tiên, xem lại định nghĩa của [data race](#sec-data-race).

Xem xét tất cả các truy cập bộ nhớ trong vòng lặp trong cùng (nghĩa là cho tất cả các giá trị của `j` và `k`), giả sử rằng hai thread khác nhau chạy các lần lặp `i = 0` và `i = 1`, tương ứng. Bên dưới, chúng ta giải thích rằng không có truy cập bộ nhớ nào trong số này sẽ gây ra race:

- Biến `sum` được khai báo trong phần song song; nó không được chia sẻ qua các thread.
- Đọc phần tử $ A_{ik} $: Không có data race, vì không có truy cập nào của hai thread là ghi.
- Đọc phần tử $ B_{kj} $: Không có data race, vì không có truy cập nào của hai thread là ghi.
- Ghi phần tử $ C_{ij} $: Không có data race. Trong khi cả hai truy cập của thread đều là ghi, các phần tử $ C_{0j} $ và $ C_{1j} $ là khác nhau, nên ghi là vào các vị trí khác nhau.[^cache-coherency]

[^cache-coherency]: Nếu cache nằm trong memory hierarchy, có khả năng hai thread sẽ mỗi thread có bản sao riêng của cùng một block của `C` trong cache tương ứng của chúng. Vì vậy trong khi không có data race, các bản sao này sẽ "không đồng bộ." Đọc thêm về **cache coherency** (tính nhất quán cache) trong [phần sau](#sec-cache-coherency-vi).

Chúng ta trình bày lập luận trên mà không mất tính tổng quát, có nghĩa là nó áp dụng cho tất cả các cấu hình work-sharing có thể trong [code DGEMM OpenMP](#code-dgemm-openmp)
:::
