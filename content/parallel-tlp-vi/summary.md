---
title: Tổng Kết
---

## Và Kết Luận$ \dots $

## Tài Liệu Đọc Giáo Trình

P\&H 1.7, 1.8, 2.11, 4.10, 4.11, 5.10, 6.1-6.3, 6.5, 6.7

## Tài Liệu Tham Khảo Bổ Sung

## Bài Tập

Kiểm tra kiến thức của bạn!

### Ôn Tập Khái Niệm

:::{exercise #parallel-01-vi}
1. **Đúng/Sai?** Sử dụng write-through cache loại bỏ nhu cầu cache coherence.
:::

:::{solution #parallel-01-sol-vi .dropdown} parallel-01-vi
**Sai.** Bạn có một bản sao. Tôi thực hiện ghi (through, đến bộ nhớ). Làm sao bạn được cập nhật khi bạn thực hiện đọc?
:::

:::{exercise #parallel-02-vi}
2. **Đúng/Sai?** Mỗi lệnh store của bộ xử lý phải kiểm tra nội dung của các cache khác.
:::

:::{solution #parallel-02-sol-vi .dropdown} parallel-02-vi
**Sai.** Đó là mục đích của các protocol này, để biết liệu các bộ xử lý khác có bản sao và liệu tôi chỉ cần thực hiện store hay làm công việc khác.
:::

:::{exercise #parallel-03-vi}
3. **Đúng/Sai?** Chỉ một bộ xử lý có thể cache bất kỳ vị trí bộ nhớ nào tại một thời điểm.
:::

:::{solution #parallel-03-sol-vi .dropdown} parallel-03-vi
**Sai.** Điều gì nếu tất cả đều đang đọc? Điều đó sẽ không hiệu quả.
:::

### Bài Tập Ngắn
