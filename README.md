# ClubLegendProAPK Website

Static GitHub Pages site for ClubLegendProAPK.

The deploy workflow publishes only the `site/` directory. Local APK files, decompiled work folders, and keystores are intentionally ignored and should not be committed.

## Local Preview

Open `site/index.html` in a browser, or run a short local server:

```powershell
python -m http.server 8080 -d site
```

Then visit `http://localhost:8080`.

## Publish

1. Create an empty GitHub repository named `clublegendproapk`.
2. Push this repo to GitHub:

```powershell
git add .gitignore .github README.md DEPLOYMENT.md site
git commit -m "Launch ClubLegendProAPK website"
git remote add origin https://github.com/YOUR-USERNAME/clublegendproapk.git
git push -u origin main
```

3. In the GitHub repository, go to `Settings > Pages` and set the source to `GitHub Actions`.
4. The included workflow will publish `site/` on every push to `main`.

See `DEPLOYMENT.md` for GitHub Pages and Cloudflare DNS setup.
