# Carousel & Thumbnail Studio

A free, in-browser studio for making Instagram carousels, YouTube thumbnails and Reel covers in one consistent visual style.

No sign-up, no install. It's a single HTML file, and everything you make stays in your own browser.

**[Open the studio →](https://workwithjelly.github.io/Carousel-and-Thumbnail-Studio/)**

![Editing a carousel in the studio](docs/editor.png)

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

Every time I opened a design app to make a carousel, I'd end up adding things just because the options were there. I wanted the opposite: a few strong templates, text and images only, and nothing to fiddle with. So I built a deliberately narrow tool. Paste your words, pick a layout, export.

It also keeps my carousels, thumbnails and Reel covers looking like they belong together, which is the whole point of a visual identity.

## How it works

**Plan → Edit → Export.** Plan is where the words go in. Edit is where they get their look.

1. **Plan.** Choose what you're making: a carousel, a Reel cover or a YouTube thumbnail. For a carousel, paste your slide copy from Notion, a doc or anywhere else. For a cover, type a headline.

   ![Pasting a carousel plan](docs/plan.png)

2. **Check.** Your copy becomes slides. Change any layout that looks wrong.

   ![Checking every slide on one screen](docs/check.png)

3. **Edit.** One editor for every format, with the same controls in the same order: layout, text, fonts, image, background.

   ![Editing a thumbnail in the same editor](docs/cover-editor.png)

4. **Export.** PNGs, a PDF or a JPG at the right size.

### Writing a plan

Start each slide with its number and, if you like, the layout name:

```
Slide 1 · Cover
4 signs your team has outgrown its *shared drive*
and what to do about each one

Slide 2 · Content
Give every file *one home*.
What it means: The same proposal lives in three places.
In practice: Pick one place for each type of file, and link to it everywhere else.

Slide 3 · Closing
Start with *one folder*.
Pick the one your team opens most
Agree on a naming format
Give it an owner
```

- **Layout names:** Cover, Content, Closing. A Content slide with labels like "What it means:" and "In practice:" becomes two sections. Leave the name out and the studio picks one for you. Older names (Point, Idea + in practice, Big statement, Point + image, Where I'd start) still work.
- **Italics and bold** come along when you paste from Notion or a doc. An italic word becomes the highlight.
- **Notes stay off the slides:** sections like "Caption", "Voice" or "Receipts to grab" are skipped.
- **Two drafts on one page?** You choose which one to use.

## What it makes

| Format | Size | Export |
|---|---|---|
| Instagram carousel | 1080 × 1350 (4:5) | PNGs in a ZIP, or one PDF for LinkedIn |
| YouTube thumbnail | 1280 × 720 (16:9) | JPG |
| Reel cover | 1080 × 1920 (9:16) | JPG |

## Two template sets

**Explainer** is for teaching: how-tos, frameworks, guide summaries and lessons from client work. There's room for full sentences, so each slide can explain one idea and what it looks like in practice.

**Bold take** is for opinions, stories and big statements, where the headline does the work. Few words per slide, big headlines and a big image.

**Paper collage** is for things you built, launches and behind the scenes: fiber paper, a white serif headline and screenshots around it.

Fonts and colors can be changed in both, so pick by what you're saying, not by the look.

## Everything it can do

### Make carousels
- **Paste a plan** and get the whole carousel, or start blank. Use Add slide → Paste more slides to add to one you've started.
- **Two built-in template sets** (Explainer and Bold take), each with a cover, a Content slide (one block of text or two sections) and a Closing slide (a list or text).
- **Up to 20 slides** per carousel. Drag to reorder, duplicate, or delete.
- **Add as many images as you want** to a slide or a cover, one at a time or several at once. Click one to size, tilt, reorder or remove it.
- **One text toolbar above the canvas:** font, size, color, highlight, bold, italic, underline, alignment (left, center, right), indent, spacing and tilt. Click text to style the whole box, click a word again to style only that word (Shift-click for more), and double-click to type. Cmd/Ctrl + B, I, U work too.
- **Text tab:** an outline of every piece of text on the slide, in reading order and in its own font, with a word count. Click a row to pick that text, double-click to type. Empty text the layout can show has an Add link, and New text adds your own headline or body text anywhere.
- **Photos tab:** choose where the photo goes, then pick it from your photos. It can sit loose on the slide, or behind your words as one photo, side by side, top and bottom, or in four. Covers also have In the frame. Photos you upload stay there to reuse, and you can drop files straight onto the tab.
- **Stickers tab:** save PNGs once, then click to add them to any slide or cover.
- **Layout and Background** sit in a small bar above the canvas. The template set is under Layout.
- **Move anything:** drag text and images on slides and covers. Pieces snap to the center, the margins and each other, with a guide line to show it. Hold Option/Alt to move freely, or nudge with the arrow keys.
- **Tilt anything:** click a piece of text, an image or a cover photo, then turn the round handle. It straightens itself near 0, and Shift turns in steps of 15°. You can also type an exact angle.
- **Highlight a word:** select it and click Highlight. The same pop-up has bold, underline, size and color. Shortcuts: Cmd/Ctrl + I to highlight, B for bold, U for underline.
- **My posts:** every carousel, Reel cover and thumbnail you've made, in one place. Open, duplicate or delete them.
- **Preview** the whole carousel, all slides at once or one at a time.
- **Check profile grid crop:** see which edges of your cover Instagram's profile grid will hide.
- **Fit warnings:** the studio tells you when a slide has too much text and roughly how many words to cut.

### Bring your own templates
- **Upload your own designs** from Canva or anywhere else: one image per slide (1080 × 1350 PNG or JPG), with your placeholder text left in.
- **Draw a box over each piece of text** and say what it is (headline, label, body…). The studio reads the color, size and alignment from your design.
- **Save a template file** (.json) to back it up or share it, and drop it back in any time.
- Hide any template set you don't use from your gallery.

### Import from a spreadsheet
- **One row becomes one slide.** Upload a CSV or Excel file, or paste rows straight from Google Sheets.
- Match your columns to the slide fields, then add the slides as a new carousel or replace the current one.
- **Download a sample sheet** to see the format.

### Thumbnails and Reel covers
- **YouTube thumbnails** (1280 × 720) and **Reel covers** (1080 × 1920) in the same two looks.
- **Three layouts** built around a small framed photo: Headline + face, Text above + below, and Face + screenshot. Reel covers also have Talking Reel and Voiceover Reel.
- **Copy to the other size:** turn a Reel cover into a YouTube thumbnail, or the other way around, in one click.
- **Start from a series** to keep the same look on every Reel cover in it.
- **Click a frame to add a photo**, drag to reposition it, and zoom to crop tighter. Add an optional small tag above each frame.
- **"How it reads small"** previews your thumbnail at phone size, and Reel covers show what your profile grid will crop.
- Duplicate one to try a second headline.

### Style it your way
- **Backgrounds:** the template's own, a brand color, or your own photo with a fade and light or dark text.
- **Fonts:** choose from the built-in list or upload your own (TTF, OTF, WOFF). Uploaded fonts work everywhere in the studio.
- **Size and spacing:** click any text to change its size, line spacing and letter spacing, right under it. Type a number or use − and +. **Apply to all slides** gives that text the same style across the carousel (the cover keeps its own), and **Reset** goes back to the layout's own style.
- **Size a few words:** select them and change the number in the pop-up.
- **Color individual words:** highlight words in any text field, then pick a color.
- **Your name on slides:** add it at the bottom of the Text section to show it on every slide, or leave it empty to hide it.

### Keyboard shortcuts

On Windows, use Ctrl in place of Cmd.

| Keys | What it does |
|---|---|
| Cmd + Z / Cmd + Shift + Z | Undo / redo |
| Cmd + C, then Cmd + V | Copy and paste the open slide, or an image you clicked on it |
| Cmd + V | Paste a picture you copied anywhere onto the slide or cover |
| Cmd + D | Duplicate the slide or cover |
| Arrow keys | Nudge the piece you just moved (add Shift for bigger steps), or change slides |
| Delete | Remove the image you clicked |

### Writing shortcuts
- `*Asterisks*` around a word do the same thing as the Highlight button: italic Garamond, plus a solid block in Explainer.
- In Bold take, press Enter before the words you want in the second tone.

### Export
- **Instagram:** every slide as a PNG, in one ZIP. Or download a single slide.
- **LinkedIn:** the whole carousel as one PDF, a page per slide.
- **Thumbnails and Reel covers:** a JPG at the exact size each platform uses.

## Make it yours

Want your own colors, fonts and layouts? You don't need to code. Download `index.html` and `CUSTOMIZE.md` from this repo, attach both to a chat with Claude (or another AI assistant that can write code), and paste the prompt below, filled in with your details.

```
I'm attaching index.html (a carousel and thumbnail studio) and CUSTOMIZE.md (a guide to its code). Read CUSTOMIZE.md first and follow its design rules.

Please customize the studio for my brand:
- My name or brand (shown on slides): [your name]
- Colors: [background], [text], [accent] (hex codes if you have them)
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
