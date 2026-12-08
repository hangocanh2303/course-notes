---
title: "Shared Memory và Caches"
subtitle: TODO
---

## Mục tiêu Học tập

* TODO
* TODO

::::{note} 🎥 Video Bài giảng
:class: dropdown

:::{iframe} https://www.youtube.com/embed/zSONGMSsMgM
:width: 100%
:title: "[CS61C FA20] Lecture 35.2 - Thread-Level Parallelism III: Shared Memory and Caches"
:::

::::

## Hình minh họa

:::{figure} images/smp.png
:label: fig-smp-vi
:width: 65%
:alt: "Sơ đồ symmetric multiprocessing: nhiều core hoặc socket kết nối qua interconnect hoặc crossbar đến một bộ nhớ vật lý thống nhất và tùy chọn một shared last-level cache. Các khối điều khiển coherence hoặc snoop filter xuất hiện trên đường dẫn để cho thấy một không gian địa chỉ hiển thị cho tất cả các bộ xử lý."

Shared-memory Multiprocessor (SMP) với nhiều core và một bộ nhớ coherent duy nhất.
:::
