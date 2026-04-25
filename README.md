# 📘 Git Branch Commands Cheat Sheet
*A practical guide to branch operations in Git version control system*

---

# 🌿 1. View Branches

## List local branches
```bash
git branch
```

## List all branches (local + remote)
```bash
git branch -a
```

## List remote branches
```bash
git branch -r
```

## Show tracking info
```bash
git branch -vv
```

---

# 🌱 2. Create Branch

## Create a new branch
```bash
git branch feature/payment
```

## Create + switch
```bash
git switch -c feature/payment
```

---

# 🔄 3. Switch Branch

```bash
git switch main
git switch feature/payment
```

---

# ✏️ 4. Rename Branch

```bash
git branch -m feature/payments
git branch -m old-name new-name
```

---

# ❌ 5. Delete Branch

## Safe delete
```bash
git branch -d feature/payment
```

## Force delete
```bash
git branch -D feature/payment
```

---

# 🌐 6. Delete Remote Branch

```bash
git push origin --delete feature/payment
```

---

# 🔀 7. Merge Branch

```bash
git switch main
git merge feature/payment
```

---

# 🔁 8. Rebase Branch

```bash
git switch feature/payment
git rebase main
```

---

# 🚀 9. Push Branch

```bash
git push origin feature/payment
git push -u origin feature/payment
```

---

# 📥 10. Pull Changes

```bash
git pull origin main
```

---

# 🔗 11. Track Remote Branch

```bash
git branch --track feature/payment origin/feature/payment
```

---

# 📍 12. Current Branch

```bash
git branch --show-current
```

---

# 🔍 13. Compare Branches

```bash
git diff main..feature/payment
```

---

# 📊 14. Merged / Not Merged

```bash
git branch --merged
git branch --no-merged
```

---

# 📦 15. Stash

```bash
git stash
git switch main
git stash pop
```

---

# 🧹 16. Clean Remote

```bash
git fetch --prune
```

---

# 🍒 17. Cherry Pick

```bash
git cherry-pick abc123
```

---

# 🔄 18. Reset

## Soft reset
```bash
git reset --soft HEAD~1
```

## Hard reset
```bash
git reset --hard HEAD~1
```

---

# 🌍 19. Create from Remote

```bash
git switch -c feature/payment origin/feature/payment
```

---

# ⚡ 20. Force Push

```bash
git push origin feature/payment --force
```

---

# 🧭 21. Workflow Example

```bash
git switch -c feature/login
git add .
git commit -m "Add login API"
git push -u origin feature/login
```

```bash
git switch main
git pull
git merge feature/login
```

```bash
git branch -d feature/login
git push origin --delete feature/login
```
