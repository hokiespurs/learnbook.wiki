## Folder Structure

- .gitignore
- readme.md
- contributing.md
- learnbook.tex
- learnbook.pdf
- _texpackages_
  - test
- _chapters_
  - _exampleclass_
    - _tex_
      - "*.tex documents"
    - _alg_
      - "algorithms used"
    - _fig_
      - "figures used"
    - _tab_
      - "tables used"
    - exampleclass.tex
    - exampleclass.pdf

## Tex Structure

exampleclass.tex is a tex file to generate a pdf for each chapter
learnbook.tex is a tex file which generates the entire book

To avoid confusion with "standalone" and "subfiles" packages, these files are both independent of each other.  The section tex files must be input into both exampleclass.tex and learnbook.tex