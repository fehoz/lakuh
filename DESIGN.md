# lakuh design notes

These design notes explain why lakuh keeps its multiline sort report sorted, small and free of runtime dependencies.

Goals: multiline sort for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Timestamps come in several formats in the same file once services are mixed, so the parser treats that case explicitly.
