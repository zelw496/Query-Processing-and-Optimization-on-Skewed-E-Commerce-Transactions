# Query Processing and Optimization on Skewed E-Commerce Transactions

SEG2102 Database Management Systems, Sunway University

**Group members:** Ethan Lee Zhen Wei, Ang Ern Ray, Phan Jin Hao

## Overview
This project benchmarks MongoDB 8.0 on the Online Retail dataset (541,909 raw rows, 522,712 after cleaning):

1. Four indexing strategies on 10k, 50k and 100k documents
2. Write and storage overhead of secondary indexes at 100k documents
3. Aggregation pipeline stage order (late filtering vs early `$match`)
4. `$jsonSchema` validation and creation of a read-only user

## Files
| File | Description |
|---|---|
| `Database_Management.ipynb` | Full code with the recorded outputs |
| `Online_Retail.xlsx` | Raw dataset |
| `figures/` | Charts from the recorded run |
| `results/` | CSV results from the recorded run |
| `requirements.txt` | Python packages |

## How to run
The notebook is written for **Google Colab**, because it installs MongoDB with Ubuntu commands and uses Colab to download the results.

1. Open `Database_Management.ipynb` in Colab.
2. Upload `Online_Retail.xlsx` to the session (if you skip this, the notebook downloads it from UCI).
3. Select **Runtime > Run all**.

The run exports three CSV files and three charts as `seg2102_results.zip`. Timings will differ between Colab sessions.

## Note on access control
The test server runs without `--auth`, so the read-only role is created but not enforced.

## Dataset
Chen, D. (2015). *Online Retail*. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33.
Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The copy here is unmodified apart from the filename.
