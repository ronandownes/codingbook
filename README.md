# Well Connected Coding

Junior Cycle short-course first edition. Source: modular PreTeXt; author: Ronan Downes.

## Scope

12 teaching chapters with original examples, supported and independent practice, feedback, key words, and links for every official outcome code. Mapping identifies teaching locations; learner mastery requires further evidence and revisiting.

## Build

Use Python 3.12 and install `requirements.txt`. From this repository root:

```text
python scripts/prepare_cover.py
pretext build web
pretext build print
```

After reviewing the printed edition, copy `output/print/well-connected-coding.pdf` to `downloads/well-connected-coding.pdf`. Then run:

```text
python scripts/build_site.py
```

The site is assembled in `output/site`, with the landing page at its root and the native PreTeXt book under `book/`. The build script checks local publication links. The GitHub Pages workflow rebuilds HTML and uses the separately verified PDF committed under `downloads/`; it does not depend on a hosted TeX installation.

## Official documents

- [2025 specification](https://www.curriculumonline.ie/getmedia/19fa6f7c-bd10-4dec-a80a-fa6b269315e4/NCCA-JC-Short-Course-Coding-EN-2025.pdf)
- [2025 assessment guidelines](https://www.curriculumonline.ie/getmedia/79e917af-e0ef-4bdc-9f38-bb7b6d11a372/CODING_Assessment_Guidelines_2025_EN.pdf)
- [Curriculum Online course page](https://www.curriculumonline.ie/junior-cycle/short-courses/coding/)

For course version and the course map, see `source/learning-outcomes/learning-outcomes.ptx`.

## Teaching and accessibility

Follow [AUTHORING.md](AUTHORING.md) when developing lessons. Use short instructions, visible scaffolds, accurate diagrams and evidence of independent learning.

## Windows PowerShell

From PowerShell 7, run `& .\scripts\build.ps1 -Install -Target all` at the repository root. Use `-Target web` for HTML only. The script displays the build report, saves it under `output/build-reports` and copies it with `Set-Clipboard`. Review the rebuilt PDF before publishing.
