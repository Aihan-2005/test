# Python exercises and a sales summary

A single Jupyter notebook contains five small Python exercises and a pandas analysis of a Persian-language sales CSV. Each exercise is a separate cell, so you can run the sales example without stepping through the interactive prompts.

## Open the notebook

From the repository directory:

```sh
python -m pip install jupyterlab pandas
jupyter lab test.ipynb
```

## What to try

| Cell | Example | Printed result |
| --- | --- | --- |
| Reverse characters | `ali` | `ila` |
| Count integers | Enter `4 7 4` | `4` |
| Check primality | Enter `7` | `True` |
| Sum the main diagonal | Use the supplied 4 × 4 matrix | `34` |
| Reverse word order | Enter `one two three` | `three two one` |

The primality exercise assumes an integer of at least 2. In the final analysis cell, pandas reads [Data.csv](Data.csv), sums and averages the `هزینه کلی فروش` column, then groups by `تاریخ` to find the highest **daily total**. Keep the CSV next to [the notebook](test.ipynb) when running it.
