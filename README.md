[![DOI](https://zenodo.org/badge/1180073522.svg)](https://doi.org/10.5281/zenodo.21512064)

Reproduce paper on TYC 4144-329-2
=================================
This repository contains data and code to reproduce a paper on TYC 4144-329-1 and TYC 4144-329-2  by Günther et al.

A link to the journal version of the paper will be added after publication.

How does this work?
-------------------
The basic idea is that `article.ipynb` contains all the steps needed to generate the paper. Python code and LaTeX text (in markdown cells) are mixed within this notebook. That way, the code retrieved the data from the archives, performs analysis and generates plots. By interspersing code and written text that code is always close to the text that describes the steps for the paper. Some analysis steps were done interactively or need other programs. This is explained in the notebook. For example, we interactively inspected the Chandra data in [ds9](https://ds9.si.edu/).

The repository also contains some of the data files that are needed to run this code. They are documented in detail below in the section "Data". However, not all data is included in the repository. Data that is available from public archives (e.g., Chandra, TESS) can be downloaded from those archives. The relevant DOIs are given in the article text (which is included in the notebook `article.ipynb`).

Requirements to run `article.ipynb`
-----------------------------------
The basic requirements are
- CIAO 4.17 (needs exactly version 4.17)
- numpy, jupyter, matplotlib etc.
- astropy
- gPhoton
- bokeh for interactive figures
- adstex
- LaTeX / bibtex (not listed in the environment file)

CIAO is distributed only for a very narrow range of Python versions, so numpy, matplotlib etc. will
probably be pretty close to the version in our production environment anyway.

A full listing of installed packages in an environment that can run this notebook is given in `installed_packages.txt` and from that an exact copy of the environment can be constructed if needed.


Workflow
--------
1. Clone repro
2. Run `article.ipynb` and save it.
3. (optionally) Run `stellar_parameters.ipynb` in a separate environment (see text in there for details)
4. In a `latex` subdirectory, run ``python ../jupyter2article.py ../article.ipynb TYC4144.tex` to extract the LaTeX (handwritten and outputs generated automatically) from the ipynb file into a text file.
5. Run `pdflatex` and `bibtex` as needed to generate article pdf.

Data
====
The following data files are included in this repository. Their provenance and content is documented below by directory.

Gondoin20052007
-----------------
The repository contains data tables from Gondoin 2005 (DOI: 10.1051/0004-6361:20053567) and Gondoin 2007 (DOI: 10.1051/0004-6361:20066751). Neither of these papers has the tables in machine-readable format and copying by hand from the PDF is error-prone. Therefore, we downloaded the LaTeX files for these publicatios from arvix, extracted the tables and saved them here as separate LaTeX files. LaTeX tables can be read directly with astropy (see the code used in `article.py` for details).

J_ApJ_743_48
------------
These files are standard MRT files prepared by ApJ for Wright et al (2011). We downloaded the files from the ApJ website and saved them here. Details of the publication and data format are in the standard MRT files in this directory.

MESA
----
This directory contains input and output files from MESA runs. See the text in the `article.ipynb` for a description of the reasoning behind this setup.

galex
-----
The GALEX data itself is downloaded from the archive using the code in `article.ipynb` and it not reproduced here. However, when testing if the GALEX data is compatible with a point source, a standard PSF is needed. The referenece for that is give in `article.ipynb` as "Ted Wyder and Chase Million and Tim Conrow and Todd Small and Patrick Morrissey and Tom Barlow and Don Neill and Mark Seibert and Min Hubbard and Karl Forster, Caltech, 2012, GALEX Technical Documentation". The standard PSF files were retrieved on 2025-07-05
from http://www.galex.caltech.edu/wiki/Public:Documentation/Chapter_106 and copie are stored in this repository. (At the time of the submission of this article, this ULR is no longer reachable.)

lc
--
This directory contains the KWS lightcurve as downloaded from the KWS website (see reference in `article.ipynb`). For ease of re-use, we also write out the filtered and merged light curves as MRT files. For reuse of data, we recommend to start from these MRT files. Metadata (such as units) are added to the files by hand. Note that these files have not been vetted by the ApJ data editors. While they follow the same file format and should be readable with any sortware that reads MRT files, the format of the metadata might differ slightly from the ApJ conventions.

other_data
----------
This file contains a VO Table downloaded from Vizier which lists photometry that is available for TYC 4144-329-2. The data is not relevant to the paper itself, but was analyzed to see what type of potential follow-up studies might be useful in the future.

proposals
---------
This directory contains proposals for follow-up observations that were written based on the findings of this analysis. This is not relevant for reproducing the paper, it only shows how this repository supports a project of understanding TYC 4144-329-2 beyond the immediate scope of the paper.