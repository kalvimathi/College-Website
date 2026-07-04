# Kalvi Aviation College — Website

A responsive, multi-page website for **Kalvi Aviation College**, a DGCA-approved pilot training college in Chennai, Tamil Nadu, India. Built with plain HTML5 and CSS3 — no build tools, no frameworks, no dependencies.

## Live pages

| Page | File | Description |
|---|---|---|
| Home | `index.html` | Hero with an animated attitude-indicator instrument, key stats, programme & faculty highlights |
| About | `about.html` | College history, mission, DGCA/AICTE/Anna University approvals, training wings |
| Faculty | `faculty.html` | Instructor directory grouped by training wing |
| Programmes | `courses.html` | DGCA ground-school subject table, degree & diploma routes |
| Facilities | `facilities.html` | Simulator centre, flying strip, ground school, met office (illustrated) |
| Contact | `contact.html` | Admissions enquiry form, campus address, visiting hours |

## Features

- Semantic HTML5 (`header`, `nav`, `main`, `section`, `article`, `figure`, `table`, `form`)
- Fully responsive layout with a mobile hamburger nav (`script.js`)
- Custom instrument-panel design system — brass and phosphor-green accents on a deep navy background, built entirely in `styles.css`
- Hand-drawn inline SVG illustrations (no external images/stock photos)
- Accessible: skip link, `aria-current`, labelled form fields, alt text on all graphics

## Tech stack

- HTML5
- CSS3 (custom properties, Grid, Flexbox, media queries)
- Vanilla JavaScript (mobile nav toggle only)
- Google Fonts: Fraunces, Inter, JetBrains Mono

No package manager or build step is required.

## Folder structure

```
├── index.html
├── about.html
├── faculty.html
├── courses.html
├── facilities.html
├── contact.html
├── styles.css
└── script.js
```

## Getting started

Clone the repo and open `index.html` in any browser — that's it.

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
open index.html      # macOS
# or: start index.html   (Windows)
# or: xdg-open index.html   (Linux)
```

For live-reload while editing, you can also serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying (GitHub Pages)

1. Push the repo to GitHub (see below).
2. Go to **Settings → Pages** on the repo.
3. Under **Source**, select the `main` branch and `/ (root)` folder.
4. Save — your site will be live at `https://<your-username>.github.io/<your-repo>/`.

## Notes

This is a sample/teaching project. Contact details, staff names, and the fee/admissions process shown are illustrative and not real.

## License

Free to use and modify for coursework or learning purposes.
