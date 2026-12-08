---
title: "DGEMM: Benchmark hiệu năng"
---

(sec-dgemm-sisd-vi)=
## Mục tiêu học tập

* Giải thích tại sao C DGEMM chạy nhanh hơn Python DGEMM.
* Hiểu rằng trong thực tế, các implementation thư viện như NumPy DGEMM đủ nhanh vì chúng sử dụng các tối ưu hóa được mô tả trong đơn vị này.
* So sánh các tối ưu hóa tuần tự trên nhân ma trận: loop unrolling, từ khóa `register`, và chuyển vị ma trận.
* So sánh hiệu năng sử dụng các cờ tối ưu hóa `gcc` khác nhau: `-O0`, `-O2`, `-O3`.

Ôn lại thuật toán DGEMM (Double GEneral Matrix Multiplication) trong [phần trước](#sec-dgemm-vi).

:::{embed} #card-dgemm-vi
:::

## Thông tin Demo

(sec-dgemm-benchmark-vi)=
:::{hint} DGEMM Benchmark

Cho mỗi tối ưu hóa được mô tả trong chương này, chúng ta đánh giá hiệu năng trên cùng một DGEMM benchmark trên cùng một máy để đo speedup do các cải tiến hiệu năng cụ thể.

* GCC: không tối ưu hóa (cờ `-O0`) trừ khi được nêu khác
* Kích thước ma trận: 512 x 512 (các ma trận chính xác có thể khác nhau theo chương trình)
* Thư viện thời gian: `<time.h>` (ngoại trừ OpenMP)
* Máy: Máy hive của khóa học

Xem bài giảng để biết code benchmark ví dụ. Benchmark sẽ được lưu trữ trên course notes trong học kỳ tương lai.

<!-- TODO put benchmark here, not in Drive -->

:::

**Tùy chọn GCC**: Hiện tại, trừ khi được nêu khác, tất cả các benchmark C được biên dịch **không có cờ tối ưu hóa** bật trong `gcc` bằng cách truyền tùy chọn `O0`.
Chúng ta thảo luận các cờ tối ưu hóa `gcc` trong [phần sau](#sec-dgemm-sequential-vi).

```bash
gcc -g3 -std=c11 -Wall -O0 matmul.c run_matmul.c -o run_matmul
```

(sec-time-h-timing-vi)=
**Thời gian**: Cho các chương trình không có thread (không có [OpenMP](#sec-openmp)[^openmp-timing-vi]), chúng ta sử dụng clock từ thư viện chuẩn C `<time.h>`. Tên `CLOCKS_PER_SEC`[^time-h-vi] được sử dụng để chuyển đổi giá trị được trả về bởi hàm clock() thành giây.

[^time-h-vi]: Xem [đặc tả UNIX](https://pubs.opengroup.org/onlinepubs/7908799/xsh/time.h.html) của `<time.h>` để biết thêm thông tin về `CLOCKS_PER_SEC` và `clock()`.

```{code} c
:label: code-time-h-vi
#include <time.h>
int main() {
  ...

  clock_t start = clock();
  matrix_d_t* C = dgemm(A, B);
  clock_t end = clock();

  // thời gian thực thi tính bằng giây
  double delta_time = (double) (end - start)/CLOCKS_PER_SEC;
  ...
}
```

[^openmp-timing-vi]: Để đo thời gian các chương trình đa luồng, xem [phần sau](#sec-dgemm-mimd).

**Máy**: Các demo trong **phần này** chạy trên các máy hive **chia sẻ** của khóa học. Bộ xử lý Intel(R) Core(TM) [i7-8700T](https://www.intel.com/content/www/us/en/products/sku/129948/intel-core-i78700t-processor-12m-cache-up-to-4-00-ghz/specifications.html). 6 core (2 thread mỗi core) và kích thước cache 12MiB.

Dù tốt hay xấu, các máy hive được chia sẻ. Thời gian của chúng ta được đo từ khi chương trình bắt đầu đến khi kết thúc, và chúng ta có thể đang chia sẻ máy với người dùng khác. Vì vậy, cải thiện từ những thời gian này chắc chắn là một giới hạn trên :-)

:::{warning} Thời gian được báo cáo

Chúng ta báo cáo runtime của một lần chạy duy nhất của mỗi chương trình. Cho mục đích của chúng ta, chúng ta chỉ quan tâm đến **bậc độ lớn** giữa các tối ưu hóa.

Trong thực tế, người ta nên báo cáo (1) runtime trung bình qua, nói, 3-5 lần chạy, và (2) runtime tối thiểu, hoặc một số metric về phân tán runtime. Các metric này sẽ đặc trưng tốt hơn phương sai dựa trên tải server và độ phức tạp ma trận.

:::

Để có số liệu chính xác hơn, chúng tôi khuyến nghị đọc Leiserson et al. 2020.[^leiserson-vi]

[^leiserson-vi]: Charles E. Leiserson et al. "There's plenty of room at the Top: What will drive computer performance after Moore's law?" _Science_ Volume 368, Issue 6495 (2020). [DOI:10.1126/science.aam9744](https://doi.org/10.1126/science.aam9744) Code trên [GitHub](https://github.com/neboat/Moore/tree/v1.0.1) như được mô tả trên [Zenodo](https://zenodo.org/records/3715525).

## DGEMM 1: `int` so với `double`, FLOPs

Thành phần **double-precision** của DGEMM là thách thức vì nó yêu cầu nhiều thao tác floating point. Phép nhân và cộng số nguyên nhanh hơn các phép tương tự floating-point:

```bash
dgemm:  0.770195 seconds
igemm:  0.734030 seconds
```

:::{note} Click để hiển thị "IGEMM" (Integer GEneral Matrix Multiplication)
:class: dropdown

```{code} c
:linenos:
:label: igemm-simple-vi
typedef struct {
  int nrows; 
  int ncols; 
  int* data;
} matrix_t;
        
matrix_t *init_mat(int nrows, int ncols);
matrix_t *load_mat(FILE* f);
void print_mat(matrix_t *mat);
void free_mat(matrix_t *mat);

matrix_t *igemm(matrix_t *mat_A, matrix_t *mat_B) {
  if (mat_A->ncols != mat_B->nrows) return NULL;
    matrix_t *mat_C = init_mat(mat_A->nrows, mat_B->ncols);
    
  for (int i = 0; i < mat_A->nrows; i++) {
    for (int j = 0; j < mat_B->ncols; j++) {
      int sum = 0; 
      for (int k = 0; k < mat_A->ncols; k++) {
        sum += mat_A->data[i*mat_A->ncols+k]*mat_B->data[k*mat_B->ncols+j];
      }
      mat_C->data[i*mat_C->ncols+j] = sum;
    } 
  } 
  return mat_C;
} 
```

:::

Để đo **số lượng instruction**, chúng ta có thể thấy hữu ích khi sử dụng một metric phụ đo rõ ràng thời gian thực thi của các thao tác nút thắt cổ chai.

**FLOPS** (Floating Point Operations per Second - Thao tác Floating Point mỗi Giây) đếm số lượng thao tác floating point (ví dụ: cộng floating point, nhân floating point, v.v.) và chia cho thời gian thực thi chương trình đo được.

@tab-flops-vi cho thấy FLOPS (và megaflops, và gigaflops) của implementation Python hoặc C chuẩn của DGEMM.

:::{table} Python so với C tính bằng FLOPS.
:label: tab-flops-vi

| N | Python (MFLOPS) | Python (GFLOPS) | C (GFLOPS) |
| :--- | :--- | :--- | :--- |
| 32 | 5.4 | 0.0054 | 1.30 |
| 160 | 5.5 | 0.0055 | 1.30 |
| 480 | 5.4 | 0.0054 | 1.32 |
| 960 | 5.3 | 0.0053 | 0.91 |

:::

## DGEMM 2: C so với Python

Code Python tương tự với [C DGEMM benchmark](#code-dgemm-vi):

(card-dgemm-py-vi)=
:::{card}
DGEMM: Python
^^^

```{code} python
:linenos:
:label: code-dgemm-py-vi
def matmul(A, B, N): 
    C = [0 for _ in A]
    for i in range(N):
        for j in range(N):
            for k in range(N):
                C[i*N + j] += A[i+k*N] * B[k+j*N]
```
:::

Chạy và đo thời gian C so với Python trên nhân ma trận 512 $\times$ 512:

```bash
C:      0.770195 seconds
Python: 32.67397 seconds
```

Triển khai DGEMM trong C cho cải thiện hơn 40 lần so với triển khai DGEMM trong Python! Hiệu năng này đến từ việc giảm số lượng thao tác chương trình thực hiện. Từ P&H 2.21:

> Lý do cho speedup về cơ bản là sử dụng trình biên dịch thay vì trình thông dịch và vì các khai báo kiểu của C cho phép trình biên dịch tạo ra code hiệu quả hơn nhiều.

## DGEMM 3: C so với Python NumPy

Chúng ta có nên quay lại C cho tất cả các tính toán toán học và khoa học không? Trong thực tế, không. Các thư viện tính toán khoa học hiện đại tận dụng nhiều tối ưu hóa hiệu năng mà chúng ta sẽ thảo luận trong vài phần tiếp theo.

NumPy là một thư viện Python được thiết kế đặc biệt để hỗ trợ các mảng và ma trận lớn, đa chiều. Nhân ma trận trong NumPy giả định rằng các ma trận `A` và `B` là `numpy.ndarray`:

(card-dgemm-numpy-vi)=
:::{card}
DGEMM: Python NumPy
^^^

```{code} python
:linenos:
:label: code-dgemm-numpy-vi

import numpy as np

...
A = np.array(A).reshape((N, N))
B = np.array(B).reshape((N, N))
C = A * B
```
:::

Bây giờ với NumPy:

```bash
C:      0.770195 seconds
NumPy:  0.000964 seconds
```

Đúng vậy—sử dụng NumPy cho cải thiện gần 800 lần so với benchmark C của chúng ta! Thay vì phát minh lại bánh xe, vì lý do thực tế trong công việc tương lai của bạn, **chúng tôi đề xuất chỉ cần sử dụng các thư viện khoa học như những thư viện được cung cấp bởi NumPy của Python**.

NumPy tăng tốc nhân ma trận bằng cách tận dụng parallelism và cache blocking, được thảo luận sau trong đơn vị này.

## DGEMM 4: Từ khóa `register`

Chúng ta cập nhật [C dgemm benchmark từ trước](#card-dgemm-vi) để sử dụng register cho biến vòng lặp trong cùng `k`, con trỏ đến các phần tử trong ma trận `A` và `B`, và giá trị `sum` cuối cùng sẽ được ghi vào phần tử tương ứng của ma trận `C`.

::::{tab-set}
:::{tab-item} DGEMM với Register
```{code} c
:linenos:
:label: code-dgemm-reg-vi

matrix_d_t *dgemm(matrix_d_t *A, matrix_d_t *B) {
  if (A->ncols != B->nrows) return NULL;
  matrix_d_t *C = init_mat_d(A->nrows, B->ncols);

  for (int i = 0; i < A->nrows; i++) {
    for (int j = 0; j < B->ncols; j++) {
      register double sum = 0;
      register double *ptr_A = (A->data) + (i*A->ncols);
      register double *ptr_B = (B->data) + j;
      register int k = 0;
      for(; k < C->ncols; ){
          sum += (*ptr_A) * (*ptr_B);
          ptr_A++;
          ptr_B += B->ncols;
          k++;
      }
      C->data[i*C->ncols+j] = sum;
    }
  }
  return C;
}
```
:::

:::{tab-item} DGEMM (gốc)

```{embed} #code-dgemm-vi
```
:::
::::

:::{note} Hiển thị giải thích

Dòng 11 sử dụng cú pháp vòng lặp không thông thường và gần nhất với sau đây:

```
for(k = 0; k < C->ncols; ) {...}
```

Lưu ý rằng giá trị ban đầu của `sum` đã được khai báo ở Dòng 7; điều này có thể giảm số lượng instruction nếu chúng ta có register zero (ví dụ: `x0`). Cuối cùng, code dễ đọc hơn nếu chúng ta chỉ định Dòng 11 bình thường hơn và ủy thác các tối ưu hóa bổ sung cho trình biên dịch.

:::

Trên nhân ma trận 512 $\times$ 512:

```bash
C          0.768672 seconds
registers: 0.277462 seconds
```

Chúng ta được cải thiện 2.8 lần bằng cách di chuyển các giá trị thường xuyên truy cập vào register!

## DGEMM 5: Cache blocking với chuyển vị ma trận

Trong phần này, chúng ta đầu tiên chuyển vị ma trận $B$ để lưu trữ nó theo column-major order (dưới dạng biến `B_T`). Chúng ta cũng bao gồm tối ưu hóa `register` từ trước.

::::{tab-set}
:::{tab-item} Chuyển vị + Register
```{code} c
:label: code-dgemm-reg-transpose-vi
:linenos:

matrix_d_t *dgemm(matrix_d_t *A, matrix_d_t *B) {
  if (A->ncols!=B->nrows) return NULL;
  matrix_d_t *C = init_mat_d(A->nrows, B->ncols);
  matrix_d_t *B_T = transpose_mat_d(B);
  for (int i = 0; i < A->nrows; i++) {
    for (int j = 0; j < B->ncols; j++) {
      register double sum = 0;
      register double *ptr_A = A->data+(i*A->ncols);
      register double *ptr_B_T = B_T->data+(j*B_T->ncols);
      register int k = 0;
      for (; k < A->ncols;) {
        sum+=(*ptr_A) * (*ptr_B_T);
        ptr_A++;
        ptr_B_T++;
        k++;
      }
      C->data[i*C->ncols+j] = sum;
    }
  }
  free_mat_d(B_T);
  return C;
}
```
:::
:::{tab-item} Register

```{embed} #code-dgemm-reg-vi
```
:::
::::

:::{note} Hiển thị giải thích
:class: dropdown

* Dòng 4 chuyển vị `B` để tạo `B_T`. `B_T` lưu trữ các phần tử của ma trận $B$ theo column-major order.
* Dòng 9 truy cập cột thứ `j` của $B$ (bằng cách trỏ đến hàng thứ `j` của `B_T`)
* Dòng 14 tăng con trỏ đến phần tử tiếp theo trong cột thứ `j` của $B$ (bằng cách tăng con trỏ `ptr_B_T`).

Tham khảo: Chúng ta sử dụng implementation chuyển vị đơn giản. Không có gì phức tạp.

```{code} c
matrix_d_t *transpose_mat_d(matrix_d_t *mat) {
    // mảng dữ liệu mới là "chuyển vị", ncols x nrows
    // data_ij = orig_data_ji
    matrix_d_t *transpose = init_mat_d(mat->ncols, mat->nrows);
    for (int i = 0; i < transpose->nrows; i++) {
        for (int j = 0; j < transpose->ncols; j++) {
            transpose->data[i*transpose->ncols+j] = mat->data[j*mat->ncols+i];
        }
    } 
    return transpose;
}
```
:::

Trên nhân ma trận 512 $\times$ 512:

```bash
C          0.768672 seconds
registers: 0.277462 seconds
transpose: 0.204523 seconds
```

Speedup hiệu năng này có thể ít hơn bạn mong đợi. Có thể hiểu được, chuyển vị ma trận ở Dòng 4 sẽ thêm các truy cập bộ nhớ chậm, mặc dù nó tăng tốc các truy cập trong vòng lặp for ba lần lồng nhau cốt lõi của nhân ma trận. Tối ưu hóa chuyển vị nên nhanh hơn cho ma trận lớn nhưng chậm hơn cho ma trận nhỏ.[^numpy-transpose-vi]

[^numpy-transpose-vi]: Trong thực tế (nếu bạn xem code NumPy), cả chuyển vị và ma trận đều được sử dụng cho nhân ma trận; tự nhiên là giả định rằng chuyển vị được tính trước và cập nhật khi cần. Xem code nguồn mở tham chiếu cho NumPy ở cuối phần nếu bạn tò mò.

## DGEMM 6: Tối ưu hóa GCC

Chúng ta chạy [DGEMM gốc](#code-dgemm-vi), [`register` DGEMM](#code-dgemm-reg-vi), [transpose DGEMM](#code-dgemm-reg-transpose-vi) với các cờ tối ưu hóa `gcc` khác nhau và báo cáo kết quả trong @tab-dgemm-gcc-vi.

:::{list-table} Runtime DGEMM/nhân ma trận (tính bằng giây) với các cờ tối ưu hóa khác nhau.
:header-rows: 1
:label: tab-dgemm-gcc-vi

* - Chương trình
  - `-O0`
  - `-O1`
  - `-O2`
  - `-O3`
* - [DGEMM](#code-dgemm-vi) (gốc)
  - 0.768672
  - 0.193948
  - 0.197389
  - 0.193935
* - [DGEMM với register](#code-dgemm-reg-vi)
  - 0.277462
  - 0.191474
  - 0.191921
  - 0.126439
* - [DGEMM transpose](#code-dgemm-reg-transpose-vi) (và register)
  - 0.204523
  - 0.132441
  - 0.132383
  - 0.126460
:::

Tại sao loop unrolling (`-O3`) không tạo ra code nhanh hơn đáng kể? Trong code hiện tại của chúng ta, hoàn toàn có thể là unrolling bị giới hạn vì vòng lặp ngoài của chúng ta **quá lớn** (kích thước của N). Để nâng cao code cho loop unrolling, chúng ta có thể giới thiệu vòng lặp lồng thứ tư (lặp cho `UNROLL` lần), sau đó để `gcc` tối ưu hóa điều đó.[^dgemm-unroll-vi]

[^dgemm-unroll-vi]: Chúng ta có thể triển khai DGEMM unrolling trong phiên bản tương lai của khóa học này. Hiện tại, chúng tôi để implementation này cho những ai thực sự được truyền cảm hứng. :-)
