# Changelog

All notable project changes are recorded here.

## 0.1.0 - 2026-11-26

### Added

- Added the `strata-core` Rust crate with bounded queue, atomic-link, hazard
  slot, virtual clock, scalar quantization, and greedy graph-search prototypes.
- Added integration coverage, a scheduler trace fixture, and a reproducible
  benchmark definition without prefilled performance claims.
- Added RFC-004 documenting the current hazard-pointer boundary and its limits.

- `2026-11-26 16:31`: docs(linux): add epoll-edge-drain-invariants analysis

- `2026-11-27 17:47`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-11-27 20:23`: docs(engine): add seccomp-unotify-openat-filter analysis

- `2026-11-28 09:00`: docs(engine): add virtual-clock-monotonic-drift analysis

- `2026-11-28 18:01`: docs(rust): add maybeuninit-ring-buffer-safety analysis

- `2026-11-28 18:02`: docs(concurrency): add spsc-cache-line-padding analysis

- `2026-11-29 22:07`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-11-29 22:07`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-11-29 22:07`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-11-30 09:55`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-11-30 21:43`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-11-30 21:43`: docs(quantization): add hnsw-binary-prefilter-recall analysis

- `2026-11-30 21:43`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-01 12:31`: docs(quantization): add simd-avx512-l2-distance analysis

- `2026-12-01 12:31`: docs(linux): add epoll-edge-drain-invariants analysis

- `2026-12-02 09:26`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-02 09:26`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-02 09:26`: docs(engine): add virtual-clock-monotonic-drift analysis

- `2026-12-03 05:48`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-03 05:48`: docs(quantization): add hnsw-binary-prefilter-recall analysis

- `2026-12-03 05:48`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-03 05:48`: docs(concurrency): add hazard-pointer-epoch-reclamation analysis

- `2026-12-03 05:48`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-03 05:48`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-03 05:48`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-03 08:58`: docs(engine): add seccomp-unotify-openat-filter analysis

- `2026-12-04 14:29`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-04 14:29`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-04 14:29`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-04 14:29`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-04 14:29`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-04 14:29`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-04 14:29`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-04 14:29`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-05 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-05 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-05 06:00`: docs(rust): refine maybeuninit-ring-buffer-safety analysis

- `2026-12-05 06:00`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-05 06:00`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-05 06:00`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-05 06:00`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-05 06:00`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-06 05:45`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-06 05:45`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-06 05:45`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-06 05:45`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-06 05:45`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-06 05:45`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-07 10:00`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-07 10:00`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-07 10:00`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-07 10:00`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-07 10:00`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-07 10:00`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-07 10:00`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-08 13:25`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-08 13:25`: docs(rust): refine maybeuninit-ring-buffer-safety analysis

- `2026-12-08 13:25`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-08 13:25`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-08 13:25`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-08 13:25`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-08 13:25`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-09 11:25`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-09 11:25`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-09 11:25`: docs(rust): refine maybeuninit-ring-buffer-safety analysis

- `2026-12-09 11:25`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-09 11:25`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-09 11:25`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-09 11:25`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-09 11:25`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-10 15:17`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-10 15:17`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-10 15:17`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-10 15:17`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-10 15:17`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-10 15:17`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-10 15:17`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-11 09:09`: docs(rust): refine maybeuninit-ring-buffer-safety analysis

- `2026-12-11 09:09`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-11 09:09`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-11 09:09`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-11 09:09`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-11 09:09`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-11 09:09`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-12 06:00`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-12 06:00`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-12 06:00`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-12 06:00`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-12 06:00`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-12 06:00`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-12 06:00`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-12 06:00`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-13 06:00`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-13 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-13 06:00`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-13 06:00`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-13 06:00`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-13 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-13 06:00`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-13 06:00`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-14 06:00`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-14 06:00`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-14 06:00`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-14 06:00`: docs(rust): refine maybeuninit-ring-buffer-safety analysis

- `2026-12-14 06:00`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-14 06:00`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-14 06:00`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-14 06:00`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-15 06:00`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-15 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-15 06:00`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-15 06:00`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-15 06:00`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-15 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-15 06:00`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-15 06:00`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-16 06:52`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-16 06:52`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-16 06:52`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-16 06:52`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-16 06:52`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-16 06:52`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-17 08:06`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-17 08:06`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-17 08:06`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-17 08:06`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-17 08:06`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-17 08:06`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-17 08:06`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-17 08:06`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-17 08:06`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-18 06:00`: docs(rust): refine maybeuninit-ring-buffer-safety analysis

