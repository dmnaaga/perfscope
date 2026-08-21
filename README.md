# PerfScope Documentation

Public documentation website for **PerfScope**, a Snowflake Native App for query-performance and cost analysis.

## Local development

```bash
python -m pip install -r requirements.txt
mkdocs serve
```

Then open:

```text
http://127.0.0.1:8000
```

## Deploy to GitHub Pages

1. Create a public GitHub repository, for example `perfscope-docs`.
2. Push this repository to the `main` branch.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **GitHub Actions**.
5. The included workflow will build and deploy the site.
6. After deployment, update `site_url` in `mkdocs.yml` with your real GitHub Pages URL.

Typical URL:

```text
https://<github-organization>.github.io/perfscope-docs/
```

## Push commands

```bash
git init
git add .
git commit -m "Add PerfScope documentation"
git branch -M main
git remote add origin https://github.com/<YOUR_ORG>/perfscope-docs.git
git push -u origin main
```
