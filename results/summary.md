# Kết quả bước 3

| run | contract | mode | pass^1 | pass^k | format | prompt tok/call | tok/solved | label |
|---|---|---|---|---|---|---|---|---|
| base-tool-zero | tool | zero | 0.10 | 0.07 | 1.00 | 946 | 17351 | live |
| base-tool-few | tool | few | 0.30 | 0.25 | 1.00 | 1914 | 13025 | live |
| base-sql-few | sql | few | 0.29 | 0.18 | 0.67 | 471 | 1746 | live |
| adapted-tool-zero | tool | zero | 0.98 | 0.97 | 1.00 | 1054 | 3423 | live |
| adapted-sql-few | sql | few | 0.36 | 0.25 | 0.92 | 471 | 1432 | live |

```json
{
 "trained_contract": "tool",
 "best_base_prompt": "few",
 "k": 3,
 "pass_k": {
  "base_best": 0.25,
  "adapted": 0.9667
 },
 "tokens_per_solved": {
  "base_best": 13025,
  "adapted": 3423
 },
 "regression": {
  "contract": "sql",
  "base": 0.1833,
  "adapted": 0.25,
  "delta": 0.0667
 }
}
```
