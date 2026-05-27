# Deployment Runbook for Tic-Tac-Toe

## Prerequisites
- Git installed and configured
- SSH key set up for github-harvistx (host: github-harvistx)
- GitHub repository created at https://github.com/harvistx/tic-tac-toe
  (create manually at github.com before Step 1 — repository must exist before cloning)

## Step 0 — Create GitHub Repository
Go to https://github.com/new and create a new repository:
- Owner: harvistx
- Name: tic-tac-toe
- Visibility: Public (required for GitHub Pages on free tier)
- Do not initialize with README, .gitignore, or license
Expected: Empty repository created at github.com/harvistx/tic-tac-toe

## Step 1 — Clone the repository
git clone git@github-harvistx:harvistx/tic-tac-toe.git
Expected: Repository cloned to local directory tic-tac-toe

## Step 2 — Navigate to project directory
cd tic-tac-toe
Expected: Current directory changed to /path/to/tic-tac-toe

## Step 3 — Verify source file exists
ls -la src/index.html
Expected: src/index.html listed with read permissions

## Step 4 — Create orphan gh-pages branch
git checkout --orphan gh-pages
Expected: Switched to new branch 'gh-pages'

## Step 5 — Remove default files (if any)
git rm -rf .
Expected: Files removed from index, working directory clean

## Step 6 — Copy source to root for GitHub Pages
cp src/index.html .
Expected: index.html copied to repository root

## Step 7 — Add and commit the file
git add index.html
git commit -m "Deploy tic-tac-toe to GitHub Pages"
Expected: New commit with message "Deploy tic-tac-toe to GitHub Pages"

## Step 8 — Push to GitHub Pages
git push origin gh-pages
Expected: Branch pushed successfully, GitHub Pages build triggered

## Verification
- Visit https://harvistx.github.io/tic-tac-toe/ (repository name may vary)
- Confirm the tic-tac-toe game loads and is playable
- Check that clicking cells places X/O alternately
- Verify win/draw detection works
- Confirm reset button clears the board