# Shrekify

Turn any image into an ogre by only moving its pixels. No pixel is recoloured, added or removed: the result is a pure rearrangement of the original.

It is a single static page, so it runs entirely on GitHub Pages. Nothing is uploaded; all the work happens in the browser.

## How it works

1. Your image and the target are both cropped square and scaled to the same grid.
2. Each placement has a cost: the colour difference to the target at that spot, plus a steep penalty for how far the pixel travelled. **Proximity importance** sets the weight of that penalty.
3. Pairs of pixels are swapped whenever the swap lowers the total cost. The search radius starts at the whole image and shrinks, so large moves settle first and fine detail last.
4. The morph is a small physics simulation: each pixel is pulled toward its destination, pushed off its neighbours and dragged along with them, which makes the image flow like liquid.

The approach is modelled on [obamify](https://github.com/Spu7Nix/obamify) by Spu7Nix, reimplemented in plain JavaScript.

The default target is `shrek.png` (or `.jpg`, `.jpeg`, `.webp`) in this folder. If no such file exists, an ogre drawn in code is used instead. Use **Change target** to rearrange your image into any other picture.

## Publish on GitHub Pages

Push this folder to a repository, then in **Settings → Pages** choose **Deploy from a branch**, pick `main` and `/ (root)`.

## License

MIT © MasstarVT
