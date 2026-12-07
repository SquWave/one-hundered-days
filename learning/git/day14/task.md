# Day 14: Cherry-Picking

## 1. Identify a Commit
**Task:** Find a specific commit on one branch that you want to apply to another.
**Command:**
git log --oneline -5
**Answer:**
feature/rebase-practice branch'inden efc8c51 hash

## 2. Cherry-pick the Commit
**Task:** Use the `git cherry-pick` command to apply that single commit to your current branch.
**Command:**
git switch master
git cherry-pick efc8c51
git log --oneline -3
**Answer:**
master adlı branch'e uyguladım, git log ile doğruladım, conflict olmadı

## Notes
- Bugün öğrendiğim en önemli şey: cherry-pick nedir ve ne zaman kullanılır, merge'den farkı nedir
