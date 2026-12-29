# Contributing to GaviMask

Thank you for helping make Zero-Trust DLP tooling stronger!

## Local Setup

```bash
git clone https://github.com/gavicode/GaviMask.git
cd GaviMask
PYTHONPATH=src python -m unittest discover -s tests -v
```

## Rules for Contributors

1. **Zero real secrets in tests or fixtures:** Always construct synthetic test keys via string concatenation or obviously invalid dummy examples so secret scanners never flag test suites.
2. **Minimize false positives:** Prefer deterministic checksum validators (e.g., mod-11 for CPF/CNPJ, Luhn for payment cards) over bare digit regexes.
3. **Zero required external dependencies:** Keep core text scanning/redaction 100% Python stdlib; image/LLM analyzers stay optional and strictly opt-in.
4. **Never echo raw secrets:** Ensure any new rule outputs masked values through `mask_sensitive_value()`.

5. **Tests come with the change:** every new rule, option or bug fix adds or updates an automated test in `tests/`. A bug fix includes a test that fails without the fix.

## How to propose a change

1. **Found a bug or have an idea?** Open an [issue](https://github.com/gavicode/GaviMask/issues) saying what you ran, what you expected and what happened. Use made-up data, never a real document or key. For a security problem, follow [SECURITY.md](SECURITY.md) instead.
2. **Sending code?** Fork the repository, create a branch and open a pull request against `main`. Say what changes for the person using the tool.
3. **Before opening it**, run the same checks as the CI:

```bash
PYTHONPATH=src python -m unittest discover -s tests -v
ruff check .
bandit -q -r src
```
