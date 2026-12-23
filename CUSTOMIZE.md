# Customizing the studio

A map of `index.html` for anyone (or any AI assistant) changing the studio to fit their own brand. Read this before editing: it says where things live and which design rules keep the output looking good.

The whole studio is one file: HTML, CSS and JavaScript together. Slides are drawn on a `<canvas>`, so most visual changes happen in JavaScript, not CSS. Search for the names below rather than relying on line numbers, which shift as the file changes.

## Where things live

### The app around the slides
- **Three areas:** `#plan` (the words), `#editor` and `#thumbs` (the Edit tab, for carousels and for covers) and two side pages, `#posts` and `#templates`. **`setTab()`** switches between them, and `body[data-tab]` tells the CSS which one is showing.
- **The look of the app** is the last block of CSS, "PLAN → EDIT → EXPORT". Its `:root` holds the app's colors, corner sizes and shadows (`--raise`, `--card`, `--inset`, `--prim`). This never affects exported slides.
- **`.logo`** in the top bar is the studio's icon.
- **Layout tiles** are small drawings: `roleWire` for slides and `coverTiles` for covers. Add one when you add a layout.

### Editing tools
- **`stepper()`**: the − number + control. **`styleBar()`** is the strip of three under a text field; **`activate()`** makes sure only the text you're working on shows it, and **`applyStyleAll()`** is the Apply to all slides button.
- **Undo:** `save()` and `thSave()` call `remember()`, which keeps the last 100 steps per post while the studio is open. Any change that ends in one of those two saves can be undone.
- **`studioKeys()`** holds the keyboard shortcuts, and the `copy`, `cut` and `paste` listeners sit right after it.
- **Photo placement choices** are listed in `PLACES`, and `placeArt()` draws the little slide for each one.
- **Alignment and indent** are `styles[field].align` (`left`, `center`, `right`) and `styles[field].indent` (pixels on the slide, in steps of `INDENT`). `rich()` applies both.
- **Selected and focused borders** in the studio use one color, `--sel`.
- **Tilt** is in degrees: `styles[field].tilt` for text, `imgs[i].rot` for an image and `slots[i].rot` for a cover photo. `rotateAt()` applies it when drawing, `toBox()` undoes it when finding what you clicked, and `tiltHandle()` is the round handle.
- **Images** are a list, `imgs`, on each slide and cover, from back to front: `{id, cx, cy, w, rot}`. Always read them with `imgsOf()` and change them through `ownImgs()`, because older posts have a single `img` instead. `renderImgs()` draws the panel for both.
- **`snapBox()`** does the snapping. Its `reach` is how close a piece must be, in screen pixels.

### Pasting a plan
- **`planFromHtml()`** turns copied rich text into simple text, keeping bold and italics. **`parsePlan()`** splits it into slides. **`planSlide()`** decides the layout and puts each line in the right field.
- **`planLayouts`**: the layout names a plan can use. Add your own wording here.
- **`PLAN_SECTION`** and **`PLAN_NOTE`**: the section labels it understands ("What it means", "In practice") and the notes it leaves off the slides ("Caption", "Voice").

### Fonts
- **Google Fonts link** in `<head>`: the `fonts.googleapis.com/css2?family=...` line. Add or swap families here. Keep the variable axes (`wght`, and `wdth` for condensed styles) if your layouts use them.
- **`loadWebFonts()`**: the list of weights the studio waits for before drawing. Add any new family and weight you use, or the first render may fall back to a system font.
- **`baseFonts`**: the fonts offered in the Fonts dropdowns.
- **`GARAMOND`**: the italic accent font used for `*asterisk*` words. Change it if you want a different accent face.

### Template sets (carousels)
- **`Object.assign(packs, { journal: {...}, cutout: {...} })`**: the two built-in sets. Each set has:
  - `name`, `tagline`, `description`: shown in the gallery
  - `layout`: which painter function draws it (`'journal'` or `'cutout'`)
  - `texture`: background texture (`'grid'`, `'grain'`, `'paper'`, `'dots'` or `'none'`)
  - `fonts`: `{head, body}` defaults
  - `colors`: per slide type, `[background, text, accent]`
  - `imageBox`: default position and width for an added image, per slide type
  - `samples`: the example text shown in the gallery and in a new carousel
- **Slide types** are in `roles` and `roleOrder`: `cover`, `explanation` (Content), `progression` (Content, two sections), `closing` (Closing). `transition` and `detail` are older content arrangements, kept for existing slides and uploaded templates. `uiRoles` lists the ones people can pick. Soft word budgets per field live in `wordBudget`. Their text fields (`eyebrow`, `title`, `body`, `sub`, `items`…) are defined in `roles`.

