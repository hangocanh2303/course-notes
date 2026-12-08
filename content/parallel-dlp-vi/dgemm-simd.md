---
title: "DGEMM: SIMD với Intel Intrinsics"
---

(sec-dgemm-simd-vi)=
## Mục tiêu học tập

* So sánh phép nhân ma trận mở rộng SIMD với các chương trình tuần tự.
* So sánh hiệu suất sử dụng các cờ tối ưu hóa `gcc` khác nhau: `-O0`, `-O2`, `-O3`.

::::{note} 🎥 Video bài giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/_z_0l6FmnbU
:width: 100%
:title: "[CS61C FA20] Lecture 32.2 - Flynn Taxonomy, SIMD Instructions: Matrix Multiplication"
:::

::::

Trước khi tiếp tục, chúng tôi khuyến nghị xem lại:

* [DGEMM benchmark](#sec-dgemm-benchmark)
* [Các tối ưu hóa hiệu suất](#sec-dgemm-sisd) trên chương trình tuần tự

:::{embed} #fig-dgemm
:::

(sec-dgemm-benchmark-simd-vi)=
:::{hint} DGEMM Benchmark với SIMD

Benchmark được cập nhật:

* GCC: không tối ưu hóa (cờ `-O0`) trừ khi có ghi chú khác
* Kích thước ma trận: 512 x 512 (các ma trận chính xác có thể thay đổi theo chương trình)
* Thư viện đo thời gian: `<time.h>` (ngoại trừ OpenMP)
* Máy: Máy hive của khóa học
* Phần mở rộng SIMD Intel: AVX (các thanh ghi 256-bit rộng đóng gói **bốn** giá trị dấu phẩy động độ chính xác kép)

Xem bài giảng để biết code benchmark ví dụ. Benchmark sẽ được đăng trên course notes trong học kỳ tới.
:::

## DGEMM 7: Naive SIMD DGEMM

Với khả năng thực hiện phép nhân SIMD, việc sử dụng các thanh ghi 256-bit rộng mới để tải các khối hàng A và các khối cột B cho phép nhân theo phần tử cần thiết cho tích vô hướng là điều hấp dẫn, như được hiển thị trong @fig-dgemm-simd-naive-vi.

:::{figure} images/dgemm-simd-naive.png
:label: fig-dgemm-simd-naive-vi
:width: 90%
:alt: "Sơ đồ của naive SIMD DGEMM sử dụng ba panel ma trận được đánh nhãn A, B, và C. Hàng 0 của A và một số cột của B được khoanh hoặc tô bóng để hiển thị toán hạng nào được tải vào các thanh ghi SIMD rộng cho một bước tích vô hướng; phần tử C[0,0] được nhấn mạnh như ô tích lũy. Hình minh họa việc đóng gói nhiều phép nhân độc lập từ cùng một tích vô hướng vào một luồng lệnh SIMD trước khi tổng vào C."

SIMD DGEMM "Naive" tận dụng các thanh ghi kiến trúc SIMD để song song hóa các phép nhân _trong_ một tích vô hướng đơn. Các ô được khoanh cho biết giá trị nào được tải vào các thanh ghi 256-bit rộng.[^block-assumption]

[^block-assumption]: Trong @fig-dgemm-simd-naive-vi, chúng ta giả định một cache có các block 256-bit. Điều này kế thừa giả định cache từ [thảo luận cache blocking](#sec-cache-blocking) của chúng ta.
:::

Triển khai SIMD naive này làm tốt hơn DGEMM naive của chúng ta nhưng kém hơn việc chỉ định các thanh ghi hẹp với từ khóa `register` trong C:

```bash
C               0.768672 seconds
registers:      0.277462 seconds
simd,naive:     0.416584 seconds
```

Non-compulsory cache miss vẫn tồn tại trong triển khai SIMD naive của chúng ta—chúng ta vẫn đang tải nhiều hàng của B thay vì các cột của B.

## DGEMM 8: Transpose SIMD DGEMM

Tiếp theo chúng ta áp dụng cache blocking bằng cách đầu tiên chuyển vị B, sau đó tận dụng các thanh ghi 256-bit rộng (bốn-double) cho phép nhân theo phần tử:

:::{figure} images/dgemm-simd-transpose.png
:label: fig-dgemm-simd-transpose-vi
:width: 90%
:alt: "Cùng bố cục ba ma trận như trường hợp SIMD naive nhưng B được hiển thị đã chuyển vị để các truy cập bộ nhớ liên tiếp căn chỉnh với các SIMD load. Hàng 0 của A và các dải liền kề dọc theo bố cục B đã chuyển vị được tô sáng để chỉ ra các lần điền thanh ghi 256-bit rộng; C[0,0] vẫn là ô đầu ra được tô sáng. Sơ đồ nhấn mạnh rằng việc chuyển vị B biến các lần đi cột thành các block thân thiện với row-major cho SIMD kernel."

SIMD DGEMM "Chuyển vị" sử dụng B đã chuyển vị để tải các cột của B nhằm tinh giản các truy cập bộ nhớ. Các ô được khoanh cho biết giá trị nào được tải vào các thanh ghi 256-bit rộng.
:::

```bash
C               0.768672 seconds
registers:      0.277462 seconds
simd,naive:     0.416584 seconds
simd,transpose: 0.275622 seconds
```

Phiên bản này chắc chắn nhanh hơn, nhưng nó không chứng minh lợi ích lớn vượt xa cách tiếp cận từ khóa `register` của chúng ta.

## DGEMM 9: Tiled SIMD DGEMM

Nhớ lại rằng cache blocking là bất kỳ việc thiết kế lại thuật toán nào để điều chỉnh các truy cập bộ nhớ. [Trước đó](#sec-cache-blocking-tiling), chúng ta đã thảo luận về cách tiếp cận chia ô ma trận con cho phép nhân ma trận—trong đó chúng ta tính nhiều phần tử của C với tập hàng hiện tại của A và tập cột của B.

Trong @fig-dgemm-simd-block-vi, chúng ta giả định rằng tích của một scalar với một vector có thể được tính như một phép toán vector, miễn là scalar được sao chép đến mỗi phần tử trong một vector có cùng độ dài.

:::{figure} images/dgemm-simd-block.png
:label: fig-dgemm-simd-block-vi
:width: 90%
:alt: "Minh họa nhân ma trận SIMD chia ô được chia thành vùng trái và phải. Trái: một hàng của C với bốn phần tử liền kề được tích lũy song song, bắt đầu từ C[i,j]. Phải: nhóm hình đám mây trong đó bốn phần tử từ hàng k của B được nhân tỷ lệ bởi scalar A[i,k] và tổng qua các lần lặp k; mũi tên hoặc chỉ số gợi ý vòng lặp k bên trong. Cùng nhau các panel cho thấy cách một ô tái sử dụng dữ liệu A và B trong khi cập nhật một vector ngắn các mục C mỗi bước."

Tính bốn phần tử của C (bắt đầu với $C_{ij}$) bằng cách lặp đi lặp lại cộng kết quả của việc nhân tỷ lệ bốn phần tử của hàng $k$ của B (bắt đầu với $B_{kj}$) với $A_{ik}$.
:::

Chúng ta có thể mở rộng ý tưởng này thành cách tiếp cận SIMD chia ô được hiển thị trong @fig-simd-dgemm-animate-vi.

::::{figure}
:label: fig-simd-dgemm-animate-vi
:alt: "Các slide nhúng hoạt hình nhân ma trận SIMD chia ô: các phần tử ma trận nào được tải vào các thanh ghi SIMD rộng và cách các tổng một phần tiến triển qua một ví dụ 8x8."
:::{iframe} https://docs.google.com/presentation/d/e/2PACX-1vQmMcdwMl4VdgEpOtv6WFcddT58fZmS6APz_ZPHzDX4LasA6KPpDdgOZGdtShY4J4cdS3htIpi4wSZz/pubembed?start=false&loop=false
:width: 100%
:title: "Các slide đi qua nhân ma trận `dgemm` SIMD chia ô, như được thảo luận trong phần này."
:::
Nhân ma trận `dgemm` SIMD chia ô. Các ô được khoanh cho biết giá trị nào được tải vào các thanh ghi 256-bit rộng. Sử dụng thanh menu để theo dõi hoạt hình hoặc truy cập [Google Slides gốc](https://docs.google.com/presentation/d/1luqaX7cXBd158mvN9ZJDBcNa5O2MK4aWIZcrm1wsXeo/edit?usp=sharing).
::::

:::{note} Hiển thị giải thích
:class: dropdown

@fig-simd-dgemm-animate-vi cho thấy một phép nhân ma trận 8x8.

1. `i = 0`. Tính các phần tử $C_{0j}$ cho $j = 0, 1, 2, 3$; gọi đây là $\vec{c}$. Gọi $\vec{b}$ là phần tương ứng của hàng $k$ của $B$.

    1a đến 1h: Lặp qua $k = 0, ..., 7$. Tính kết quả của $A_{ik} \cdot \vec{b}$ và cộng vào bốn phần tử của $\vec{c}$.
1. `i = 0`, vẫn vậy. Tiếp theo, tính các phần tử $C_{0j}$ cho $j = 4, 5, 6, 7$; gọi đây là $\vec{c}$. Gọi $\vec{b}$ là phần tương ứng của hàng $k$ của $B$. Một lần nữa, lặp qua chỉ số $k$ để cộng kết quả scalar-nhân-vector vào các phần tử của $\vec{c}$.
1. `i = 1`. Tính các phần tử $C_{1j}$ cho $j = 0, 1, 2, 3$.
1. `i = 1`. Tính các phần tử $C_{1j}$ cho $j = 4, 5, 6, 7$.
:::

Cách tiếp cận cache blocking SIMD "chia ô" hoạt động kém hơn một chút so với cách tiếp cận SIMD chuyển vị.
```bash
C               0.768672 seconds
registers:      0.277462 seconds
simd,naive:     0.416584 seconds
simd,transpose: 0.275622 seconds
simd,tiled:     0.356344 seconds
```

## DGEMM 10: Tối ưu hóa GCC

Cuối cùng, hãy biên dịch sử dụng các cờ tối ưu hóa `gcc` khác nhau. Trong @tab-dgemm-gcc-simd-vi, chúng ta có thể thấy rằng ngay cả với các tối ưu hóa `gcc` nhẹ như `-O1`, SIMD vượt trội hơn hẳn bất kỳ cách tiếp cận SISD nào.

:::{list-table} Thời gian chạy DGEMM SIMD (tính bằng giây) với các cờ tối ưu hóa khác nhau.
:header-rows: 1
:label: tab-dgemm-gcc-simd-vi

* - Chương trình
  - `-O0`
  - `-O1`
  - `-O2`
  - `-O3`
* - [DGEMM](#code-dgemm) (gốc)
  - 0.768672
  - 0.197168
  - 0.197538
  - 0.193889
* - [DGEMM với registers](#code-dgemm-reg)
  - 0.277462
  - 0.191474
  - 0.191921
  - 0.126439
* - [DGEMM, naive SIMD](#code-dgemm-simd-naive)
  - 0.416584
  - 0.048405
  - 0.049970
  - 0.049045
* - [DGEMM transpose SIMD](#code-dgemm-simd-transpose)
  - 0.275622
  - 0.031824
  - 0.032188
  - 0.031978
* - [DGEMM tile SIMD](#code-dgemm-simd-tile)
  - 0.356344
  - 0.033386
  - 0.035177
  - 0.037030
:::

Nói chung, hầu hết tốc độ tăng không đến từ việc thực hiện nhiều phép toán cùng lúc, mà thay vào đó là từ việc thực hiện **load/store bộ nhớ lớn** cùng lúc.

## Code DGEMM SIMD

Ba thuật toán được thảo luận trong phần này tận dụng các phần mở rộng SIMD của Intel. Bạn sẽ thấy trong code bên dưới rằng các lệnh SIMD được viết trong C dưới dạng [Intel Intrinsics](#sec-intrinsics-vi). Thêm nữa ở phần tiếp theo!


::::{tab-set}
:::{tab-item} DGEMM, SIMD naive
```{code} c
:linenos:
:label: code-dgemm-simd-naive-vi
:linenos:

matrix_d_t *dgemm_simd(matrix_d_t *A, matrix_d_t *B) {
  if (A->ncols!=B->nrows) return NULL; 
  matrix_d_t *C = init_mat_d(A->nrows, B->ncols);
  for (int i = 0; i < A->nrows; i++) {
    for (int j = 0; j < B->ncols; j+=4) { // 4 doubles at a time
            avx256_t v_C = avx_load(C->data + i*C->ncols +j);
            for (int k = 0; k < A->ncols; k++) {
                avx256_t s_A = avx_set_num(A->data[(i*A->ncols)+k]);
                avx256_t v_B = avx_load(B->data+k*B->ncols+j);
                // C_ij += a_ik * B_jk (for j = 0...3)
                v_C = avx_mul_add(s_A, v_B, v_C);
            }
            avx_store(C->data+i*C->ncols+j, v_C);
    }
  }
  return C;
}
```
:::
:::{tab-item} DGEMM, SIMD Transpose
```{code} c
:linenos:
:label: code-dgemm-simd-transpose-vi

matrix_d_t *dgemm_simd_transpose(matrix_d_t *A, matrix_d_t *B) {
  if (A->ncols!=B->nrows) return NULL;
  matrix_d_t *C = init_mat_d(A->nrows, B->ncols);
  matrix_d_t *B_T = transpose_mat_d(B);
  for (int i = 0; i < A->nrows; i++) {
    for (int j = 0; j < B->ncols; j++) {
      double *ptr_A = A->data+(i*A->ncols);
      double *ptr_B_T = B_T->data+(j*B_T->ncols);
      int k = 0;
  
            // 4 doubles at a time
            avx256_t v_C = avx_set_num(0);
            for (; k < A->ncols/4*4; k+= 4) {
                avx256_t v_A = avx_load(ptr_A+k);
                avx256_t v_B = avx_load(ptr_B_T+k);
                v_C = avx_mul_add(v_A, v_B, v_C);
            }
  
      double mem[4] __attribute__ ((aligned (64)));
            avx_store(mem, v_C);
            double sum = mem[0] + mem[1] + mem[2] + mem[3];

            // tail case
            for(; k < A->ncols; k++) {
                sum += ptr_A[k]*ptr_B_T[k];
            }
            C->data[i*C->ncols+j] = sum;
    }
  }
  free_mat_d(B_T);
  return C;
}
```
:::
:::{tab-item} DGEMM, SIMD Tiled
```{code} c
:linenos:
:label: code-dgemm-simd-tile-vi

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
matrix_d_t *dgemm_simd_block(matrix_d_t *A, matrix_d_t *B) {
  if (A->ncols!=B->nrows) return NULL;
  matrix_d_t *C = init_mat_d(A->nrows, B->ncols);
  for (int si = 0; si < A->nrows; si += BLOCKSIZE) {
    for (int sj = 0; sj < B->ncols; sj += BLOCKSIZE) {
            for (int sk = 0; sk < A->ncols; sk+= BLOCKSIZE) {
                matmul_simd_tile(si, sj, sk, A, B, C);
            }
    }
  }
  return C;
}
```
:::

:::{tab-item} DGEMM (gốc)

```{embed} #code-dgemm
```
:::

:::{tab-item} AVX intrinsics
```{code} c
:linenos:
:label: code-dgemm-avx-vi

typedef __m256d avx256_t;

// Loads 8 doubles at memory address A into a avx256_t
static inline avx256_t avx_load(double *A) {
  return _mm256_load_pd(A);
}

// Stores the avx256_t at SRC to DST. Each avx256_t element gets stored in a 
// different index of the array passed into DST.
static inline void avx_store(double *dst, avx256_t src) {
  _mm256_store_pd(dst, src);
}

// Creates a avx256_t where every element is equal to num
static inline avx256_t avx_set_num(double num) {
  return _mm256_set1_pd(num);
}

// A * B + C
static inline avx256_t avx_mul_add(avx256_t A, avx256_t B, avx256_t C) {
  return _mm256_fmadd_pd(A, B, C);
}
```
:::
::::
