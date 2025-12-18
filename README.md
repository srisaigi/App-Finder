# Simple Website (header + footer example)

Files created:

- `index.html` — Home page with header and footer
- `about.html` — About page (same header/footer)
- `contact.html` — Contact page with a small form
- `styles.css` — Styles for header, footer and layout

## Open locally

Option 1 — Open directly in browser:

1. In VS Code Explorer, open the folder `d:\web_lab\simple-website`.
2. Double-click `index.html` to open it and then click "Open in Default Browser" or right-click the file and choose "Reveal in File Explorer" and open it.

Option 2 — Serve with a tiny static server (recommended if you later add fetch/JS):

PowerShell command (from the `simple-website` folder):

```powershell
# Python 3 built-in server on port 8000
python -m http.server 8000

# Then open http://localhost:8000 in your browser
```

Notes
- Copy the header/footer HTML into other pages to keep layout consistent. For larger projects consider templates or server-side includes.
- Styling is intentionally minimal — edit `styles.css` to change colors, spacing, or add a responsive menu.
