# Wireboard

Wireboard is a wireframing tool that runs in the browser. You drop components onto screens, link the screens together, and click through the result before anything gets built. The components follow the [Primer design system](https://primer.style), so a sketch looks like a real interface.

**[Open Wireboard](https://martinsolent.github.io/wireboard_primer_ds/)** · **[About and walkthrough video](https://martinsolent.github.io/wireboard_primer_ds/about.html)**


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

1. Open [Wireboard](https://martinsolent.github.io/wireboard_primer_ds/).
2. Press **Example** to load two phone screens that link to each other.
3. Press **Preview** and click through them. Escape leaves the preview.
4. Select a component on the board and look at the panel on the right to see how it is set up, including **When clicked, go to**.

The [about page](https://martinsolent.github.io/wireboard_primer_ds/about.html) has a short walkthrough video with captions, a step-by-step guide and the keyboard shortcuts.

## Saving and sharing

Work saves in your browser as you go. That copy disappears if you clear the browser's site data, so use **Project** to keep something safer:

- **Download project file** to reopen the work later or send it on, pictures included
- **Download prototype page** for a single web page with just the preview
- **Screens as PNG** for pictures to use in documents and slides

## Pictures

Pictures are resized to 1280 pixels on the longest side and saved as JPEG (WebP if they have transparency). Use images you have the right to use. Public domain collections such as Wikimedia Commons, the Smithsonian Open Access collection, the Met's Open Access images and NASA are good sources. Put the source in the Credit field, and **Copy picture credits** in the Project menu collects them.

## Sharing a prototype with a user tester

You can turn a Wireboard project into a web page that anyone can open on their own phone, with nothing to install. The page is a single file, so GitHub Pages can host it.

A short video shows the whole process, from downloading the page to what the tester sees on their phone: [Watch the sharing overview](media/wireboard-sharing-overview.mp4). It has captions, and the narration is in `media/walkthrough-script.txt`.

1. **Download the page.** In Wireboard, open **Project** and choose **Download prototype page**. Open it in your own browser first and click through to check the links work.
2. **Create a repository.** On GitHub, make a new repository for the prototype. Give it a clear name, such as `checkout-prototype`.
3. **Upload the file.** Choose **Add file**, then **Upload files**, and drop the page in. Rename it `index.html` first so the address stays short. Commit it.
4. **Turn on GitHub Pages.** Open the repository's **Settings**, then **Pages**. Under **Build and deployment**, set the source to **Deploy from a branch**, pick the `main` branch and the root folder, and save.
5. **Wait for the address.** After a minute or two the Pages settings show the live link, which looks like `https://your-username.github.io/checkout-prototype/`. Open it to check it works.
6. **Send the link.** Share it by message or email, or turn it into a QR code so people can scan it from your laptop screen. Try it on your own phone before the session.

On a phone the prototype shows the bare screen at full width, without the phone frame or the fake status bar, because the real phone already has them. On a laptop the frame stays.

**Full screen on the tester's device**
- **iPhone:** Safari can't go full screen from a button. Tap the Share button, then **Add to Home Screen**, and open the prototype from the new icon. A short tip on the page says this.
- **Android:** Tap **Full screen** in the bar at the top of the prototype.

**Updating it.** Download the page again, then upload it over the old `index.html` in the repository with the same name and commit. The live page refreshes after a minute or so. Testers may need to reload it.

**Things to know**
- A repository that serves a public page is open to anyone with the link, so keep real names, photos and personal details out of the design.
- Add `?view=phone` to the end of the address to see the phone layout on a laptop. Add `?view=desktop` to force the framed view on a phone.
- To host several prototypes, make one repository for each, or put each page in its own folder in one repository.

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
