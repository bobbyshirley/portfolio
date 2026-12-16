# Bobby Shirley | Portfolio

A single-page social media and digital marketing portfolio. Plain HTML and CSS, no build step, no dependencies.

## Files

- `index.html` is the whole site. Edit text and links directly in this file.
- `photo.jpg` is the round photo at the top. `about.jpg` is the portrait in the About section. Replace either file to change them.

## Deploy to Vercel

1. Push this folder to a new GitHub repo (see below).
2. Go to [vercel.com/new](https://vercel.com/new) and import the repo.
3. Leave the framework preset as **Other**, and leave build command and output directory empty.
4. Click **Deploy**. Every push to `main` redeploys automatically.

To use your own domain, open the project in Vercel, then **Settings → Domains**.

## Push to GitHub

```bash
cd bobby-portfolio
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/bobby-portfolio.git
git push -u origin main
```

## Preview locally

Open `index.html` in a browser, or run `npx serve` in this folder.
