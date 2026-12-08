---
title: "Address Translation"
---

(sec-vm-address-translation-vi)=
## Mục Tiêu Học Tập

* Sử dụng page table đã được điền sẵn để dịch virtual addresses thành physical addresses.
* Định nghĩa page fault và xác định khi nào một kịch bản address translation kích hoạt page fault.

:::{note} Truy cập memory
:label: block-address-translation-vi

Một "memory manager" (xem [phần này](#sec-memory-manager-vi)) truy xuất dữ liệu bằng cách dịch virtual addresses thành physical addresses như sau:

1. Một process yêu cầu truy cập memory tại một virtual address (VA) cho trước.
1. Dịch virtual address thành physical address:
    * Trích xuất virtual page number (VPN) từ VA
    * Truy cập **page table entry** tương ứng với VPN này để tra cứu physical page number (PPN) tương ứng.
1. Xây dựng physical address (PA):
    * Nếu page table entry tương ứng là valid, lấy PPN từ page table entry và xây dựng PA bằng cách nối PPN và page offset.
    * Nếu page table entry tương ứng **không** valid, kích hoạt một **page fault**. Sau khi page được tải từ disk vào memory, lặp lại bước này.
1. Truy cập memory tại physical address trong memory và trả về cho process.

Hai bước giữa là **address translation**. Bước cuối cùng là **data access**.

:::

Trong phần này chúng ta thảo luận:

* Cách thực hiện address translation khi dữ liệu được yêu cầu ở trong memory, tức là không có page fault xảy ra.
* Cách thực hiện address translation khi dữ liệu được yêu cầu **không** ở trong memory, tức là page fault xảy ra.

Chúng ta để lại mô tả về cách hệ thống thực hiện address translation cho [phần này](#sec-memory-manager-vi).

```{embed} #block-page-table
```

Chúng ta thảo luận các chi tiết tinh tế của page tables trong [phần khác](#sec-page-table-vi).

## Address Translation, Khái Niệm

### Trường hợp I: Page Ở Trong Memory

Xem xét một kịch bản nơi một process có virtual address space 32-bit, và physical memory là 16 KiB và được phân trang thành bốn pages 4 KiB. Có bốn bước để address translation, như được hiển thị bởi animation của @fig-address-translation-i. Hiện tại, về mặt khái niệm, một page table entry là valid nếu nó có physical page number (PPN) và invalid nếu nó được đánh nhãn "disk".

::::{figure}
:label: fig-address-translation-i-vi
:alt: "Slide deck nhúng animation address translation cho virtual memory, Trường hợp I: page mục tiêu ở trong memory."
:::{iframe} https://docs.google.com/presentation/d/e/2PACX-1vQOMr3azgvCiLNd6mZyisZqT4gs0-P6I7phPyt7o5KNOE3fJCqPJ-yiyyKixNPxbyMF0CjazcKaAxEH/pubembed?start=false&loop=false
:width: 100%
:enumerated: false
:title: "Animation đi qua từng bước văn bản được đánh số trong phần này về address translation. Truy cập [Google Slides gốc](https://docs.google.com/presentation/d/1GtFuG_Oyo6V_ZrY37R5UM7arrzluN5nnuiUuSus-RLE/edit?usp=sharing)"
:::
Address Translation, Trường hợp I: Page mục tiêu ở trong memory.
::::

:::{note} Giải thích cho @fig-address-translation-i
:class: dropdown

1. **Chương trình yêu cầu truy cập memory tại một virtual address (VA).** Ở đây, load byte @ địa chỉ `0xFFFF F004` vào register `t0`. Giá trị `0xFFFF F004` là một virtual address (VA).
2. **Dịch virtual address thành physical address** (tức là vị trí trong memory).
    * Trích xuất virtual page number (VPN) từ VA. 12 bits thấp hơn của mỗi địa chỉ được dành cho page offset (4 KiB pages = $2^{12}$ B pages), nên VPN là 20 bits trên của VA, hoặc `0xFFFFF`.
3. **Xây dựng physical address (PA).** Entry liên kết với VPN `0xFFFFF` có page table entry valid. Truy cập entry để lấy physical page number (PPN, `0x1`) và nối với offset `0x004` để xây dựng physical address `0x1004`.
4. **Truy cập memory tại physical address trong memory và trả về cho process.** Ở đây, byte @ địa chỉ `0x1004` được đọc và trả về cho process.
:::

Trường hợp này dựa trên page table entry của chúng ta là valid. Một page table entry valid có nghĩa là virtual page có physical page number tương ứng, và do đó page ở trong memory. Tiếp theo, hãy khám phá khi page _không_ ở trong memory.

### Trường hợp II: Page Fault

Chúng ta tiếp tục kịch bản với cùng process. Bây giờ, giả sử rằng lần truy cập memory tiếp theo kích hoạt một page fault, như được hiển thị trong animation của @fig-address-translation-ii.

::::{figure}
:label: fig-address-translation-ii-vi
:alt: "Slide deck nhúng animation address translation cho virtual memory, Trường hợp II: page mục tiêu không ở trong memory, kích hoạt page fault."
:::{iframe} https://docs.google.com/presentation/d/e/2PACX-1vTbLQECEMErmE2XPTIZjqwzMUdTYvmZWxYvMa1yvFqvBQ7ZG645I9nZdE2N8S8LLmkNUP16f2174XRQ/pubembed?start=false&loop=false
:width: 100%
:enumerated: false
:title: "Animation đi qua từng bước văn bản được đánh số trong phần này về address translation. Truy cập [Google Slides gốc](https://docs.google.com/presentation/d/1F5Y4renut4fcXZh05XArHGSJY4t_0QqvAhba5kAW8No/edit?usp=sharing)"
:::
Address Translation, Trường hợp II: Page mục tiêu không ở trong memory, kích hoạt page fault. Với demand paging, một page fault có nghĩa là page được fetch từ disk.
::::

:::{note} Giải thích cho @fig-address-translation-ii
:class: dropdown

1. **Chương trình yêu cầu truy cập memory tại một virtual address (VA).** Ở đây, load byte @ địa chỉ `0x6000 0030` vào register `t0`. Giá trị `0x6000 0030` là một virtual address (VA).
2. **Dịch virtual address thành physical address** (tức là vị trí trong memory).
    * Trích xuất virtual page number (VPN) từ VA. 12 bits thấp hơn của mỗi địa chỉ được dành cho page offset (4 KiB pages = $2^{12}$ B pages), nên VPN là 20 bits trên của VA, hoặc `0x60000`.
3. **Xây dựng physical address (PA).**
    * Entry liên kết với VPN `0x60000` _không_ có page table entry valid. Một page table entry _invalid_ có nghĩa là physical page không ở trong memory.
    * Yêu cầu OS thực hiện một interrupt để yêu cầu page từ disk (xem chi tiết trong [phần này](#sec-memory-manager-vi)).
    * Một khi page được tải từ disk vào memory (khoảng một triệu cycles sau[^jim-gray]), tiếp tục address translation.
    * Entry liên kết với VPN `0x60000` (bây giờ) có page table entry valid. Truy cập entry để lấy physical page number (PPN, `0x2`) và nối với offset `0x030` để xây dựng physical address `0x2030`.
4. **Truy cập memory tại physical address trong memory và trả về cho process.** Ở đây, byte @ địa chỉ `0x2030` được đọc và trả về cho process.

[^jim-gray]: [Hình ảnh tương tự](#fig-3-locality) của Jim Gray để tham khảo.

:::

### Nhìn Lại Phép Tương Tự Thư Viện

Hãy hiểu virtual memory sử dụng [phép tương tự thư viện](#sec-library) của chúng ta về memory hierarchy.

* Tiêu đề sách giống như một virtual address, và [Library of Congress call number](https://ask.loc.gov/faq/396298) giống như một physical address. Chúng ta thường nhớ một cuốn sách bằng tiêu đề (VA), không phải call number (PA).
* Danh mục thẻ giống như một page table, ánh xạ từ tiêu đề sách đến call number. Nếu chúng ta đi thẳng đến kệ sách để tìm một số sách _mà không có_ call number, chúng ta có thể sẽ không tìm thấy sách. Vì vậy danh mục thẻ (page table) quan trọng.
* Entry thẻ tương ứng trong danh mục có thông tin hữu ích:
  * Valid bit: Sách này có tồn tại trong thư viện này không? (Page có ở trong memory không?) Hay bạn cần yêu cầu giữ sách và được thông báo khi sách có sẵn trong thư viện? (Kích hoạt page fault và thông báo khi page được tải từ disk vào memory?)
  * Access bit: Bạn có thể mượn sách này, hay chỉ được tham khảo tại chỗ? (Chúng ta thảo luận về memory page access rights thêm trong [phần này](#sec-page-table-vi).)

Phép tương tự này bị phá vỡ một chút vì page table là tra cứu **page number**, không phải tra cứu address. Nhưng chúng tôi hy vọng phép tương tự yếu này giúp ích.

## Luyện Tập

:::{tip} Kiểm tra Nhanh

Xem [Spring 2025 Lecture 34 Slide 30](https://docs.google.com/presentation/d/1HXo7Adnk8eJZ53UVngsSEhPoneA-H02Qfpn8BjaAs1I/edit?slide=id.g34f3c4927f7_0_15#slide=id.g34f3c4927f7_0_15) cho bài tập luyện tập.

:::
