---
title: "DGEMM: Nhân ma trận"
---

(sec-dgemm-vi)=
## Mục tiêu học tập

* Giải thích benchmark DGEMM: nhân ma trận theo thứ tự row-major.
* Giải thích tại sao C DGEMM chạy nhanh hơn Python DGEMM.
* Hiểu rằng trong thực tế, các implementation thư viện như NumPy DGEMM đủ nhanh vì chúng sử dụng các tối ưu hóa được mô tả trong chương này.

::::{note} 🎥 Video bài giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/_z_0l6FmnbU
:width: 100%
:title: "[CS61C FA20] Lecture 32.2 - Flynn Taxonomy, SIMD Instructions: Matrix Multiplication"
:::

::::

::::{note} 🎥 Video bài giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/V-uBL49SFK0
:width: 100%
:title: "[CS61C FA20] Lecture 32.6 - Flynn Taxonomy, SIMD Instructions: Matrix Multiply Example"
:::

::::

Làm thế nào chúng ta có thể bắt đầu đánh giá hiệu năng? Nhớ lại từ thảo luận của chúng ta về [iron law of processor performance](#sec-iron-law) rằng để đánh giá hiệu năng, chúng ta phải xác định một **program benchmark.** Trong vài bài giảng tiếp theo, chúng ta sẽ đánh giá các tối ưu hóa khác nhau của một benchmark cốt lõi cho nhiều tác vụ kỹ thuật, dữ liệu và xử lý hình ảnh ngày nay: **nhân ma trận.**

:::{figure} images/matmul-ml.png
:label: fig-matmul-ml-vi
:alt: "Sơ đồ nhân ma trận kiểu machine learning cho thấy các lớp tuần tự của mạng neural từ đầu vào đến đầu ra, trong đó ở mỗi lớp có trọng số đầu vào và nhân ma trận-ma trận hoặc ma trận-vector."
:width: 80%

Một ứng dụng machine learning được hiển thị. Có nhiều phép nhân ma trận-ma trận và ma trận-vector, ví dụ: trong mỗi lớp của mạng neural nhiều lớp. Nhân ma trận cũng là cốt lõi cho các tác vụ trong các lĩnh vực khác, ví dụ: lọc hình ảnh và giảm nhiễu.
:::

## Nhân ma trận

Nhân ma trận được định nghĩa là $C = AB$ cho các ma trận $A$, $B$, và $C$. Nếu $\mathbb{R}$ là tập hợp tất cả các số thực, kích thước của ba ma trận này là: $A \in \mathbb{R}^{n \times d}, B \in \mathbb{R}^{d \times m}, C \in \mathbb{R}^{n \times m}$.

Để tính mỗi phần tử của ma trận kết quả $C$, chúng ta lấy **tích vô hướng** của một hàng của $A$ và một cột của $B$. **Tích vô hướng** của hai vector là tổng của tích từng phần tử của hai vector. @fig-matmul-00-vi cho thấy cách chúng ta có thể tính phần tử hàng thứ không, cột thứ không của $C$, $C_{00}$, bằng cách nhân từng phần tử hàng thứ không (đánh số từ không) của $A$ và cột thứ không của $B$, sau đó cộng tất cả lại.

:::{figure} images/matmul-00.png
:label: fig-matmul-00-vi
:alt: "Minh họa với ba hình chữ nhật ma trận, bao gồm các hình vuông nhỏ hơn đại diện cho các phần tử riêng lẻ. Hình chữ nhật đầu tiên hiển thị ma trận A rộng với hàng 0 được đánh dấu. Ma trận giữa hiển thị ma trận B cao với cột 0 được đánh dấu. Ma trận kết quả bên phải là ma trận vuông với phần tử 0,0 được đánh dấu, mô tả cách tích vô hướng của hàng 0 của A và cột 0 của B tạo ra phần tử 0,0 của C."
:width: 60%

Tính $C_{00}$ bằng cách lấy tích vô hướng của hàng $0$ của $A$ và cột $0$ của $B$.
:::

Tương tự, để tính $C_{01}$, chúng ta có thể nhân từng phần tử hàng thứ không của $A$ và cột thứ nhất của $B$, sau đó cộng tất cả lại, như trong @fig-matmul-ij-vi.

:::{figure} images/matmul-ij.png
:label: fig-matmul-ij-vi
:alt: "Minh họa tổng quát việc tính Cij trong ma trận kết quả bằng tích vô hướng của hàng i của ma trận A với cột j của ma trận B. Hình ảnh một lần nữa hiển thị ba hình chữ nhật với hàng, cột và phần tử kết quả được đánh dấu để mô tả phép nhân ma trận."
:width: 60%

Tính $C_{ij}$ bằng cách lấy tích vô hướng của hàng $i$ của $A$ và cột $j$ của $B$.
:::

```c
// nhân ma trận cơ bản
void dgemm(int N, double **A, double **B, double **C) {
  for (int i = 0; i < N; i++) {
    for (int j = 0; j < N; j++) {
        // cho hàng i, cột j của C
        double sum = 0;
        for (int k = 0; k < size; k++) {
        sum += A[i][k] * B[k][j];
        }
        C[i][j] = sum;
    }
  }
}
```

Code trên giả định rằng ma trận được lưu trữ dưới dạng mảng hai chiều, nhưng điều này sẽ làm phức tạp phân tích bộ nhớ của chúng ta—đặc biệt liên quan đến spatial locality cho cache và memory hierarchy. Do đó, chúng ta mô tả implementation row-major order bên dưới, mà chúng ta sẽ sử dụng làm benchmark task.

## Code Benchmark DGEMM

Tác vụ nhân ma trận trên thường được gọi là DGEMM, viết tắt của **D**ouble-precision **GE**neral **M**atrix **M**ultiply (Nhân Ma trận Tổng quát Độ chính xác Kép).

Code sau đại diện cho các ma trận $A$, $B$, và $C$ dưới dạng các biến `A`, `B`, và `C`, tương ứng. Các giả định thêm:

* Được cấp phát trên heap;
* **Vuông** với kích thước $n \times n$; và
* Có các phần tử được lưu trong mảng `double`, theo **row-major order**.

(card-dgemm-vi)=
:::{card}
DGEMM: Nhân Ma trận Tổng quát Độ chính xác Kép
^^^

```{code} c
:linenos:
:label: code-dgemm-vi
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

@fig-dgemm-vi cho thấy vòng lặp trong cùng của [code DGEMM](#code-dgemm-vi) để tính $C_{ij}$, trong đó $i = j = 0$.

:::{figure} images/dgemm.png
:label: fig-dgemm-vi
:alt: "Sơ đồ ba ma trận hiển thị cấu trúc vòng lặp lồng nhau DGEMM và ánh xạ chỉ số trên các chiều i, j, và k. Nhân hàng 0 trong ma trận A với cột 0 của ma trận B tạo ra phần tử 0,0 trong ma trận C."
:width: 100%

DGEMM cho ma trận vuông $8 \times 8$ A và B. $C_{00}$ được tính là tích vô hướng của hàng `i = 0` của A và cột `j = 0` của B.
:::


### Kích thước ma trận

Sách giáo khoa P&H giả định rằng tất cả các ma trận đều vuông, trong đó `N` chỉ định cả kích thước hàng và cột. Đối với những người ít quen thuộc với nhân ma trận, việc giảm xuống một giá trị này có thể khiến khó hình dung phép nhân ma trận, ngay cả khi nó làm cho code đơn giản hơn.

Cho mục đích demo khóa học, chúng ta sẽ giả định DGEMM hoạt động trên một struct lưu trữ kích thước hàng và cột cùng với dữ liệu ma trận của chúng ta, như được hiển thị [bên dưới](#card-dgemm-helper-vi). Tất cả các ma trận là **con trỏ** đến các **struct được cấp phát trên heap**; chúng được cấp phát và giải phóng với `init_mat_d` và `free_mat_d`.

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

:::{table} Kích thước nhân ma trận với struct `matrix_d_t`.

| Ma trận | Khai báo C | Hàng | Cột |
| :-- | :-- | :-- | :-- |
| $A$ | `matrix_d_t *A;` | `A->nrows` hoặc $n$ | `A->ncols` hoặc $d$ |
| $B$ | `matrix_d_t *B;` | `B->nrows` hoặc $d$ | `B->ncols` hoặc $m$|
| $C$ | `matrix_d_t *C;` | `C->nrows` hoặc $n$ | `C->ncols` hoặc $m$|
:::

Từ giờ trở đi, chúng ta sẽ sử dụng cú pháp này, nhưng tất cả các benchmark thời gian và tối ưu hóa tiếp theo sẽ giả định rằng tất cả các ma trận đều vuông, tức là $n = d = m$. Chúng ta sẽ tiếp tục giả định $n$ **lũy thừa của hai** (hoặc ít nhất là bội số của 4). Chúng ta sẽ kiểm tra:

* $512 \times 512$
* $1024 \times 1024$
* $2048 \times 2048$
* v.v.

Trong thực tế, kích thước ma trận được truyền dưới dạng tham số để tránh `struct` và giữ indirection ở mức tối thiểu. Chúng ta có thể sẽ xem xét lại và viết lại benchmark này trong các học kỳ tương lai để đo hiệu năng rõ ràng hơn.

### Row-major order

Giả sử các ma trận $A$, $B$, và $C$ được lưu trữ dưới dạng `A`, `B`, và `C`. Trong code, các ma trận này được lưu trữ dưới dạng mảng các mảng `double`. Theo quy ước, các mảng này lưu trữ các phần tử ma trận theo **row-major order**.[^col-major-vi]

[^col-major-vi]: Quy ước **row-major order** được sử dụng trong C và Python (ví dụ: NumPy), mặc dù quy ước **column-major order** tồn tại trong các ngôn ngữ khác (ví dụ: FORTRAN). Một lý do là trong C, `A[i][j]` hầu như chắc chắn ngụ ý row-major order vì nó có thể được viết lại thành `(A[i])[j]`, trong đó `A[i]` là một hàng. Đọc thêm trên [Wikipedia](https://en.wikipedia.org/wiki/Row-_and_column-major_order).

Trong @fig-matmul-row-major-vi, mỗi phần tử của `A[i]` là hàng thứ $i$ của ma trận $A$; hơn nữa, phần tử thứ không của hàng thứ $i+1$ ngay sau phần tử cuối cùng của hàng thứ $i$, như được hiển thị trong @fig-matmul-row-major-vi.

:::{figure} images/matmul-row-major.png
:label: fig-matmul-row-major-vi
:alt: "Minh họa bố cục bộ nhớ ma trận hiển thị thứ tự lưu trữ row-major cho các ma trận A, B, và C trong bộ nhớ. Hình chữ nhật trên hiển thị ma trận Nx8 rộng với các phần tử được đánh số từ 1 đến 16. Hình chữ nhật dưới hiển thị Nx8 phần tử của ma trận được bố trí trong không gian liên tục trong bộ nhớ nơi ma trận được lưu trữ."

Giả sử tất cả các ma trận được lưu trữ theo **row-major order**.
:::

Chúng ta xem lại vòng lặp trong của [code benchmark DGEMM](#code-dgemm-vi). Chuyển đổi giữa hai tab để xem cách tính $C_{ij}$, phần tử của $C$ ở hàng `i` và cột `j` nếu chúng ta giả định tất cả các ma trận được lưu trữ theo row-major order.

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

:::{tab-item} 2-D
```{code} c
double sum = 0;
for (int k = 0; k < size; k++) {
sum += A[i][k] * B[k][j];
}
C[i][j] = sum;
```
:::
::::

:::{note} Hiển thị giải thích
:class: dropdown

* Hàng `i`, cột `k` của $A$: Đầu tiên tìm địa chỉ của hàng thứ `i` tại `A->data + i*A->ncols`. Sau đó, tăng thêm `k` phần tử để lấy địa chỉ của phần tử thứ `k` trong hàng này.
* Hàng `k`, Cột `j` của $B$: Đầu tiên tìm địa chỉ của hàng thứ `k` tại `B->data + k*B->ncols`. Sau đó, tăng thêm `j` phần tử để lấy địa chỉ của phần tử thứ `j` trong hàng này.
* Hàng `i`, Cột `j` của $C$: Đầu tiên tìm địa chỉ của hàng thứ `i` tại `C->data + i*C->ncols`. Sau đó, tăng thêm `j` phần tử để lấy địa chỉ của phần tử thứ `j` trong hàng này.
:::
