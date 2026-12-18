# Verify

- Research before recommending (`git log -S`, upstream docs, run it).
- `/pstack:principle-prove-it-works`: the real artifact, rendered output,
  measured data. Never a proxy, a build log, or a derivation from the code.
- Every number and choice names its source. An unmeasured number is never
  reported as a measurement.
- A bug fix reproduces before and after.
- A hand edit to a generated config is cross-checked: run the tool's updater
  on a scratch copy, diff, and report any deviation beyond the expected.
