# Deploying William Palmer's Website to GitHub Pages

This is a mirror of https://www.asc.ohio-state.edu/palmer.2/, cloned on 2026-02-17.

## Quick Setup (5 minutes)

### 1. Create a GitHub repository

```bash
cd ~/code/fun/william-palmer
gh repo create william-palmer --public --source=. --push
```

Or if you prefer private (GitHub Pages works with private repos on paid plans):

```bash
gh repo create william-palmer --private --source=. --push
```

### 2. Enable GitHub Pages

```bash
gh api repos/{owner}/william-palmer/pages \
  -X POST \
  -f source.branch=main \
  -f source.path=/
```

Or do it in the browser:
1. Go to your repo on GitHub
2. Settings > Pages
3. Source: "Deploy from a branch"
4. Branch: `main`, folder: `/ (root)`
5. Click Save

### 3. Wait a minute, then visit your site

Your site will be live at: `https://<your-username>.github.io/william-palmer/`

The entry point is `index.htm`.

## Important Notes

- **Size**: The repo is ~1.3 GB (mostly Sedona trail photos). GitHub repos have a soft limit of 1 GB, but this should still work. If you run into issues, consider using Git LFS for the large JPG files.
- **GitHub Pages limit**: GitHub Pages sites have a 1 GB soft limit. If deployment fails, you may need to optimize images or use an alternative host (see below).
- **Custom domain** (optional): If you want something like `palmer.yourdomain.com`, add a CNAME file and configure DNS per GitHub's docs.

## Alternative Hosts (if GitHub Pages has size issues)

### Netlify (free, no size limit issues)
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
cd ~/code/fun/william-palmer
netlify deploy --prod --dir=.
```

### Cloudflare Pages (free, generous limits)
1. Push to GitHub first (step 1 above)
2. Go to https://dash.cloudflare.com > Pages > Create a project
3. Connect your GitHub repo
4. Build settings: leave blank (static site, no build step)
5. Deploy

## Verifying the Clone

To check if any files were missed, you can re-run the mirror command:

```bash
cd ~/code/fun/william-palmer
wget --mirror --convert-links --adjust-extension --page-requisites \
     --no-parent -P . https://www.asc.ohio-state.edu/palmer.2/
```

wget will skip files already downloaded and only grab anything new.
