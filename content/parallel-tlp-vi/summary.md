---
title: "Tổng kết"
---

## Và để kết luận$\dots$



## Các bài đọc trong sách giáo khoa

P&H 1.7, 1.8, 2.11, 4.10, 4.11, 5.10, 6.1-6.3, 6.5, 6.7

## Tài liệu tham khảo bổ sung

## Bài tập
Kiểm tra kiến thức của bạn!

### Ôn tập khái niệm

:::{exercise}
:label: parallel-01-vi
1. **Đúng/Sai?** Sử dụng write-through cache loại bỏ nhu cầu về cache coherence.
:::

:::{solution} parallel-01-vi
:label: parallel-01-sol-vi
:class: dropdown

**Sai.** Bạn có một bản sao. Tôi thực hiện ghi (through, đến bộ nhớ). Làm sao bạn được cập nhật khi bạn thực hiện đọc?
:::

:::{exercise}
:label: parallel-02-vi
2. **Đúng/Sai?** Mỗi instruction store của bộ xử lý phải kiểm tra nội dung của các cache khác.
:::

:::{solution} parallel-02-vi
:label: parallel-02-sol-vi
:class: dropdown

**Sai.** Đó là mục đích của các protocol này, để biết liệu những người khác có bản sao và liệu tôi chỉ cần thực hiện store hay phải làm thêm công việc khác.
:::

:::{exercise}
:label: parallel-03-vi
3. **Đúng/Sai?** Chỉ một bộ xử lý có thể cache bất kỳ vị trí bộ nhớ nào tại một thời điểm.
:::

:::{solution} parallel-03-vi
:label: parallel-03-sol-vi
:class: dropdown

**Sai.** Điều gì xảy ra nếu tất cả đều đang thực hiện đọc? Điều đó sẽ không hiệu quả.
:::

### Bài tập ngắn
