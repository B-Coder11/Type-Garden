# Type Garden

Type a word and flowers grow out of the letters.

Live demo: https://b-coder11.github.io/Type-Garden/

:: What it does
- Type to grow roses, daisies, vines and leaves out of every letter
- Space cuts the stems, so the next word grows a fresh garden
- Backspace withers the last letter
- Enter clears the canvas
- Move the pointer and the flowers lean toward it
- 13 colour palettes in a vertical picker on the right
- PNG button (or Cmd/Ctrl+S) saves your garden as an image
- Works on phones too

:: My changes
- Added a second flower, the daisy (about 1 in 4 blooms), with petals that spring open one by one
- Created 3 new palettes: Sunset, Ocean and Lavender
- Redesigned the layout: vertical palette on the right, hints at the top-left, credit at the bottom-left
- Bigger, blobbier roses with a stronger wobble
- Bouncier, denser growth and faster boil animation
- Added my own Instagram credit on the page

:: Tweak it yourself
All the settings are in one line near the top of `index.html`:

    const OPT = { boil, boilMs, boilAmp, recoil, density, daisyP, roseScale, wobble };

For example, `roseScale: 2` gives giant roses and `daisyP: 0` removes the daisies.

:: Built with
HTML, CSS, JavaScript and the Canvas API. One file, no libraries, no build step.
Fonts: Playfair Display and DM Mono (Google Fonts). Hosted free on GitHub Pages.

:: About
Made by **Rishabh**, B.Sc. Data Science & Analytics, Jain University, Bengaluru.
GitHub: [B-Coder11](https://github.com/B-Coder11)
