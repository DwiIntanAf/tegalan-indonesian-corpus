# Tegalan–Indonesian parallel corpus and benchmark: partial release

Archived version: https://doi.org/10.5281/zenodo.25604650
Repository: https://github.com/DwiIntanAf/tegalan-indonesian-corpus

## Contents
- `data/`: conversational subset, group split with seed 42: 5,397 training, 637 validation, 636 test pairs (TSV: tegalan, indonesian).
- `predictions/`: model outputs on the conversational test set (122 files; columns src, ref, hyp, dir).
- `results/`: aggregate scores, significance tests and split statistics for all configurations.
- `code/`: training and evaluation notebook. It is set to the `proper` protocol reported in the paper and expects the full corpus as plain-text files
  (one sentence per line, `<Domain>Tegalan.txt` / `<Domain>Indonesia.txt`), including the news subset that is not distributed here;
  set the data and output paths before running. Runs were distributed over several GPUs, so exact scores may differ slightly on rerun.

## Not included
The news subset (12,472 pairs after deduplication) consists of Tegalan-language news text from the Kumparan portal translated into Indonesian, whose copyright
is held by the publisher. It is not redistributed here. It can be requested from the authors for non-commercial research.
Results on news and mixed test sets therefore cannot be reproduced from this package alone.

## Source and licence
The Indonesian sentences come from the English-Indonesian pairs of the Tatoeba project (https://tatoeba.org), prepared by
https://www.manythings.org/anki/ and redistributed in the Kaggle dataset "Bilingual Sentence Pairs".
The conversational subset was produced by translating these sentences into a
parallel Tegalan–Indonesian form. Tatoeba text is released under CC BY 2.0 FR
(https://creativecommons.org/licenses/by/2.0/fr/). This conversational subset and the predictions are released under the
same licence. Attribution: Tatoeba contributors and the authors of the accompanying paper.

## Known quality limits
An expert audit of a sample of the benchmark data (both subsets) estimated that 17.0% of pairs (95% CI 10.9–25.5%) are
not usable as they stand. Rejected pairs have not been removed, so that the files match the reported experiments.

## Licences and citation
Data and predictions: CC BY 2.0 FR (`LICENSE-DATA.md`). Code: MIT (`LICENSE`). Citation details: `CITATION.cff`.
