# Day 5: Branching

## 1. Create a New Branch
**Task:** Use the `git branch` command to create a new branch.
**Command:**
git branch feature/readme-update
git branch
**Answer:**
branch adını feature/readme-update olarak belirledim çünkü readme dosyası üzerinde değişiklik yaptım ve git branch komutu ile doğruladım

## 2. Switch to the New Branch
**Task:** Use `git checkout` or `git switch` to start working on the new branch.
**Command:**
git switch feature/readme-update
git branch
**Answer:**
git switch ile branch değiştirdim ve git branch çıktısında * yeni oluşturduğum feature/readme-update adlı branch'te kaldı

## 3. Make a Commit
**Task:** Create a new commit on the new branch.
**Command:**
Add-Content -Encoding utf8 README.md "`n## Feature branch note"
git add README.md
git commit -m "Document work on feature branch"
git log -1 --oneline
git status
**Answer:**
README dosyasında değişiklik yaptım ve commit mesajım "Document work on feature branch" git status çıktısında yalnızca .gitignore dosyası untracked olarak kaldı

## 4. Visualize the History
**Task:** Use `git log --graph` to see how the commit history has diverged.
**Command:**
git log --graph --oneline --all
**Answer:**
Çıktıdaki "HEAD" şuan bulunduğum ve yeni commit yaptığım branchi, "master" reponun ana branchini belirtiyor

## Notes
- Bugün öğrendiğim en önemli şey: branchin neden kullanıldığı ve nasıl kullanıldığı
