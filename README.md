# Portfolio

Static website that introduces my CV. Plain HTML and CSS, no build step.

```bash
python3 -m http.server 4000 --bind 127.0.0.1   # then open http://localhost:4000
```

- The text follows the LaTeX source in `../CV`. After changing the CV, update `index.html` and run `make web` in `../CV`. That PDF leaves out the phone number and birth date; do not copy the full one here.
- When Wordhaven or Daily Basis goes online, follow the comment next to "Live demo coming soon" in `index.html`.
