---
title: Tóm tắt
---

## Kết luận

Trong bài này, ta đã học về:

- **Định luật Amdahl**: Mức tăng tốc tổng thể bị giới hạn bởi phần tuần tự của chương trình. Dù có bao nhiêu processor, speedup không thể vượt quá $1/s$ với $s\$ là tỷ lệ phần tuần tự.

- **Các tối ưu hóa tuần tự**:
  - Từ khóa `register`: Lưu biến hay dùng vào register
  - Loop unrolling: Giảm số lần branch
  - Function inlining: Thay lời gọi hàm bằng thân hàm
  - Cache blocking: Tận dụng spatial và temporal locality

- **Benchmark DGEMM**: Nhân ma trận là benchmark cốt lõi cho nhiều ứng dụng như machine learning, xử lý hình ảnh. Ta đã thấy:
  - C nhanh hơn Python \~40 lần
  - NumPy nhanh hơn C cơ bản \~800 lần (nhờ parallelism và cache blocking)
  - Từ khóa `register` cải thiện \~2.8 lần
  - Chuyển vị ma trận cải thiện thêm cho ma trận lớn

- **Cờ tối ưu hóa GCC**: `-O0` (không tối ưu), `-O1`, `-O2`, `-O3` (tối ưu hóa tích cực). Nên dùng `-Og` khi debug, `-O2` cho production.

**Bài học quan trọng**: Tối ưu hóa sớm là gốc rễ của mọi rắc rối (Don Knuth). Chỉ tối ưu hóa sau khi xác định được phần nào thực sự quan trọng.

## Tài liệu đọc thêm

P\&H 1.7, 1.8, 2.11, 4.10, 4.11, 5.10, 6.1-6.3, 6.5, 6.7

## Tham khảo bổ sung

Các tham chiếu về nhân ma trận `dgemm` trong P\&H, ấn bản thứ 2:

- Section 1.10: Code Python 2-D (không có hình; nhúng trong văn bản)
- Figure 2.43: Code C naive
- Figure 3.19: Intel intrinsics, AVX512 (thực tế là Figure 3.22)
- Figure 3.22: (không tồn tại nhưng được tham chiếu bởi nhiều hình)
- Figure 4.78: (không tồn tại nhưng được tham chiếu bởi nhiều hình)
- Figure 4.82: Loop Unrolling (thực tế là Figure 4.78)
- Figure 5.21: Cache Blocking
- Figure 5.48: Cache Blocking + Loop Unrolling
- Figure 6.31: OpenMP

Nếu bạn tò mò về NumPy:

- [xgemm trong clBLAS](https://github.com/clMathLibraries/clBLAS/blob/cf9113982fdfc994297d372785ce76eb80911af2/src/library/blas/xgemm.cc#L606)
- [group__GEMM trong clBLAS](http://clmathlibraries.github.io/clBLAS/group__GEMM.html#ga15b5b2ba7a28915e41f63342c108949%E2%80%A6)
- [pyclBLAS](https://github.com/jroose/pyclblas/blob/a6267bd518d4a59536b896b87be674ebcf428b3a/src/pyclblas.py#L4477)
- [NumPy matmul](https://github.com/numpy/numpy/blob/240732d6993bba2ef673f1d1995c4b2b4bef1b2e/numpy/core/src/umath/matmul.c.src#L113-L191)

## Bài tập

Kiểm tra kiến thức của bạn!

### Ôn tập khái niệm

1. **Định luật Amdahl**: Một chương trình có 80% thời gian chạy có thể song song hóa. Nếu ta có 4 processor, speedup tối đa là bao nhiêu? Còn với vô số processor?

2. **Register**: Tại sao từ khóa `register` chỉ là "gợi ý" cho trình biên dịch?

3. **Cache blocking**: Giải thích tại sao GCC không thể tự động thực hiện cache blocking.

### Bài tập ngắn

1. Tính speedup theo Định luật Amdahl với:
   - 60% chương trình có thể tăng tốc gấp 10 lần
   - 20% chương trình có thể tăng tốc gấp 5 lần
   - 20% còn lại không thể tối ưu

2. So sánh chi phí của các loại thao tác: I/O, bộ nhớ, branch, số học.
