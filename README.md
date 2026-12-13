# NanoConnect website

Static site: plain HTML, no build step.

- `index.html`: forside
- `binmate.html`, `om-os.html`, `kontakt.html`
- `nyheder.html`: ready for later, not linked in the menu yet
- `assets/`: images and favicon

## Deploy on Coolify

1. Push this folder to a Git repository (GitHub, GitLab, Gitea …).
2. In Coolify: **+ New → Application → Public/Private Repository** and pick the repo and branch.
3. **Build Pack: Static**, Base directory `/`, web server Nginx.
4. Enter your domain (e.g. `https://nanoconnect.dk`). Point the domain's DNS A record to the Coolify server's IP first.
5. **Deploy**.

Alternative: choose **Build Pack: Dockerfile**. The included `Dockerfile` serves the files with nginx on port 80.

To update the site: replace the files, commit, and redeploy (or turn on automatic deploys on push).
