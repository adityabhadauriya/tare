# tare

A portfolio that weighs itself. One HTML file, no build step, no dependencies.

Live at https://adityabhadauriya.github.io/tare/

## What it is

Three projects, each in three parts: what it **claims**, what the run **measured**, and the **tare**, meaning what gets subtracted. The hero measures the page itself in the visitor's browser at load: document weight against a stated 100 KB budget, request count, inline script size, and cumulative layout shift. Nothing in that panel is typed in by hand.

The work section above them is one employer, written at the level of the systems rather than the tickets: mailbox ingestion into structured records, the reporting that growth decisions come out of, and the pipelines, exports and matching around them. No vendor, no internal tool, no incident and no figure from a system he does not own appears there, which is a constraint the page states out loud in its own tare note.

The projects: **Memora** (a Linux desktop memory app with local retrieval and cited answers), **Wapsi** (a deterministic detector for failed bank transactions against RBI rules), and **Ledgerlens** (a local-first personal finance agent, currently a skeleton).

## Structure

`01 Identity`, `02 Work`, `03 Case files`, `04 The rule`, `05 Elsewhere`. Each section header carries its number and a short counterweight on the right, the way a scale has a label and a unit.

## The rules this page is built under

- One request. The document is the whole site; nothing loads after it.
- No framework, no web font, no analytics, no cookies, no tracking pixels.
- No number that cannot be reproduced. The method behind each one is in `notes.md`.
- No layout shift. Every measured value sits in a slot with the space already reserved.
- No lying when something cannot run. Scripting off hides the panel and says why; a browser that cannot report layout shift gets `n/a`, not a zero.
- Prints as a document. `Cmd/Ctrl + P` drops the panel, the pipes and the decoration, and spells out every link in full. It runs to about seven pages, and every one of them is readable.

## Running it

    open index.html

or, if you want a real origin so the navigation timing entries are populated:

    python3 -m http.server 8099

## Editing it

Everything lives in `index.html`: the CSS is in `<style>`, and roughly 2 KB of inline JavaScript at the bottom fills the instrument panel and the footnote. There is no build step, so the file you edit is the file that ships.

If you change a figure on the page, change `notes.md` in the same commit. That is the rule the page is about.

## Deploying it

GitHub Pages, deploy from the `main` branch, root folder. No workflow, no Jekyll plugins, nothing to configure.
