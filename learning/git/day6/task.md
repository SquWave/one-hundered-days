# Day 6: Merging

## 1. Switch to the Main Branch
**Task:** Go back to your main branch using `git checkout main` (lab’de `master` olabilir).
**Command:**
git switch master
git branch
**Answer:**
master ana branchine geçtim ve git branch ile doğruladım

## 2. Merge the Feature Branch
**Task:** Use the `git merge` command to integrate the changes from your feature branch into the main branch.
**Command:**
git merge feature/readme-update
**Answer:**
feature/readme-update ile master branchlerini merge ettim (master ana branch) ve Fast-forward oldu

## 3. Verify the Merge
**Task:** Check the log to see the new merge commit and confirm that the changes are now present in the main branch.
**Command:**
git log --graph --oneline --all
git show HEAD:README.md
**Answer:**
HEAD etiketi master da ve README'de feature değişikliği mevcut

## Notes
- Bugün öğrendiğim en önemli şey: branchler nasıl merge edilir
