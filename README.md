# Agent Regression Pilot — An AI update can quietly break a working workflow

### 1. The problem, in one sentence
A team changes an AI agent's model or instructions and has no repeatable way to tell whether a business task that used to work now fails.

### 2. What I built
A small test runner compares an existing agent configuration with a proposed replacement.
It runs the same cases repeatedly, checks expected results and flags uncertain outcomes for people to review.
It can stop an automated release check when the new version fails a case the old version passed.

### 3. What works today
**Working evaluation prototype—not a validated customer deployment.** The Python runner produces execution logs and reviewable JSON/Markdown reports. It distinguishes **PASS, FAIL and UNCERTAIN**; an example CI workflow can fail on regression. The included cases and sample agents are illustrative, not evidence of production accuracy. [Runner details and example commands](docs/TECHNICAL_README.md).

### 4. What I learned
A good-looking AI answer is not a release decision. When repeated runs disagree, treating the result as **uncertain** is more informative than forcing a pass/fail score. This experiment demonstrates a test-and-review mechanism; it does not yet show that a particular customer's workflow became more reliable.

### 5. Who this matters to—and what comes next
**CTO / AI product team:** a starting point for deciding whether an agent change is safe to ship. **Recruiter:** evidence of practical evaluation design and release discipline. **Potential customer:** a prototype that can be adapted to their real tasks.

**Next step:** run it against a real customer's critical workflow, establish baseline failure rates and measure whether the gate catches consequential regressions.

**Related reading:** [Your best engineer just became an AI babysitter](https://itayfoyerstein.com/fast-code-slow-org/04) — practical questions about review effort and when senior engineering judgment is needed.
