# Maheswari Vijayakumar | Portfolio

Personal portfolio site for Maheswari Vijayakumar, a Senior QA Automation Engineer with 8+ years of experience in Playwright, Robot Framework, Selenium, API testing, and AI chatbot and voice testing.

**Live site:** https://YOUR-USERNAME.github.io (replace with your site or custom domain)

## What's on the site

- **Hero** with a short summary and highlights from the current role
- **About** with key facts
- **Skills** grouped by automation, API and data, AI and voice, CI/CD and cloud, testing types, and process
- **Experience** for Tenant Inc., Republic World (SARG Global) and Instinctus.ai
- **Projects** including Alita Chatbot and Voice, SARG, Rbeta, Tabner and Autograding.ai
- **Education and learning**, and contact links

## Tech

A single static page with no build step and no dependencies.

- HTML, CSS and a few lines of vanilla JavaScript
- Google Fonts (Bricolage Grotesque and Public Sans)
- Responsive layout, automatic dark mode, keyboard focus styles and reduced-motion support

## Project structure

```
.
├── index.html   # the whole site (content, styles, script)
├── README.md
└── CNAME        # created by GitHub if you set a custom domain
```

## Run locally

Open `index.html` in your browser, or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on GitHub Pages

1. Create a public repository. For a user site, name it `YOUR-USERNAME.github.io`.
2. Add `index.html` and `README.md` to the root of the repository.
3. Go to **Settings > Pages**, set the source to the `main` branch and the `/ (root)` folder, then save.
4. Your site goes live within a few minutes.

## Custom domain (optional)

1. In **Settings > Pages**, enter your domain under **Custom domain** and save.
2. At your registrar, add these DNS records:

| Type | Name | Value |
|---|---|---|
| A | `@` | 185.199.108.153 |
| A | `@` | 185.199.109.153 |
| A | `@` | 185.199.110.153 |
| A | `@` | 185.199.111.153 |
| CNAME | `www` | `YOUR-USERNAME.github.io` |

3. Wait for DNS to update (up to 24 hours), then enable **Enforce HTTPS**.

Check GitHub's current guide, "Managing a custom domain for your GitHub Pages site", in case these values change.

## Update the content

All text lives in `index.html`. Search for the section you want to change:

- `id="experience"` for jobs
- `id="projects"` for projects (each project is an `<article class="proj">`)
- `id="skills"` for the skills list
- `id="contact"` for email and links

Commit and push the change, and GitHub Pages redeploys automatically.

## Contact

- Email: mahekumar13@gmail.com
- LinkedIn: https://linkedin.com/in/maheswari-vijayakumar
- Location: Bangalore, India

## License

&copy; Maheswari Vijayakumar. All rights reserved. Please don't copy the content without permission.
