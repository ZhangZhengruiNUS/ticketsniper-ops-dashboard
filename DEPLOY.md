# Deploy To GitHub Pages

## Recommended Structure

This folder is the publish-only repository for the ops dashboard static site.
Do not push the parent `TicketSniper` repository to GitHub if you want to keep the ticketing code private.

## What Is Already Prepared

- `index.html` is in the repository root.
- `version.json` is in the repository root and exposes the current build version / generation time for freshness checks.
- Report links inside the dashboard have been rewritten for GitHub Pages.
- Referenced report HTML files and their required static assets have been copied into `logs/`.
- `.nojekyll` is included so GitHub Pages can serve the files directly without unwanted Jekyll processing.

## First-Time Push

1. Open a terminal in this folder:

```powershell
cd "E:\Cursor Project\TicketSniper\dashboard_pages"
```

2. Confirm this folder is an independent Git repository:

```powershell
git status
```

3. Add your GitHub repository as the remote:

```powershell
git remote add origin https://github.com/<your-user>/<your-pages-repo>.git
```

If `origin` already exists, use:

```powershell
git remote set-url origin https://github.com/<your-user>/<your-pages-repo>.git
```

4. Commit and push:

```powershell
git add .
git commit -m "deploy: publish ops dashboard site"
git push -u origin main
```

## Enable GitHub Pages

After the repository is on GitHub:

1. Open the repository on GitHub.
2. Go to `Settings`.
3. In the left sidebar, open `Pages`.
4. Under `Build and deployment`, set `Source` to `Deploy from a branch`.
5. Select branch `main`.
6. Select folder `/(root)`.
7. Click `Save`.

After GitHub finishes the deployment, the site URL is usually:

- `https://<your-user>.github.io/<your-pages-repo>/` for a project site
- `https://<your-user>.github.io/` for a user site repository named `<your-user>.github.io`

## Updating The Site Later

When `dashboard/ops_dashboard.html` changes in the main project:

1. Re-run the export script from the parent repository:

```powershell
cd "E:\Cursor Project\TicketSniper"
.\.venv\Scripts\python.exe tools\dashboard\export_github_pages_site.py
```

2. Return to this folder and push the updated static files:

```powershell
cd "E:\Cursor Project\TicketSniper\dashboard_pages"
git add .
git commit -m "deploy: refresh ops dashboard site"
git push
```

## Official References

- GitHub Docs: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- GitHub Docs: https://docs.github.com/pages/setting-up-a-github-pages-site-with-jekyll
