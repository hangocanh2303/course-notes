---
title: Các Ví Dụ OpenMP
---

## Ví dụ 1: Mảng

:::{card}
Chương trình C OpenMP: `for.c`
^^^

```{code} c
:linenos:
#include <stdio.h>
#include <omp.h>
int main() {
  omp_set_num_threads(4);
  int a[] = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9};
  const int N = sizeof(a)/sizeof(int);

  #pragma omp parallel for
  for (int i = 0; i < N; i++) {
    printf("thread %d, i = %2d\n", omp_get_thread_num(), i);
    a[i] = a[i] + 10 * omp_get_thread_num();
  }

  for (int i = 0; i < N; i++) {
    printf("%02d ", a[i]);
  }
  printf("\n");
  return 0;
}
```
:::

Output:

```{code} bash
$ gcc -fopenmp -o for for.c
$ ./for
thread 0, i =  0
thread 1, i =  3
thread 2, i =  6
thread 3, i =  8
thread 0, i =  1
thread 1, i =  4
thread 2, i =  7
thread 3, i =  9
thread 0, i =  2
thread 1, i =  5
00 01 02 13 14 15 26 27 38 39 
```

## Ví dụ 2: Tính $ \pi $

::::{note .dropdown} 🎥 Video Bài Giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 34.3 - Thread-Level Parallelism II: Computing Pi\""} https://www.youtube.com/embed/bqdaOK9mHeU
:::
::::

Chúng ta có thể tính $ \pi $ với tích phân số học[^compute-pi]:

$$ \pi = \int_0^1 \frac{4.0}{1+x^2} dx $$

