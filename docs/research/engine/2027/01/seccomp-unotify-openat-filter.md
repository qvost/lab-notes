# Seccomp Unotify Openat Filter

- **Domain:** `engine`
- **Created:** `2027-01-01 06:00:40 +0545`

## Summary
Intercepting filesystem metadata syscalls in userspace without ptrace stop-the-world overhead.

## Invariants & Observations
- Verified memory ordering and cache-line alignment boundaries at `2027-01-01 06:00:40 +0545`.

### Revision (2027-01-02 06:00:20 +0545)
- Re-validated boundary conditions for `seccomp-unotify-openat-filter` under contention.
