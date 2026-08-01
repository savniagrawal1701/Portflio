# Savni Agrawal — Portfolio

A single static site: `index.html` + `/assets`. No build step, no framework — so any static host works.

## Run it locally with live reload

So changes show up the moment you save a file:

```bash
npx live-server
```

Run that from this folder. It opens `http://localhost:8080`, watches every file, and auto-refreshes the browser on save. (First run will ask npm to install `live-server` — say yes.)

Alternative if you use VS Code: install the **Live Server** extension, right-click `index.html` → "Open with Live Server."

## Deploy it so it updates automatically on every code change

This is the part that makes "I edit → it goes live" happen without manual re-uploading:

1. **Push this folder to GitHub.**
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/savniagrawal1701/portfolio.git
   git push -u origin main
   ```
2. **Connect it to Vercel (or Netlify) once.**
   - Go to vercel.com → "Add New Project" → import the `portfolio` repo.
   - Framework preset: **Other** (it's plain HTML, no build command needed).
   - Click Deploy. You'll get a live URL like `savni-portfolio.vercel.app`.
3. **From then on:** every time you `git push`, Vercel automatically rebuilds and redeploys the live site within seconds. No manual step after the first setup.

Netlify works the same way — drag-and-drop the folder once for a one-off deploy, or connect the GitHub repo for auto-deploy on every push.

## Folder structure

```
index.html              → the whole site (HTML/CSS/JS in one file)
assets/profile.jpg       → hero photo
assets/Savni_Agrawal_Resume.pdf  → downloadable resume
```
