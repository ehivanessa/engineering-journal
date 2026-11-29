## Engineering Journal — Week 3

*16–22 November 2026 · A3 Types & Data Modelling · Sprint 2*

**Learned**
  - Coming from Java, I'd have written a class with private fields, a constructor and getters. In Python, `@dataclass(frozen=True)` with two typed fields does the same job: attributes are public, so there are no getters, and the decorator writes the constructor.
- I'd have used loops that fill a list or a map. In Python the loops in `tokenize` and `countWords` became one-line list comprehensions, `re.findall` returns all the matches as a list (no matcher loop), and `Counter` does the counting.
- I'd have put everything in a class of static methods. In Python these are plain module-level functions, and `if __name__ == "__main__":` replaces `main`.
- I'd have written a Comparator with a `compare` method. In Python, `sorted(items, key=lambda wc: (-wc.count, wc.word))` sorts by a tuple: count descending (the minus sign), then word alphabetically.
  - Protocol vs a Java interface, TypedDict, `--strict`.
  - Dataclass vs Pydantic: data your own code builds and trusts vs data that arrives from outside.

**Built**
- both models, the tests, the docstrings, the README section, `mypy --strict` clean, PR #2 merged, `v0.2.0`.

**Problem**
- Saturday's first `Book` commit was stopped by the `ruff-format` hook.

**Solution**
- `git diff` to see what ruff changed, `git add`, then the same commit again.

**Next week**
 - `@timed` decorator + tests.
 - Context manager for resource handling + tests.
 - Streaming Gutenberg parser against the three fixtures.
