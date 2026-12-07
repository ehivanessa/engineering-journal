## Engineering Journal — Week 5

*30 November–6 December 2026 · A5 Async, Errors, Packaging · Sprint 3*

**Learned**
- Async pays off only when independent waits can overlap, and it is cooperative: one blocking call freezes every task. In my measurements one thread hop around ingestion gave no consistent gain, and `gather` over three books ran in 0.46x the time only once I added a pretend 0.2 s wait per book.
- Decide before measuring. I wrote the expectation and the rule first (at least 10% faster on every fixture, by more than the run-to-run spread), and the numbers then said: ingestion stays synchronous.
- Exception design: one base class (`AsofarError`), a type per failure, `raise ... from` to keep the cause, and `except` only for what the program can handle. `run_parse` catches `AsofarError` and `OSError` but not `Exception`, so a bug still ends in a traceback.
- structlog: one JSON object per event on stderr, with context such as the book's name attached by `bound_contextvars` (Java's MDC with the cleanup built in). The program configures logging once; a library never does it on import.
- A package is tested by installing it. `pip install .` in an empty environment catches what `pytest` can't: a dependency in the dev group, a missing `py.typed`, an entry point that points nowhere.

**Built**
- The error hierarchy (`AsofarError`, the book-file errors, `MalformedBookError`): `open_book` raises them with the original error as the cause, and `parse` raises `MalformedBookError` instead of `ValueError`.
- `scripts/measure_ingest.py` and `docs/async-measurement.md`: the measurement, the decision rule and the decision.
- JSON logging with context and the `asofar parse BOOK --out UNITS` command: exit status 0, 1 or 2, failure paths tested, output written to a `.partial` file and moved into place only when the whole run succeeds.
- Packaging: entry point, `python -m asofar`, `py.typed`, and `scripts/check_install.py`, which installs the project into an empty environment, runs the command, and also runs in CI. PR #4 merged, 72 tests.

**Problem**

The first version of my measurement write-up carried numbers from the worked example, not from my own runs.

**Solution**

I ran `scripts/measure_ingest.py` on my machine and rewrote the table, the Result and the Decision from those runs, then separated the real-disk and slow-disk ratios so the two cases can't be mixed up. Numbers in a write-up come only from runs I can repeat.

**Next week**
- Provision a VPS or local VM, harden SSH (keys only, no root login) and deploy the package by hand.
- A Makefile (`install`, `test`, `lint`, `run`) and `.env` handling.
- A README quickstart a stranger can follow from start to finish.
