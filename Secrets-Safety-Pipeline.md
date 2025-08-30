# Secrets Safety

We have three layers of safety to prevent committing secrets:
1. ignore files
2. pre-commit hook
3. CI checks

---

## Ignore files

- .gitignore ensures that sensitive files (e.g., `.env`) are not tracked by git in the first place.
- This should prevent mistakes before they even reach the commit stage.

---

## Local Pre-commit Hook

- To catch any accidental staging of sensitive files. It aborts the commit if such files are detected.
- At the moment, it only checks for `.env` file.
- Future plans include expanding this to check for other sensitive files as well as scanning for patterns that resemble secrets (e.g., API keys, passwords).

#### Setup (run once after cloning the repo)

```bash
chmod +x .hooks/pre-commit
git config core.hooksPath .hooks
```

---

## CI Checks

- As a final safeguard, our CI pipeline includes a step that scans the commit history for any sensitive information.
- If any secrets are detected, the CI build will fail, preventing the code from being pushed/merged.
- This acts as a last line of defense against accidental exposure of sensitive data.
- Future plans include integrating with secret scanning tools for more robust detection (Gitleaks).
