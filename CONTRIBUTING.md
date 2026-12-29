# Contributing

Hello, friend.

This repository is the mdBook behind [causal-engineering.github.io]. The 52-week curriculum lives in
`src/` and is listed in `src/SUMMARY.md`; anything not listed there is not published.

## The spec format

New writing in this repo uses the **spec format** — the shape of `drafts/03-spec.md`. It is the
house format for manifestos, pages and position pieces here. The shape, in order:

Worked example of the method in practice (with the multi-person, multi-agent, multi-terminal workflow):
[The 2,500-Person Power Plant](src/1.Projects/TownWasteToSteam.md).

1. **Title.** One blunt claim, no subtitle.
2. **One-line kicker.** An italic line under the title that says what the thing is.
3. **Preface: testimony.** First person, the experience that earned the right to write the rest.
   Short paragraphs, plain words, the evidence and the scars. No throat-clearing.
4. **The spec.** The body as numbered steps in a table — step, question, deliverable — one row per
   move in the loop. Then one `###` section per step that matters, in order, with the argument
   written out in full.
5. **Step 0 is the precondition.** The thing that invalidates everything downstream if it is not
   met, stated first and stated plainly.
6. **Failure mode.** A section named for the way this goes wrong — stated as a named thing, not a
   disclaimer. It includes the author. It is the reason the page exists.
7. **The maintenance rule.** What to keep remembering after the method works.
8. **Close on the bold refrain.** One bold line, the sentence the whole page was built to deliver.

Kept conventions:

- Tables beat prose wherever a thing has more than two dimensions.
- One heading per real idea. Never a heading for its own sake.
- Scripture is cited by book, chapter and verse, KJV, linked to Bible Gateway — never paraphrased
  from memory.
- Nothing is softened for the reader. The first-person indictment includes the author.
- Drafts live in `drafts/`; the winner is copied into `src/` and listed in `src/SUMMARY.md`.

## Build

```
./mdbook build
```

or, to check without dirtying the tracked `book/` directory:

```
./mdbook build -d /tmp/ce-book
```

The GitHub Actions workflow deploys `book/` to Pages on every push to `main`.

[causal-engineering.github.io]: https://causal-engineering.github.io/
