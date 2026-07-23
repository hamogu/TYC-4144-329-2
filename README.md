[![DOI](https://zenodo.org/badge/1180073522.svg)](https://doi.org/10.5281/zenodo.21512064)

Reproduce paper on TYC 4144-329-2
=================================
This repository contains data and code to reproduce the out paper on TYC 4144-329-1 and TYC 4144-329-2.

A link to the journal version of the paper will be added after publication.

How does this work?
-------------------
The basic idea is that `article.ipynb` contains all the steps needed to generate the paper. Python code and LaTeX text (in markdown cells) are mixed. That way, the code that performs an analysis or generates a plot is always close to the text that describes the steps for the paper. Some analysis steps were done interactively or needed other programs. This is explained in the notebook. For example, we interactively inspected the Chandra data in [ds9](https://ds9.si.edu/).

Requirements
------------
The basic requirements are
- CIAO 4.17
- numpy, jupyter, matplotlib etc.
- astropy
- gPhoton
- bokeh for interactive figures
- adstex
- LaTeX / bibtex (not listed in the environment file)

CIAO is distributed only for a very narrow range of Python versions, so numpy, matplotlib etc. will
probably be pretty close to the version in our production environment anyway.
We do not give a single environment file because some of those requirements have to be installed with conda, others with pip. A full listing of installed packages in an environment that can run this notebook is given in `installed_packages.txt` and from that an exact copy of the environment can be constructed if needed.


Workflow
--------
1. Clone repro
2. Run `article.ipynb` and save it.
3. (optionally) Run `stellar_parameters.ipynb` in a separate environment (see text in there for details)
4. In a `latex` subdirectory, run ``python ../jupyter2article.py ../article.ipynb TYC4144.tex` to extract the LaTeX (handwritten and outputs generated automatically) from the ipynb file into a text file.
5. Use [adstex](https://github.com/yymao/adstex) to automatically pull the reference information from the ADS. In the `latex` subdirectory: ``adstex --no-update TYC4144.tex ``
6. Run `pdflatex` and `bibtex` as needed to generate article pdf.