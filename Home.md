# Tagging APL Charts

We need to tag `apl-charts` versions to ensure each APL version uses a compatible chart version.  
This avoids unintended changes from `main` and allows safe merges without affecting production deployments.

---

## Steps for Creating a Tag and Pushing It

### 1. Clone `apl-charts` Repo and Reset to `main`

```bash
git clone https://github.com/linode/apl-charts.git
cd apl-charts
git checkout main
git reset --hard origin/main
```

### a) Tagging the Latest Commit on main

```bash
git tag <tagname>
# e.g. git tag v1.0.1
```
```bash
git push origin <tagname>
# e.g. git push origin v1.0.1
```

### b) Tagging an Earlier Commit on main
```bash
git tag <tagname> <commit-hash>
# e.g. git tag v1.0.2 bf712c5
```
```bash
git push origin <tagname>
# e.g. git push origin v1.0.2
```


## How to Delete a Tag on Remote

```bash
git push origin :refs/tags/<tagname>
# e.g. git push origin :refs/tags/v1.0.2
```