# Rahul Gupta, personal site

Live at https://mygithub-rahul.github.io/cv/

- `index.html`: the whole page
- `styles.css`: styles, including the print version
- `Images/portrait.webp`: cut-out photo used in the header
- `Images/Photo.jpg`: square photo used for link previews
- `hobbies.html`, `contactdetails.html`: redirects, so old links still work

Preview locally with `python3 -m http.server 8000`, then open http://localhost:8000.

The career chart has one column per month from June 2021. When a new month matters, raise `repeat(67, ...)` in `styles.css` and the last `grid-column` in `index.html`.
