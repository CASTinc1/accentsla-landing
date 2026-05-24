# AccentsLA — Landing Page

The official landing page for **AccentsLA**, an LA-based luxury event planning and design studio.
Founded by Ashley Givens.

> _It's not just an event. It's an experience._ ✨

**Live site:** _coming soon — see deployment instructions below_

---

## What this is

A single-page, self-contained marketing site built to:
- Showcase AccentsLA's full service catalog (Social, Weddings, Corporate, Schools, Dealership, Retail, Retirement, Funeral)
- Capture inbound inquiries via the contact form
- Funnel ad traffic, email campaigns, and social referrals into a single qualified-lead pipeline
- Embed cleanly inside Squarespace via iframe — or stand on its own as a standalone site

No build tools, no frameworks, no JavaScript dependencies. Just `index.html` + an `images/` folder.

---

## File structure

```
accentsla-landing/
├── index.html          # The full landing page (25 KB)
├── 404.html            # Fallback for broken links
├── images/             # 38 portfolio photos (~1.2 MB)
│   ├── ashley_portrait.jpg
│   ├── portfolio_moon_arch.jpg
│   ├── wedding_garden_arch.jpg
│   └── ... (etc.)
├── README.md           # This file
├── LICENSE             # All rights reserved — AccentsLA
└── .gitignore
```

---

## How to deploy this (GitHub Pages — the easy way)

1. **Create the repo on GitHub**
   - Go to https://github.com/new
   - Repository name: `accentsla-landing` (or whatever you prefer)
   - Set it to **Public** (required for free GitHub Pages)
   - Click **Create repository**

2. **Upload the files**
   - On the new empty repo page, click **uploading an existing file**
   - Drag the entire contents of this folder (the `index.html`, `404.html`, `images/` folder, etc.) into the upload area
   - Scroll down, click **Commit changes**

3. **Turn on GitHub Pages**
   - In the repo, click **Settings** (top right)
   - In the left sidebar, click **Pages**
   - Under "Source," select **Deploy from a branch**
   - Branch: **main** · Folder: **/ (root)** · click **Save**
   - Wait ~60 seconds. GitHub will give you a URL like:
     ```
     https://YOUR-USERNAME.github.io/accentsla-landing/
     ```

4. **Share that URL anywhere** — Instagram bio, ads, emails, business cards, QR codes.

---

## Updating the page later

Any time you want to change copy, swap a photo, or update a service:

1. Open the file directly on GitHub (click `index.html` in the repo)
2. Click the pencil ✏️ icon (top right)
3. Edit the HTML
4. Scroll down, click **Commit changes**
5. The live site updates in 30–60 seconds

To swap a photo: upload the new image to `images/` with the same filename as the old one, commit, and it auto-replaces everywhere on the page.

### Setting the contact email (one-time setup)

The contact form is wired but currently uses a placeholder so it won't email a wrong address by mistake. Once the AccentsLA email is set up, do this:

1. In the repo, open `index.html`
2. Click the pencil ✏️ to edit
3. Hit `Ctrl+F` (or `Cmd+F` on Mac) and search for: `REPLACE_WITH_ACCENTSLA_EMAIL`
4. You'll find it in two places (the form and the footer). Replace both with the real email address.
5. Scroll down, click **Commit changes**. Done.

---

## Embedding inside Squarespace

If you also want this page to live inside the existing Squarespace site:

1. In Squarespace, add a **Code Block** to the page where you want it
2. Paste this code, replacing the URL with your GitHub Pages URL:

```html
<iframe src="https://YOUR-USERNAME.github.io/accentsla-landing/"
        width="100%"
        style="border:none;display:block;min-height:100vh;width:100%;margin:0;padding:0;"
        scrolling="yes"
        frameborder="0">
</iframe>
```

3. Save the page.

---

## Brand & technical details

- **Founder:** Ashley Givens
- **Phone:** (626) 923-0353
- **Service area:** 15-mile radius around Hollywood, Rowland Heights, Riverside, and Irvine
- **Instagram:** [@accentsla](https://www.instagram.com/accentsla/)
- **Pinterest:** [accentslaevents](https://www.pinterest.com/accentslaevents/)
- **TikTok:** [@accentsla](https://www.tiktok.com/@accentsla)

**Brand colors used:**
- Plum `#3D1F4A` (primary)
- Plum-dark `#2A1535` (footer / accent)
- Mauve `#E5C9C9` (warm accent)
- Cream `#FAF5F0` (base)
- Gold `#C9A96E` (micro details)

**Fonts:** Playfair Display (headlines) + Inter (body), loaded from Google Fonts.

---

## License

© AccentsLA. All photos, copy, and brand assets are property of AccentsLA and not licensed for reuse.
