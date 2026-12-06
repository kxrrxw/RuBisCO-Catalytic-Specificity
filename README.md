# Structure-Guided Deep Learning of RuBisCO Catalytic Specificity

MASC 520 | Fall 2026 | Kaden Corrow-Webb

For my final project in our course, I investigate whether explicit emphasis on the Mg²⁺-centered RbcL sequence environment improves the prediction of experimentally measured CO₂/O₂ specificity relative to broader sequence representations. My principal investigation uses an experimentally characterized reference structure, curated plant RuBisCO kinetics, PCA, grouped cross-validation, Ridge and Gaussian-process regression, and a PyTorch multilayer perceptron. Supplementary analyses evaluate radial neighborhoods, repeated position-count-matched distal controls, photosynthetic-category confounding, accession sensitivity, frozen ESM-2 embeddings, and a separate electrostatic-potential comparison.

## Project Report and Symposium Poster

- [Final Project Report (PDF)](Docs/Report.pdf)
- [Final Symposium Poster (PDF)](Docs/Symposium.pdf)

## Reproduction

1. Open `P Analysis.ipynb` in Jupyter or Google Colab and run all cells. Public source files are retrieved automatically, and SHA-256 checksums are recorded in the output metadata. The archive `P Results.zip` is generated.
2. Place `P Results.zip` in the working directory and run `P Supplementary.ipynb`. The optional ESM-2 branch is enabled for the supplied execution; set `RUN_ESM = False` to reproduce the other analyses without model-weight retrieval. The resulting archive is `P Supplementary Results.zip`.
3. The two archives supplied here preserve the executed outputs, including tables, held-out predictions, plots, and metadata. My final primary Colab execution is authoritative for my primary comparison. My supplementary notebook independently refits models on the same primary folds; its reported results correspond to its own execution. The `Figures/` directory contains the nine figures from these two archives, in their original numerical order.

## Data Sources

- Iqbal et al. (2023), Table S2: [https://github.com/Iqbalwasim01/Mining-Rubisco-kinetics](https://github.com/Iqbalwasim01/Mining-Rubisco-kinetics); [doi:10.1093/jxb/erac368](https://doi.org/10.1093/jxb/erac368).
- Flamholz et al. (2019), source kinetic dataset: [https://github.com/flamholz/rubisco](https://github.com/flamholz/rubisco); [doi:10.1021/acs.biochem.9b00237](https://doi.org/10.1021/acs.biochem.9b00237).
- Protein Data Bank 8RUC: [https://www.rcsb.org/structure/8RUC](https://www.rcsb.org/structure/8RUC); Andersson (1996), [doi:10.1006/jmbi.1996.0310](https://doi.org/10.1006/jmbi.1996.0310).
- Lin et al. (2023), ESM-2: [doi:10.1126/science.ade2574](https://doi.org/10.1126/science.ade2574).
- Bathellier et al. (2020), mechanistic motivation: [doi:10.1073/pnas.2008824117](https://doi.org/10.1073/pnas.2008824117).

I received assorted data relevant to our ongoing RuBisCO research from Anya, my PhD research peer; I use her electrostatic-potential calculations in a separate exploratory analysis. Investigation of variant-specific electric fields and elementary oxygenation energetics requires additional physical descriptors.

## Environment

The exported metadata records the execution environments: Python 3.13.16 and PyTorch 2.14.1+cu130 for my primary execution; Python 3.13.18 and PyTorch 2.14.1+cpu for my supplementary execution. Both use NumPy 2.4.6, Pandas 2.2.3, and Scikit-learn 1.6.1; my primary notebook also uses Biopython 1.88. Exact numerical results may vary across software versions and devices. Additional packages include matplotlib, openpyxl, and fair-esm (optional).
