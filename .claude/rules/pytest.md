---
paths:
  - "test*/**/*.py"
  - "test_*.py"
  - "*_test.py"
  - "conftest.py"
---

# Pytest

- Annotate every function's arguments meaningfully, test functions
  included, except trivial ones (`self`, `cls`, `*args: object`,
  `**kwargs: object`).
- Don't annotate trivial returns, especially `-> None`.
- Assert behavior or relations between values; never restate a value the
  code only declares.