- `2026-12-18 06:00`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-18 06:00`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-18 06:00`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-18 06:00`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-18 06:00`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-18 06:00`: docs(rust): refine maybeuninit-ring-buffer-safety analysis

- `2026-12-19 07:51`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-19 07:51`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-19 07:51`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-19 07:51`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-19 07:51`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-19 07:51`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-19 07:51`: docs(rust): refine maybeuninit-ring-buffer-safety analysis

- `2026-12-20 06:40`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-20 06:40`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-20 06:40`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-20 06:40`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-20 06:40`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-21 06:59`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-21 06:59`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-21 06:59`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-21 06:59`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-21 06:59`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-21 06:59`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-21 06:59`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-22 12:25`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-22 12:25`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-22 12:25`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-22 12:25`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-22 12:25`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-22 12:25`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-22 12:25`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-22 12:25`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-22 12:25`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-22 12:25`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-23 06:00`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-23 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-23 06:00`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-23 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-23 06:00`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-23 06:00`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-23 06:00`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-23 06:00`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-24 08:20`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-24 08:20`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-24 08:20`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-24 08:20`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-24 08:20`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-24 08:20`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-24 08:20`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-24 08:20`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-25 08:48`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-25 08:48`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-25 08:48`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-25 08:48`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-25 08:48`: docs(rust): refine maybeuninit-ring-buffer-safety analysis

- `2026-12-25 08:48`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-25 08:48`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-26 06:00`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-26 06:00`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-26 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-26 06:00`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-26 06:00`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-26 06:00`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-26 06:00`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-26 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-26 06:00`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-26 06:00`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-27 06:00`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-27 06:00`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-27 06:00`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-27 06:00`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-27 06:00`: docs(rust): refine maybeuninit-ring-buffer-safety analysis

- `2026-12-27 06:00`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-27 06:00`: docs(rust): refine maybeuninit-ring-buffer-safety analysis

- `2026-12-27 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-28 06:00`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-28 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-28 06:00`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-28 06:00`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-28 06:00`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-28 06:00`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-28 06:00`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-28 06:00`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-29 06:00`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-29 06:00`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-29 06:00`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-29 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-29 06:00`: docs(linux): refine epoll-edge-drain-invariants analysis

- `2026-12-29 06:00`: docs(rust): refine maybeuninit-ring-buffer-safety analysis

- `2026-12-30 06:00`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-30 06:00`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-30 06:00`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2026-12-30 06:00`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2026-12-30 06:00`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-30 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-30 06:00`: docs(quantization): refine hnsw-binary-prefilter-recall analysis

- `2026-12-30 06:00`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-30 06:00`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-31 06:00`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-31 06:00`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2026-12-31 06:00`: docs(linux): refine uffd-wp-async-dirty-pages analysis

- `2026-12-31 06:00`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-31 06:00`: docs(linux): refine io-uring-sqpoll-batching analysis

- `2026-12-31 06:00`: docs(engine): refine virtual-clock-monotonic-drift analysis

- `2026-12-31 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2026-12-31 06:00`: docs(quantization): refine simd-avx512-l2-distance analysis

- `2027-01-01 06:00`: docs(rust): add maybeuninit-ring-buffer-safety analysis

- `2027-01-01 06:00`: docs(concurrency): add hazard-pointer-epoch-reclamation analysis

- `2027-01-01 06:00`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2027-01-01 06:00`: docs(rust): refine maybeuninit-ring-buffer-safety analysis

- `2027-01-02 06:00`: docs(engine): add virtual-clock-monotonic-drift analysis

- `2027-01-02 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis

- `2027-01-02 06:00`: docs(engine): refine seccomp-unotify-openat-filter analysis

- `2027-01-02 06:00`: docs(linux): add io-uring-sqpoll-batching analysis

- `2027-01-02 06:00`: docs(concurrency): refine hazard-pointer-epoch-reclamation analysis

- `2027-01-02 06:00`: docs(concurrency): refine spsc-cache-line-padding analysis
