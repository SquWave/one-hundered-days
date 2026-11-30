# Day 2: Staging & Committing

## 1. Create a New File
**Task:** Add a new file to your repository.
**Command:**
"Merhaba Git" | Out-File -Encoding utf8 README.md
**Answer:**
git add komutunu kullanabilmek için daha önce oluşturmuş olduğum dizine README.md adında bir dosya oluşturdum.

## 2. Stage the File
**Task:** Use the `git add` command to add the file to the staging area.
**Command:**
git add README.md
**Answer:**
README.md dosyasını staging area'ya ekledim.

## 3. Commit the Changes
**Task:** Use the `git commit` command to save the staged changes to the repository's history.
**Command:**
git commit -m "Add README with project intro"
**Answer:**
Staging area'da bulunan dosyayı repoya kaydettim.

## 4. Write a Good Commit Message
**Task:** Practice writing a clear and concise commit message.
**Command:**
git log -1
**Answer:**
Mesaj, kısa ve net bir şekilde README dosyasının eklendiğini anlatıyor.

## Notes
- Bugün öğrendiğim en önemli şey: Commit mesajının önemi ve nasıl olması gerektiği