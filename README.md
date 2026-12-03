# AQUACODE website

The public site for [AQUACODE Software](https://www.aquacodesoftware.com): a static site with no build step. Netlify publishes the repository root.

## Preview locally

    python3 -m http.server 4173
    # open http://localhost:4173

## Contact form

The contact form uses [Netlify Forms](https://docs.netlify.com/forms/setup/). After this version is deployed, confirm a "contact" form appears under Forms in the Netlify dashboard and add an email notification (for example to info@aquacodesoftware.com) under Site configuration > Forms > Form notifications. A honeypot field is already in the form.

The previous site sent messages through a Netlify Function and SendGrid. That function is no longer part of the site; git history still has it if it is ever needed again.

## Files

- `index.html`, `styles.css`: the main page
- `case-studies.html`: selected work
- `thanks.html`, `404.html`, `robots.txt`, `sitemap.xml`, `netlify.toml`
- `assets/`: logo mark and portrait
