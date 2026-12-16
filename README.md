# cain-service-veritasengine

Veritas engine: evidence-backed claim evaluation

**Evidence:** a real pytest run of the component's suite in this environment.

```bash
python3 -m pytest -q cain-microservices/veritasengine
```

The transcript is in `EVIDENCE.txt`; `EVIDENCE.json` records the command, exit code,
Python/platform and the SHA-256 of the transcript. **Engine source is withheld** under
the IP rule, so this repository documents behaviour; it is not independently runnable
without the private source.

## What this does not claim

- A passing test suite is **not** a production assessment, a security audit, or a
  customer result.
- The tests are constructed; they are not customer data.
- External attestation of this repository: open.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** Team: Vincent Noriega (founder) and his two co-founders.

## External verification of CAIN-42
[Amanda](https://github.com/cainstudio/cain-42-external-review-ledger) signed a paid offline review of 100 public repositories (165 checks, 8 December 2026). [Darla Brown](https://zenodo.org/records/25246277) signed a reproduction of the frozen KSR-81R engine (15 December 2026; raw output not public yet). Neither covered this repository.
