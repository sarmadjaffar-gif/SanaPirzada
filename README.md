# Sana Pirzada — Gothic Fiction Author Website

A single-page website for author Sana Pirzada: hero, biography, the book library
(with covers), an Amazon storefront link, a "Moving Pictures" section (book-launch
video, book trailers, and signing photos), themes, and a contact form.

It is a plain static site — just HTML, CSS, and media files. There is no build
step and nothing to install.

## Folder structure

```
sana-pirzada-website/
├─ index.html              ← the entire website (HTML + CSS in one file)
├─ netlify.toml            ← Netlify deploy settings
├─ .gitignore
├─ README.md               ← this file
└─ assets/
   ├─ covers/              ← book cover images
   │  ├─ cover_vernon_hall.jpg
   │  ├─ cover_naomi_byron.webp
   │  ├─ cover_ravens_call.jpg
   │  ├─ cover_tainted_whispers.jpg
   │  └─ cover_gavel_lotus.jpg
   ├─ trailers/            ← book trailer videos
   │  ├─ Book_Trailer_for_The_Gavel_and_the_Lotus.mp4
   │  └─ Book_Trailer_for_upcoming_book_My_Lovely_Alibi.mp4
   ├─ posters/             ← still frames shown before each trailer plays
   │  ├─ poster_gavel.jpg
   │  └─ poster_alibi.jpg
   └─ photos/              ← book-signing photographs
      ├─ signing_tainted_whispers.jpg
      └─ signing_table.jpg
```

Keep this structure intact. The page references every file by these exact paths.

## Preview it locally

Because browsers restrict media loaded from `file://`, the most reliable local
preview is a tiny web server. From inside this folder:

```
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser. (Opening `index.html` directly
by double-clicking also mostly works, but the launch video — which is on YouTube —
plays reliably only from a real web address, which is what hosting provides.)

## Deploy: GitHub → Netlify

### 1. Put the project on GitHub

If you use the GitHub website (no command line needed):
1. Go to https://github.com/new and create a repository, e.g. `sana-pirzada-website`.
   Leave it empty (no README — this project already has one).
2. On the new repo page, choose **uploading an existing file**.
3. Drag the whole contents of this folder in (the `index.html`, `assets/` folder,
   and the config files). Commit the upload.

If you prefer the command line, from inside this folder:
```
git init
git add .
git commit -m "Initial commit: Sana Pirzada author website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/sana-pirzada-website.git
git push -u origin main
```

### 2. Connect Netlify to the repository

1. Sign in at https://app.netlify.com (you can sign in with your GitHub account).
2. Click **Add new site → Import an existing project**.
3. Choose **GitHub** and authorize Netlify, then pick the `sana-pirzada-website` repo.
4. Build settings: leave the **build command empty** and set the **publish directory**
   to `.` (a single dot — the repository root). The included `netlify.toml` already
   sets this, so you can usually just accept the defaults.
5. Click **Deploy**.

Netlify gives you a live URL like `https://your-site-name.netlify.app`. Every time
you push a change to GitHub (or upload a new file on github.com), Netlify
redeploys automatically.

### 3. (Optional) Use your own domain

In Netlify: **Domain settings → Add a custom domain**, then follow the prompts to
point your domain's DNS at Netlify. Netlify provisions HTTPS automatically.

## Notes

- **The launch video** is embedded from YouTube and will play correctly once the
  site is live on Netlify (a real web address satisfies YouTube's referrer rules).
  A "Watch on YouTube" link is always available as a fallback.
- **The trailers** are real video files served from `assets/trailers/`. One is ~12 MB,
  so it may take a moment to start on slower connections. This is well within
  GitHub's 100 MB per-file limit, so a normal upload/push works fine.
- **Contact form**: submissions are handled by FormSubmit (formsubmit.co) and are
  emailed to the address configured in the form. The first time someone submits,
  FormSubmit sends a one-time confirmation email to that address to activate it.
- To add the missing cover for *The Rose Within*, drop the image into
  `assets/covers/` and add an `<img class="cover" ...>` to that book's card in
  `index.html` (copy the pattern used by the other books).
