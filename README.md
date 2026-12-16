# data-analytics

Data analytics portfolio for Tyler Kunkel, live at **https://tylerontech.github.io/data-analytics/**.

The software portfolio lives at [tylerontech.github.io](https://tylerontech.github.io).

## How it's built

Plain HTML and CSS with no framework and no build step, so GitHub Pages serves the files as-is.
It shares the main portfolio's type, spacing, and light/dark themes, with a teal accent.
`.nojekyll` turns off Jekyll processing.

```
index.html            the whole page
assets/css/style.css  styles (light + dark follow the visitor's system setting)
assets/img/           portrait, favicon, and case-study charts
```

## Adding a case study

1. In `index.html`, find the `HOW TO ADD A FINISHED CASE STUDY` comment in the Projects section.
2. Copy the `<article class="case">` template out of the comment and fill in the question, data,
   approach, findings, tools, and GitHub link.
3. Save the chart as an image in `assets/img/` and point the template's `<img>` at it.
4. Delete one of the "In progress" slot cards. When all three are gone, delete the empty
   `<div class="slots">` too.

Commit and push to `main`. GitHub Pages redeploys within a minute or two. To preview locally,
open `index.html` in a browser.
