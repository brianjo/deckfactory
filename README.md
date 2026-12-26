# Deck Factory

A free fingerboard deck designer by Brian Johnson. Pick a shape, tune it, and download a print-ready STL — no install, it runs in your browser.

**Try it live: [deckfactory.cc](https://deckfactory.cc)**

Open `index.html` to start designing. The full guide is in [`help.html`](help.html).

## What you can do

- **Six shapes** — Popsicle, Egg, Old School, W-Concave, Swallowtail, and Surf
- **Tune the deck** — width, length, concave, kick steepness, and thickness
- **Place the trucks** — move the front and rear truck positions independently
- **Check the specs** — live dimensions and a solid check before you download
- **Download an STL** ready to slice and print

## Save and reopen a design

Every STL the app generates carries its own settings inside the file, in a spot slicers ignore — so the deck prints exactly as normal, and the design travels with it.

To keep editing later, open that STL in the app (the **Open a saved deck…** button, or drag and drop it onto the page) and every control snaps back to your saved design. A separate **Save settings (.json)** download is there as a backup.

One caveat: only STLs downloaded from Deck Factory carry settings. STLs from before this feature, STLs re-saved by other programs, and 3MF files won't reopen — the app will tell you if a file has no settings in it.

## Kick steepness

Kick Steepness scales each shape's built-in rise: Mellow 0.7×, Standard 1.0×, Steep 1.35×. Standard lands in the same range as commercial fingerboard decks (about 20–23° on the Popsicle, Egg, and W-Concave). Steep on the Old School tail goes past anything commercial — that's there on purpose, for fun.

## License

Deck Factory is free software under the [GNU General Public License v3.0](LICENSE).

The decks you design with it are yours: output STL files may be used for any purpose, including selling printed decks, with no restrictions. If you share or sell a deck you designed here, a credit — *"Designed with Deck Factory by Brian Johnson"* — is appreciated, but not required.
