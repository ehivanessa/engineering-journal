## Engineering Journal — Week 3

*23–29 November 2026 · A4 Decorators, Context Managers, Generators · Sprint 2*

**Learned**
  - what a generator's frame does at yield, tracemalloc, and why a measurement needs a control.

**Built**
  - @timed, open_book, the streaming parser with tests on three real books, and PR #3 merged.

**Problem**
- scripts/report.py said 59 chapters for Pride and Prejudice, and the book has 61. Chapter 1 also started with [Illustration] instead of "It is a truth universally acknowledged".Problem and Solution: the two heading spellings you found on Saturday, and how you found and fixed them.
- two headings didn't match the pattern. Chapter XLVI. isn't in capitals, and Chapter I.] has a stray closing bracket left over from an illustration caption.

**Solution**
- added re.IGNORECASE and an optional \]? to HEADING, plus a test with both spellings. The report then said 61

**Next week**
 - Convert one blocking I/O path to async and measure the difference.
 - A custom exception hierarchy plus structured JSON logging.
 - A package that installs from a clean venv, with the `parse` CLI.
