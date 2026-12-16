# Wireboard

Wireboard is a wireframing tool that runs in the browser. You drop components onto screens, link the screens together, and click through the result before anything gets built. The components follow the [Primer design system](https://primer.style), so a sketch looks like a real interface.

**[Open Wireboard](https://martinsolent.github.io/wireboard_primer/)** · **[About and walkthrough video](https://martinsolent.github.io/wireboard_primer_ds/about.html)**

The whole tool is one file, `index.html`, with no install and no build step.

## What you can do

- Lay out screens on a board you can pan and zoom
- Add Primer components: typography, buttons, form controls, navigation, feedback, avatars, labels, tables and cards
- Use iPhone and Android frames, with a status bar that keeps clear of the camera and notch
- Link components to other screens and see the links as arrows on the board
- Add your own pictures, which are shrunk automatically
- Preview the design and click through it like an app
- Undo and redo changes, with snapping and alignment guides

## Try it

1. Open [Wireboard](https://martinsolent.github.io/wireboard_primer/).
2. Press **Example** to load two phone screens that link to each other.
3. Press **Preview** and click through them. Escape leaves the preview.
4. Select a component on the board and look at the panel on the right to see how it is set up, including **When clicked, go to**.

The [about page](https://martinsolent.github.io/wireboard_primer/about.html) has a short walkthrough video with captions, a step-by-step guide and the keyboard shortcuts.

## Saving and sharing

Work saves in your browser as you go. That copy disappears if you clear the browser's site data, so use **Project** to keep something safer:

- **Download project file** to reopen the work later or send it on, pictures included
- **Download prototype page** for a single web page with just the preview
- **Screens as PNG** for pictures to use in documents and slides

## Pictures

Pictures are resized to 1280 pixels on the longest side and saved as JPEG (WebP if they have transparency). Use images you have the right to use. Public domain collections such as Wikimedia Commons, the Smithsonian Open Access collection, the Met's Open Access images and NASA are good sources. Put the source in the Credit field, and **Copy picture credits** in the Project menu collects them.

## Limits

Wireboard is a lot for a single web page to carry, and everything happens inside your browser. Most projects will be fine, but a big one can push it. Things to watch for:

- **It can slow down.** Every change redraws the board, so a project with many screens, hundreds of components or lots of pictures will start to lag, especially on an older laptop, a phone or a tablet. If dragging gets sluggish, split the work into several smaller projects.
- **Large projects can fail to save.** The browser only gives a page a few megabytes of storage. When it runs out, the automatic save stops and does not tell you. Wireboard shows a coloured bar under the toolbar when a project is getting heavy, and a red one if a save has actually failed. Treat either as a cue to download a project file, and download regularly anyway rather than trusting the automatic copy.
- **Pictures add weight.** They are shrunk on import, but a dozen large photos still add up. The Project menu shows the total. If a project feels heavy, use fewer pictures or smaller ones.
- **Your work lives in one browser.** Clearing site data, using a private window or switching to another browser or device leaves it behind. In a private window pictures may not be kept at all.
- **Two tabs can overwrite each other.** Both save to the same place, and whichever saved last wins. Work in one tab at a time.
- **Undo goes back 100 steps.** It is held in memory, so reloading the page clears it.
- **Exports can fail in some browsers.** Screen pictures (PNG) are made by the browser itself and may not work in every one, particularly for very large screens. Chrome, Edge and Firefox are the safest choices. If one fails, download the prototype page instead.
- **It needs a recent browser.** An older one may show the page without its colours or layout.
- **Phones and tablets are cramped.** Touch dragging and pinch zoom work, but building anything detailed is much easier with a mouse and a bigger screen.

If a page ever freezes or looks wrong, reload it. Your last automatic save is usually still there, but a downloaded project file is the only copy you can rely on.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The Wireboard app |
| `about.html` | The about page, with the walkthrough video |
| `media/` | Walkthrough video, captions, poster image and narration script |

## Running it yourself

Download the repository and open `index.html` in a browser. To publish your own copy, turn on GitHub Pages for the repository and point it at the main branch.

## Credits

Components follow the Primer design system and icons come from Octicons, both by GitHub. Wireboard is an independent project and isn't made or endorsed by GitHub.
