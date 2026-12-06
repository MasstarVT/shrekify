# Shrekify

Turn any image into an ogre by only moving its pixels. No pixel is recoloured, added or removed: the result is a pure rearrangement of the original.

It is a single static page, so it runs entirely on GitHub Pages. Nothing is uploaded; all the work happens in the browser.

## How it works

1. Your image and the target are both cropped square and scaled to the same grid.
2. Pixels are matched by brightness rank. For a one-dimensional cost this is the exact optimal transport solution.
3. Random pairs of pixels are swapped whenever the swap lowers the total weighted colour error against the target, until swaps stop helping.
4. Each pixel is then animated from where it started to where it ended up.

The default target is `shrek.png` (or `.jpg`, `.jpeg`, `.webp`) in this folder. If no such file exists, an ogre drawn in code is used instead. Use **Change target** to rearrange your image into any other picture.

## Publish on GitHub Pages

Push this folder to a repository, then in **Settings → Pages** choose **Deploy from a branch**, pick `main` and `/ (root)`.

## License

MIT © MasstarVT
