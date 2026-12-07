# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.11 | 0.07 | 1.00 | 947 | 16436 | live |
| base-tool-few | tool | few | 0.30 | 0.27 | 1.00 | 1917 | 13117 | live |
| base-sql-few | sql | few | 0.29 | 0.10 | 0.71 | 471 | 1743 | live |
| adapted-tool-zero | tool | zero | 0.99 | 0.98 | 1.00 | 1056 | 3434 | live |
| adapted-sql-few | sql | few | 0.42 | 0.40 | 1.00 | 471 | 1211 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.2667,
  "adapted": 0.9833
 },
 "tokens_per_solved": {
  "base_best": 13117,
  "adapted": 3434
 },
 "regression": {
  "contract": "sql",
  "base": 0.1,
  "adapted": 0.4,
  "delta": 0.3
 }
}
```
