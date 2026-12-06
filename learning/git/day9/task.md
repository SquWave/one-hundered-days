# Day 9: Pushing Changes

## 1. Push Your Commits
**Task:** Use the `git push` command to upload your local commits to the remote repository.
**Command:**
git push -u origin master
**Answer:**
master branch'ini remote'a (github'a) push ettim ve -u ile remote-local branchleri senkronize ettim

## 2. Push a New Branch
**Task:** Learn how to push a new local branch to the remote so that others can see it.
**Command:**
git switch -c feature/push-demo
"Push demo note" | Add-Content -Encoding utf8 README.md
git add README.md
git commit -m "Add push demo note on feature branch"
git push -u origin feature/push-demo
**Answer:**
yeni oluşturduğum feature/push-demo isimli branch'i push ettim ve github'daki branch listesinden doğruladım

## Notes
- Bugün öğrendiğim en önemli şey: push nedir ve nasıl yapılır
