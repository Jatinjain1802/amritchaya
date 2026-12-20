# Amrit Chaya Foundation

A static, multi-page website for the Ujjain-based foundation, presenting spiritual services, pilgrimage information and Gau Seva.

## Pages

- [Home](index.html) and [Foundation](about.html)
- [Poojas](pooja.html) and [Pooja details](pooja_details.html)
- [Yatra](tours.html) and [Goshala](goshala.html)
- [Gallery](gallery.html), [Blogs](blogs.html), [Contact](contact.html) and [Donations](donate.html)

## Technology

HTML, CSS, browser JavaScript, SVG decoration and Google Fonts. Shared styles are in `style.css`; local media is stored in `images/` and `img/`. CommonJS scripts at the root support page generation and maintenance.

## Preview locally

```bash
python -m http.server 8000
```

Run from the repository root and open http://localhost:8000. No package installation is required for a static preview.

## Limitations

The inspected homepage links to booking and donation pages; this does not establish a working payment or booking backend. Verify external integrations and contact details before deployment. Runtime testing was not performed.
