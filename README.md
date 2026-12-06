# MONEEG technical note

[Read the compiled draft (PDF)](moneeg-note-v03.pdf) · [LaTeX source](moneeg-note-v03.tex)

Version 0.3 is a working draft prepared for consideration as a Technical Note in *Physiological Measurement*. It describes a 32-channel EEG acquisition prototype using existing bench evidence. It has not been submitted or published by the journal. This repository contains no raw data or participant records.

## Previous version

[Version 0.2 PDF](moneeg-note-v02.pdf) · [Version 0.2 LaTeX](moneeg-note-v02.tex)

## Rebuild the PDF

Install a TeX Live distribution with latexmk, pdfLaTeX, Latin Modern, PGF/TikZ, booktabs, tabularx, natbib, geometry, and hyperref. From this directory, run:

    latexmk -pdf -interaction=nonstopmode -halt-on-error moneeg-note-v03.tex

The output is moneeg-note-v03.pdf. The plotted architecture is built from the LaTeX source; no external figure files are needed.
