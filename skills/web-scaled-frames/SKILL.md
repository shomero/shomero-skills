---
name: web-scaled-frames
description: Show a page shrunk inside a rounded box on the web — a thumbnail, a design preview, an app running in a device frame — without a white flash while it loads and without jagged corners. The frame stays hidden until it has loaded, the corners come from a mask image instead of a clip, rings stay outside the mask, and the result is checked at real pixels on a GPU. Use when an iframe, video or canvas is scaled with transform inside a box with border-radius, or when such corners look pixelated.
---

# Scaled frames on the web

A page shown shrunk (an `<iframe>` at its real size under `transform: scale(…)`) sits inside a box with round corners. Two things go wrong in Chrome: the frame's white shows before its page draws, and the corners come out jagged.

## No white flash

- The frame stays invisible until its `load` event, then shows: `opacity: 0`, a `loaded` class on `onLoad`, `opacity: 1` with a short fade (about 120 ms). A frame is white until its document paints, whatever the page around it is.
- The box behind it has the page's own ground (`background: var(--panel)`), so the hidden frame leaves the ground showing, not a hole.
- Don't use `visibility: hidden` with a fade: visibility doesn't animate.
- A frame that may never load (a sleeping server, a failed build) shows a state of its own over the ground: a loader, then an error with a retry.

## Round corners with a mask

- On the GPU, Chrome clips a scaled, composited frame with jagged corners. `overflow: hidden` with `border-radius` does it, and so does `clip-path: inset(0 round r)`. A CPU-rendered headless Chrome draws both smoothly, so a local check won't show the bug.
- Round with a mask image instead. A mask is an image, so its edge is antialiased on every path. It's made of four radial gradients for the corners and three bands between them:

```css
.smooth-round {
  --rt: var(--round-top, 0px);
  --rb: var(--round-bottom, var(--rt));
  --corner: radial-gradient(closest-side, #000 calc(100% - 0.5px), #0000 calc(100% + 0.5px));
  --mask:
    var(--corner) left top / calc(2 * var(--rt)) calc(2 * var(--rt)) no-repeat,
    var(--corner) right top / calc(2 * var(--rt)) calc(2 * var(--rt)) no-repeat,
    var(--corner) left bottom / calc(2 * var(--rb)) calc(2 * var(--rb)) no-repeat,
    var(--corner) right bottom / calc(2 * var(--rb)) calc(2 * var(--rb)) no-repeat,
    linear-gradient(#000 0 0) var(--rt) 0 / calc(100% - 2 * var(--rt)) calc(var(--rt) + 1px) no-repeat,
    linear-gradient(#000 0 0) var(--rb) 100% / calc(100% - 2 * var(--rb)) calc(var(--rb) + 1px) no-repeat,
    linear-gradient(#000 0 0) 0 var(--rt) / 100% calc(100% - var(--rt) - var(--rb)) no-repeat;
  -webkit-mask: var(--mask);
  mask: var(--mask);
}
```

- Put the mask on a wrapper around the frame, not on the bordered box: `position: absolute; inset: 0; overflow: hidden` (a square clip, which is never jagged), with `--round-top` set to the box's radius minus its border width.
- The bordered box itself keeps `border`, `border-radius` and `background`, and no `overflow: hidden` and no `clip-path`. A mask or a clip on it would cut its selected ring (`box-shadow: 0 0 0 1px`), its focus outline and its shadow.
- Keep `border-radius` off the masked element: a radius clip under the mask adds its jagged edge back.
- A device frame with different top and bottom radii sets `--round-top` and `--round-bottom` as inline custom properties.
- A plain `<img>` isn't composited on its own, so `overflow: hidden` and a radius stay fine for it.

## Check it for real

- Look at the corners at real pixels, on a machine with a GPU, in the browser people use. Browser-extension and remote screenshots are often scaled down, and a one-pixel stair step disappears in them. Zoom into a region the size of the corner, or ask the person to look.
- A headless render is good for checking the mask's shape (crop a corner, enlarge it 8× with nearest neighbour). It doesn't prove the GPU path.
- Check a selected or focused item too: its ring must be whole.

## Checklist

- [ ] The frame is hidden until `load`, over the page's ground.
- [ ] Corners come from a mask on a wrapper, with no `clip-path` or radius clip under it.
- [ ] Rings, outlines and shadows sit on the unmasked box.
- [ ] Checked at real pixels on a GPU, selected state included.
