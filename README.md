# Travel · Scott Moser

[Travel](https://smoser11.github.io/) · [Hendricks County](https://smoser11.github.io/travel/hendricks-county/) · [Mousehole](https://smoser11.github.io/travel/mousehole/)

Open `Travel.Rproj` in RStudio. Edit the QMD files. Quarto renders the homepage and the Hendricks County pages. Mousehole is a static HTML archive.

## A diary entry

Open [the diary](travel/hendricks-county/_diary.qmd). Replace the empty message for the first entry, then append new entries in date order. There is a [short template](_templates/entry.qmd).

Put a marginal observation immediately **before** the paragraph it comments on. Readers with narrow screens see it inset above that paragraph.

```markdown
::: {.column-margin}
A thought added later.
:::

The paragraph it belongs to.
```

Render [the Hendricks County page](travel/hendricks-county/index.qmd) to preview the diary and the essay list together. The files starting with an underscore are fragments of that page.

## An essay

Copy [the essay template](_templates/essay.qmd) into `travel/hendricks-county/essays/`, for example as `books.qmd`. Replace the sample text and title. Add a link in [the essay list](travel/hendricks-county/_essays.qmd), replacing the empty message for the first essay.

```markdown
- [Essay title](essays/books.html)
```

Link to a particular entry from an essay with `[Diary](../index.html#diary)`. Give the entry its own heading ID for a more precise link.

## Photographs and handwriting

Use [the handwriting example](_templates/handwriting.qmd) for a linked image, caption, alternative text and an expandable transcription. Copy the example into the QMD and change the filenames and wording. Use `images/` in the diary and `../images/` in essays. The same convention applies to `videos/`. Select an image to see its full size.

## Preview and publish

From the project root run `quarto render` and open `index.html`. To preview a specific page while editing, run `quarto preview travel/hendricks-county/index.qmd`.

GitHub Pages serves the root of `main`. Quarto renders in place to keep the original media URLs. Commit the QMD, updated HTML and any new public assets together. Review `git status` and the staged changes before pushing.

This repository is public, including its source files and history. Keep private drafts and original family material outside the repository. Only add copies intended for publication. The folders `_private/` and `_drafts/` are ignored by Git as an extra precaution.

## Design and archive

The [page template](_templates/page.html) and [site styles](assets/notes.css) apply to the homepage and Hendricks County. [Tufte CSS](https://github.com/edwardtufte/tufte-css) is included with WOFF-only font sources. [ET Book](https://github.com/edwardtufte/et-book) is served locally. Both licences are in `assets/`.

The [original Mousehole page](https://github.com/smoser11/smoser11.github.io/blob/d050f75eb2eaaa88be7a456e0729a6c1043d6fa4/index.html) is served as [static HTML](travel/mousehole/index.html) with relative media links adjusted for its location. Its photographs and films retain their original filenames and paths. The alternative Quarto version is archived in `travel/mousehole/_quarto-version.qmd` and excluded from normal project renders. The home page forwards earlier day and footnote links to the travelogue.
