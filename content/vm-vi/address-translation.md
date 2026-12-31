---
title: Dịch địa chỉ (Address Translation)
---

(sec-vm-address-translation-vi)=
## Mục tiêu học tập

- Dùng page table đã điền sẵn để dịch địa chỉ ảo thành địa chỉ vật lý.
- Định nghĩa page fault và xác định khi nào nó xảy ra trong quá trình dịch địa chỉ.

:::{note #block-address-translation-vi} Truy cập bộ nhớ
"Trình quản lý bộ nhớ" (xem [phần này](#sec-memory-manager-vi)) truy xuất dữ liệu bằng cách dịch địa chỉ ảo thành địa chỉ vật lý như sau:

1. Tiến trình yêu cầu truy cập bộ nhớ tại một địa chỉ ảo (VA).
2. Dịch địa chỉ ảo thành địa chỉ vật lý:
   - Trích xuất virtual page number (VPN) từ VA
   - Truy cập **page table entry** tương ứng với VPN để lấy physical page number (PPN).
3. Xây dựng địa chỉ vật lý (PA):
   - Nếu page table entry hợp lệ (valid), lấy PPN và ghép với page offset để tạo PA.
   - Nếu page table entry **không** hợp lệ, kích hoạt **page fault**. Sau khi page được tải từ disk vào memory, lặp lại bước này.
4. Truy cập memory tại địa chỉ vật lý và trả dữ liệu về cho tiến trình.

Hai bước giữa là **dịch địa chỉ** (address translation). Bước cuối là **truy cập dữ liệu** (data access).
:::

Trong phần này ta thảo luận:

- Cách dịch địa chỉ khi dữ liệu đã có trong memory (không có page fault).
- Cách dịch địa chỉ khi dữ liệu **chưa** có trong memory (có page fault).

Cách hệ thống thực hiện dịch địa chỉ sẽ được mô tả ở [phần này](#sec-memory-manager-vi).

:::{embed} #block-page-table
:::

Chi tiết về page table sẽ được thảo luận ở [phần khác](#sec-page-table-vi).

## Dịch địa chỉ: Khái niệm

### Trường hợp 1: Page đã có trong Memory

Xét một tiến trình có không gian địa chỉ ảo 32-bit, bộ nhớ vật lý 16 KiB được chia thành bốn page 4 KiB. Dịch địa chỉ gồm bốn bước như trong animation @fig-address-translation-i. Hiện tại, ta hiểu đơn giản: page table entry hợp lệ nếu có physical page number (PPN), và không hợp lệ nếu ghi "disk".

::::{figure #fig-address-translation-i-vi alt="\"Animation dịch địa chỉ cho virtual memory, Trường hợp 1: page mục tiêu đã có trong memory.\""}
:::{iframe enumerated=false width="100%" title="\"Animation từng bước dịch địa chỉ. Xem [Google Slides gốc](https://docs.google.com/presentation/d/1GtFuG_Oyo6V_ZrY37R5UM7arrzluN5nnuiUuSus-RLE/edit?usp=sharing)\""} https://docs.google.com/presentation/d/e/2PACX-1vQOMr3azgvCiLNd6mZyisZqT4gs0-P6I7phPyt7o5KNOE3fJCqPJ-yiyyKixNPxbyMF0CjazcKaAxEH/pubembed?start=false&loop=false
:::

Dịch địa chỉ, Trường hợp 1: Page mục tiêu đã có trong memory.
::::

:::{note .dropdown} Giải thích @fig-address-translation-i
1. **Chương trình yêu cầu truy cập bộ nhớ tại địa chỉ ảo (VA).** Ở đây, load byte tại địa chỉ `0xFFFF F004` vào thanh ghi `t0`. Giá trị `0xFFFF F004` là địa chỉ ảo.
2. **Dịch địa chỉ ảo thành địa chỉ vật lý** (vị trí trong memory).
   - Trích xuất VPN từ VA. 12 bit dưới dành cho page offset (page 4 KiB = $2^{12}\$ B), nên VPN là 20 bit trên, tức `0xFFFFF`.
3. **Xây dựng địa chỉ vật lý (PA).** Entry ứng với VPN `0xFFFFF` có page table entry hợp lệ. Lấy PPN (`0x1`) và ghép với offset `0x004` để được địa chỉ vật lý `0x1004`.
4. **Truy cập memory tại địa chỉ vật lý và trả về cho tiến trình.** Ở đây, byte tại địa chỉ `0x1004` được đọc và trả về.
:::

Trường hợp này dựa trên page table entry hợp lệ, nghĩa là page đã có trong memory. Tiếp theo, ta xem khi page _chưa_ có trong memory.

### Trường hợp 2: Page Fault

Tiếp tục với cùng tiến trình. Giả sử lần truy cập tiếp theo kích hoạt page fault, như trong animation @fig-address-translation-ii.

::::{figure #fig-address-translation-ii-vi alt="\"Animation dịch địa chỉ cho virtual memory, Trường hợp 2: page mục tiêu chưa có trong memory, kích hoạt page fault.\""}
:::{iframe enumerated=false width="100%" title="\"Animation từng bước dịch địa chỉ. Xem [Google Slides gốc](https://docs.google.com/presentation/d/1F5Y4renut4fcXZh05XArHGSJY4t_0QqvAhba5kAW8No/edit?usp=sharing)\""} https://docs.google.com/presentation/d/e/2PACX-1vTbLQECEMErmE2XPTIZjqwzMUdTYvmZWxYvMa1yvFqvBQ7ZG645I9nZdE2N8S8LLmkNUP16f2174XRQ/pubembed?start=false&loop=false
:::

Dịch địa chỉ, Trường hợp 2: Page mục tiêu chưa có trong memory, kích hoạt page fault. Với demand paging, page fault nghĩa là page được fetch từ disk.
::::

:::{note .dropdown} Giải thích @fig-address-translation-ii
1. **Chương trình yêu cầu truy cập bộ nhớ tại địa chỉ ảo (VA).** Ở đây, load byte tại địa chỉ `0x6000 0030` vào thanh ghi `t0`.
2. **Dịch địa chỉ ảo thành địa chỉ vật lý.**
   - Trích xuất VPN từ VA. 12 bit dưới dành cho page offset, nên VPN là 20 bit trên, tức `0x60000`.
3. **Xây dựng địa chỉ vật lý (PA).**
   - Entry ứng với VPN `0x60000` _không_ có page table entry hợp lệ. Nghĩa là page chưa có trong memory.
   - Yêu cầu OS kích hoạt interrupt để lấy page từ disk (xem chi tiết ở [phần này](#sec-memory-manager-vi)).
   - Sau khoảng một triệu cycle[^jim-gray], page được tải từ disk vào memory, tiếp tục dịch địa chỉ.
   - Entry ứng với VPN `0x60000` (giờ) đã hợp lệ. Lấy PPN (`0x2`) và ghép với offset `0x030` để được địa chỉ vật lý `0x2030`.
4. **Truy cập memory tại địa chỉ vật lý và trả về cho tiến trình.** Ở đây, byte tại địa chỉ `0x2030` được đọc và trả về.

[^jim-gray]: Xem [hình ảnh so sánh](#fig-3-locality) của Jim Gray để tham khảo.
:::

### Nhìn lại phép so sánh thư viện

Hãy hiểu virtual memory qua [phép so sánh thư viện](#sec-library) về memory hierarchy.

- Tiêu đề sách giống địa chỉ ảo, còn [Library of Congress call number](https://ask.loc.gov/faq/396298) giống địa chỉ vật lý. Ta thường nhớ sách bằng tiêu đề (VA), không phải call number (PA).
- Danh mục thẻ giống page table, ánh xạ từ tiêu đề đến call number. Nếu đi thẳng đến kệ sách mà không có call number, ta khó tìm được sách. Vì vậy danh mục thẻ (page table) rất quan trọng.
- Entry thẻ tương ứng có thông tin hữu ích:
  - Valid bit: Sách này có trong thư viện không? (Page có trong memory không?) Hay bạn cần đặt giữ sách và được thông báo khi có? (Kích hoạt page fault và đợi page được tải từ disk?)
  - Access bit: Bạn có thể mượn sách này, hay chỉ được đọc tại chỗ? (Quyền truy cập page sẽ được thảo luận ở [phần này](#sec-page-table-vi).)

Phép so sánh này không hoàn toàn chính xác vì page table tra cứu theo **page number**, không phải địa chỉ. Nhưng hy vọng nó giúp bạn hiểu được ý tưởng.

## Luyện tập

:::{tip} Kiểm tra nhanh
Xem [Spring 2025 Lecture 34 Slide 30](https://docs.google.com/presentation/d/1HXo7Adnk8eJZ53UVngsSEhPoneA-H02Qfpn8BjaAs1I/edit?slide=id.g34f3c4927f7_0_15#slide=id.g34f3c4927f7_0_15) để làm bài tập.
:::
