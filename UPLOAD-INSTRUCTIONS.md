# Create the GitHub repo and upload

Repo name: `northstar-care-grc` under github.com/precious-azun

## Option A — GitHub website (easiest)
1. Go to https://github.com/new
2. Owner: precious-azun. Repository name: northstar-care-grc. Public. Do NOT tick "Add a README" (this folder already has one).
3. Create repository.
4. On the empty repo page, click "uploading an existing file".
5. Drag in all files/folders from this northstar-grc-github folder (unzip first if using the zip).
6. Commit message: `Week 1: Precious People Care Group page one template`
7. Commit. Check README renders on the repo home page.
8. Pin the repo on your GitHub profile and add the link to LinkedIn / CV only after page one is filled in.

## Option B — Git command line
```bash
cd northstar-grc-github
git init
git add .
git commit -m "Week 1: Precious People Care Group page one template"
git branch -M main
git remote add origin https://github.com/precious-azun/northstar-care-grc.git
git push -u origin main
```
Create the empty repo on github.com/new first (same name, no README).

## Weekly routine
1. Finish the lesson, fill that week's README.
2. Add the artifact file to the week folder.
3. Update risk-register.csv / ai-inventory.csv if changed.
4. Commit with a clear message, e.g. `Week 2: asset inventory`.
5. Never upload real employer, client, or patient information. Fictional only.
