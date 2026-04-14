# CLAUDE.md — skills-introduction-to-github

## Project Overview

This is a **GitHub Skills educational exercise** titled "Introduction to GitHub." It is an interactive, self-paced course that teaches beginners the core GitHub workflow: creating branches, committing files, opening pull requests, and merging them.

There is no application source code. The repository consists entirely of:
- **Markdown files** — instructional content for learners
- **GitHub Actions YAML** — automation that validates learner progress and posts next steps

**License:** MIT (copyright GitHub, Inc.)

---

## Repository Structure

```
/
├── CLAUDE.md                          # This file
├── README.md                          # Welcome page shown to the learner
├── LICENSE                            # MIT License
├── .gitignore                         # Standard binary/log/OS file exclusions
└── .github/
    ├── steps/                         # Instructional content, one file per step
    │   ├── 1-create-a-branch.md       # Step 1 instructions
    │   ├── 2-commit-a-file.md         # Step 2 instructions
    │   ├── 3-open-a-pull-request.md   # Step 3 instructions
    │   ├── 4-merge-your-pull-request.md  # Step 4 instructions
    │   └── x-review.md               # Final recap shown after exercise completion
    └── workflows/                     # GitHub Actions automation
        ├── 0-start-exercise.yml       # Entry point — triggered on push to main
        ├── 1-create-a-branch.yml      # Validates step 1 completion
        ├── 2-commit-a-file.yml        # Validates step 2 completion
        ├── 3-open-a-pull-request.yml  # Validates step 3 completion
        └── 4-merge-your-pull-request.yml  # Finalizes exercise on PR merge
```

---

## How the Exercise Works (GitHub Actions Sequence)

The exercise is driven by a **sequential workflow gating pattern**:

1. **`0-start-exercise.yml`** — Triggered by a push to `main`. Creates the exercise issue and posts the step 1 instructions from `.github/steps/1-create-a-branch.md`. Enables workflow 1, disables itself.

2. **`1-create-a-branch.yml`** — Triggered by a push to `my-first-branch`. Validates that the branch exists, then posts step 2 instructions. Enables workflow 2, disables itself.

3. **`2-commit-a-file.yml`** — Triggered by a push to `my-first-branch`. Validates that `PROFILE.md` exists on that branch, then posts step 3 instructions. Enables workflow 3, disables itself.

4. **`3-open-a-pull-request.yml`** — Triggered by pull request events. Validates that a PR titled "Add my first file" exists with a non-empty description. Posts step 4. Enables workflow 4, disables itself.

5. **`4-merge-your-pull-request.yml`** — Triggered when a PR is closed (merged). Posts the final review content from `.github/steps/x-review.md`.

**Key pattern:** Each workflow enables the next step and disables itself to enforce linear progression. Learners cannot skip steps.

---

## Key Files

| File | Purpose |
|---|---|
| `README.md` | Entry point for the learner; contains a badge linking to the exercise issue |
| `.github/steps/*.md` | Instructional Markdown posted as GitHub issue comments at each step |
| `.github/workflows/0-start-exercise.yml` | Bootstraps the exercise when the repo is first used |
| `.github/workflows/1-4-*.yml` | Step validators; each checks one learner action |

---

## Conventions

### Workflow Patterns
- All workflows use `actions/checkout@v4` for repo access.
- Reusable actions from `skills/exercise-toolkit` (external) provide common operations (posting comments, enabling/disabling workflows).
- Permissions are scoped per workflow: `contents`, `actions`, and `issues` only as needed.
- Validation results are passed as JSON via action outputs.
- GitHub CLI (`gh`) is used within workflow steps for issue/PR operations.

### Naming Conventions
- Workflow files are numbered (`0-`, `1-`, `2-`, etc.) to reflect execution order.
- Step instruction files in `.github/steps/` use the same numeric prefix.
- The learner's branch must be named exactly `my-first-branch` — workflows key on this name.
- The learner's PR must be titled exactly `"Add my first file"` — workflow 3 validates this string.

### Instructional Content
- Step files in `.github/steps/` are written in GitHub-flavored Markdown.
- They use collapsible `<details>` blocks for hints and additional guidance.
- Each file begins with a recap of the previous step and ends with the next task.

---

## Working on This Repository

### Active Development Branch
All changes for AI-assisted work should go to:
```
claude/add-claude-documentation-se370
```

### How to Modify Exercise Steps
1. Edit the relevant `.github/steps/*.md` file.
2. The content is posted verbatim as a GitHub issue comment by the corresponding workflow.
3. No build step is needed — changes take effect on the next workflow run.

### How to Modify Workflows
1. Edit the relevant `.github/workflows/*.yml` file.
2. Validate YAML syntax before committing (no linter is configured; use a YAML validator).
3. Be careful with the enable/disable workflow gating logic — breaking it will prevent learners from progressing.

### Commit Style
- Use clear, imperative commit messages (e.g., `Update step 2 instructions`, `Fix PR validation logic`).
- No automated tests exist; verify changes by reviewing workflow logic manually.

### Pushing Changes
```bash
git push -u origin claude/add-claude-documentation-se370
```

---

## What This Repo Does NOT Have
- No package manager (no `package.json`, `requirements.txt`, etc.)
- No test suite
- No linter or formatter configuration
- No Docker or containerization
- No application code of any kind
