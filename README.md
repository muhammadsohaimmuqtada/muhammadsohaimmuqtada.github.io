# muhammadsohaimmuqtada.github.io

Personal GitHub Pages research hub for Post-Quantum Cryptography (PQC) engineering, implementation security, quantum algorithms, and QKD / network security.

## Publish to GitHub Pages

Create an empty public repo named `muhammadsohaimmuqtada.github.io` on GitHub, then run:

```bash
cd /home/kali/Downloads/muhammadsohaimmuqtada.github.io
git init -b main
git add .
git commit -m "Initial GitHub Pages site with pq-zk post"
git remote add origin https://github.com/muhammadsohaimmuqtada/muhammadsohaimmuqtada.github.io.git
git push -u origin main
```

GitHub Pages automatically builds Jekyll sites from `main` (Settings → Pages → Deploy from a branch: `main` / `/ (root)`).

## Add a New Post (Hermes Workflow)

Copy `canonical.md` from `research-publisher/drafts/<slug>/` into `_posts/YYYY-MM-DD-<slug>.md`, review, commit, and push.
