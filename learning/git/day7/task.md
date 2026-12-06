# Day 7: Resolving Merge Conflicts

## 1. Create a Merge Conflict
**Task:** Intentionally create a situation where Git cannot automatically merge two branches.
**Command:**
git switch master
"Master version of the title" | Set-Content -Encoding utf8 README.md
git add README.md
git commit -m "Update README title on master"

git switch -c feature/conflict-demo 8fa8d8b
"Feature version of the title" | Set-Content -Encoding utf8 README.md
git add README.md
git commit -m "Update README title on feature"

git switch master
git merge feature/conflict-demo
**Answer:**
2 farklı branch üzerinde README dosyasında değişiklik yaparak ve daha sonra bu 2 branchi merge ederek conflict oluşturdum. Çıktıdaki 
"CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result." ifadesi yer aldı.

## 2. Identify the Conflict
**Task:** Use `git status` to see that there is a merge conflict.
**Command:**
git status
**Answer:**
On branch master
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   README.md

## 3. Resolve the Conflict
**Task:** Open the conflicting file, manually edit it to resolve the differences, and save the file.
**Command:**
Get-Content README.md

@"
Merged README title
--## Feature branch note
"@ | Set-Content -Encoding utf8 README.md
**Answer:**
"Merged README title ## Feature branch note" metnini nihai olarak bıraktım. 

## 4. Complete the Merge
**Task:** Use `git add` to mark the conflict as resolved, and then `git commit` to finish the merge.
**Command:**
git add README.md
git commit -m "Merge feature/conflict-demo; resolve README conflict"
git status
**Answer:**
git status ile conflict yaşanmadığını doğruladım

## Notes
- Bugün öğrendiğim en önemli şey: conflict neden ve nasıl oluşur, nasıl düzeltilir
