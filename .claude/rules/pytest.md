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
- A behavior is tested in its owning layer's test file, not through each
  caller. One end-to-end reproduction of the incident may stay with the
  caller.
- Test with scratch real objects. Redesign code if a test requires complex
  setup or extensive mocking. Mocks are for external I/O, not for internal
  logic.
- A static multi-line mocked output is a `"""\` block string for better
  readability. Output assembled from parameterized rows stays assembled.
