# Notes for Claude

This repo is the live Bit Sixty-Six business site. See `README.md` for how it's wired (DNS, hosting, files).

- **Pushing to `main` publishes to https://bitsixtysix.com within about a minute.** The repo is public.
- Plain HTML/CSS only. Don't add frameworks, build steps, npm packages, or outside fonts/scripts unless asked.
- Keep both themes working: any new color goes in the CSS variables at the top of `css/style.css`, for dark and light.
- The logo is drawn inline in `index.html` (`<symbol id="logo">`) and in `assets/logo.svg`; keep them the same.
  Source files are in `C:\Bit Sixty-six\images` (use the SVGs; the Gemini PNGs are early drafts).
- Preview before pushing: serve the folder locally and check both themes and a narrow (phone) width.
- DNS is at Namecheap (Advanced DNS). Never change the email records (MX via Mail Settings, SPF TXT, DKIM TXT)
  without the owner's explicit OK.
- Tone of site copy: first person ("I"), plain and direct; one-person consultancy.
