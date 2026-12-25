---
title: 'DGEMM: Nhân ma trận'
---

(sec-dgemm-vi)=
## Mục tiêu học tập

- Hiểu benchmark DGEMM: nhân ma trận theo thứ tự row-major.
- Giải thích tại sao DGEMM viết bằng C chạy nhanh hơn Python.
- Hiểu rằng các thư viện như NumPy đủ nhanh vì chúng sử dụng các tối ưu hóa được mô tả trong chương này.

::::{note .dropdown} 🎥 Video bài giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 32.2 - Flynn Taxonomy, SIMD Instructions: Matrix Multiplication\""} https://www.youtube.com/embed/_z_0l6FmnbU
:::
::::

::::{note .dropdown} 🎥 Video bài giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 32.6 - Flynn Taxonomy, SIMD Instructions: Matrix Multiply Example\""} https://www.youtube.com/embed/V-uBL49SFK0
:::
::::

Làm sao đánh giá hiệu năng? Nhớ lại từ [iron law of processor performance](#sec-iron-law) rằng để đánh giá hiệu năng, ta cần xác định một **benchmark**. Trong các bài tiếp theo, ta sẽ đánh giá các tối ưu hóa của một benchmark cốt lõi cho nhiều tác vụ kỹ thuật, dữ liệu và xử lý hình ảnh ngày nay: **nhân ma trận**.

:::{figure #fig-matmul-ml-vi width="80%" alt="\"Sơ đồ nhân ma trận trong machine learning: các lớp tuần tự của neural network từ input đến output, mỗi lớp có trọng số và phép nhân ma trận-ma trận hoặc ma trận-vector.\""} images/matmul-ml.png
Một ứng dụng machine learning. Có nhiều phép nhân ma trận-ma trận và ma trận-vector, ví dụ trong mỗi lớp của neural network nhiều lớp. Nhân ma trận cũng là cốt lõi cho các tác vụ khác như lọc hình ảnh và giảm nhiễu.
:::

## Nhân ma trận

Nhân ma trận được định nghĩa là $ C = AB $ với các ma trận $ A $, $ B $, và $ C $. Nếu $ \mathbb{R} $ là tập số thực, kích thước của ba ma trận là: $ A \in \mathbb{R}^{n \times d}, B \in \mathbb{R}^{d \times m}, C \in \mathbb{R}^{n \times m} $.

Để tính mỗi phần tử của ma trận kết quả $ C $, ta lấy **tích vô hướng (dot product)** của một hàng của $ A $ và một cột của $ B $. **Tích vô hướng** của hai vector là tổng các tích từng phần tử tương ứng. @fig-matmul-00-vi minh họa cách tính phần tử $ C_{00} $ bằng cách nhân từng phần tử của hàng 0 của $ A $ với cột 0 của $ B $, rồi cộng tất cả.

:::{figure #fig-matmul-00-vi width="60%" alt="\"Minh họa ba ma trận: A với hàng 0 được đánh dấu, B với cột 0 được đánh dấu, và C với phần tử 0,0 được đánh dấu. Tích vô hướng của hàng 0 của A và cột 0 của B tạo ra C[0,0].\""} images/matmul-00.png
Tính $ C_{00} $ bằng tích vô hướng của hàng $ 0 $ của $ A $ và cột $ 0 $ của $ B $.
:::

Tương tự, để tính $ C_{01} $, ta nhân từng phần tử của hàng 0 của $ A $ với cột 1 của $ B $, rồi cộng lại (@fig-matmul-ij-vi).

:::{figure #fig-matmul-ij-vi width="60%" alt="\"Minh họa tổng quát việc tính Cij: tích vô hướng của hàng i của A với cột j của B.\""} images/matmul-ij.png
Tính $ C_{ij} $ bằng tích vô hướng của hàng $ i $ của $ A $ và cột $ j $ của $ B $.
:::

```c
// nhân ma trận cơ bản
void dgemm(int N, double **A, double **B, double **C) {
  for (int i = 0; i < N; i++) {
    for (int j = 0; j < N; j++) {
        // tính phần tử hàng i, cột j của C
        double sum = 0;
        for (int k = 0; k < size; k++) {
        sum += A[i][k] * B[k][j];
        }
        C[i][j] = sum;
    }
  }
}
```

Code trên giả định ma trận được lưu dưới dạng mảng 2 chiều, nhưng điều này làm phức tạp phân tích bộ nhớ — đặc biệt về spatial locality cho cache và memory hierarchy. Vì vậy, ta sẽ dùng implementation row-major order bên dưới làm benchmark.

## Code Benchmark DGEMM

Tác vụ nhân ma trận này thường được gọi là DGEMM, viết tắt của **D**ouble-precision **GE**neral **M**atrix **M**ultiply (Nhân Ma trận Tổng quát Độ chính xác Kép).

Code sau đại diện cho các ma trận $ A $, $ B $, và $ C $ dưới dạng biến `A`, `B`, và `C`. Các giả định:

- Được cấp phát trên heap;
- **Vuông** với kích thước $ n \times n $; và
- Các phần tử được lưu trong mảng `double`, theo **row-major order**.

(card-dgemm-vi)=
:::{card}
DGEMM: Nhân Ma trận Tổng quát Độ chính xác Kép
^^^

```{code #code-dgemm-vi} c
:linenos:
matrix_d_t *dgemm(matrix_d_t *A, matrix_d_t *B) {
  if (A->ncols != B->nrows) return NULL;
  matrix_d_t *C = init_mat_d(A->nrows, B->ncols);
    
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

@fig-dgemm-vi minh họa vòng lặp trong cùng của [code DGEMM](#code-dgemm-vi) để tính $ C_{ij} $ với $ i = j = 0 $.

:::{figure #fig-dgemm-vi width="100%" alt="\"Sơ đồ ba ma trận hiển thị cấu trúc vòng lặp lồng nhau DGEMM và ánh xạ chỉ số i, j, k. Nhân hàng 0 của A với cột 0 của B tạo ra phần tử 0,0 của C.\""} images/dgemm.png
DGEMM cho ma trận vuông $8 \times 8$ A và B. $C\_{00}\$ được tính là tích vô hướng của hàng `i = 0` của A và cột `j = 0` của B.
:::

### Kích thước ma trận

Sách P\&H giả định tất cả ma trận đều vuông, với `N` là cả số hàng và số cột. Với người ít quen nhân ma trận, việc giảm còn một giá trị có thể khiến khó hình dung, dù nó làm code đơn giản hơn.

Cho mục đích demo, ta sẽ dùng struct lưu trữ kích thước hàng và cột cùng với dữ liệu, như [bên dưới](#card-dgemm-helper-vi). Tất cả ma trận là **con trỏ** đến **struct được cấp phát trên heap**; chúng được cấp phát và giải phóng với `init_mat_d` và `free_mat_d`.

(card-dgemm-helper-vi)=
:::{card}
DGEMM Helpers
^^^

```{code} c
:linenos:
typedef struct {
    int nrows; 
    int ncols;
  double* data;
} matrix_d_t;
            
matrix_d_t *init_mat_d(int nrows, int ncols);
matrix_d_t *load_mat_d(FILE* f);
void print_mat_d(matrix_d_t *mat);
void free_mat_d(matrix_d_t *mat);
```
:::

:::{table} Kích thước ma trận với struct `matrix_d_t`.
| Ma trận | Khai báo C       | Hàng                  | Cột                   |
| :------ | :--------------- | :-------------------- | :-------------------- |
| $ A $   | `matrix_d_t *A;` | `A->nrows` hoặc $ n $ | `A->ncols` hoặc $ d $ |
| $ B $   | `matrix_d_t *B;` | `B->nrows` hoặc $ d $ | `B->ncols` hoặc $ m $ |
| $ C $   | `matrix_d_t *C;` | `C->nrows` hoặc $ n $ | `C->ncols` hoặc $ m $ |
:::

Từ giờ, ta sẽ dùng cú pháp này, nhưng tất cả benchmark thời gian sẽ giả định ma trận vuông, tức $ n = d = m $. Ta cũng giả định $ n $ là **lũy thừa của 2** (hoặc ít nhất là bội của 4). Ta sẽ kiểm tra:

- $512 \times 512\$
- $1024 \times 1024\$
- $2048 \times 2048\$
- v.v.

Trong thực tế, kích thước ma trận được truyền dưới dạng tham số để tránh `struct` và giảm indirection. Ta có thể sẽ viết lại benchmark này trong các học kỳ tương lai để đo hiệu năng rõ ràng hơn.

### Row-major Order

Giả sử các ma trận $ A $, $ B $, và $ C $ được lưu dưới dạng `A`, `B`, và `C`. Trong code, các ma trận được lưu dưới dạng mảng các số `double`. Theo quy ước, các mảng này lưu phần tử theo **row-major order**.[^col-major-vi]

[^col-major-vi]: Quy ước **row-major order** được dùng trong C và Python (NumPy), còn **column-major order** được dùng trong các ngôn ngữ khác (FORTRAN). Lý do là trong C, `A[i][j]` ngụ ý row-major order vì có thể viết thành `(A[i])[j]`, trong đó `A[i]` là một hàng. Xem thêm trên [Wikipedia](https://en.wikipedia.org/wiki/Row-_and_column-major_order).

Trong @fig-matmul-row-major-vi, mỗi phần tử `A[i]` là hàng thứ $ i $ của ma trận $ A $; hơn nữa, phần tử đầu tiên của hàng $ i+1 $ nằm ngay sau phần tử cuối cùng của hàng $ i $.

:::{figure #fig-matmul-row-major-vi alt="\"Minh họa bố cục bộ nhớ ma trận theo row-major order. Ma trận Nx8 với các phần tử 1-16 được bố trí liên tục trong bộ nhớ theo hàng.\""} images/matmul-row-major.png
Giả sử tất cả ma trận được lưu theo **row-major order**.
:::

Xem lại vòng lặp trong của [code benchmark DGEMM](#code-dgemm-vi). Chuyển đổi giữa hai tab để xem cách tính $ C_{ij} $ (phần tử ở hàng `i` và cột `j`) khi ma trận được lưu theo row-major order.

::::{tab-set}
:::{tab-item} Row-major
```{code} c
double sum = 0; 
for (int k = 0; k < A->ncols; k++) {
  sum += A->data[i*A->ncols+k]*B->data[k*B->ncols+j];
}
C->data[i*C->ncols+j] = sum;
```
:::

:::{tab-item} Mảng 2 chiều
```{code} c
double sum = 0;
for (int k = 0; k < size; k++) {
sum += A[i][k] * B[k][j];
}
C[i][j] = sum;
```
:::
::::

:::{note .dropdown} Giải thích chi tiết
- Phần tử hàng `i`, cột `k` của $ A $: Tìm địa chỉ hàng thứ `i` tại `A->data + i*A->ncols`. Rồi cộng thêm `k` để lấy địa chỉ phần tử thứ `k` trong hàng này.
- Phần tử hàng `k`, cột `j` của $ B $: Tìm địa chỉ hàng thứ `k` tại `B->data + k*B->ncols`. Rồi cộng thêm `j` để lấy địa chỉ phần tử thứ `j` trong hàng này.
- Phần tử hàng `i`, cột `j` của $ C $: Tìm địa chỉ hàng thứ `i` tại `C->data + i*C->ncols`. Rồi cộng thêm `j` để lấy địa chỉ phần tử thứ `j` trong hàng này.
:::
