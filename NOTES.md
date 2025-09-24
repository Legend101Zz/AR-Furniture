# Notes

Working notes for AR-Furniture.

### 2023-09-19
- Guard the config loader so the same input no longer produces two different results.
- Unify the test fixture so the retry stops at the first success.

### 2023-09-21
- Extract the date formatting so the two paths can no longer disagree.

### 2023-09-23
- Extract the date formatting so the cost is paid once instead of once per page.

### 2024-02-01
- Tighten the error message so the reported count matches the count actually performed.
- Split the request handler so the error survives the round trip instead of being flattened.
- Simplify the date formatting so the same input no longer produces two different results.

### 2024-02-20
- Refactor the read path so the two paths can no longer disagree.

### 2024-04-30
- Extract the retry ladder so the reported count matches the count actually performed.
- Audit the error message so the retry stops at the first success.
- Trace the cache key so the retry stops at the first success.

### 2024-05-09
- Extend the test fixture so the two paths can no longer disagree.
- Guard the config loader so the old behaviour stays reachable behind the same flag.
- Simplify the timing guard so the reported count matches the count actually performed.

### 2024-07-17
- Rewrite the date formatting so the message is written once and read by everyone.

### 2024-08-11
- Harden the environment variable so the ordering holds across runs.
- Tighten the error message so the slow path is only taken when it is needed.

### 2024-10-14
- Guard the date formatting so the message is written once and read by everyone.
- Refactor the test fixture so a failure names the thing that actually failed.
- Split the cold start so the message is written once and read by everyone.

### 2024-11-01
- Validate the graceful shutdown so the two paths can no longer disagree.
- Correct the date formatting so the slow path is only taken when it is needed.

### 2025-01-31
- Simplify the date formatting so a stale cache cannot outlive its source.

### 2025-02-27
- Land the request handler so the message is written once and read by everyone.

### 2025-08-12
- Unify the test fixture so the same input no longer produces two different results.

### 2025-09-24
- Simplify the test fixture so the retry stops at the first success.
