# Day 4: Ignoring Files

## 1. Create a `.gitignore` File
**Task:** Create a new file named `.gitignore` in the root of your repository.
**Command:**
New-Item -ItemType File -Name .gitignore -Force
**Answer:**
Dosyayı daha önce oluşturduğum dizinde git ile track edilmeyecek dosyaları kaydetmek için oluşturdum.

## 2. Add Patterns to the File
**Task:** Add lines to the `.gitignore` file to specify which files and directories Git should ignore.
**Command:**
@"
*.log
.env
temp/
"@ | Set-Content -Encoding utf8 .gitignore

"secret" | Out-File -Encoding utf8 .env
"log line" | Out-File -Encoding utf8 app.log
New-Item -ItemType Directory -Name temp -Force | Out-Null
"tmp" | Out-File -Encoding utf8 temp\cache.txt
**Answer:**
log, env ve temp kalıplarını kullandım çünkü bu dosyalar hassas/gizli bilgiler içermekte

## 3. Verify the Ignored Files
**Task:** Use `git status` to confirm that the ignored files are no longer showing up as untracked.
**Command:**
git status
**Answer:**
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        .gitignore

nothing added to commit but untracked files present (use "git add" to track)

gitignore dosyasına kaydettiğim kalıplar git status yazınca çıkmadı, sadece gitignore dosyasının track edilmediği bilgisi yer aldı

## Notes
- Bugün öğrendiğim en önemli şey: gitignore dosyasının önemi ve hassas/gizli bilgiler içere dosya ve klasörleri gizlemenin yolu
