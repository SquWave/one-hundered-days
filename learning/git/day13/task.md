# Day 13: Interactive Rebase

## 1. Start an Interactive Rebase
**Task:** Use `git rebase -i` to begin an interactive rebase session for your last few commits.
**Command:**
git switch -c feature/rebase-practice

"one" | Out-File -Encoding utf8 rebase-a.txt
git add rebase-a.txt
git commit -m "Add rebase-a"

"two" | Out-File -Encoding utf8 rebase-b.txt
git add rebase-b.txt
git commit -m "Add rebase-b"

"three" | Out-File -Encoding utf8 rebase-c.txt
git add rebase-c.txt
git commit -m "Add rebase-c"

git rebase -i HEAD~3
**Answer:**
editörde son yaptığım 3 commiti gördüm

## 2. Squash Commits
**Task:** Combine multiple commits into a single, more meaningful commit.
**Command:**
git rebase -i HEAD~3

git log --oneline -5
**Answer:**
3 pick'ten 2 tanesini squash olarak değiştirdim, toplam 3 commit birleşti. final mesajı: Add rebase practice files (a, b, c)

## 3. Edit a Commit Message
**Task:** Change the message of a previous commit.
**Command:**
git rebase -i HEAD~1

git log --oneline -3
**Answer:**
mesajı reword ile Add rebase practice files (a, b, c) -> Add squashed rebase practice files olarak değiştirdim

## Notes
- Bugün öğrendiğim en önemli şey: geçmiş commitler nasıl düzenlenir
