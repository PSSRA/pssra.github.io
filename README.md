# Contributing

1. Fork the project
2. (Recommended) Clone locally and edit
3. (Recommended) Install Hugo locally for quick `hugo server` renders
4. (Optional) Set up Github actions on your fork for remote github.io renders

## New pages

New pages should go in the `/content` folder; see existing markdown pages for an example. Those in `/content` will not be automatically linked anywhere, those in the `/content/join` folder will appear on the join info page (which itself is not linked from index).


## Bylaws headings and references

Applies to `content/join/bylaws.md` only (front matter `numbered = true`).

Headings are numbered automatically by level: `#` Article, `##` Section, `###` Subsection. Do not type the number. Write the title in caps with a named anchor:

```
## EVENT PLANNING {#event-planning}
```

This renders as `SECTION TWO: EVENT PLANNING`, with the whole heading as a link to itself. A `##` before the first `#` is Section Zero. Reordering headings renumbers everything.

Anchors are names, never numbers. If `{#id}` is omitted, Hugo generates one from the title, so changing the title changes the anchor.

Reference a heading with a normal link, using custom text:

```
[CCC](#chapter-central-committee)
```

Or have the number written for you (renders a link, e.g. "Article Five, Section Two"):

```
{{< sec "event-planning" >}}
```

A link or `sec` pointing at a missing anchor fails the build.

Reference a specific paragraph: put `{{< anchor "name" >}}` at the start of the paragraph, then cite it with `{{< sec "name" >}}` ("Article Four, Section Two, paragraph 4") or `{{< sec "name" "digits" >}}` ("Article 4, Section 2, paragraph 4"). A paragraph is a blank-line-separated block, counted from the heading it falls under (a list counts as one).
