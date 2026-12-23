# Sloan (1996) replication: README

This project replicates Tables 1–6 and Figures 1–2 of Sloan (1996) for fiscal years 1962–1991, and repeats them for 2010–2020. A `Final Report.docx` was produced to summarize my finding and intuition.

## Requirements

- A WRDS account with access to Compustat and CRSP.
- WRDS JupyterLab. The `wrds` connection in Run1 works only there.
- Python packages: `wrds`, `pandas`, `numpy`, `statsmodels`, `scipy`, `matplotlib`.

## How to run

Run the three notebooks of one period in this order, in one folder. Each notebook reads the CSV files that the earlier ones save.

| Step | 1962–1991 (`code_data`) | 2010–2020 (`2010_20`) | What it does |
|---|---|---|---|
| 1 | `Run1_data.ipynb` | `Run1-data-2010-2020-122026.ipynb` | Downloads Compustat and CRSP data. Builds monthly returns, size groups and index returns. |
| 2 | `Run2_H1.ipynb` | `Run2-H1-2010-2020-122026.ipynb` | Applies the sample rules. Makes Tables 1–3 and Figure 1. |
| 3 | `Run3_H2.ipynb` | `Run3-H2-2010-2020-122026.ipynb` | Makes Tables 4–6, Figure 2 and the additional tests. |

Both periods use the same method. The years and the file suffix are set at the top of each notebook. The 2010–2020 Run3 also tests the hedge return without fiscal 2020.

Compustat data run from six years before the first sample year to five years after the last one (1956–1996 and 2004–2025), because Figure 1 follows each portfolio from year −5 to year +5. The portfolio years stay 1962–1991 and 2010–2020.

## WRDS tables

| Data | Table |
|---|---|
| Annual financial statements, industry codes | `comp.funda`, `comp.company` |
| Link from Compustat to CRSP | `crsp.ccmxpf_lnkhist` |
| Monthly stock data | `crsp.msf` |
| Exchange and industry codes | `crsp.msenames` |
| Delistings | `crsp.msedelist` |
| Equal-weighted NYSE/AMEX index | `crsp.msic` |
| 30-day T-bill return | `crsp.mcti` |

## Output files

**Data not included.** CRSP and Compustat are licensed, so this repository leaves out the files marked “not included”. Run the notebooks with your own WRDS account to rebuild them.

The outputs are in `code_data/data` (suffix `121526`) and `2010_20/data2` (suffix `122026`). Each file name has the period and the suffix.

| File | Contents |
|---|---|
| `sloan-firms-*` | Compustat firm-years with CRSP codes (not included) |
| `sloan-stocks-raw-*`, `sloan-stocks-*` | Monthly CRSP data, before and after the return rules (not included) |
| `sloan-group-returns-*` | Monthly return of each size group (not included) |
| `sloan-index-raw-*`, `sloan-index-years-*` | Market and T-bill returns, by month and by return year (not included) |
| `sloan-sample-*` | Final firm-year sample (not included) |
| `sloan-table1-*` to `sloan-table6-*` | Tables 1–6 |
| `sloan-table3-tests-*` | F-test and sign test of Table 3 |
| `sloan-figure1-*`, `sloan-figure2-*` (.csv and .png) | Figures 1–2 |

Additional tests, not in Sloan (1996):

| File | Contents |
|---|---|
| `sloan-table4nodelistings-*`, `sloan-table5nodelistings-*` | Tables 4–5 without firms that delist within three years |
| `sloan-robust-coefficients-*`, `sloan-robust-tests-*` | Ordinary and robust standard errors |
| `sloan-figure1-check-*` | Figure 1 with medians, and without the firm with the highest earnings (2010–2020 only; file not included, results shown in the notebook) |
| `sloan-table5-check-*` | Table 5 tests of each price weight, and of the gap between them (2010–2020 only; file not included, results shown in the notebook) |
| `sloan-hedge-check-*` | Hedge return with capped returns, and without the stock with the highest return (2010–2020 only; file not included, results shown in the notebook) |
| `sloan-table6-without2020-*`, `sloan-hedge-leave-one-out-*` | Hedge return without fiscal 2020, and without each year in turn (2010–2020 only) |

## Sample sizes

| Period | Firm-years | December year-end firm-years (betas, alphas) |
|---|---|---|
| 1962–1991 | 49,303 | 29,704 |
| 2010–2020 | 18,042 | 13,927 |

## Reference

Sloan, R. G. (1996). Do stock prices fully reflect information in accruals and cash flows about future earnings? *The Accounting Review*, 71(3), 289–315.