[^compute-pi]: Xem lại giải tích (ví dụ: [wikipedia](https://en.wikipedia.org/wiki/Pi)), hoặc tin tôi. Tóm tắt: một vòng tròn đơn vị thỏa mãn phương trình tọa độ Descartes $ x^2 + y^2 = 1 $. Độ dài cung của nửa trên của vòng tròn là $ \pi = \int_{-1}^1 \frac{dx}{\sqrt{1 - x^2}} $. Sử dụng các quy tắc giải tích để có $ \pi = \int_0^1 \frac{4}{1+x^2} dx $.

Chúng ta có thể sử dụng tổng Riemann để xấp xỉ tích phân như tổng của $ N $ hình chữ nhật:

$$ \pi \approx \sum_{i=0}^N F(x_i) \Delta x, $$

trong đó hình chữ nhật thứ $ i $ có chiều rộng $ \Delta x $ và chiều cao $ F(x_i) = \frac{4}{1+x^2} $ tại giữa khoảng $ i $.

::::{figure #fig-openmp-pi-vi alt="\"Các slide nhúng với sơ đồ ước tính pi qua tích phân số học và cấu trúc vòng lặp song song OpenMP tương ứng được thảo luận trong phần này.\""}
:::{iframe width="100%" title="\"Slide liên quan đến code trong phần này. Truy cập [Google Slides gốc](https://docs.google.com/presentation/d/1XyhToa61fNXXBWOOerjT5AgiJs_-iLQI/edit?usp=sharing&ouid=113745915748997113650&rtpof=true&sd=true)\""} https://docs.google.com/presentation/d/e/2PACX-1vQj4u8ExC2O8m288BGtkBQzM8SE0bj8TQDCTo9a06ZGIZ-fFBP2y4CDS9Ih_3U0hw/pubembed?start=false&loop=false
:::

Phiên bản slide của code bên dưới, với một số sơ đồ bổ sung.
::::

::::{tab-set}
:::{tab-item} Pi Tuần Tự
```{code} c
#include <stdio.h>

int main(void) {
  const long num_steps = 10;
  double step = 1.0/((double) num_steps);
  double sum = 0.0;
  for (int i = 0; i < num_steps; i++) {
    double x = (i + 0.5) * step;
    sum += 4.0 * step/(1.0 + x*x);
  }
  printf("pi = %6.12f\n", sum);

  return 0;
}
```

Output:

```{code} bash
pi = 3.142425985001
```

Giống $ \pi $, nhưng không chính xác lắm. Hãy tăng `num_steps` và song song hóa.
:::

:::{tab-item} Song song hóa 1
```{code} c
#include <stdio.h>
#include <omp.h>

int main(void) {
  const long num_steps = 10;
  double step = 1.0/((double) num_steps);
  double sum = 0.0;
  #pragma omp parallel for
  for (int i = 0; i < num_steps; i++) {
    double x = (i + 0.5) * step;
    sum += 4.0 * step/(1.0 + x*x);
  }
  printf("pi = %6.12f\n", sum);

  return 0;
}
```

Vấn đề: Mỗi thread cần truy cập vào biến shared `sum`. Nhưng nhiều thread cập nhật `sum` đồng thời gây ra [data race](#sec-data-race-overall-vi)!
:::

:::{tab-item} Song song hóa 2
Tính mảng `sum`, được chia thành các thành phần của Tổng Riemann. Sau đó, cộng các phần tử của mảng `sum`.

```{code} c
#include <stdio.h>
#include <omp.h>

int main(void) {
  const int NUM_THREADS = 4;
  omp_set_num_threads(NUM_THREADS);

  double sum[NUM_THREADS];
  for (int tid = 0; tid < NUM_THREADS; tid++) {
    sum[tid] = 0;
  }

  const long num_steps = 10;
  double step = 1.0/((double) num_steps);
  #pragma omp parallel
  {
    int tid = omp_get_thread_num();
    for (int i = tid; i < num_steps; i+= NUM_THREADS) {
      double x = (i + 0.5) * step;
      sum[tid] += 4.0 * step/(1.0 + x*x);
      printf("i = %3d, tid = %3d\n", i, tid);
    }
  }

  double pi = 0;
  for (int tid = 0; tid < NUM_THREADS; tid++) {
    pi += sum[tid];
  }
  printf("pi = %6.12f\n", pi);

  return 0;
}
```

Output:

```{code} bash
$ ./pi
i =  1,  tid =  1
i =  0,  tid =  0
i =  2,  tid =  2
i =  3,  tid =  3
i =  5,  tid =  1
i =  4,  tid =  0
i =  6,  tid =  2
i =  7,  tid =  3
i =  9,  tid =  1
i =  8,  tid =  0
pi = 3.142425985001
```
:::

:::{tab-item} Song song hóa 3: Mở rộng
Mở rộng: `num_steps` = 10{sup}`6`

```{code} c
#include <stdio.h>
#include <omp.h>

int main(void) {
  const int NUM_THREADS = 4;
  omp_set_num_threads(NUM_THREADS);

  double sum[NUM_THREADS];
  for (int tid = 0; tid < NUM_THREADS; tid++) {
    sum[tid] = 0;
  }

  const long num_steps = 1000000;
  double step = 1.0/((double) num_steps);
  #pragma omp parallel
  {
    int tid = omp_get_thread_num();
    for (int i = tid; i < num_steps; i+= NUM_THREADS) {
      double x = (i + 0.5) * step;
      sum[tid] += 4.0 * step/(1.0 + x*x);
      // printf("i = %3d, tid = %3d\n", i, tid);
    }
  }

  double pi = 0;
  for (int tid = 0; tid < NUM_THREADS; tid++) {
    pi += sum[tid];
  }
  printf("pi = %6.12f\n", pi);

  return 0;
}
```

Output:

```{code} bash
$ ./pi
pi = 3.141592653590
```

Kiểm tra xem có bao nhiêu chữ số đúng!
:::
::::

<!-- tab-set -->

Ví dụ này được điều chỉnh từ OpenMP "Hands On Tutorial" từ SC08.[^openmp-sc08] Xem [slides PDF](https://www.openmp.org/wp-content/uploads/omp-hands-on-SC08.pdf) gốc.

[^openmp-sc08]: Tim Mattson và Larry Meadows, SC08 OpenMP "Hands On Tutorial." 2008. [Truy cập trên website OpenMP](https://www.openmp.org/uncategorized/sc08-openmp-hands-on-tutorial-available/)

(sec-openmp-for-ex-vi)=
## Ví dụ 3: Thêm về Chỉ thị `for`

Phần này mở rộng chỉ thị OpenMP `for` được mô tả trong [phần trước](#sec-openmp-for-vi). Xem xét chương trình bên dưới, sử dụng vòng lặp để gán các phần tử của một mảng heap-allocated khổng lồ:

```{code} c
#define LENGTH (1 << 27)
int main(void) {
  char *arr = malloc(sizeof(char) * LENGTH);
  for (int i = 0; i < LENGTH; i++) {
      arr[i] = ...;
  }
}
```

Chuyển đổi giữa các card bên dưới để so sánh các cách song song hóa khác nhau của chương trình này. Giả sử rằng `OMP_NUM_THREADS` trên máy này là 12.

::::{tab-set}
:::{tab-item sync=tab-openmp-for-1} Code 1
```{code} c
#define LENGTH (1 << 27)
int main(void) {
  char *arr = malloc(sizeof(char) * LENGTH);
  #pragma omp parallel
  {
    for(int i = 0; i < LENGTH; i++) {
      arr[i] = ...;
    }
  }
}
```
:::

:::{tab-item sync=tab-openmp-for-2} Code 2
```{code} c
#define LENGTH (1 << 27)
int main(void) {
  char *arr = malloc(sizeof(char) * LENGTH);
  #pragma omp parallel
  {
    int tid = omp_get_thread_num();
    int num_threads = omp_get_num_threads();
    for(int i = tid; i < LENGTH; i+= num_threads) {
      arr[i] = ...;
    }
  }
}
```
:::

:::{tab-item sync=tab-openmp-for-3} Code 3
```{code} c
#define LENGTH (1 << 27)
int main(void) {
  char *arr = malloc(sizeof(char) * LENGTH);
  #pragma omp parallel
  {
    int tid = omp_get_thread_num();
    int num_threads = omp_get_num_threads();
    int thread_start = tid * LENGTH / num_threads;
    int thread_end = (tid+1)*LENGTH / num_threads;
    for(int i = thread_start; i < thread_end; i++) {
      arr[i] = ...;
    }
  }
}
```
:::

:::{tab-item sync=tab-openmp-for-4} Code 4
```{code} c
#define LENGTH (1 << 27)
int main(void) {
  char *arr = malloc(sizeof(char) * LENGTH);
  #pragma omp parallel
  {
    #pragma omp for
    for(int i = 0; i < LENGTH; i++) {
      arr[i] = ...;
    }
  }
}
```
:::

:::{tab-item sync=tab-openmp-for-5} Code 5
```{code} c
#define LENGTH (1 << 27)
int main(void) {
  char *arr = malloc(sizeof(char) * LENGTH);
  #pragma omp parallel for
  for(int i = 0; i < LENGTH; i++) {
    arr[i] = ...;
  }
}
```
:::
::::

<!-- tab-set-->

<!-- GOT TO HERE

make two different tab sets, which are synced-->

::::{tab-set}
:::{tab-item sync=tab-openmp-for-1} Giải thích 1
Nhân đôi công việc. Vòng lặp for được lặp lại 12 lần, nên mỗi phần tử mảng được gán 12 lần.
:::

:::{tab-item sync=tab-openmp-for-2} Giải thích 2
"Đan xen" truy cập mảng giữa các thread. Nếu có 12 OpenMP thread, thì thread 0 truy cập các phần tử 0, 12, 24, v.v.; thread 1 truy cập các phần tử 1, 13, 25, v.v. Mẫu truy cập bộ nhớ có thể lãng phí.
:::

:::{tab-item sync=tab-openmp-for-3} Giải thích 3
"Chia chunk" các phần mảng theo thread. Nếu có 12 OpenMP thread, thì thread 0 truy cập các phần tử từ 0 đến `LENGTH/12 - 1`; thread 1 các phần tử từ `LENGTH/12` đến phần tử `2*LENGTH/12`, v.v. Giống như Code 4 và Code 5.
:::

:::{tab-item sync=tab-openmp-for-4} Giải thích 4
Giống như Code 3 và Code 5. Ở đây, chỉ thị `#pragma omp for` chỉ định worksharing vòng lặp, sau đó được lên kế hoạch qua OpenMP.
:::

:::{tab-item sync=tab-openmp-for-5} Giải thích 5
Giống như Code 3 và Code 4. Như Code 4, worksharing vòng lặp được lên kế hoạch qua OpenMP, mặc dù code dễ đọc hơn vì chỉ thị kết hợp `#pragma omp parallel for`.
:::
::::

<!-- tab-set-->