### How a slide is drawn
- **`paint()`**: draws the background, texture and image, then hands off to the set's painter.
- **`paintJournal()`** (Explainer) and **`paintCutout()`** (Bold take): one block per slide type. Each text field is placed with an x, y, width, height, size and line spacing, on a 1080 × 1350 canvas.
- **`rich()`**: the text engine every layout uses. It handles `*italic*` words, colored words, letter spacing, condensed width, the highlight block (sized to the whole word, with lines around it making room), and shrinking text until it fits its box. Options worth knowing: `size`, `min`, `lead` (line spacing), `track` (letter spacing in em), `stretch: 'condensed'`, `upper`, `hl` (highlight block colors), `anchor: 'bottom'`.
- **Text styles:** a slide's or cover's `styles` holds what someone picked, per field: `{title:{size, lead, track, tilt}}`. Anything not picked keeps the layout's value from the painter. `rich()` reads it through `RICH_STYLE`, and `RICH_INFO` reports what was drawn so the number boxes can show it. (`scale` is the older slider format; it's still read so old posts look the same.)
- **`brandMark()`**: draws "Your name on slides" at the top.
- **`texture()`**: draws grid, grain, paper and dot textures.

To add a third set: copy the `cutout` entry in `packs`, give it a new id and `layout` name, write a `paintYourSet()` function modeled on `paintCutout()`, and add one line to `paint()`: `if(pack.layout==='yourset')return paintYourSet(...)`.

### Colors
- **`brandSwatches`**: colors offered for carousel backgrounds and text.
- **`TH_SWATCHES`**: colors offered for thumbnail backgrounds.
- **`resolveLook()`**: works out readable text colors when someone picks a background color or photo.

### Thumbnails and Reel covers
- **`TH_LAYOUTS`** (YouTube, 1280 × 720) and **`TH_REEL`** (Reel cover, 1080 × 1920): the photo frames for each layout as `{x, y, w, h, r}`. `r` is 0 everywhere (square corners). A frame with `shade: true` gets a soft dark gradient on its lower half so light text reads over a photo. The Reel-only layouts `home` (Talking Reel) and `canvas` (Voiceover Reel) match the two Reel editing styles.
- **`TH_SERIES`**: the "Start from a series" starters (Talking Reel, Voiceover Reel, Notioning). Each is a complete starting thumbnail: format, look, layout, colors, label. Add a series here to give it a fixed template, so only the words and photos change.
- A thumbnail with `grid: false` drops the Explainer grid paper (used by the Reel starters, which match the grainy Reel pages).
- **`thLook()`**: colors for each look and background.
- **`thText()`**: where the label, headline and bottom line go in each layout and format.

### Saved data
Everything is stored in the browser: carousels in `localStorage` (`jelly-carousel-library-v1`), thumbnails in `jelly-thumbs-v1`, and images and fonts in IndexedDB. If you rename these keys, existing users lose access to their saved work, so leave them alone unless you're starting fresh.

## Design rules that keep it looking good

These are what make the two built-in sets feel designed rather than templated. Keep them in any new set.

1. **Scale contrast.** Headlines are roughly 4–5× the body size. When everything is similar in size, every slide feels the same.
2. **Two kinds of line spacing.** Headlines sit tight (about 0.70–0.90). Body text breathes (about 1.35–1.45).
3. **Weight contrast.** Pair a heavy headline with light body text (for example 800 with 300–350).
4. **Condensed type works in caps.** Condensed extra-bold looks strong in ALL CAPS and awkward in lowercase.
5. **Text moves.** Body text doesn't always sit under the headline. Drop it to a corner, center it under an image, or set it opposite a short line.
6. **One emphasis per slide.** An italic word, a highlight block, a second tone or a color. Pick one.
7. **Text and images only.** No decorative lines, icons or shapes. It keeps slides consistent and quick to make.
8. **Check it small.** Thumbnails are seen at phone size. Five words or fewer in a headline reads best.
9. **Square corners.** Photo frames, image boxes and highlight blocks are sharp rectangles (radius 0). A slight rounding reads as unsure; a sharp edge reads as decided. Use a circle only when the thing itself is round, never as softened corners.

## Testing a change

Open `index.html` in a browser and check, for every slide type in every set:
- long and short headlines (text should shrink to fit, never overlap)
- a slide with several images, one with a single image, and one without
- a color background and a photo background
- the export: a ZIP of PNGs, the PDF, and a thumbnail JPG
- a pasted plan, with and without layout names
- a wide window, a small one and a phone

Nothing needs building or installing. Edit the file, refresh the page, and you'll see the change.
