---
title: OpenMP
---

(sec-openmp-vi)=
## Mục Tiêu Học Tập

- Định nghĩa một OpenMP thread.
- Viết code C tận dụng song song hóa OpenMP với pragma `#pragma omp parallel`.
- Viết code C tận dụng worksharing vòng lặp for của OpenMP với pragma `#pragma omp parallel for`. Giải thích worksharing có nghĩa là gì.

::::{note .dropdown} 🎥 Video Bài Giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 34.2 - Thread-Level Parallelism II: OpenMP\""} https://www.youtube.com/embed/--GhW3gvalE
:::
::::

::::{note .dropdown} 🎥 Video Bài Giảng
:::{iframe width="100%" title="\"[CS61C FA20] Lecture 34.1 - Thread-Level Parallelism II: Parallel Programming Languages\""} https://www.youtube.com/embed/vyTwKNWKpLw
:::
::::

**OpenMP** viết tắt của "Open Multi-Processing" và là một API[^api] với các extension ngôn ngữ cho C, C++, và Fortran. OpenMP cho phép **song song bộ nhớ chia sẻ đa luồng** với [mô hình fork-join](#fig-fork-join-vi).

[^api]: Application Programming Interface

OpenMP là một API di động, chuẩn hóa được hỗ trợ trên nhiều compiler, bao gồm GCC. Chúng ta có thể viết các chương trình song song trong code cấp cao sau đó biên dịch dễ dàng:

- Include thư viện `<omp.h>` trong code C của bạn: `#include <omp.h>`
- Cung cấp một flag bổ sung cho compiler `gcc`: `gcc -fopenmp foo.c`

Trong C, OpenMP sử dụng các chỉ thị compiler gọi là **pragma**. Pragma là một [cơ chế tiền xử lý C](#sec-preprocessor) được cung cấp để mở rộng ngôn ngữ.[^pragmas] OpenMP sử dụng cơ chế này vì các compiler không nhận ra một pragma được cho là bỏ qua chúng, có nghĩa là code C với các pragma OpenMP được nhúng vẫn có thể biên dịch và chạy được trên máy tính tuần tự.

[^pragmas]: Các pragma thường được triển khai không được đề cập trong khóa học này: đóng gói cấu trúc, alias symbol, chế độ ngoại lệ dấu phẩy động.

## OpenMP Hello World

:::{card}
Chương trình C OpenMP: `hello_world.c`
^^^

```{code #code-hello-world-openmp-vi} c
:linenos:
#include <stdio.h>
#include <omp.h>
int main() {
  /* Fork team of threads with private variable tid */
  #pragma omp parallel
  {
    int tid = omp_get_thread_num(); /* get thread id */
    printf("Hello World from thread = %d\n", tid);
    /* Only main thread does this */
    if (tid == 0) {
      printf("Number of threads = %d\n",
             omp_get_num_threads());
    }
  } /* All threads join main and terminate */
  return 0;
}
```

Output:

```{code} bash
$ ./hello_world
Hello World from thread = 0
Number of threads = 12
Hello World from thread = 2
Hello World from thread = 7
Hello World from thread = 1
Hello World from thread = 9
Hello World from thread = 5
Hello World from thread = 8
Hello World from thread = 3
Hello World from thread = 11
Hello World from thread = 10
Hello World from thread = 4
Hello World from thread = 6
```
:::

Trong code trên, main thread fork thành một nhóm các subthread song song. Mỗi subthread thực thi vùng song song (được phân định bởi chỉ thị `parallel`) đồng thời, trước khi điều khiển trở về main thread.

## Các Cấu Trúc OpenMP

### Vùng song song

Một **vùng song song** (parallel region) là một đoạn code được thực thi song song và được phân định bởi cấu trúc `parallel`. Trong [code trên](#code-hello-world-openmp-vi), vùng song song trải dài từ Dòng 6 đến 14.

### OpenMP Thread

OpenMP tạo ra nhiều **software thread** như được chỉ định trong biến môi trường `OMP_NUM_THREADS`. Trong quá trình thực thi, mỗi OpenMP (software) thread được ghép kênh vào các hardware thread có sẵn.

Để chỉ định số lượng thread, sử dụng `omp_set_num_threads(x);` bên ngoài vùng song song. Nếu không, theo mặc định, số lượng OpenMP thread được đặt thành số lượng hardware thread tối đa trên máy. Chúng ta đã thấy [trước đó](#code-hive-lscpu-vi) rằng các máy hive của khóa học có 12 hardware thread.

:::{table #tab-openmp-threads-vi} OpenMP Software Thread
| OpenMP Intrinsic                  | Mô tả                        |
| :-------------------------------- | :--------------------------- |
| `omp_set_num_threads(x);`         | Đặt số lượng thread thành x. |
| `num_th = omp_get_num_threads();` | Lấy số lượng thread.         |
| `tid = omp_get_thread_num();`     | Lấy số ID Thread.            |
:::

Chắc chắn có thể chỉ định nhiều OpenMP thread hơn hardware thread. Có thể có các tác vụ đồng thời khác chạy trên cùng một máy. Nếu các vùng song song OpenMP của bạn có I/O hoặc truy cập bộ nhớ đáng kể, ghép kênh là điều không thể tránh khỏi. Hãy cẩn thận với quá nhiều context switching trên máy chia sẻ: trong giờ cao điểm, đo thời gian các chương trình OpenMP có thể vô tình đo khối lượng công việc máy chia sẻ, chứ không phải mục tiêu benchmark. Đọc thêm về đo thời gian OpenMP khi chúng ta xây dựng [benchmark DGEMM OpenMP](#sec-dgemm-benchmark-mimd-vi)

### Biến Shared và Private

OpenMP có cả biến shared và private.

- **Biến shared**, nơi tất cả các thread đọc/ghi cùng một biến. Biến shared là những biến được khai báo bên ngoài vùng song song, biến được cấp phát trên heap, và biến static.
- **Biến private**, nơi mỗi thread có bản sao riêng của biến. Biến private là những biến được khai báo bên trong vùng song song; chúng sẽ được cấp phát vào stack frame riêng của thread (xem lại trạng thái thread trong [phần này](#sec-thread-state-vi)).

```{code} c
int var1, var2;
char *var3 = malloc(…);
#pragma omp parallel private(var2)
{
  int var4;
  // var1 shared (default)
  // var2 private
  // var3 shared (heap)
  // var4 private (thread's stack)
  …
}
```

(sec-openmp-for-vi)=
## Worksharing OpenMP với `for`

Trong [ví dụ hello world](#code-hello-world-openmp-vi) của chúng ta, công việc vùng song song được nhân bản trên tất cả các OpenMP thread. Trong thực tế, chúng ta có thể muốn viết các chương trình đa luồng cho **worksharing**, nơi chúng ta _chia/phân vùng_ và _phân phối_ công việc qua các OpenMP thread.

Cấu trúc OpenMP `for` có thể được liên kết với vòng lặp `for` của vùng song song bên trong một vùng song song. Với cấu trúc này, hệ thống thời gian chạy xác định chunk nào của các lần lặp vòng lặp để gán cho mỗi thread. Ở mức cao, code

```{code} c
#include <omp.h>

omp_set_num_threads(4);
#pragma omp parallel for
for (int i=0; i<100; i++) { 
    ...
}
```

sẽ tạo ra bốn subthread:

1. `for (int i=0; i<25; i++) { … }`
2. `for (int i=25; i<50; i++) { … }`
3. `for (int i=50; i<75; i++) { … }`
4. `for (int i=75; i<100; i++) { … }`

Ví dụ trên về chỉ thị `#pragma omp parallel for` là đủ cho hầu hết các khối lượng công việc trong lớp này. Với những ai tò mò, có hai chỉ thị đang hoạt động:

- `#pragma omp parallel` khai báo một vùng song song
- `#pragma omp for` khai báo một vòng lặp for worksharing bên trong một vùng song song

Nếu một vùng song song là một vòng lặp `for` khổng lồ, chúng ta có thể kết hợp hai khai báo với `#pragma omp parallel for`. Với những ai tò mò, hãy xem [ví dụ liên quan](#sec-openmp-for-ex-vi).

## Ngoài OpenMP

Không có giải pháp phổ quát cho lập trình song song. OpenMP giả định một mô hình fork-join, mặc dù các mô hình khác nhau cần thiết cho các ứng dụng khác nhau. @tab-tlp-pros-cons-vi liệt kê các lợi ích của mô hình lập trình song song OpenMP.

:::{table #tab-tlp-pros-cons-vi} Song song mức thread với OpenMP: ưu và nhược điểm.
| Giả định                                                                                                     | Ưu điểm                                                                                  | Nhược điểm                                                                                                       |
| :----------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| Thread là một mô hình lập trình tường minh với toàn quyền kiểm soát của lập trình viên đối với song song hóa | - Các chỉ thị compiler đơn giản và dễ sử dụng <br/> - Code tuần tự cũ không cần viết lại | - Compiler phải hỗ trợ OpenMP (ví dụ: gcc 4.2)<br/> - Định luật Amdahl sẽ bắt bạn sau không quá nhiều core       |
| Nhiều thread hoạt động trong môi trường bộ nhớ chia sẻ.                                                      | - Giảm yêu cầu bộ nhớ<br/>- Lập trình viên không cần lo lắng (nhiều) về vị trí dữ liệu   | - Code chỉ có thể chạy trong môi trường bộ nhớ chia sẻ<br/> - Đồng bộ hóa việc sử dụng tài nguyên chia sẻ là khó |
:::

Nhu cầu lập trình song song có thể rất cụ thể theo vấn đề—tính toán khoa học, học máy, web server, ứng dụng nặng I/O, v.v. Do đó, các mô hình khác—ví dụ: truyền thông điệp cho song song mức tiến trình, với các tác vụ độc lập đồng thời—có thể cần thiết.

:::{note .dropdown} Hiển thị một số ngôn ngữ lập trình song song
- ActorScript
- Ada
- Afnix
- Alef
- Alice
- APL
- Axum
- Chapel
- Cilk
- Clean
- Clojure
- Concurrent C
- Concurrent Haskell
- Concurrent ML
- Concurrent Pascal
- CUDA
- Curry
- E
- Eiffel
- Erlang
- Fortran 90
- Go
- Io
- Janus
- Java
- JoCaml
- Join
- Joule
- Joyce
- LabVIEW
- Limbo
- Linda
- Modula-3
- MultiLisp
- Occam
- occam-π
- Orc
- Oz
- Pict
- Reia
- SALSA
- Scala
- SISAL
- SR
- Stackless Python
- SuperPascal
- VHDL
- XC
:::
