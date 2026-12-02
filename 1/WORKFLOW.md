# Fork + Pull Request Workflow (step by step)

Roles in this demo:
- **Maintainer** (Asha) owns `asha/food-delivery-demo`  -> the *upstream* repo
- **Contributor** (Ravi) works from `ravi/food-delivery-demo` -> his *fork*

```
 upstream (asha/...)  <---- Pull Request ----  fork (ravi/...)
        |  ^                                        ^   |
 fetch/ |  | merge PR                       push    |   | clone
 pull   v  |                                        |   v
        +------------- Ravi's local clone -----------+
```

## 0. One-time setup
```bash
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"
```

## 1. Fork (GitHub website)
Open the project page -> click **Fork** -> Create fork.
You now own `YOUR-USER/food-delivery-demo`.

## 2. Clone YOUR fork & add `upstream`
```bash
git clone https://github.com/YOUR-USER/food-delivery-demo.git
cd food-delivery-demo
git remote add upstream https://github.com/asha/food-delivery-demo.git
git remote -v        # origin = your fork, upstream = original
```

## 3. Create a feature branch (never commit to main)
```bash
git switch main
git pull upstream main          # start from the latest code
git switch -c feature/filter-by-cuisine
```

## 4. Work, test, commit in small steps
```bash
# edit files...
python -m unittest discover tests
git add -A
git commit -m "Add filter_by_cuisine to restaurant listing"
```
Good commit messages: imperative, specific, one idea per commit.

## 5. Push the branch to YOUR fork
```bash
git push -u origin feature/filter-by-cuisine
```

## 6. Open the Pull Request (GitHub website)
GitHub shows **Compare & pull request**. Check:
- base repository: `asha/food-delivery-demo`, base: `main`
- head repository: `YOUR-USER/...`, compare: `feature/filter-by-cuisine`
- Fill in the PR template, link the issue (`Closes #1`), submit.

## 7. Review round
Maintainer comments -> you fix locally -> same branch:
```bash
git commit -am "Address review: document empty-result behaviour"
git push                         # PR updates automatically
```

## 8. Maintainer merges
Merge options on GitHub: *Merge commit*, *Squash and merge*, *Rebase and merge*.

## 9. Sync your fork & clean up
```bash
git switch main
git fetch upstream
git merge upstream/main          # or: git pull upstream main
git push origin main             # update your fork on GitHub
git branch -d feature/filter-by-cuisine
git push origin --delete feature/filter-by-cuisine
```

## If upstream moved on while your PR was open
```bash
git fetch upstream
git rebase upstream/main         # or: git merge upstream/main
# fix conflicts -> git add <file> -> git rebase --continue
git push --force-with-lease      # only needed after a rebase
```

## Handy commands
| Goal | Command |
|------|---------|
| See history graph | `git log --oneline --graph --all` |
| What changed? | `git status`, `git diff` |
| Undo unstaged edit | `git restore <file>` |
| Unstage | `git restore --staged <file>` |
| Save work temporarily | `git stash` / `git stash pop` |
| Fix last commit message | `git commit --amend` |

## Rules of thumb
1. One branch per feature/fix.  2. Sync with upstream often.
3. Small PRs get reviewed faster.  4. Never force-push to `main`.
