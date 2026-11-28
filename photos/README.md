# Photos — drop them in here

This is where the shop's photos live. The page already has 3 slots built in. Your photos are NOT in this repo yet — they are on your Dell.

## What to drop in

- `photo-01.jpg`
- `photo-02.jpg`
- `photo-03.jpg`

JPG, at least 1200px on the short side. The page shows them 4:5 (portrait) — your collection is mostly 4:5 / 5:4, which is fine; the page crops with `object-fit: cover`, so nothing gets squashed.

## How it works

- The page looks for `photos/photo-01.jpg`, `photo-02.jpg`, `photo-03.jpg` automatically.
- If the file is there, the placeholder box is replaced by your photo. If it isn't, the placeholder stays — nothing breaks.
- No code change needed to add your first 3 photos. Just drop the files in, commit, push, Netlify redeploys.

## More than 3 photos

Copy one whole `<article class="print-card"> … </article>` block in `index.html`, change `data-photo="photo-01"` to `photo-04`, change the title/price line, and drop in `photo-04.jpg`. Repeat for 05, 06, etc.

## Mockups

If you want the mockup (print on a wall) instead of the bare photo, drop that in as `photo-01.jpg` — the page doesn't care what the image is, it just shows the file. Keep the bare photo as a backup on your Dell.

## Filenames — keep them exact

Lowercase, `photo-01.jpg` not `Photo-01.JPG`. The page asks for the exact name, and GitHub/Netlify are case-sensitive.
