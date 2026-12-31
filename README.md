# DSA 2026 Summer School Entry Notebook

My solutions to the admittance notebook for the [Data Science Africa](https://www.datascienceafrica.org/) 2026 Summer School, held at Makerere University, Kampala. The notebook checks basic Python proficiency across data analysis, NLP and machine learning, and is auto-graded with [Otter-Grader](https://otter-grader.readthedocs.io/).

## Contents

| Section | Questions | Topics |
| --- | --- | --- |
| The Extra Mile | E1–E5 | Loading the Uganda CPI dataset (2020–2023), wide-to-long reshaping, date parsing, filtering CPI indicators, median imputation |
| NLP and LLMs | N1–N3 | Word frequency counting, keyword-based sentence extraction, Jaccard similarity |
| Machine Learning and Visualization | M1–M4 | Scatterplots of 2-class data, a manual linear separator, fitting 2D Gaussians, density heatmaps |

## Repository layout

```
DSA_2026_Entry.ipynb   # the notebook with solutions and outputs
data/
  data-2class.npz                                    # 1000 labelled 2D points
  uganda-consumer-price-index-trends-2020-2023.xlsx  # Uganda CPI indicators
tests/                 # Otter-Grader test files (e*, n*, m*)
```

## Running it

Requires Python 3.10+.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook DSA_2026_Entry.ipynb
```

Run the cells from top to bottom. Each `grader.check("...")` cell runs the matching test in `tests/`, and the last cell exports a submission zip with `grader.export()`.

## License

The code in this repository is released under the [MIT License](LICENSE). The notebook questions, tests and datasets come from the DSA 2026 organisers and the original data publishers, and remain subject to their terms.
