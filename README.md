# my little corner

A cozy, retro-modern personal portfolio site — photography, fashion, and sketching, laid out like a moodboard with floating framed images and a custom-keyboard-inspired aesthetic.

## Current look

- Slate-blue backdrop with off-white panels (matching the menu bar)
- White photo boxes (placeholders, ready for real images)
- Burnt rust accents on the section numbers, top bar, stickers, and link hovers
- Rounded floating section cards, gentle orbiting hero images, soft drop shadows

## Running it locally

It's a single static HTML file — no build step. To preview with live reload:

```bash
npx serve .
```

Then open the local URL it prints (usually http://localhost:3000).

Or, in VSCode: install the **Live Server** extension, right-click `portfolio.html`, and choose **Open with Live Server**.

## Project structure

```
.
├── portfolio.html        # the whole site (HTML + CSS + JS in one file)
├── images/               # drop your real photos here
├── README.md
└── .gitignore
```

## Adding your photos

1. Put image files in an `images/` folder.
2. In `portfolio.html`, find the placeholder boxes — they look like:
   ```html
   <div class="frame f-tall r1"><div class="ph">35mm · 01</div></div>
   ```
3. Replace the inner placeholder with a real image:
   ```html
   <div class="frame f-tall r1"><img src="images/your-photo.jpg" alt="description"></div>
   ```

(Claude Code can do this part for you — just point it at the folder.)

## Deploying

Any static host works. Easiest options:

- **Netlify Drop** — drag the folder onto https://app.netlify.com/drop
- **Vercel** — `npx vercel` in the folder
- **GitHub Pages** — push to GitHub, enable Pages in repo settings
