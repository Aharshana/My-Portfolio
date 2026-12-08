# Milestone 2 notes: Aharshana R

## What I changed
I edited the starter files `index.html` and `style.css`. In `index.html` I replaced the placeholder name, the About text and the project card with my own content, and added a short tagline and a footer. In `style.css` I kept the starter's responsive card grid and focus outline, then added a scaling heading size, a card accent border, and text wrapping so long words don't break the layout.

## Required checks
- **About:** replaced with my own introduction.
- **Project card:** one card with a title and short description ("Responsive Portfolio Page").
- **Readable at narrow and wide widths:** checked at 1280px (desktop) and 375px (mobile); no sideways scrolling at either width.
- **Submission:** source folder plus two screenshots (`screenshot-desktop.png`, `screenshot-mobile.png`).

## Testing (dummy data only)
- **Ordinary case:** opened the page at 1280px and 375px. Text, heading and the project card stayed readable and inside the screen.
- **Boundary case:** at 320px I replaced my name with a very long dummy name that had no spaces. Without wrapping rules this would run off the screen. With `overflow-wrap:anywhere` it wrapped and the page did not scroll sideways.

## One decision
I used `clamp()` for the heading size instead of a fixed size, so the name shrinks smoothly on small phones and stays large on desktop without needing separate media queries.

## One thing I learned
A layout that looks fine on my laptop can break on a small phone, especially with long words, so I need to test narrow and wide widths and not only the screen I'm using.
