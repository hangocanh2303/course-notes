---
title: 'DGEMM: MIMD với OpenMP'
---

(sec-dgemm-mimd-vi)=
## Mục Tiêu Học Tập

- So sánh phép nhân ma trận đa luồng với các chương trình tuần tự.
- So sánh hiệu năng sử dụng các flag tối ưu hóa `gcc` khác nhau: `-O0`, `-O2`, `-O3`.

Phần này là bước cuối cùng và lớn nhất trong hành trình hiệu năng tăng dần của chúng ta trong việc điều chỉnh DGEMM theo phần cứng cơ bản của các máy hive khóa học. Chúng ta sử dụng OpenMP để viết code đa luồng có thể tận dụng nhiều core.

Trước khi tiếp tục, chúng tôi khuyến nghị xem lại:

- [Benchmark DGEMM](#sec-dgemm-benchmark)
- [Các tối ưu hóa hiệu năng](#sec-dgemm-sisd) trên chương trình tuần tự
- [DGEMM trên kiến trúc SIMD](#sec-dgemm-simd)

:::{embed} #fig-dgemm
:::

(sec-dgemm-benchmark-mimd-vi)=
:::{hint} Benchmark DGEMM với MIMD
Benchmark đã cập nhật:

- GCC: không tối ưu hóa (flag `-O0`) trừ khi có ghi chú khác
- Kích thước ma trận: 512 x 512 (các ma trận chính xác có thể khác nhau tùy chương trình)
- Thư viện đo thời gian: `<openmp.h>` (không phải `<time.h>`)
- Máy: Các máy hive khóa học (6 core, 12 hardware thread)
- Intel SIMD extension: AVX (thanh ghi rộng 256-bit đóng gói **bốn** giá trị dấu phẩy động độ chính xác kép)

Xem bài giảng để biết code benchmark ví dụ. Benchmark sẽ được lưu trữ trên course notes trong học kỳ tương lai.
:::

**Đo thời gian** Với các chương trình không đa luồng, chúng ta sử dụng thư viện C chuẩn `<time.h>` để đo thời gian chương trình. Tuy nhiên, trên Linux, `clock()` đo thời gian CPU qua tất cả các thread, điều này sẽ dẫn đến một ước tính **quá cao** tổng thể. Trong các chương trình bên dưới, chúng ta sẽ sử dụng `omp_get_wtime()` để lấy **wall time** (thời gian thực) từ main thread; thời gian này sẽ nhất quán trong main thread nhưng không qua các thread. Đọc thêm trên [tài liệu OpenMP](https://www.openmp.org/spec-html/5.0/openmpsu160.html).

:::::{tab-set}
:::{tab-item} Đo thời gian OpenMP
```{code #code-openmp-timing-vi} c
#include <omp.h>
int main() {
  ...

  double start = omp_get_wtime();
  matrix_d_t* C = dgemm(A, B); // threaded
  double end = omp_get_wtime();

  // execution time in seconds
  double delta_time = end - start;
  ...
}
```
:::

::::{tab-item} Đo thời gian <time.h>
:::{embed} #code-time-h
:::
::::
:::::

## DGEMM 11: OpenMP DGEMM

Trong [code bên dưới](#code-dgemm-openmp-vi), dòng 5 là phần chèn duy nhất làm cho code này chạy trên nhiều bộ xử lý. Dòng 5, `#pragma omp parallel for`, là một OpenMP pragma cho compiler biết sử dụng nhiều thread trong vòng lặp ngoài cùng. Chương trình đã biên dịch kết quả trải công việc của vòng lặp ngoài cùng qua 12 thread trên các máy hive khóa học. Với phép nhân ma trận 512 x 512, mỗi thread sau đó xử lý khoảng 42 lần lặp của vòng lặp.

:::::{tab-set}
:::{tab-item} DGEMM, MIMD
```{code #code-dgemm-openmp-vi} c
:linenos:
matrix_d_t *dgemm_openmp(matrix_d_t *A, matrix_d_t *B) {
  if (A->ncols != B->nrows) return NULL;
  matrix_d_t *C = init_mat_d(A->nrows, B->ncols);

  #pragma omp parallel for
  for (int i = 0; i < A->nrows; i++) {
    for (int j = 0; j < B->ncols; j++) {
      double sum = 0;
      for (int k = 0; k < A->ncols; k++) {
        sum += A->data[i*A->ncols+k]*B->data[k*B->ncols+j];
      }
      C->data[i*C->ncols+j] = sum;
    }
  }
  return C;
}
```
:::

::::{tab-item} DGEMM (gốc)
:::{embed} #code-dgemm
:::
::::
:::::

Ngay cả khi không có tối ưu hóa compiler `gcc`, DGEMM OpenMP đa luồng của chúng ta bây giờ _cực kỳ_ nhanh so với tất cả các tối ưu hóa chúng ta đã thử trước đó _và thậm chí so với NumPy_:

```bash
C                  0.768672 seconds
python NumPy:      0.000964 seconds
registers:         0.277462 seconds
simd,naive:        0.416584 seconds
openmp:            0.131526 seconds
```

## DGEMM 12: OpenMP Tiled SIMD DGEMM

Đây là tối ưu hóa chương trình cuối cùng của chúng ta. Nhớ lại những gì chúng ta đã nói [trước đó](#sec-flynns-taxonomy):

:::{embed} #sec-spmd
:::

[Code bên dưới](#code-dgemm-openmp-simd-tile-vi) kết hợp các tối ưu hóa cốt lõi của chúng ta:

- Sử dụng Intel Intrinsics để tận dụng SIMD cho các phép toán dấu phẩy động.
- Sử dụng cache blocking để tile tính toán của nhiều phần tử của C đồng thời.
- Sử dụng OpenMP để trải vòng lặp ngoài cùng qua tất cả các thread.

:::::{tab-set}
:::{tab-item} DGEMM, OpenMP Tiled SIMD
```{code #code-dgemm-openmp-simd-tile-vi} c
:linenos:
static inline void matmul_simd_tile(int si, int sj, int sk,
                 matrix_d_t *A, matrix_d_t *B, matrix_d_t *C) {
    for (int i = si; i < si + BLOCKSIZE; i++) {
        for (int j = sj; j < sj + BLOCKSIZE; j+=4) { // 4 doubles at a time
            avx256_t v_C = avx_load(C->data+i*C->ncols+j);

            for (int k = sk; k < sk + BLOCKSIZE; k++) {
                avx256_t s_A = avx_set_num(A->data[(i*A->ncols)+k]);
                avx256_t v_B = avx_load(B->data+k*B->ncols+j);
                v_C = avx_mul_add(s_A, v_B, v_C);
            }
            avx_store(C->data+i*C->ncols+j, v_C);
        }
    }
}
matrix_d_t *dgemm_openmp_simd_block(matrix_d_t *A, matrix_d_t *B) {
  if (A->ncols!=B->nrows) return NULL;
  matrix_d_t *C = init_mat_d(A->nrows, B->ncols);
  #pragma omp parallel for
  for (int sj = 0; sj < B->ncols; sj += BLOCKSIZE) {
      for (int si = 0; si < A->nrows; si += BLOCKSIZE) {
            for (int sk = 0; sk < A->ncols; sk+= BLOCKSIZE) {
                matmul_simd_tile(si, sj, sk, A, B, C);
            }
    }
  }
  return C;
}
```
:::

::::{tab-item} DGEMM Tiled SIMD
:::{embed} #code-dgemm-simd-tile
:::
::::

::::{tab-item} AVX intrinsics
:::{embed} #code-dgemm-avx
:::
::::
:::::

Kết hợp Intel SIMD Intrinsics và OpenMP cho chúng ta phép nhân ma trận nhanh nhất cho đến nay:

```bash
C                  0.768672 seconds
python NumPy:      0.000964 seconds
registers:         0.277462 seconds
simd,naive:        0.416584 seconds
openmp:            0.131526 seconds
openmp,simd,tiled: 0.069595 seconds
```

## DGEMM 13: Các Tối Ưu Hóa GCC

Một lần nữa, hãy biên dịch sử dụng các flag tối ưu hóa `gcc` khác nhau trong @tab-dgemm-gcc-mimd-vi. Với một số flag tối ưu hóa nhất định, SIMD chạy khá tương đương. Nhưng nói chung, các phiên bản OpenMP đa luồng chạy nhanh; mức tăng hiệu năng này với các chỉnh sửa code tối thiểu là đặc biệt hấp dẫn.

:::{list-table #tab-dgemm-gcc-mimd-vi header-rows=1} Thời gian chạy DGEMM đa luồng (tính bằng giây) với các flag tối ưu hóa khác nhau.
- - Chương trình
  - `-O0`
  - `-O1`
  - `-O2`
  - `-O3`
- - [DGEMM](#code-dgemm) (gốc)
  - 0.768672
  - 0.197168
  - 0.197538
  - 0.193889
- - [DGEMM, naive SIMD](#code-dgemm-simd-naive)
  - 0.416584
  - 0.048405
  - 0.049970
  - 0.049045
- - [DGEMM tile SIMD](#code-dgemm-simd-tile)
  - 0.356344
  - 0.033386
  - 0.035177
  - 0.037030
- - [DGEMM, đa luồng](#code-dgemm-openmp-vi)
  - 0.131526
  - 0.050824
  - 0.039006
  - 0.046711
- - [DGEMM, đa luồng, tile SIMD](#code-dgemm-openmp-simd-tile-vi)
  - 0.069595
  - 0.012494
  - 0.012640
  - 0.013847
:::
