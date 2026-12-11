# QA Log: Mendieta, Cheena Angela J.

## Test Matrix
Legend: PASS, FAIL (bug ID), or FIXED (bug ID, retested)

| Page | HTML valid | 1280 px | 768 px | 375 px | 320 px | Keyboard + skip link | Second browser: Firefox |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| index.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| about.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| projects.html | FIXED (B02) | PASS | PASS | PASS | PASS | PASS | PASS |
| domains.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| reflections.html | FIXED (B01) | PASS | PASS | PASS | PASS | PASS | PASS |
| contacts.html | PASS | PASS | PASS | PASS | PASS | PASS | PASS |

CSS validator (style.css): PASS
Lighthouse Accessibility (live home page): 100

## Bug Log

| Bug ID | Page and Width | What Happened | Cause | Fix | Commit |
| :---: | :--- | :--- | :--- | :--- | :--- |
| B01 | reflections.html, all widths | Validator warned "Section lacks heading" on `#digital-citizenship` and `#growth` | Each `<section>` only wrapped an `<article>`, so the `<h3>` belonged to the article, not the section | Removed the `<section>` wrappers and moved the ids onto the `<article>` elements | |
| B02 | projects.html, all widths | Validator warned "Section lacks heading" on `.project-grid` | `<section>` was used as a layout wrapper with no heading | Changed `<section class="project-grid">` to `<div class="project-grid">` | |
| B03 | reflections.html, all widths | Meta description named a different person than the footer | Description copied from another page and not updated | Changed the meta description to "Reflections of Mendieta, Cheena Angela J." | |
| B04 | projects.html, nav | Current page not marked in the nav | Projects link was missing `aria-current="page"` | Added `aria-current="page"` to the Projects link | |
| B05 | projects.html, all widths | Typo "psuedocode" in the Project One description | Spelling error | Corrected to "pseudocode" | |
| B06 | projects.html, all widths | Projects Two and Three showed template placeholder text | Template description never replaced | Wrote real descriptions for both projects | |