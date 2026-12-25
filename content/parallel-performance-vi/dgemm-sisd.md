---
title: 'DGEMM: Đánh giá hiệu năng'
---

(sec-dgemm-sisd-vi)=
## Mục tiêu học tập

- Giải thích tại sao DGEMM viết bằng C chạy nhanh hơn Python.
- Hiểu rằng các thư viện như NumPy đủ nhanh vì chúng sử dụng các tối ưu hóa được mô tả trong bài này.
- So sánh các tối ưu hóa tuần tự trên nhân ma trận: loop unrolling, từ khóa `register`, và chuyển vị ma trận.
- So sánh hiệu năng với các cờ tối ưu hóa `gcc` khác nhau: `-O0`, `-O2`, `-O3`.

Ôn lại thuật toán DGEMM (Double GEneral Matrix Multiplication) trong [phần trước](#sec-dgemm-vi).

:::{embed} #card-dgemm-vi
:::

## Thông tin Demo

(sec-dgemm-benchmark-vi)=
:::{hint} DGEMM Benchmark
Cho mỗi tối ưu hóa trong chương này, ta đánh giá hiệu năng trên cùng một DGEMM benchmark, cùng một máy, để đo speedup từ từng cải tiến.

- GCC: không tối ưu hóa (cờ `-O0`) trừ khi nói khác
- Kích thước ma trận: 512 x 512 (ma trận cụ thể có thể khác nhau)
- Thư viện đo thời gian: `<time.h>` (ngoại trừ OpenMP)
- Máy: Máy hive của khóa học

Xem bài giảng để biết code benchmark ví dụ. Benchmark sẽ được lưu trữ trên course notes trong học kỳ tương lai.

<!-- TODO put benchmark here, not in Drive -->
:::

**Tùy chọn GCC**: Trừ khi nói khác, tất cả benchmark C được biên dịch **không có cờ tối ưu hóa** bằng `-O0`.
Chi tiết về các cờ tối ưu hóa `gcc` trong [phần sau](#sec-dgemm-sequential-vi).

```bash
gcc -g3 -std=c11 -Wall -O0 matmul.c run_matmul.c -o run_matmul
```

(sec-time-h-timing-vi)=
**Đo thời gian**: Với chương trình không có thread (không có [OpenMP](#sec-openmp)[^openmp-timing-vi]), ta dùng clock từ thư viện chuẩn C `<time.h>`. Hằng số `CLOCKS_PER_SEC`[^time-h-vi] dùng để chuyển đổi giá trị từ hàm `clock()` thành giây.

[^time-h-vi]: Xem [đặc tả UNIX](https://pubs.opengroup.org/onlinepubs/7908799/xsh/time.h.html) của `<time.h>` để biết thêm về `CLOCKS_PER_SEC` và `clock()`.

```{code #code-time-h-vi} c
#include <time.h>
int main() {
  ...

  clock_t start = clock();
  matrix_d_t* C = dgemm(A, B);
  clock_t end = clock();

  // thời gian chạy tính bằng giây
  double delta_time = (double) (end - start)/CLOCKS_PER_SEC;
  ...
}
```

[^openmp-timing-vi]: Với chương trình đa luồng, xem [phần sau](#sec-dgemm-mimd).

**Máy**: Các demo trong **phần này** chạy trên máy hive **chia sẻ** của khóa học. Bộ xử lý Intel(R) Core(TM) [i7-8700T](https://www.intel.com/content/www/us/en/products/sku/129948/intel-core-i78700t-processor-12m-cache-up-to-4-00-ghz/specifications.html). 6 core (2 thread mỗi core), cache 12MiB.

Do máy hive được chia sẻ, thời gian đo bao gồm cả việc chia sẻ máy với người dùng khác. Vì vậy, cải thiện từ những thời gian này là giới hạn trên :-)

:::{warning} Thời gian được báo cáo
Ta báo cáo runtime của một lần chạy duy nhất. Với mục đích của ta, chỉ cần quan tâm đến **bậc độ lớn** giữa các tối ưu hóa.

Trong thực tế, nên báo cáo (1) runtime trung bình qua 3-5 lần chạy, và (2) runtime tối thiểu hoặc một metric về phương sai. Các metric này đặc trưng tốt hơn phương sai do tải server và độ phức tạp ma trận.
:::

Để có số liệu chính xác hơn, xem Leiserson et al. 2020.[^leiserson-vi]

[^leiserson-vi]: Charles E. Leiserson et al. "There's plenty of room at the Top: What will drive computer performance after Moore's law?" _Science_ Volume 368, Issue 6495 (2020). [DOI:10.1126/science.aam9744](https://doi.org/10.1126/science.aam9744). Code trên [GitHub](https://github.com/neboat/Moore/tree/v1.0.1) như được mô tả trên [Zenodo](https://zenodo.org/records/3715525).

## DGEMM 1: `int` so với `double`, FLOPs

Phần **double-precision** của DGEMM là thách thức vì nó đòi hỏi nhiều thao tác floating point. Phép nhân và cộng số nguyên nhanh hơn các phép tương tự floating-point:

```bash
dgemm:  0.770195 seconds
igemm:  0.734030 seconds
```

:::{note .dropdown} Code "IGEMM" (Integer GEneral Matrix Multiplication)
```{code #igemm-simple-vi} c
:linenos:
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

Để đo **số lượng instruction**, có thể dùng metric đo thời gian thực thi của các thao tác nút thắt cổ chai.

**FLOPS** (Floating Point Operations per Second) đếm số thao tác floating point (cộng, nhân, v.v.) chia cho thời gian chạy.

@tab-flops-vi cho thấy FLOPS (megaflops, gigaflops) của implementation Python hoặc C chuẩn của DGEMM.

:::{table #tab-flops-vi} Python so với C tính bằng FLOPS.
| N   | Python (MFLOPS) | Python (GFLOPS) | C (GFLOPS) |
| :-- | :-------------- | :-------------- | :--------- |
| 32  | 5.4             | 0.0054          | 1.30       |
| 160 | 5.5             | 0.0055          | 1.30       |
| 480 | 5.4             | 0.0054          | 1.32       |
| 960 | 5.3             | 0.0053          | 0.91       |
:::

## DGEMM 2: C so với Python

Code Python tương tự [C DGEMM benchmark](#code-dgemm-vi):

(card-dgemm-py-vi)=
:::{card}
DGEMM: Python
^^^

```{code #code-dgemm-py-vi} python
:linenos:
def matmul(A, B, N): 
    C = [0 for _ in A]
    for i in range(N):
        for j in range(N):
            for k in range(N):
                C[i*N + j] += A[i+k*N] * B[k+j*N]
```
:::

Chạy và đo thời gian C so với Python trên ma trận 512 $ \times $ 512:

```bash
C:      0.770195 seconds
Python: 32.67397 seconds
```

DGEMM viết bằng C nhanh hơn Python hơn 40 lần! Hiệu năng này đến từ việc giảm số lượng thao tác chương trình phải thực hiện. Từ P\&H 2.21:

> Lý do cho speedup về cơ bản là sử dụng trình biên dịch thay vì trình thông dịch, và vì khai báo kiểu của C cho phép trình biên dịch tạo ra code hiệu quả hơn nhiều.

## DGEMM 3: C so với Python NumPy

Vậy có nên quay lại C cho mọi tính toán khoa học không? Trong thực tế, không. Các thư viện tính toán khoa học hiện đại tận dụng nhiều tối ưu hóa mà ta sẽ thảo luận trong các phần tiếp theo.

NumPy là thư viện Python được thiết kế đặc biệt để hỗ trợ các mảng và ma trận lớn, đa chiều. Nhân ma trận trong NumPy giả định `A` và `B` là `numpy.ndarray`:

(card-dgemm-numpy-vi)=
:::{card}
DGEMM: Python NumPy
^^^

```{code #code-dgemm-numpy-vi} python
:linenos:
import numpy as np

...
A = np.array(A).reshape((N, N))
B = np.array(B).reshape((N, N))
C = A * B
```
:::

Với NumPy:

```bash
C:      0.770195 seconds
NumPy:  0.000964 seconds
```

NumPy nhanh hơn benchmark C của ta gần 800 lần! Thay vì phát minh lại bánh xe, **hãy sử dụng các thư viện khoa học như NumPy** trong công việc thực tế.

NumPy tăng tốc nhân ma trận bằng cách tận dụng parallelism và cache blocking, sẽ được thảo luận sau trong bài này.

## DGEMM 4: Từ khóa `register`

Ta cập nhật [C DGEMM benchmark](#card-dgemm-vi) để dùng register cho biến vòng lặp trong cùng `k`, con trỏ đến các phần tử trong ma trận `A` và `B`, và giá trị `sum` sẽ được ghi vào ma trận `C`.

:::::{tab-set}
:::{tab-item} DGEMM với Register
```{code #code-dgemm-reg-vi} c
:linenos:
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

::::{tab-item} DGEMM (gốc)
:::{embed} #code-dgemm-vi
:::
::::
:::::

:::{note} Giải thích
Dòng 11 dùng cú pháp vòng lặp không thông thường, tương đương:

```
for(k = 0; k < C->ncols; ) {...}
```

Giá trị ban đầu của `sum` đã được khai báo ở Dòng 7; điều này có thể giảm số instruction nếu có register zero (ví dụ: `x0`). Code sẽ dễ đọc hơn nếu viết Dòng 11 bình thường và để trình biên dịch tự tối ưu hóa.
:::

Trên ma trận 512 $ \times $ 512:

```bash
C          0.768672 seconds
registers: 0.277462 seconds
```

Cải thiện 2.8 lần bằng cách đưa các giá trị thường truy cập vào register!

## DGEMM 5: Cache blocking với chuyển vị ma trận

Trong phần này, ta chuyển vị ma trận $ B $ để lưu theo column-major order (dưới dạng biến `B_T`). Ta cũng giữ tối ưu hóa `register` từ trước.

:::::{tab-set}
:::{tab-item} Chuyển vị + Register
```{code #code-dgemm-reg-transpose-vi} c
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

::::{tab-item} Register
:::{embed} #code-dgemm-reg-vi
:::
::::
:::::

:::{note .dropdown} Giải thích chi tiết
- Dòng 4 chuyển vị `B` thành `B_T`. `B_T` lưu các phần tử của $ B $ theo column-major order.
- Dòng 9 truy cập cột thứ `j` của $ B $ (bằng cách trỏ đến hàng thứ `j` của `B_T`).
- Dòng 14 tăng con trỏ đến phần tử tiếp theo trong cột thứ `j` của $ B $ (bằng cách tăng `ptr_B_T`).

Code chuyển vị đơn giản:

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

Trên ma trận 512 $ \times $ 512:

```bash
C          0.768672 seconds
registers: 0.277462 seconds
transpose: 0.204523 seconds
```

Speedup có thể ít hơn bạn mong đợi. Chuyển vị ma trận ở Dòng 4 thêm các truy cập bộ nhớ chậm, dù nó tăng tốc các truy cập trong vòng lặp for lồng nhau. Tối ưu hóa chuyển vị nên nhanh hơn cho ma trận lớn nhưng chậm hơn cho ma trận nhỏ.[^numpy-transpose-vi]

[^numpy-transpose-vi]: Trong thực tế (nếu xem code NumPy), cả chuyển vị và ma trận gốc đều được dùng cho nhân ma trận; tự nhiên là giả định chuyển vị được tính trước và cập nhật khi cần. Xem code nguồn mở của NumPy ở cuối phần nếu bạn tò mò.

## DGEMM 6: Tối ưu hóa GCC

Ta chạy [DGEMM gốc](#code-dgemm-vi), [`register` DGEMM](#code-dgemm-reg-vi), [transpose DGEMM](#code-dgemm-reg-transpose-vi) với các cờ tối ưu hóa `gcc` khác nhau và báo cáo kết quả trong @tab-dgemm-gcc-vi.

:::{list-table #tab-dgemm-gcc-vi header-rows=1} Runtime nhân ma trận (giây) với các cờ tối ưu hóa khác nhau.
- - Chương trình
  - `-O0`
  - `-O1`
  - `-O2`
  - `-O3`
- - [DGEMM](#code-dgemm-vi) (gốc)
  - 0.768672
  - 0.193948
  - 0.197389
  - 0.193935
- - [DGEMM với register](#code-dgemm-reg-vi)
  - 0.277462
  - 0.191474
  - 0.191921
  - 0.126439
- - [DGEMM transpose](#code-dgemm-reg-transpose-vi) (và register)
  - 0.204523
  - 0.132441
  - 0.132383
  - 0.126460
:::

Tại sao loop unrolling (`-O3`) không tạo ra code nhanh hơn đáng kể? Có thể là vì vòng lặp ngoài **quá lớn** (kích thước N). Để hỗ trợ loop unrolling, ta có thể giới thiệu vòng lặp lồng thứ tư (lặp `UNROLL` lần), rồi để `gcc` tối ưu hóa.[^dgemm-unroll-vi]

[^dgemm-unroll-vi]: Ta có thể triển khai DGEMM unrolling trong phiên bản tương lai của khóa học. Hiện tại, để lại cho những ai thực sự hứng thú. :-)
