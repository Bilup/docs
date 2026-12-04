---
title: The cover image
sidebar_position: 6
---

# The cover image

The gallery page shows one image per extension. It lives in `images/`, at the same path as the extension with an image extension, so `extensions/your-name/timekit.js` pairs with `images/your-name/timekit.svg`.

An image is optional, but an extension without one looks unfinished in the gallery and in the editor's library, and reviewers often ask for one. If you add one, validation checks it, so the rules are not negotiable.

## The rules

- **SVG, PNG or JPG.** SVG is preferred; PNG and JPG should be 600×300.
- **Exactly 2:1.** Any other aspect ratio fails validation. 600×300 and 1200×600 both pass; 600×301 does not.
- **No text in SVG.** An SVG that contains a `<text>` element fails validation, because text renders differently on different devices. Convert it to paths, or leave the text out. This also applies to text baked into a PNG.
- **Attribution.** Add a line for your image to `images/README.md`, and credit anything you did not draw yourself. Images in the repository are licensed under GPL-3.0.

Leaving the text out is not only a technical rule: an image cannot be translated, so the clock face below says more about the extension than a caption would.

## A starting point

Save this as `images/your-name/timekit.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="600" height="300" viewBox="0 0 600 300">
  <rect width="600" height="300" rx="24" fill="#1D4C57"/>
  <circle cx="152" cy="150" r="86" fill="none" stroke="#2E7D8F" stroke-width="12"/>
  <line x1="152" y1="150" x2="152" y2="96" stroke="#F2F7F8" stroke-width="10" stroke-linecap="round"/>
  <line x1="152" y1="150" x2="190" y2="172" stroke="#F2F7F8" stroke-width="10" stroke-linecap="round"/>
  <circle cx="152" cy="150" r="9" fill="#F2F7F8"/>
  <rect x="288" y="104" width="230" height="26" rx="13" fill="#2E7D8F"/>
  <rect x="288" y="146" width="168" height="26" rx="13" fill="#256573"/>
  <rect x="288" y="188" width="200" height="26" rx="13" fill="none" stroke="#2E7D8F" stroke-width="4"/>
</svg>
```

The colours match `color1`, `color2` and `color3` from `getInfo()`, which makes the category and its gallery card look like one thing. The `viewBox` and the `width`/`height` are both 2:1, so the image passes validation at the size the gallery displays it.

## Add the attribution

Open `images/README.md` and add a line under the existing text:

```markdown
- `your-name/timekit.svg` — drawn by Your Name.
```

If the image is based on someone else's work, name them and link the source. Ask before you copy an image you did not make.

## Check it

Open the file in a browser; it should fill a 2:1 rectangle without stretching. If the shapes are squashed, the `viewBox` does not match the content. Validation runs on the next page and reports the aspect ratio and any `<text>` element by file name, so a mistake here is easy to find.

## Next steps

Next, [register the extension and run the checks](/extensions/writing-extensions/checks).
