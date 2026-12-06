# Day 8: Connecting to a Remote

## 1. Create a Remote Repository
**Task:** Go to a service like GitHub and create a new, empty repository.
**Command:**
gh repo create git-day1-lab --private --description "Git track lab (MasterFabric Academy)"
**Answer:**
https://github.com/SquWave/git-day1-lab

## 2. Connect Your Local Repository
**Task:** Use the `git remote add` command to link your local repository to the remote one.
**Command:**
git remote add origin https://github.com/SquWave/git-day1-lab.git
**Answer:**
git-day1-lab adlı oluşturduğum repoya bağladım

## 3. Verify the Connection
**Task:** Use `git remote -v` to see that the remote repository has been successfully added.
**Command:**
git remote -v
**Answer:**
origin  https://github.com/SquWave/git-day1-lab.git (fetch)
origin  https://github.com/SquWave/git-day1-lab.git (push)

## Notes
- Bugün öğrendiğim en önemli şey: local-github bağlantısı remote ile nasıl yapılır
