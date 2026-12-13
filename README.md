# bitsixtysix.com

The Bit Sixty-Six website: plain HTML and CSS, hosted free on GitHub Pages.
No WordPress, no build step, no database. The files in this repo are the site.

Live at **https://bitsixtysix.com**. Moved off Namecheap EasyWP (WordPress) on 2026-12-13.

## How it's wired

```
Visitor types bitsixtysix.com
        │
        ▼
Namecheap DNS (domain registrar and DNS host)
   ├─ website ──► GitHub Pages ──► this repo, branch main, root folder
   └─ email   ──► Namecheap Private Email
```

- **Namecheap** owns the domain and its DNS, and hosts email (Private Email). It no longer hosts the website.
- **GitHub Pages** serves the files from `main`. HTTPS uses a free GitHub certificate for
  `bitsixtysix.com` and `www.bitsixtysix.com`, with "Enforce HTTPS" on.
- **`CNAME`** (the file) tells GitHub Pages the custom domain. Don't delete it.

### DNS records (Namecheap → Domain List → bitsixtysix.com → Advanced DNS)

| Type | Host | Value | Purpose |
|---|---|---|---|
| A | `@` | 185.199.108.153 | GitHub Pages |
| A | `@` | 185.199.109.153 | GitHub Pages |
| A | `@` | 185.199.110.153 | GitHub Pages |
| A | `@` | 185.199.111.153 | GitHub Pages |
| CNAME | `www` | `rmanjr.github.io.` | www goes to the same site |
| TXT | `@` | `v=spf1 include:spf.privateemail.com ~all` | SPF: lets Private Email send mail for the domain |
| TXT | `default._domainkey` | `v=DKIM1; ...` | DKIM: email signing for Private Email |
| TXT | `_dmarc` | `v=DMARC1; p=none; rua=mailto:jonathanpierce@bitsixtysix.com` | DMARC: report-only for now; reports go to that address. Can tighten to `p=quarantine` later |
| TXT | `_github-pages-challenge-rmanjr` | (verification code) | Proves the domain belongs to the rmanjr GitHub account, so no other account can claim it. Keep it |

Mail Settings is set to **Private Email**, which manages the MX records (`mx1`/`mx2.privateemail.com`).
**Don't change the email records** unless you're changing email providers.

## Files

| File | What it is |
|---|---|
| `index.html` | All page content: header, hero, Services, About, Contact, footer |
| `css/style.css` | All styling. Theme colors are at the top (dark and light) |
| `assets/logo.svg` | The `{66}` logo. Brackets are brand blue; the "66" uses `currentColor` and follows the theme |
| `assets/favicon.svg` | Browser tab icon (the logo on a dark square) |
| `404.html` | Page shown for a broken link |
| `CNAME` | Custom domain for GitHub Pages |
| `.nojekyll` | Tells GitHub to serve the files as they are, without processing |

The logo is also drawn once inside `index.html` as an SVG `<symbol id="logo">` and reused with `<use href="#logo">`,
so the "66" can take the theme's text color. If you change the logo, update it in both places.
The original logo files are in `C:\Bit Sixty-six\images`.

## Design

- **Brand colors:** blue `#0390d5`, ink `#1a1e23` (from the logo).
- **Themes:** dark and light. The site follows the visitor's system setting, and the ☾/☀ button switches it,
  saved in `localStorage`. A small script in `<head>` sets the theme before the page draws, so it never flashes the wrong one.
- **Look:** grid background in the hero, monospace labels (`// services`), a terminal-style summary card.
- **Fonts:** system fonts only (Segoe UI and Cascadia Code/Consolas on Windows); nothing loaded from outside.
- **Responsive:** columns stack below 900px; nav links hide below 560px.
- **Accessibility:** skip link, visible focus outlines, `prefers-reduced-motion` turns off the animation,
  text colors chosen for readable contrast in both themes.

## Edit and publish

1. Edit `index.html` or `css/style.css`. To preview, open `index.html` in a browser.
2. Commit and push to `main`:
   ```
   git add -A
   git commit -m "Describe the change"
   git push
   ```
3. GitHub Pages publishes it in about a minute. Every version stays in git history; use `git revert` to undo a change.

## Troubleshooting

- **HTTPS certificate not issuing:** in the repo's Settings → Pages, remove the custom domain, save,
  add `bitsixtysix.com` back, and save again. That restarts GitHub's domain check.
- **A change isn't showing:** GitHub's cache can hold an old copy for up to 10 minutes. Hard-refresh with Ctrl+F5.
- **Email going to spam:** check that the SPF TXT record still says `include:spf.privateemail.com`.
