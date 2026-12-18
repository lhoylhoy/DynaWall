# Source media (not shipped)

The files here are the full-resolution originals behind the curated wallpapers in
`images/`: 4K and HEIC/Light/Dark variants of the same six Golden Gate scenes.

Nothing in the wallpaper, the app bundles or the Lively / Wallpaper Engine
previews reads them — the twelve curated pictures in `images/` are what ships.
They live here so the source material is kept without travelling in every
checkout and every wallpaper payload (`tests/verify.cjs` asserts that `images/`
holds only the bundled collection).
