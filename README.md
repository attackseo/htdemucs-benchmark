# htdemucs-benchmark

Five reproducible benchmarks for [HTDemucs](https://github.com/facebookresearch/demucs) music source separation, run on the [MUSDB18-7s](https://zenodo.org/record/1117372) dataset.

Results and analysis: **[stemsplitter.github.io/research/](https://stemsplitter.github.io/research/)**

## What this measures

| Test | Question | Key metric |
|------|----------|------------|
| [Format quality](https://stemsplitter.github.io/research/format-quality/) | Does MP3/AAC input degrade separation? | SDR delta vs WAV 24-bit |
| [Model comparison](https://stemsplitter.github.io/research/model-comparison/) | Which HTDemucs variant is best? | SDR + seconds/track |
| [Track characteristics](https://stemsplitter.github.io/research/genre-performance/) | Does genre or track type affect quality? | SDR by quality tier |
| [Reconstruction fidelity](https://stemsplitter.github.io/research/reconstruction-fidelity/) | How much info is lost in separation? | MSE, Pearson r, dB diff |
| [Complexity prediction](https://stemsplitter.github.io/research/complexity-prediction/) | What makes a track hard to separate? | Pearson r (feature vs SDR) |

## Setup

```bash
# Install dependencies (macOS)
bash setup.sh
```

Requires Python 3.10+. On first run the MUSDB18-7s dataset (~140MB) and HTDemucs model weights (~320MB) download automatically.

## Run all tests

```bash
bash run_all.sh
```

The pipeline runs in sequence, saves YAML results to `results/`, and prints a summary. End-to-end runtime is approximately 4-6 hours on Apple M4 MPS.

## Run individual tests

```bash
python test1_format.py --output results/format_quality.yml
python test2_models.py --output results/model_comparison.yml --raw-output results/raw/test2_tracks.json
python test3_genre.py --input results/raw/test2_tracks.json --output results/genre_performance.yml
python test4_reconstruction.py --output results/reconstruction.yml
python test5_complexity.py --input results/raw/test2_tracks.json --output results/complexity.yml
```

## Results data

Published results (YAML) are at:
- [`format_quality.yml`](https://raw.githubusercontent.com/stemsplitter/stemsplitter.github.io/main/_data/research/format_quality.yml)
- [`model_comparison.yml`](https://raw.githubusercontent.com/stemsplitter/stemsplitter.github.io/main/_data/research/model_comparison.yml)
- [`reconstruction.yml`](https://raw.githubusercontent.com/stemsplitter/stemsplitter.github.io/main/_data/research/reconstruction.yml)
- [`genre_performance.yml`](https://raw.githubusercontent.com/stemsplitter/stemsplitter.github.io/main/_data/research/genre_performance.yml)
- [`complexity.yml`](https://raw.githubusercontent.com/stemsplitter/stemsplitter.github.io/main/_data/research/complexity.yml)

## Methodology

**Evaluation metric:** BSSEval v4 Signal-to-Distortion Ratio (SDR) via [mir_eval](https://github.com/craffel/mir_eval).

**Dataset:** MUSDB18-7s -- 7-second clips of the standard [MUSDB18](https://sigsep.github.io/datasets/musdb.html) benchmark (100 training + 50 test tracks). Using the 7-second clips means SDR scores have more per-track variance than full-track evaluation. Relative comparisons between conditions are reliable; absolute scores should not be compared directly to full-track academic benchmarks.

**Hardware:** Apple M4 (MPS acceleration). All model weights from the official `demucs` Python package.

**Models tested:** `htdemucs`, `htdemucs_ft`, `htdemucs_6s`, `hdemucs_mmi`.

## Citation

If you use these results, please cite:

```bibtex
@misc{michaels2026htdemucs,
  author  = {Aaron Michaels},
  title   = {HTDemucs Benchmark: Five Reproducible Tests on MUSDB18-7s},
  year    = {2026},
  url     = {https://stemsplitter.github.io/research/},
  note    = {Benchmark on MUSDB18-7s using HTDemucs variants on Apple M4 MPS}
}
```

Also cite the original HTDemucs paper:

```bibtex
@inproceedings{defossez2022hybrid,
  title     = {Hybrid Transformers for Music Source Separation},
  author    = {Defossez, Alexandre},
  booktitle = {ISMIR},
  year      = {2022},
  url       = {https://arxiv.org/abs/2211.02302}
}
```

## License

Code: MIT. Results data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
