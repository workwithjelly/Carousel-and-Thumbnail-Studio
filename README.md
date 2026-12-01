# Carousel & Thumbnail Studio

A free, in-browser studio for making Instagram carousels, YouTube thumbnails and Reel covers in one consistent visual style.

No sign-up, no install. It's a single HTML file, and everything you make stays in your own browser.

**[Open the studio →](https://workwithjelly.github.io/Carousel-and-Thumbnail-Studio/)**

![The carousel editor](docs/editor.png)

## Made with it

<table>
  <tr>
    <td><img src="docs/sample-carousel.png" alt="A carousel slide" height="260"></td>
    <td><img src="docs/sample-reel-cover.jpg" alt="A Reel cover" height="260"></td>
    <td><img src="docs/sample-youtube-thumbnail.jpg" alt="A YouTube thumbnail" height="260"></td>
  </tr>
  <tr>
    <td align="center">Carousel slide</td>
    <td align="center">Reel cover</td>
    <td align="center">YouTube thumbnail</td>
  </tr>
</table>

## Why I built it

Every time I opened a design app to make a carousel, I'd end up adding things just because the options were there. I wanted the opposite: a few strong templates, text and images only, and nothing to fiddle with. So I built a deliberately narrow tool. Pick a template, write, export.

It also keeps my carousels, thumbnails and Reel covers looking like they belong together, which is the whole point of a visual identity.

## What it makes

| Format | Size | Export |
|---|---|---|
| Instagram carousel | 1080 × 1350 (4:5) | PNGs in a ZIP, or one PDF for LinkedIn |
| YouTube thumbnail | 1280 × 720 (16:9) | JPG |
| Reel cover | 1080 × 1920 (9:16) | JPG |

## Two template sets

**Explainer** is for teaching: how-tos, frameworks, guide summaries and lessons from client work. There's room for full sentences, so each slide can explain one idea and what it looks like in practice.

**Bold take** is for opinions, stories and big statements, where the headline does the work. Few words per slide, big headlines and a big image.

Fonts and colors can be changed in both, so pick by what you're saying, not by the look.

## Everything it can do

### Make carousels
- **Two built-in template sets** (Explainer and Bold take), each with a cover, four content layouts (Point, Idea + in practice, Big statement, Point + image) and a Where I'd start closing slide (as a list or as text).
- **Up to 20 slides** per carousel. Drag to reorder, duplicate, or delete.
- **Move anything:** drag text and images on the slide (and text on thumbnails and Reel covers). Guides appear when something lines up with the center, the margins or another piece (hold Option/Alt to move freely).
- **Format selected text:** highlight words for color, bold, italic, underline and size, or use Cmd/Ctrl + B, I, U.
- **My carousels:** keep several carousels and switch between them.
- **Preview** the whole carousel, all slides at once or one at a time.
- **Check profile grid crop:** see which edges of your cover Instagram's profile grid will hide.
- **Fit warnings:** the studio tells you when a slide has too much text and roughly how many words to cut.

### Bring your own templates
- **Upload your own designs** from Canva or anywhere else: one image per slide (1080 × 1350 PNG or JPG), with your placeholder text left in.
- **Draw a box over each piece of text** and say what it is (headline, label, body…). The studio reads the colour, size and alignment from your design.
- **Save a template file** (.json) to back it up or share it, and drop it back in any time.
- Hide any template set you don't use from your gallery.

### Import from a spreadsheet
- **One row becomes one slide.** Upload a CSV or Excel file, or paste rows straight from Google Sheets.
- Match your columns to the slide fields, then add the slides as a new carousel or replace the current one.
- **Download a sample sheet** to see the format.

### Thumbnails and Reel covers
- **YouTube thumbnails** (1280 × 720) and **Reel covers** (1080 × 1920) in the same two looks.
- **Three layouts** built around a small framed photo: Headline + face, Text above + below, and Face + screenshot.
- **Click a frame to add a photo**, drag to reposition it, and zoom to crop tighter. Add an optional small tag above each frame.
- **"How it reads small"** previews your thumbnail at phone size, and Reel covers show what your profile grid will crop.
- Keep a list of thumbnails, and duplicate one to try a second headline.

### Style it your way
- **Backgrounds:** the template's own, a brand colour, or your own photo with a fade and light or dark text.
- **Fonts:** choose from the built-in list or upload your own (TTF, OTF, WOFF). Uploaded fonts work everywhere in the studio.
- **Text size:** make the headline or the other text smaller or bigger, per slide or for the whole carousel.
- **Colour individual words:** highlight words in any text field, then pick a colour.
- **Your name on slides:** add it at the top of the Editor panel to show it on every slide, or leave it empty to hide it.

### Writing shortcuts
- Put `*asterisks*` around a word to make it italic Garamond. In Explainer, it also gets a solid highlight block.
- In Bold take, press Enter before the words you want in the second tone.

### Export
- **Instagram:** every slide as a PNG, in one ZIP. Or download a single slide.
- **LinkedIn:** the whole carousel as one PDF, a page per slide.
- **Thumbnails and Reel covers:** a JPG at the exact size each platform uses.

## Make it yours

Want your own colours, fonts and layouts? You don't need to code. Download `index.html` and `CUSTOMIZE.md` from this repo, attach both to a chat with Claude (or another AI assistant that can write code), and paste the prompt below, filled in with your details.

```
I'm attaching index.html (a carousel and thumbnail studio) and CUSTOMIZE.md (a guide to its code). Read CUSTOMIZE.md first and follow its design rules.

Please customise the studio for my brand:
- My name or brand (shown on slides): [your name]
- Colours: [background], [text], [accent] (hex codes if you have them)
- Headline font: [a Google Font] · Body font: [a Google Font]
- The feel I want: [e.g. calm and editorial / bold and playful]
- Reference images: [attach 2–3 carousels or thumbnails you love]
- Keep or remove: [e.g. keep Explainer, replace Bold take with my own set]

Change only what's needed, keep everything else working, and give me back the full updated index.html. Then list what you changed.
```

Open the new `index.html` in your browser to try it. If something looks off, tell the assistant what you see and ask for a fix. `CUSTOMIZE.md` also works on its own if you'd rather edit the code yourself.

## Privacy

Nothing is uploaded anywhere. Your carousels, thumbnails, photos and fonts are saved in your browser's local storage. That also means they're tied to that browser on that device. Clearing your browser data clears your work, so export anything you want to keep.

## Run it yourself

Download `index.html` and open it in any modern browser. Fonts load from Google Fonts, so you'll need an internet connection for those.

## Credits

Built by [Work With Jelly](https://workwithjelly.com): operations and knowledge systems for teams, and the occasional tool I build for myself and share.

Fonts: [Bricolage Grotesque](https://fonts.google.com/specimen/Bricolage+Grotesque) and [EB Garamond](https://fonts.google.com/specimen/EB+Garamond), both under the SIL Open Font License.

## License

MIT. Use it, change it, make it yours. See [LICENSE](LICENSE).
