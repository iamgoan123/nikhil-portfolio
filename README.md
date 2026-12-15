# Nikhil Deshpande | Portfolio

Personal portfolio of Nikhil Deshpande, Senior Digital Analyst at Pattern. It covers digital analytics, tracking and measurement for global e-commerce brands.

**LinkedIn:** https://www.linkedin.com/in/nikhildeshpande1305/

## What's on the site

- **Recent work:** Supermetrics custom connectors (including a custom Dotdigital CRM connector, since there is no official one) and Supermetrics Studio
- **Level Up:** promotion to Senior Digital Analyst
- **About, Experience, Projects:** GA4, GTM, server-side tracking, Meta CAPI, Looker Studio, Tableau, n8n automation
- **Projects:** Analytics Auditor, GTM Auditor, Amazon Product Page Mockup Generator, Tech Spotter, automated reporting dashboards
- **Testimonials and Recognition:** feedback from colleagues and internal awards
- **Skills and Contact**

## Tech

A single static page: plain HTML, CSS and a little JavaScript, with no build step and no dependencies. Fonts (Inter, Fira Code) load from Google Fonts.

## Structure

```
index.html            Main portfolio page
linkedin-posts/       LinkedIn posts pages (index.html, seed.html)
README.md
```

## Run locally

Open `index.html` in a browser. Or serve the folder:

```
python -m http.server 8000
```

Then visit http://localhost:8000.

## Updating

Edit `index.html` directly. Sections are marked with HTML comments (`<!-- HERO -->`, `<!-- PROJECTS -->`, and so on).