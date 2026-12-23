# Notes for Claude

This repo is the live Bit Sixty-Six business site.

- **Pushing to `main` publishes to https://bitsixtysix.com within about a minute.** The repo is public, history included:
  keep setup details, account information, local file paths and private notes out of it.
- Plain HTML/CSS only. Don't add frameworks, build steps, npm packages, or outside fonts/scripts unless asked.
- Keep both themes working: any new color goes in the CSS variables at the top of `css/style.css`, for dark and light.
- The logo is drawn inline in `index.html` (`<symbol id="logo">`) and in `assets/logo.svg`; keep them the same.
- Don't delete `CNAME` or `.nojekyll`; hosting depends on them.
- Preview before pushing: serve the folder locally and check both themes and a narrow (phone) width.
- Never change the domain's DNS or email records without the owner's explicit OK.
- Tone of site copy: first person ("I"), plain and direct; one-person consultancy.
