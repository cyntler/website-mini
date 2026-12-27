# website-mini

Mini version of my own website.

## Why?

This simple project was created because I needed to serve something minimalistic under my domain while creating a full version of my own website.

## UI Design / Figma

I designed this project in Figma.<br>
I highly recommend this tool, it's fun to work with!

<a href="https://www.figma.com/file/UjtPCXBBOQmR4cU5zhPyLU/Website-Mini?node-id=0%3A1" target="_blank">Take a look!</a>

## Themes

The page follows the system light or dark preference. Theme colors are CSS
variables in `src/index.scss`; the dark background is also set as `theme-color` in
`src/index.html`. The page logo is black (`logo.svg`) in the light theme and
white (`logo-white.svg`) in the dark theme.

## Languages

The English page is the default and the Polish one is published under `/pl/`. An
inline script in `src/index.html` redirects visitors whose preferred browser
language is Polish from the English page to `/pl/`. A choice made with the EN / PL
switcher is stored in `localStorage` and takes precedence.

## Favicons

The square black logo is the default icon. The SVG also contains a dark-mode
media query, and `src/favicon.js` switches the SVG, PNG and ICO links to the white
logo when the system prefers dark mode, including when the preference changes.
Explicit file switching covers Safari versions that ignore SVG media queries.

PNG fallbacks are provided at 16, 32 and 48 pixels, and each ICO contains all three
sizes. The Apple touch icon (180 pixels) and manifest icons (192 and 512 pixels)
use the default black logo. Safari pinned tabs use a monochrome square SVG mask
with transparent initials. The build also publishes the default `favicon.ico`
and `apple-touch-icon.png` at the site root for automatic discovery. Both language
versions use the same icon configuration.
