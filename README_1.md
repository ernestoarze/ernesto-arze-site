# Ernesto Arze — Portfolio Site

Personal portfolio site for IT Support / Helpdesk roles. Static HTML/CSS/JS, no build step, no dependencies beyond Google Fonts.

**Live site:** https://ernestoarze.github.io/ernesto-arze-site/ *(update once GitHub Pages is enabled — see below)*

## Pages

| File | Purpose |
|---|---|
| `index.html` | Home — intro, career timeline, quick stats |
| `projects.html` | Home lab work, written up as resolved-ticket case studies |
| `resume.html` | Full work history, certifications, skills |
| `contact.html` | Email, phone, LinkedIn |
| `style.css` | Shared styling — one file, all pages |
| `nav.js` | Mobile menu toggle |

## Running locally

No build tools needed. Either:

- Open `index.html` directly in a browser, or
- From this folder, run a tiny local server so relative links behave the same as they will live:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploying / updating

This repo is deployed with **GitHub Pages**.

To publish updates:
1. Edit the relevant `.html` or `.css` file
2. Commit and push to `main`
3. GitHub Pages redeploys automatically within a minute or two — no separate build step

To enable Pages for the first time: **Settings → Pages → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save.**

## Content notes

- All resume and project content is sourced directly from Ernesto's real work history and self-directed IT lab work (Active Directory, Group Policy, VMware, SIEM) — nothing fabricated.
- No tracking scripts or analytics included by default.
