# Holistic Web Holdings, LLC — website

Marketing site for Holistic Web Holdings, LLC: websites, marketing and
automation for acupuncture clinics, TCM schools and integrative medicine
practices.

Live site: https://holisticweb.netlify.app

## Structure

A single static page with no build step. All CSS and JavaScript are inline in
`index.html`, so it can be opened directly in a browser or dragged onto
Netlify.

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: markup, styles, and the services cabinet script |
| `netlify.toml` | Publishes the repo root and sets basic security headers |

## Editing

Open `index.html` in any editor.

- **Prices and service copy** live in the `SERVICES` object in the `<script>`
  block near the bottom. Each entry has a Chinese drawer label (`cn`), the
  service name, a starting price shown on the drawer, the full range, a short
  description, and the list of what's included. Edit that object to change
  pricing; the drawers and detail panels are generated from it.
- **Colors and type** are CSS custom properties in the `:root` block at the top
  of the `<style>` section.
- **The contact form** uses Netlify Forms (`data-netlify="true"`). Submissions
  appear under Forms in the Netlify dashboard. The hidden `company-website`
  field is a honeypot and should stay empty.

## Deploying

Connect this repository to the Netlify site and every push to `main` deploys
automatically. No build command is needed; the publish directory is the repo
root.

## Status

Draft pending review. Outstanding items:

- Confirm the work descriptions for Nourish Herb & Acupuncture and Chicago
  College of Oriental Medicine, and add a link for Nourish
- Review the Chinese drawer labels
- Confirm the client names shown publicly
- Add the logo as an image or inline SVG in place of the current text seal
