# NLP — AIRINA Labs

A Quarto-based course site for **Natural Language Processing**, hosted by [AIRINA Labs](https://airina-labs.github.io/AIRINA-Labs/).

- **Live site**: <https://airina-labs.github.io/nlp/>
- **Catalogue entry**: <https://airina-labs.github.io/courses/applied/tal-nlp/>
- **Sister sites**: [DL](https://airina-labs.github.io/deep-learning/) · [ML](https://airina-labs.github.io/machine-learning/) · [MLOps](https://airina-labs.github.io/mlops/) · [TDA](https://airina-labs.github.io/tda/) · [Linear Algebra with Julia](https://airina-labs.github.io/linear-algebra-julia/) · [Numerical Analysis with Python](https://airina-labs.github.io/numerical-analysis-python/)

## Structure

```
.
├── index.qmd
├── about.qmd
├── lectures/   # Why-NLP-is-hard · Classical · Transformers for NLP · Fine-tuning · Evaluation
├── labs/       # First HF pipeline (classical vs zero-shot vs fine-tuned, IMDB)
├── resources.qmd
├── assets/styles.css      # NLP-terracotta + amber
├── _quarto.yml            # execute.eval=false (HF model downloads + GPU-in-CI complexity)
└── .github/workflows/publish.yml
```

## Local development

```bash
pip install quarto-cli torch transformers datasets evaluate peft \
            scikit-learn matplotlib
quarto preview   # live reload
quarto render    # one-shot
```

## Licence

Content: CC BY 4.0 · Code: MIT

## Citation

```bibtex
@misc{airina2026nlp,
  title        = {Natural Language Processing},
  author       = {{AIRINA Labs}},
  year         = {2026},
  howpublished = {\url{https://airina-labs.github.io/nlp/}}
}
```
