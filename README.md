# Statistics and Its Applications

This project studies how entorhinal cortex thickness relates to cognitive and functional difficulties in the NACC data.

- [Project card](PROJECT_CARD.md)
- [Phase 1 report](reports/phase1.pdf) and [notebook](phase1.ipynb)
- [Phase 2 report](reports/phase2.pdf), [notebook](phase2.ipynb), [tables](tables/phase2/), and [figures](figures/phase2/)
- [Phase 3 report](reports/phase3.pdf), [notebook](phase3.ipynb), [tables](tables/phase3/), and [figures](figures/phase3/)

## Run the notebooks

Put `alzheimer(1).zip` next to the notebooks. See the [data guide](data/README.md) for the files inside it.

```sh
python -m pip install notebook numpy pandas matplotlib "scipy>=1.16"
jupyter notebook
```

Phase 3 saves the tables and SVG figures when run. With XeLaTeX installed it also regenerates the PGF figures. To build the [report source](reports/phase3.tex) with XB Niloofar and Latin Modern, run this from the repository root.

```sh
xelatex -output-directory=reports reports/phase3.tex
```
