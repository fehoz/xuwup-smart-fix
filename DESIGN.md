# xuwup-smart-fix design notes

These design notes explain why xuwup-smart-fix keeps its smart fix report sorted, small and free of runtime dependencies.

Scope: smart fix for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons, so the parser treats that case explicitly.
