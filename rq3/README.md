# Project Kirikiri: Romanized vs. native-script Kannada in language models

LIGN 167 final project. This repository contains the shared parallel sentence set (Step 1) and the
back-transliteration experiments (RQ3).

## Contents

```
data/
  kirikiri_parallel.csv            1,500 Dakshina sentences in four versions (1,000 train / 500 test)
notebooks/
  step1_build_parallel_set.ipynb   builds data/kirikiri_parallel.csv from Dakshina
  rq3_backtranslit.ipynb           RQ3: romanized -> native Kannada (dictionary, Sarvam-105B, Sarvam-1)
results/rq3_outputs/
  summary.csv                      CER / WER with 95% bootstrap CIs, per system and input type
  paired_diffs.csv                 paired bootstrap comparisons (input types, systems)
  sentence_outputs.csv             every system x input x sentence, with edit counts
  word_records.csv                 per gold word: recovered or not (used for RQ4 and error analysis)
  errors.csv                       sentences with at least one error
  cer_by_input.png                 main figure
  cache_*.jsonl                    saved raw model replies (lets anyone reproduce without an API key or GPU)
```

## The parallel set (`data/kirikiri_parallel.csv`)

| column | contents |
|---|---|
| `native` | Kannada script (gold) |
| `human` | Dakshina's human romanization |
| `deterministic` | ISO 15919 romanization via `indic_transliteration` (e.g. *nānu*) |
| `deterministic_ascii` | the same with diacritics removed |
| `lexicon_sampled` | each word replaced by a spelling attested in Dakshina's lexicon, sampled by frequency; unattested words fall back to `deterministic_ascii` |
| `split` | `train` / `test` (test is held out) |
| `lexicon_coverage` | share of words in the sentence found in the lexicon (mean 0.66) |

Known limitation: in `deterministic_ascii` (and lexicon-sampled fallback words) the anusvara is always written
as "m" (e.g. *bamdanu* rather than the typed *bandanu*). RQ3 uses the `deterministic` column with diacritics.

## Reproducing RQ3

Open `notebooks/rq3_backtranslit.ipynb` in Colab, upload `data/kirikiri_parallel.csv` and the
`results/rq3_outputs/` folder to `/content`, and run all cells. Model replies are read from the
`cache_*.jsonl` files, so no Sarvam API key or GPU is needed to reproduce the reported numbers.
The notebook downloads Dakshina itself (Kannada only).

Settings used: seed 167; Sarvam-105B on 300 test sentences (temperature 0, reasoning off, 3 few-shot
examples from the train split); Sarvam-1 on the first 20 of those; dictionary on all 500.

To query the API again, add a Sarvam key as the Colab secret `SARVAM_API_KEY`. Never commit a key.

## Main RQ3 results (CER %, 95% CI)

| System | human | deterministic | lexicon-sampled |
|---|---|---|---|
| Sarvam-105B (n=300) | 6.1 [5.5, 6.8] | 5.9 [5.4, 6.5] | 7.3 [6.6, 8.1] |
| Dictionary (n=500) | 55.3 [53.5, 57.1] | 59.6 [58.2, 61.2] | 44.9 [43.1, 46.6] |
| Sarvam-1 (n=20) | 98.5 | 94.0 | 102.0 |

Sarvam-1 mostly answered in Latin script, so it effectively failed the task. IndicXlit could not be run
(its fairseq dependency is incompatible with current Python).

## Data and license

Sentences come from the Dakshina dataset (Roark et al., 2020), released under CC BY-SA 4.0.
`data/kirikiri_parallel.csv` is a derived work and is shared under the same license.

> Brian Roark, Lawrence Wolf-Sonkin, Christo Kirov, Sabrina J. Mielke, Cibu Johny, Işın Demirşahin and
> Keith Hall. 2020. Processing South Asian Languages Written in the Latin Script: the Dakshina Dataset.
> In *Proceedings of LREC 2020*.
