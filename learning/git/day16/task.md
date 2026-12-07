# Day 16: Tagging Releases

## 1. Create a Tag
**Task:** Use the `git tag` command to create a new tag for a specific commit.
**Command:**
git tag v1.0
git tag
**Answer:**
v1.0 tag'ını son clean commite koydum ve git tag ile doğruladım

## 2. Push the Tag
**Task:** Push the new tag to the remote repository so that others can see it.
**Command:**
git push origin v1.0
**Answer:**
GitHub'da relase olarak göründü, tag'ler oto. push edilmediği için ayrıca push gerekti

## 3. Explore Tag Options
**Task:** Learn how to create annotated tags that include more information.
**Command:**
git tag -a v1.1 -m "Lab release: Git track complete"
git show v1.1
git push origin v1.1
**Answer:**
lightweight sadece sürüm, annotated ise sürüm, mesaj ve metadata verisiyle işaretler, git show annotated tag'i gösterdi

## Notes
- Bugün öğrendiğim en önemli şey: tag nedir, ne zaman kullanılır, lightweight ile annotated farkı
