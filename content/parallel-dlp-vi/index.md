---
title: "Phân loại Flynn"
---

(sec-flynns-taxonomy-vi)=
## Mục tiêu học tập

* Giải thích ý nghĩa của việc "song song hóa một chương trình".
* Nhận diện bốn loại khác nhau trong Flynn's Taxonomy: SISD, SIMD, MISD, và MIMD.

::::{note} 🎥 Video bài giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/sbXviUwXRxA
:width: 100%
:title: "[CS61C FA20] Lecture 32.3 - Flynn Taxonomy, SIMD Instructions: Flynn's Taxonomy"
:::

::::

Liệu chúng ta có thể viết code C tuần tự hiệu quả hơn trên bộ xử lý nối tiếp không? Chúng ta đã thảo luận một số tối ưu hóa trong [phần trước](#sec-dgemm-sequential). Chúng ta có thể viết mã assembly và làm tốt hơn với các tối ưu hóa "vi mô" như loop unrolling—nhưng nói chung, trình biên dịch hiện nay khá tốt và không dễ để đánh bại chúng. Chúng ta có thể viết lại chương trình để tận dụng tốt hơn memory hierarchy, như đã khám phá với bài tập cache blocking trước đó.

Nhưng làm thế nào để tận dụng các cải tiến **phần cứng**? Đó là chủ đề của phần này.

## Song song hóa: Phần mềm vs. Phần cứng

Do sự chuyển đổi đột ngột trong thiết kế bộ xử lý hướng tới parallelism, có RẤT NHIỀU thuật ngữ liên quan chặt chẽ khi nói đến parallelism. @tab-hw-sw-parallelism-vi là bản điều chỉnh từ P&H 6.1 để làm rõ các thuật ngữ được sử dụng trong phần mềm so với phần cứng. Sự nhầm lẫn lớn nhất thường là giữa **concurrency** (đồng thời) và **parallelism** (song song).[^stackoverflow]

[^stackoverflow]: Để tìm hiểu thêm về concurrency và parallelism, xem [StackOverflow](https://stackoverflow.com/questions/1050222/what-is-the-difference-between-concurrency-and-parallelism).

:::{table} Góc nhìn phần mềm về concurrency vs. góc nhìn phần cứng về parallelism.
:label: tab-hw-sw-parallelism-vi

<style>
    .hwsw-table {
        width: 100%;
        border-collapse: collapse;
        text-align: center;
        font-family: sans-serif;
    }
    .hwsw-table th, .hwsw-table td {
        border: 1px solid #ddd;
        padding: 12px;
    }
    .hwsw-table thead tr, .hwsw-table .label-cell {
        background-color: #f2f2f2;
        font-weight: bold;
    }
</style>

<table class="hwsw-table">
    <thead>
        <tr>
            <th></th>
            <th colspan="2">Phần mềm</th>
        </tr>
        <tr>
            <th class="label-cell">Phần cứng</th>
            <th>Tuần tự</th>
            <th>Đồng thời</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td class="label-cell"><b>Nối tiếp</b></td>
            <td>Nhân ma trận cơ bản chạy trên hệ thống đơn nhân</td>
            <td>Hệ điều hành chạy trên hệ thống đơn nhân</td>
        </tr>
        <tr>
            <td class="label-cell"><b>Song song</b></td>
            <td>Nhân ma trận cơ bản chạy trên laptop hiện đại</td>
            <td>Hệ điều hành chạy trên laptop hiện đại</td>
        </tr>
    </tbody>
</table>
:::

Ghi chú:

* Phần mềm vốn dĩ là tuần tự hoặc đồng thời.
* Phần cứng là nối tiếp hoặc song song.
* Phần mềm đồng thời có thể chạy trên phần cứng nối tiếp và song song; tương tự, phần mềm tuần tự có thể chạy trên phần cứng nối tiếp và song song.
* **"Song song hóa" một chương trình** theo cách nói thông thường có nghĩa là tìm cách viết phần mềm để chạy hiệu quả trên phần cứng song song. Điều này có thể bao gồm việc làm cho phần mềm tuần tự tự nhiên có hiệu suất cao trên phần cứng song song, hoặc làm cho các bộ xử lý đồng thời có hiệu suất cao trên hệ thống đa nhân khi số lượng nhân (bộ xử lý) tăng lên.

Điểm cuối cùng là quan trọng nhất.

## Flynn's Taxonomy

Bây giờ hãy chuyển sang phân loại phần cứng nối tiếp và song song bằng **Flynn's Taxonomy**.[^flynn] Có bốn mục trong @tab-flynn-taxonomy-vi phân loại các mức độ parallelism khác nhau dựa trên **data streams** (luồng dữ liệu) và **instruction streams** (luồng lệnh).

[^flynn]: Giáo sư Michael J. Flynn là Giáo sư Danh dự tại Đại học Stanford. Năm 1962, ông đề xuất một phân loại kiến trúc máy tính. Flynn's taxonomy vẫn được sử dụng ngày nay để mô tả các bộ xử lý hiện đại. [Wikipedia](https://en.wikipedia.org/wiki/Flynn%27s_taxonomy)

:::{table} [Flynn's taxonomy](https://en.wikipedia.org/wiki/Flynn%27s_taxonomy): Hệ thống phân loại phần cứng song song.
:label: tab-flynn-taxonomy-vi

<style>
    .flynn-table {
        width: 100%;
        border-collapse: collapse;
        text-align: center;
        font-family: sans-serif;
    }
    .flynn-table th, .flynn-table td {
        border: 1px solid #ddd;
        padding: 12px;
    }
    .flynn-table thead tr, .flynn-table .label-cell {
        background-color: #f2f2f2;
        font-weight: bold;
    }
</style>

<table class="flynn-table">
    <thead>
        <tr>
            <th></th>
            <th colspan="2">Luồng dữ liệu</th>
        </tr>
        <tr>
            <th class="label-cell">Luồng lệnh</th>
            <th>Đơn</th>
            <th>Đa</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td class="label-cell"><b>Đơn</b></td>
            <td>SISD</td>
            <td>SIMD</td>
        </tr>
        <tr>
            <td class="label-cell"><b>Đa</b></td>
            <td>MISD</td>
            <td>MIMD</td>
        </tr>
    </tbody>
</table>
:::

* [SISD](#fig-sisd-vi) (**Single Instruction, Single Data**, phát âm "SIS-dee"): Máy tính nối tiếp không khai thác parallelism trong cả luồng lệnh lẫn luồng dữ liệu.
* [SIMD](#fig-simd-vi) (**Single Instruction, Multiple Data**, phát âm "SIM-dee"): Máy tính áp dụng một luồng lệnh đơn lên nhiều luồng dữ liệu cho các phép toán có thể được song song hóa một cách tự nhiên.
* [MISD](#fig-misd-vi) (**Multiple Instruction, Single Data**, phát âm "MIZ-dee"): Khai thác nhiều luồng lệnh trên một luồng dữ liệu đơn cho các phép toán dữ liệu có thể được song song hóa một cách tự nhiên.
* [MIMD](#fig-mimd-vi) (**Multiple Instruction, Multiple Data**, phát âm "MIM-dee"): Nhiều bộ xử lý tự trị đồng thời thực thi các lệnh khác nhau trên dữ liệu khác nhau.

Chuyển đổi các tab bên dưới để khám phá ví dụ của từng loại kiến trúc.

<!-- start grid -->
:::::::{grid} 2

::::::{tab-set} <!-- SISD -->

:::::{tab-item} SISD
:::{figure} images/sisd.png
:label: fig-sisd-vi
:width: 100%
:alt: "Sơ đồ Flynn taxonomy SISD với một data pool bên trái và một instruction pool phía trên cùng đều đưa vào một đơn vị xử lý ở trung tâm."
SISD: Luồng lệnh đơn/Luồng dữ liệu đơn
:::
:::::
:::::{tab-item} Ứng dụng SISD
Một bộ xử lý tuần tự đi qua từng bước trong instruction pool, ghép nối với dữ liệu trong bộ nhớ, và xử lý từng cặp instruction-data một lần.

* Bộ xử lý RISC-V của chúng ta (single-cycle hoặc five-stage pipeline)
* (ngoài phạm vi) Các bộ xử lý superscalar vì mô hình lập trình là tuần tự
:::::
::::::

::::::{tab-set}

:::::{tab-item} SIMD
:::{figure} images/simd.png
:label: fig-simd-vi
:width: 100%
:alt: "Sơ đồ Flynn taxonomy SIMD với một data pool bên trái đưa vào bốn đơn vị xử lý song song ở trung tâm. Một instruction pool đơn ở phía trên tương tự đưa vào bốn đơn vị xử lý song song."
SIMD: Luồng lệnh đơn/Luồng dữ liệu đa
:::
:::::
:::::{tab-item} Ứng dụng SIMD
Phát hành một lệnh (ví dụ: "cộng") hoạt động trên nhiều cặp dữ liệu cùng lúc. Hữu ích cho mạng neural, xử lý hình ảnh, và các ứng dụng khoa học.

* Phần mở rộng SIMD của Intel (xem phần sau về [Intel intrinsics](#sec-intrinsics-vi))
* GPU (Graphics Processing Unit) của NVIDIA[^nvidia]

[^nvidia]: Xem [NVIDIA Graphics Cards](https://www.nvidia.com/en-us/geforce/graphics-cards/).

:::::
::::::

::::::{tab-set}
:::::{tab-item} MISD
:::{figure} images/misd.png
:label: fig-misd-vi
:width: 100%
:alt: "Sơ đồ Flynn taxonomy MISD với một luồng dữ liệu đơn đưa vào một đơn vị xử lý rồi đến đơn vị khác, và một instruction pool đưa vào cả hai đơn vị xử lý song song."
MISD: Luồng lệnh đa/Luồng dữ liệu đơn
:::
:::::
:::::{tab-item} Ứng dụng MISD

Không còn được sử dụng ngày nay.

* Ý nghĩa lịch sử, ví dụ: một số loại array processors nhất định
* Giáo sư Nikolic: "Giống như việc bạn muốn trứng chiên hay trứng ốp la và nói, 'cả hai'."

:::::
::::::

::::::{tab-set}
:::::{tab-item} MIMD
:::{figure} images/mimd.png
:label: fig-mimd-vi
:width: 100%
:alt: "Sơ đồ Flynn taxonomy MIMD với một data pool đưa bốn luồng dữ liệu qua bốn đơn vị xử lý song song rồi đến bốn đơn vị xử lý song song khác, và một instruction pool đưa vào tập đầu tiên các đơn vị xử lý song song và tập thứ hai gồm bốn đơn vị xử lý song song với luồng lệnh thứ hai."
MIMD: Luồng lệnh đa/Luồng dữ liệu đa
:::
:::::
:::::{tab-item} Ứng dụng MIMD

Bất kỳ hệ thống nào liên quan đến nhiều bộ xử lý hoạt động đồng thời.

* Bộ xử lý đa nhân (ví dụ: laptop hiện đại)
* Warehouse Scale Computers (ví dụ: trung tâm dữ liệu)

:::::
::::::

:::::::
<!-- end grid -->

(#sec-spmd-vi)=
:::{note} Loại nào phổ biến nhất?

SISD là những gì chúng ta đã làm cho đến nay trong CS 61C. Tuy nhiên, trong các kiến trúc hiện đại, **SIMD và MIMD** là những loại phổ biến nhất ngày nay—thường là cả hai trong cùng một hệ thống.[^spmd]
:::

[^spmd]: Điều đáng nói là hầu hết các chương trình được viết ngày nay giả định mô hình SPMD (single program, multiple data). Với SPMD, chúng ta viết một chương trình đơn sử dụng nhiều mức độ parallelism trên các bộ xử lý của máy tính MIMD với một số phối hợp giữa các bộ xử lý.

Trong vài bài giảng tiếp theo, chúng ta sẽ khám phá các kiến trúc này và viết các chương trình khai thác hardware parallelism có sẵn. Hãy chờ đợi!!!
