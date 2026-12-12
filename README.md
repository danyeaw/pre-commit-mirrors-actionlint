# actionlint pre-commit hook

pre-commit hook of actionlint with conda as a `language` / package manager.

For pre-commit: see [here](https://github.com/pre-commit/pre-commit)

For actionlint: see [here](https://github.com/rhysd/actionlint)

## Using actionlint with pre-commit and conda:

Add this to your `.pre-commit-config.yaml`

```yaml
 - repo: https://github.com/danyeaw/pre-commit-mirrors-actionlint
   rev: ''  # Use the sha / tag you want to point at
   hooks:
     - id: actionlint-conda
```
