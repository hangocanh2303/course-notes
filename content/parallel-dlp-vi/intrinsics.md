---
title: "Intel Intrinsics"
---

(sec-intrinsics-vi)=
## Mục tiêu học tập

* Hiểu cách Intel Intrinsics mở rộng các ISA SIMD của Intel trong ngôn ngữ C cấp cao.
* Viết code C tận dụng Intel Intrinsics.
* Cho một Intel intrinsic, diễn giải độ rộng thanh ghi và (nếu có) kiểu dữ liệu đóng gói.

::::{note} 🎥 Video bài giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/MHIrM4VFzBk
:width: 100%
:title: "[CS61C FA20] Lecture 32.5 - Flynn Taxonomy, SIMD Instructions: SIMD Array Processing"
:::

::::

Chúng ta đã thảo luận [trước đó](#sec-simd-intel-isa-vi) rằng các kiến trúc tập lệnh (ISA) SIMD của Intel là **phần mở rộng** của kiến trúc Intel x86/x87 cơ bản. Các ISA chỉ định **các lệnh assembly**. Trong phần này, chúng ta thảo luận ở mức cao về định dạng lệnh assembly, sau đó tập trung hơn vào cách gọi các lệnh assembly này từ chương trình C cấp cao của chúng ta bằng **Intel Intrinsics**.

## Intel ISA, tiếp tục

Các lệnh SIMD hoạt động như phần mở rộng của một tập lệnh cơ bản, với các hệ thống khác nhau hỗ trợ các lệnh SIMD khác nhau.

### Các thanh ghi SIMD của Intel

Các thanh ghi "rộng" mà các kiến trúc SIMD của Intel sử dụng là riêng biệt với các thanh ghi mục đích chung và dấu phẩy động được sử dụng trong x86/x87. Ví dụ, phần mở rộng SSE2 có các thanh ghi 128-bit. Như được hiển thị trong @fig-intel-simd-regs-vi, các thanh ghi 128-bit rộng này có thể được diễn giải như các giá trị được **đóng gói** theo nhiều cách khác nhau: hai word 64-bit, bốn word 32-bit, v.v.

:::{figure} images/intel-simd-regs.png
:label: fig-intel-simd-regs-vi
:width: 100%
:alt: "Hình so sánh cách các bit thanh ghi vật lý giống nhau có thể được diễn giải dưới SSE so với AVX. Hình trên: các lane XMM 128-bit được minh họa như các hình chữ nhật xếp chồng liệt kê các cách đóng gói như bốn float độ chính xác đơn, hai double, mười sáu byte, tám word 16-bit, bốn doubleword 32-bit, hai quadword 64-bit, hoặc một khối 128-bit. Hình dưới: các lane YMM 256-bit hiển thị tám float hoặc bốn double được đóng gói cạnh nhau. Các nhãn chỉ ra độ rộng bit cho mỗi lane để người đọc có thể ánh xạ các kiểu intrinsic đến các hình thanh ghi."

Các thanh ghi Intel SSE/AVX-128 128-bit rộng và các thanh ghi AVX 256-bit rộng đóng gói các số lượng kiểu dữ liệu khác nhau. Trên các kiến trúc Intel, word là 16-bit, nên dấu phẩy động độ chính xác đơn là double-word (32bit) và dấu phẩy động độ chính xác kép là quadword (64-bit).
:::

Như một lưu ý phụ, các thanh ghi từ các phần mở rộng cũ hoạt động trên các bit thấp hơn của các phần mở rộng hiện đại, như được hiển thị trong @fig-intel-simd-regs-compatible-vi.

:::{figure} images/intel-simd-regs-compatible.png
:label: fig-intel-simd-regs-compatible-vi
:width: 50%
:alt: "Sơ đồ tương thích cho các thanh ghi AVX YMM so với các thanh ghi XMM cũ. Nền trước: ba khối thanh ghi YMM rộng (dấu chấm ngụ ý một file thanh ghi vật lý lớn hơn) mỗi khối trải dài 256 bit. Nền sau: các lớp phủ XMM nửa rộng mờ chỉ chiếm 128 bit thấp của mỗi YMM, cho thấy các lệnh SSE vẫn nhắm vào các lane thấp hơn trong khi các lệnh AVX có thể sử dụng toàn bộ độ rộng. Mũi tên hoặc bóng làm rõ mối quan hệ bí danh giữa các tên XMM và YMM."

Các thanh ghi YMM 256-bit rộng của AVX. Các lệnh SSE cũ (sử dụng các thanh ghi XMM) vẫn có thể được sử dụng để hoạt động trên 128 bit thấp hơn của các thanh ghi YMM.
:::

### Các lệnh Assembly SIMD của Intel

Các lệnh assembly, ví dụ trong SSE, hoạt động trên các thanh ghi SSE. Mở rộng code bên dưới để xem ví dụ về các lệnh assembly phần mở rộng SSE.

:::{note} SSE: Cộng các giá trị dấu phẩy động độ chính xác đơn
:class: dropdown

Phép tính cần thực hiện:

```{code} c
// pseudocode
vec_res.x = v1.x + v2.x;
vec_res.y = v1.y + v2.y;
vec_res.z = v1.z + v2.z;
vec_res.w = v1.w + v2.w;
```

Chuỗi lệnh SSE:

```{code} bash
# v1.w | v1.z | v1.y | v1.x -> xmm0
movaps  address-of-v1, %xmm0 

# v1.w+v2.w | v1.z+v2.z | v1.y+v2.y | v1.x+v2.x -> xmm0
addps   address-of-v2, %xmm0  

movaps  %xmm0, address-of-vec_res
```
:::

Chúng ta sẽ không thảo luận nhiều về các lệnh assembly Intel trong khóa học này. Thay vào đó, vì chúng ta tận dụng trình biên dịch như `gcc` để dịch C thành assembly, chúng ta sẽ trực tiếp viết các lệnh như vậy vào chương trình C cấp cao của chúng ta bằng **Intel intrinsics**.

### Nhận xét cuối cùng

RISC-V không có thư viện vector chuẩn, nên chúng ta đang sử dụng các toán tử phần mở rộng SIMD của x86 trên các máy hive của khóa học.
Trong thực tế, điều này không quan trọng lắm vì cú pháp số học hoạt động tương tự như RISC-V.

Một số lưu ý:

* Vẫn chỉ có một PC, nên chúng ta không thể vectorize các lệnh branch hoặc jump.
* Vì chúng ta chỉ có các lệnh hạn chế có sẵn, chúng ta không thể thực hiện các phép toán khác nhau trên các thành phần vector.
* Danh sách lớn nhất của các kiến trúc SIMD đến từ việc load và store hiệu quả (mặc dù tất nhiên có những hiệu quả nhỏ từ việc thực hiện các phép toán số học song song). Tuy nhiên, với các thanh ghi SIMD, chúng ta chỉ có thể dễ dàng load/store đến/từ bộ nhớ **các khối liền kề** của bộ nhớ.[^vector-vs-simd]
* Mỗi lệnh cần mạch riêng của nó, nên chúng ta bị giới hạn ở tập lệnh đi kèm với CPU. Các thanh ghi lớn đòi hỏi lượng mạch đáng kể, nên chúng đắt để triển khai, và thường có cycles/instruction cao hơn các lệnh chuẩn.

[^vector-vs-simd]: Một lần nữa, các kiến trúc vector không phải là kiến trúc SIMD, mặc dù các kiến trúc SIMD triển khai một số phép toán vector. Một lần nữa, một điểm khác biệt lớn là các phép toán SIMD bị giới hạn ở truy cập bộ nhớ liên tiếp, trong khi các phép toán kiến trúc vector thì không.

## Intel Intrinsics

**Intel Intrinsics** là các hàm và thủ tục C cung cấp quyền truy cập vào ngôn ngữ assembly.
Với intrinsics, chúng ta có thể lập trình sử dụng các lệnh assembly một cách gián tiếp. Có sự tương ứng một-một giữa một Intel intrinsic cho trước và một lệnh assembly phần mở rộng SIMD của Intel (ví dụ: SSE, AVX).

### Khai báo biến

C có các biến có kiểu (trái ngược với assembly, chỉ có các thanh ghi phần cứng lưu trữ bit). Để sử dụng Intel intrinsics, chúng ta phải khai báo các thanh ghi như các biến C của một kiểu biến Intel intrinsic cụ thể.

:::{figure} images/intrinsic-reg.png
:label: fig-intrinsic-reg-vi
:width: 90%
:alt: "Dải thanh ghi có chú thích cho một biến Intel intrinsic được khai báo như __m256d. Một thanh ngang được chia thành bốn khe có độ rộng bằng nhau được đánh nhãn X3 xuống X0 từ trái sang phải, mỗi khe đại diện cho một lane độ chính xác kép bên trong một thanh ghi AVX 256-bit. Chú thích liên kết hình vẽ với kiểu C intrinsic đóng gói bốn double cho số học vectorized."

Trong họ phần mở rộng Intel AVX, các thanh ghi có độ rộng 256-bit. Khai báo Intel intrinsic tương ứng `__m256d reg;` chỉ ra rằng `reg` là một thanh ghi AVX 256-bit rộng đóng gói bốn giá trị dấu phẩy động độ chính xác kép.
:::

:::{table} Các kiểu dữ liệu Intel Intrinsic.
:label: tab-intrinsics-types-vi
| Kiểu | Họ Intel Intrinsic | Mô tả |
| :--- | :--- | :-- |
| `__m256` | AVX | Thanh ghi 256 bit để lưu trữ float |
| `__m256d` | AVX | Thanh ghi 256 bit để lưu trữ double |
| `__m256i` | AVX | Thanh ghi 256 bit để lưu trữ số nguyên 32-bit |
| `__m128`, `__m128d`, `__m128i` | SSE | Các thanh ghi 128 bit |
:::

Sau khi được khai báo, chúng ta có thể sử dụng tên Intel intrinsic tương tự như các biến C. Quan trọng là, tên được liên kết với các thanh ghi có sẵn, nên chúng ta không thể chỉ khởi tạo, chẳng hạn, một mảng các `__mm256d`.

### Các thủ tục

Sau khi chúng ta đã khai báo các biến Intel intrinsic, chúng ta có thể gọi các Intel intrinsics. Mặc dù chúng trông giống như các hàm và thủ tục, mỗi lời gọi hàm đều ánh xạ trực tiếp đến một lệnh assembly cho phần cứng SIMD.

:::{table} Ví dụ SSE: Intel intrinsic được ánh xạ đến lệnh assembly cho phần mở rộng SIMD SSE. SSE có kiểu dữ liệu Intel intrinsic `_m128` (thanh ghi 128-bit rộng).
:label: tab-intrinsic-sse-vi

| Intel Intrinsic | Lệnh Assembly | Ghi chú |
| :-- | :-- | :-- |
| `_mm_load_ps`	| `movaps` | Phép toán Load/Store. Aligned, packed single-precision float |
| `_mm_store_ps` | `movaps` | Phép toán Load/Store. Aligned, packed single-precision float |
| `_mm_add_pd` | `addpd` | add packed double |
| `_mm_mul_pd` | `mulpd` | multiply, packed double |

:::

## Hiểu định dạng Intel Intrinsics

May mắn thay, hầu hết các thủ tục và kiểu dữ liệu Intel intrinsic được định dạng tương tự. @fig-intrinsics-format-vi cung cấp một hướng dẫn.

:::{figure} images/intrinsics-format.png
:label: fig-intrinsics-format-vi
:width: 100%
:alt: "Poster sư phạm về quy ước đặt tên Intel intrinsic với ba panel xếp chồng. Trên: chuỗi template tổng quát _mm<width>_<operation>_<element type> với mỗi trường phân cách bằng dấu gạch dưới được giải thích. Giữa: ví dụ làm việc _mm256_add_epi32 hiển thị tám lane số nguyên có dấu 32-bit bên trong một vector 256-bit và cách mnemonic mã hóa độ rộng, add, và packed số nguyên 32-bit. Dưới: ví dụ load nhắm vào thanh ghi 128-bit với bốn float 32-bit, bao gồm các gợi ý căn chỉnh bộ nhớ được ngụ ý bởi hậu tố intrinsic."

Các lệnh và định dạng Intel.
:::

:::{note} Hiển thị giải thích
:class: dropdown

Trong @fig-intrinsics-format-vi, chúng ta thấy rằng các chữ ký intrinsic tuân theo dạng: `_mm<register_width>_<instruction>_<datatype>`.[^epi]

[^epi]: Chữ `p` trong `epi32` và `ps` viết tắt cho "packed." Chữ `e` trong `epi32` có thể viết tắt cho "extended" (ví dụ: từ MMX đến SSE), và chữ `s` trong `si64` có thể viết tắt cho "scalar." [Stack Overflow](https://stackoverflow.com/questions/70911872/what-are-the-names-and-meanings-of-the-intrinsic-vector-element-types-like-epi6)

`__m256i _mm256_add_epi32 (__m256i a, __m256i b);` Hai tham số 256-bit rộng đóng gói với số nguyên 32-bit, trả về một kết quả 256-bit rộng đóng gói với số nguyên 32-bit. Từ [Intel Intrinsics Guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html#ig_expand=4760,4769,986,305,3107,4022,4016,6546,4648,218,476,92&techs=SSE_ALL,AVX_ALL&text=_mm256_add_epi32):

  > Add packed 32-bit integers in a and b, and store the results in dst.

`__m128 _mm_load_ps (float const* mem_addr);` Tham số là một con trỏ đến `float` độ chính xác đơn. Trả về một kết quả 128-bit rộng đóng gói với bốn `float`. Từ [Intel Intrinsics Guide]:

  > Load 128-bits (composed of 4 packed single-precision (32-bit) floating-point elements) from memory into dst. mem_addr must be aligned on a 16-byte boundary or a general-protection exception may be generated.
:::

:::{hint} Đọc tài liệu Intel Intrinsics

Cách tốt nhất để làm quen với Intel Intrinsics là hiểu @fig-intrinsics-format-vi và giữ tài liệu sẵn sàng: [Intel Intrinsics Guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html)

:::

## Ví dụ

:::{hint} Kiểm tra nhanh

[Pseudocode bên dưới](#code-simd-ex-pseudo-vi) làm gì? Chúng ta đã trừu tượng hóa các Intel Intrinsics bây giờ để bạn có thể tập trung vào luồng vector của code.

:::

```{code} c
:linenos:
:label: code-simd-ex-pseudo-vi

void simd_example_pseudo() {
    int arr[8] = {3, 1, 4, 1, 5, 9, 2, 6};
    // 1. 
    sse128_t sum_sse = sse_set_zero();
    // sum_sse: {0, 0, 0, 0}

    // 2. P
    sse128_t tmp = sse_load(arr);
    sum_sse = sse_add(sum_sse, tmp);
    // sum_sse: {3, 1, 4, 1}

    // 3. 
    tmp = sse_load(arr + 4);
    // tmp: {5, 9, 2, 6}
    sum_sse = sse_add(sum_sse, tmp);
    // sum_sse: {3 + 5, 1 + 9, 4 + 2, 1 + 6}
    // sum_sse: {8, 10, 6, 7}

    // 4. 
    int tmp_arr[4];
    sse_store(tmp_arr, sum_sse);
    int sum = tmp_arr[0] + tmp_arr[1] + tmp_arr[2] + tmp_arr[3];
    printf("sum: %d\n", sum);
}
```

:::{note} Hiển thị đáp án
:class: dropdown

1. Tạo mảng tổng con 4 phần tử `sum_sse`.
1. Xử lý các phần tử mảng `arr` 0-3 bằng cách đưa chúng vào `sum_sse`.
1. Xử lý các phần tử mảng `arr` 4-7 bằng cách cộng chúng vào `sum_sse`.
1. Tính tổng các phần tử trong `sum_sse`. Làm điều này bằng cách lưu các giá trị đóng gói `sum_sse` vào một mảng `int` C `tmp_arr`, sau đó tổng các giá trị của `tmp_arr` sử dụng C thông thường.
:::

Hãy viết lại pseudocode này với Intel Intrinsics, bạn có thể giải thích cách [code bên dưới](#code-simd-ex-sse-vi) triển khai pseudocode vector từ trước đó không?

::::{tab-set}
:::{tab-item} Intel Intrinsics
```{code} c
:label: code-simd-ex-sse-vi
:linenos:
int simd_example_sse() {
    int arr[8] = {3, 1, 4, 1, 5, 9, 2, 6};

    // 1.
    __m128i sum_sse = _mm_setzero_si128();
    // sum_sse: {0, 0, 0, 0}

    // 2.
    __m128i tmp = _mm_loadu_si128((__m128i *) arr);
    sum_sse = _mm_add_epi32(sum_sse, tmp);
    // sum_sse: {3, 1, 4, 1}

    // 3.
    tmp = _mm_loadu_si128((__m128i *) (arr + 4));
    sum_sse = _mm_add_epi32(sum_sse, tmp);
    // sum_sse: {3 + 5, 1 + 9, 4 + 2, 1 + 6}

    // 4.
    int tmp_arr[4];
    _mm_storeu_si128((__m128i *) tmp_arr, sum_sse);
    int sum = tmp_arr[0] + tmp_arr[1] + tmp_arr[2] + tmp_arr[3];

    printf("sum: %d\n", sum);
    return sum;
}
```
:::

:::{tab-item} Vector pseudocode
```{embed} #code-simd-ex-pseudo-vi
```
:::
::::

:::{hint} Kiểm tra nhanh

Xem xét biến `sum` ở Dòng 21 của [code SSE](#code-simd-ex-sse-vi). Tại sao chúng ta không thể tính `sum` như kết quả của một lời gọi thủ tục Intel intrinsic?
:::

:::{note} Hiển thị đáp án
Đây không phải là phép toán "single instruction, multiple-data", vì các kênh dữ liệu không độc lập. Thay vào đó, việc tổng các phần tử của một mảng ("tổng tích lũy") ngụ ý rằng các phép cộng tiếp theo phụ thuộc vào các phép cộng trước đó.
:::

:::{hint} Kiểm tra nhanh

Xem xét các lệnh load và store được sử dụng trong Dòng 14 và 20 của [code SSE](#code-simd-ex-sse-vi):

* `tmp = _mm_loadu_si128((__m128i *) (arr + 4));`
* `_mm_storeu_si128((__m128i *) tmp_arr, sum_sse);`

Chữ `u` trong `loadu` và `storeu` có nghĩa là gì? Tại sao điều này quan trọng cho các kiến trúc SIMD?

:::

:::{note} Hiển thị đáp án

Từ [Intel Intrinsics Guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html#ig_expand=4760,4769,986,305,3107,4022,4016,6546,4648,218,476,92,4013,4106&techs=SSE_ALL,AVX_ALL&text=_mm_loadu_si128) cho `_mm_loadu_si128`:

> Load 128-bits of integer data from memory into dst. mem_addr does not need to be aligned on any particular boundary.

Tìm kiếm qua [Intel Intrinsics Guide](https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html#ig_expand=4760,4769,986,305,3107,4022,4016,6546,4648,218,476,92,4013,4106,4029,4029&techs=SSE_ALL,AVX_ALL&text=load_si128), chúng ta tìm thấy chữ ký hàm rất tương tự, `_mm_load_si128`:

> Load 128-bits of integer data from memory into dst. mem_addr must be aligned on a 16-byte boundary or a general-protection exception may be generated.

Nói cách khác, `_mm_loadu_si128` linh hoạt hơn và cho phép tải các giá trị đóng gói không được căn chỉnh trên ranh giới (Intel word) trong bộ nhớ. `_mm_loadu_si128` chậm hơn `_mm_load_si128`.
:::

@tab-simd-intel-vi mô tả thêm một số phép toán phổ biến. Lưu ý chúng ta sử dụng pseudocode `vector` ở đây; điều này nhất quán với nhiều ví dụ bài thi cuối kỳ.

:::{table} Các phép toán SIMD ví dụ với Intel Intrinsics
:label: tab-simd-intel-vi

| SIMD Pseudocode | Intel Intrinsic (SSE hoặc AVX) | Mô tả |
| :--- | :--- | :--- |
| `vector vec_load(int32_t *A);` | `__m128i _mm_loadu_si128(__m128i *p)` | Tải bốn số nguyên tại địa chỉ bộ nhớ A vào một vector. | 
| `void vec_store(int32_t *dst, vector src);` | `void _mm_storeu_si128(__m128i *p, __m128i a)` | Lưu `src` vào `dst`. |
| `vector vec_setnum(int32_t num);` | n/a | Tạo một vector trong đó mọi phần tử đều bằng `num`. |
| `vec_setnum(0);` | `__m128i _mm_setzero_si128()` | Tạo một vector với tất cả các phần tử được đặt về không. |
| `vec_setnum(*p);` | `__m256d _mm256_broadcast_sd(double const *p)` | Tạo một vector với tất cả các phần tử được đặt thành double (từ bộ nhớ). |
| `vector vec_add(vector A, vector B);` | `__m128i _mm_add_epi32(__m128i a, __m128i b)` | Trả về kết quả của việc cộng A và B theo phần tử. |

:::

## Các lỗi phổ biến với các lệnh SIMD

* Cố gắng truy cập trực tiếp một khối 32-bit của thanh ghi SIMD (chẳng hạn thông qua typecasting)
  * Cần thực hiện load/store rõ ràng, vì các thanh ghi khác với bộ nhớ
* Cố gắng `_mm_load` hoặc `_mm_store` với các địa chỉ không được căn chỉnh
  * Sử dụng `loadu` hoặc `storeu` nếu cần thiết, hoặc cố gắng căn chỉnh địa chỉ của bạn.
  * Cho các `malloc`, `aligned_alloc` (từ C `<stdlib.h>`, C11 trở lên) cho bạn một địa chỉ được căn chỉnh.
  <!-- * For local variables, you can set an attribute. -->
* Quên trường hợp "tail"
  * Nếu dữ liệu của bạn không phải là mảng có độ dài là bội số của kích thước thanh ghi SIMD (ví dụ: 4), bạn cần xử lý các lần lặp cuối cùng của tập dữ liệu từng cái một thay vì, ví dụ: 4 cái cùng lúc.
* Sử dụng quá nhiều thanh ghi SIMD (hoặc tạo một mảng lớn các thanh ghi)
  * Kết thúc bằng việc làm chậm code của bạn vì trình biên dịch cố gắng load/store các thanh ghi SIMD vào stack nhiều lần.
