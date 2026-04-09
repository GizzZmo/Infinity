# Developer's Codex: Contribution Guidelines

> *You are not just a "dev"; you are a digital artisan.*

This document outlines the non-negotiables for contributing to this repository. Follow these standards to maintain the **Triple-S Tier** of excellence.

---

## Commit Messages

Every commit message should be **descriptive and meaningful**. Treat every commit as a journal entry in the history of progress.

**Good:**
```
Add golden-ratio layout engine for biometric canvas renderer
```

**Avoid:**
```
fix stuff
wip
update
```

---

## Documentation

- Use precise, clear language. If a reader cannot understand the *why*, the *how* is useless.
- Include visual flowcharts where architecture or data flow is complex.
- For mathematical concepts, use LaTeX notation (e.g., $f(x) = \sin(\omega t + \phi)$) in Markdown where supported.
- Every public function, class, and module must have a docstring or comment block explaining its purpose.

---

## Refactoring Philosophy

Follow the **Minimalist Standard**:

> *"Delete code until only the essential remains. Perfection is reached when there is nothing left to take away."*

- Remove dead code and unused imports before opening a pull request.
- Prefer clarity over cleverness.
- Keep functions small and focused on a single responsibility.

---

## The Recursive Design Loop

Before writing a single line of code, run through the **Heuristic Heart** loop:

1. **Observe** — What human friction point does this change address?
2. **Quantify** — How can the problem be expressed precisely?
3. **Humanize** — What is the simplest, most elegant solution?
4. **Execute** — Build with precision and intentionality.

---

## Pull Request Checklist

Before submitting a PR, confirm:

- [ ] Commit messages are descriptive and explain the *why*
- [ ] All new code is documented
- [ ] Dead code and unused imports have been removed
- [ ] The change addresses a specific, identified need
- [ ] Tests cover the new behavior (where a test suite exists)

---

*"If the math isn't beautiful, the machine will eventually fail."*
