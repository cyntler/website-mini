# website-mini

Mini version of my own website.

## Why?

This simple project was created because I needed to serve something minimalistic under my domain while creating a full version of my own website.

## UI Design / Figma

I designed this project in Figma.<br>
I highly recommend this tool, it's fun to work with!

<a href="https://www.figma.com/file/UjtPCXBBOQmR4cU5zhPyLU/Website-Mini?node-id=0%3A1" target="_blank">Take a look!</a>

## Themes

The switcher next to EN / PL offers a light, a dark and a system theme. System is
the default and follows the device preference, including live changes. The choice
is stored in `localStorage` under `cyntler-theme`, applies to both language
versions and is synchronized between open tabs.

An inline script in the `<head>` of `src/index.html` sets `data-theme` on `<html>`
before the first render, so the wrong theme never flashes. It also updates the
`theme-color` tags. Theme colors, `color-scheme` and the logo variant (black
`logo.svg` or white `logo-white.svg`) depend on that attribute in
`src/index.scss`. Without JavaScript the page follows the system preference and
the switcher is hidden. Favicons always follow the system preference.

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
