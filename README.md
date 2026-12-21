# HOOS Lab website

Health, Outcomes & Optimization in Sport · UVA School of Data Science. Live at https://hoos-lab.github.io/ once GitHub Pages is on.

- `index.html`: the lab page (HOOS "Sideline" style)
- `index.md`: Markdown copy for AI tools to read and cite
- `llms.txt`: index of pages for AI tools

## Turn on GitHub Pages
Settings → Pages → "Deploy from a branch" → branch `main`, folder `/ (root)` → Save.

## Editing
Edit text in `index.html` directly (GitHub's pencil icon, or press `.` for the web editor), and keep `index.md` in step. Add lab members in the "People" section by copying the `<div class="person">` block.

## Adding people with headshots
1. Put a square photo in `people/` (e.g. `people/jane-doe.jpg`, about 400×400px).
2. Copy this block into the People section of `index.html`:

```html
<div class="person"><span class="ph"><img src="people/jane-doe.jpg" alt="Jane Doe"></span><span><b>JANE DOE</b><span>PhD student, Data Science</span></span></div>
```
Without a photo, put initials in place of the `<img>` (e.g. `<span class="ph" aria-hidden="true">JD</span>`).
