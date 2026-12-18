---
paths:
  - "**/*.{h,hh,hpp,hxx,cc,cpp,cxx}"
---

# C++ conventions

## Structure

- Function bodies live in the implementation file. A header keeps only
  templates and trivial bodies: a one-expression accessor, a thin
  forwarder, a constructor that only wires members. A relatively complex
  body that is likely to change is an implementation detail and stays in
  the `.cpp`, unless inlining it is proven performance-critical for
  downstream callers.
- One-shot initialization that would need a new function is an IILE instead.
- In an implementation file, a function split for size becomes
  anonymous-namespace free functions with explicit parameters;
  out-parameters by reference are fine. A class is for state with an
  invariant.
- A guard only some callers need is a `bool` template parameter with an
  `if constexpr` branch, never an unconditional runtime check. Audit the
  call sites first, each with file:line. When none needs it, the guard
  goes and a debug assertion stays.

## Public API design rounds

- Header first: rewrite the public header to its final shape, old types
  removed, no aliases or shims; the user refines it over review rounds;
  only then implement and fix callers, tests, and bindings.
- After the rewrite and after each revision, syntax-check a scratch stub
  that includes the header, instantiates every public class, and calls
  every public function, with the flags of one `compile_commands.json`
  entry. The tree is not built and nothing is committed before the
  implementation step.

## WIP review

- No include or header hygiene findings until the user announces the lint
  stage.
