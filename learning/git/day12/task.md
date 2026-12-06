# Day 12: Undoing Changes

## 1. Unstage a File
**Task:** Use `git reset` to remove a file from the staging area.
**Command:**
"oops staging practice" | Out-File -Encoding utf8 undo-practice.txt
git add undo-practice.txt
git status
git reset undo-practice.txt
git status
**Answer:**
reset sonrası dosya untracked olarak kaldı

## 2. Undo a Commit
**Task:** Use `git reset` to go back to a previous commit, discarding the changes from the more recent commits.
**Command:**
git add undo-practice.txt
git commit -m "Practice commit to reset"
git log --oneline -3
git reset --hard HEAD~1
git log --oneline -3
git status
**Answer:**
bir önceki commite döndüm, hard reset olduğu için dosya ve commit tamamen kayboldu

## 3. Revert a Commit
**Task:** Use `git revert` to create a new commit that undoes the changes of a previous commit.
**Command:**
"bad change to revert" | Out-File -Encoding utf8 revert-me.txt
git add revert-me.txt
git commit -m "Add revert-me (will revert)"
git log --oneline -3
git revert HEAD --no-edit
git log --oneline -3
**Answer:**
git reset stage e eklenen bir dosyayı kaldırmak, git revert hatalı yapılan bir commiti geri almak için kullanırım. logda revert işlemine de ait commit görünmekte

## Notes
- Bugün öğrendiğim en önemli şey: reser ve revert nedir, ne zaman kullanılır
