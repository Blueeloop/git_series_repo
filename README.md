# Git Series Repo

A small sandbox used to practise commits, branches, merges and pull requests. It is not an application.

## Files

- `first_alex_file.py`: the original print demo.
- `branched_file.txt`: a text file added on a branch.
- `firstr text file.txt`: an empty file whose original misspelled name is kept for Git practice.

## Practising the workflow

```bash
git clone https://github.com/Blueeloop/git_series_repo.git
cd git_series_repo
git switch -c feature/my-change
git add .
git commit -m "docs: add README"
git push -u origin feature/my-change
```

Open a pull request from the new branch and merge it to finish the exercise.

## Known issue

`first_alex_file.py` ends with `Print("I love merging and branching in git and GitHub! ")`. Python is case-sensitive, so that line raises `NameError`; the lowercase `print` call earlier in the file works. The misspelling is useful as a practice fix, but the script will not run cleanly until it is corrected.
