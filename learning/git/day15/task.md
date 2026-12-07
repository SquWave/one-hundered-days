# Day 15: Stashing Changes

## 1. Make Some Changes
**Task:** Modify some files in your working directory.
**Command:**
"WIP stash practice" | Add-Content -Encoding utf8 README.md
git status
**Answer:**
README.md dosyasında değişiklik yaptım ama commit etmedim

## 2. Stash the Changes
**Task:** Use `git stash` to save your changes without committing them.
**Command:**
git stash push -m "WIP README stash practice"
git status
git stash list
**Answer:**
status clean di, stash list stash edilen değişikliği gösterdi

## 3. Switch Context
**Task:** Switch to a different branch to work on something else.
**Command:**
git switch feature/push-demo
git status
**Answer:**
feature/push-demo adlı branch'e geçtim ve working tree clean di

## 4. Re-apply the Changes
**Task:** Come back to your original branch and use `git stash pop` to get your stashed changes back.
**Command:**
git switch master
git stash pop
git status
git stash list
**Answer:**
WIP geri geldi, stash list clean

## Notes
- Bugün öğrendiğim en önemli şey: git stash nedir, ne zaman kullanılır ve commit ile farkı nedir
