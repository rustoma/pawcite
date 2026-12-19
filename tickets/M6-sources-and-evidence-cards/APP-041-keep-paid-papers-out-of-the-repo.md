---
id: APP-041
title: Keep paid papers out of the repo
milestone: APP-M6 · Sources and evidence cards
labels: ci, data
size: S (about 45 min)
depends_on: APP-040
---

# APP-041 · Keep paid papers out of the repo

## Goal
Your own PDFs live in a git-ignored `library/` folder, and both a pre-commit hook and a CI check
stop any PDF from being committed.

## Why it matters
The repo is public. One careless `git add .` could publish a paper you paid for.

## You will learn
- `.gitignore` patterns, and `git check-ignore -v` to see which rule matched a file.
- A local pre-commit hook with `language: fail`, which blocks matching files and prints a message.
- Defence in depth: the hook protects your laptop; CI protects the repo.

## Steps
1. Add `library/` and `*.pdf` to `.gitignore`.
2. Add a hook to `.pre-commit-config.yaml`:
   ```yaml
   - repo: local
     hooks:
       - id: no-pdfs
         name: no PDFs in the repo (see docs/sources-policy.md)
         entry: PDFs must not be committed. Keep papers in library/.
         language: fail
         files: \.pdf$
   ```
3. In `.github/workflows/python.yml`, add a step that fails if `git ls-files '*.pdf'` prints
   anything.
4. Try it: put a PDF in `data/`, run `git add -f`, then try to commit. The hook blocks it.
5. Try CI on a throwaway branch with `--no-verify`, watch it fail, then delete the branch.
6. Add a line to `docs/sources-policy.md`: where `library/` is, and that it is never uploaded.

## Acceptance criteria
- [ ] A force-added PDF cannot be committed (screenshot of the hook message in the pull request).
- [ ] CI failed on the throwaway branch.

## Explain it back
1. Why have both a pre-commit hook and a CI check?
2. What does `git check-ignore -v library/paper.pdf` tell you?
