# Lawrence John — Portfolio

My personal portfolio website: a dark, single-page site with project case studies, open source work, skills, experience and contact links.

**Live site:** [lawrence-john-portfolio.vercel.app](https://lawrence-john-portfolio.vercel.app)

## What is inside

- Intro and profile card with a CV download
- Project cards for NovaCart (with live demo), LASTMA, Banking System and Todo API
- Four short case studies: problem, what I built, result
- Open source section, skills groups, experience timeline and contact links
- Phone, email, WhatsApp and GitHub links
- Phone, tablet and desktop layouts
- Dark theme with self-hosted Switzer fonts

## Tech

Plain **HTML, CSS and JavaScript**. No framework and no build step.
Hosted on **Vercel**.

## Project structure

```
.
├── index.html                  # All page content and sections
├── styles.css                  # Theme tokens, layout and components
├── main.js                     # Mobile menu, scroll reveal, footer year
├── favicon.ico / favicon.svg   # Browser tab icons
├── vercel.json                 # Cache and security headers
├── .vercelignore               # Files Vercel should not upload
└── assets/
    ├── Lawrence_John_CV.pdf    # CV for the download buttons
    ├── fonts/                  # Switzer woff2 files
    └── images/                 # Photos, project previews, social image, icons
```

## Run locally

```bash
python3 -m http.server 4173 --bind 127.0.0.1
```

Then open <http://127.0.0.1:4173>.

## Deploy

The site is deployed to Vercel with the Vercel command line tool:

```bash
npx vercel deploy --prod
```

Vercel serves the files as they are. `vercel.json` adds long cache headers for `/assets/*` and basic security headers.

## Contact

- Email: [lawjoh30@gmail.com](mailto:lawjoh30@gmail.com)
- WhatsApp: [wa.me/2347041408321](https://wa.me/2347041408321)
- GitHub: [github.com/lawrencejohn-dev](https://github.com/lawrencejohn-dev)
