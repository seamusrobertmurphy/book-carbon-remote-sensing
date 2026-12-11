# Remote Sensing for Forest Carbon Accounting

Working title, 10 December 2026. A book on building and verifying a forest carbon inventory from remote sensing and field data, read the way an auditor reads it. Uncertainty is the measure used throughout. Each chapter takes one source of error, measures it on public data and shows how to reduce it, with working code in R and Python.

## Reading the Book

The full book is the Word file in this folder, `Remote-Sensing-for-Forest-Carbon-Accounting.docx`. Each chapter also has its own Word file at the top of its folder, such as `01-area/01-area.docx`. Every Word file is rebuilt from the Quarto source each time the book is rendered.

## Chapters

1. `01-area`. Project boundaries and the error in a GPS position.
2. `02-field-measurement`. Ground plots, tree height and airborne lidar.
3. `03-biomass`. Species against generic allometry, and a model tuned to its uncertainty.
4. `04-classification`. Forest types mapped from Sentinel-2, with accuracy assessment.
5. `05-emissions`. A yearly image series split into baseline and reporting periods.
6. `06-additionality`. Net present value from carbon prices, wood prices and site costs. Not yet written.
7. `07-risk`. Disturbance, megafires, reversals and buffer pool pricing.
8. `08-uncertainty`. Monte Carlo simulation of the total error, and the deduction it costs. Appendix A, on statistics, is kept in this folder.

## Chapter Folders

Every chapter folder has the same layout, shown here for `02-field-measurement`.

1. `02-field-measurement.docx` is the latest Word render of the chapter, for reading and comment.
2. `markdowns/02-field-measurement.qmd` is the chapter file. It joins the section files beside it, here `plot-design.qmd` and `airborne-laser.qmd`.
3. `data/` holds the inputs the chapter's code reads, with the R scripts that built them.
4. `archive/`, where a chapter has one, holds superseded drafts and planning notes. The book does not include them.

## Editing Chapters

Co-authors edit a chapter's Word file with Track Changes on, and return a copy named with their initials and the date, such as `03-biomass-AB-2026-12-15.docx`. Each render replaces the Word files, so edits are carried into the markdowns before the book is rendered again. Numbers, tables and figures come from code, so a change to one goes in a comment.

## Other Folders

1. `references/` holds the reference list page, `references.qmd`, the citation library, `references.bib`, and the citation style, `apa.csl`.
2. `style/` holds the Word template, `reference.docx`, and the website style, `styles.scss`, that every render uses.
3. `planning/` holds working papers outside the book. These are the eight-chapter outline, `outline.md`, a summary of the case study data, `case-studies.qmd`, and the book's argument, `book-spine.md`. Its `archive/` holds the nineteen-chapter contents of September 2026 and earlier front matter.

## Top Folder

`index.qmd` is the Preface. `_quarto.yml` lists the chapters and sets how the book renders. `render.sh` and `_quarto-chapters.yml` produce the Word file for each chapter, as described under Building.

## Data Sources

The chapters run on public data. The main sources are the ForestGEO census of the Smithsonian Conservation Biology Institute plot in Virginia, and the United States Geological Survey lidar flown over it in 2020. Rondonia, on the Amazon frontier in Brazil, supplies a 2022 land cover map, 2,032 validation points and Sentinel-2 imagery, from the `sitsdata` package.

Two further sites are planned as case studies. Soaproot Saddle is a site of the National Ecological Observatory Network in the Sierra Nevada of California. It has species measured on permanent plots under lidar flown in 2019, 2021 and 2023, around the Creek Fire of September 2020. Barro Colorado Island in Panama is under review as the source of tropical tree measurements.

## Building

The book is a Quarto book. `quarto render` alone builds it as a website in `_book/`, with the whole book as one Word file. Quarto writes no Word file per chapter, so run `./render.sh` from this folder instead. It renders the book, copies the full book's Word file here, then renders each chapter alone and puts its Word file in its folder. It needs R, Quarto and the R packages the chapters load. Downloading NEON data needs a free NEON token, kept in `~/.Renviron` as `NEON_TOKEN` and never in this repository.

## Earlier Work

The earlier nineteen-chapter version of this book is archived as release `archive-2026-12-10` of [training-rspatial](https://github.com/seamusrobertmurphy/training-rspatial/releases/tag/archive-2026-12-10). Material is brought across from it chapter by chapter.

## Licence

Code and text are released under the GNU General Public License, version 3. NEON data are released by NEON under CC BY 4.0.
