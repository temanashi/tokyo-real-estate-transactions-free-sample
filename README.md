# Free Sample — Tokyo Real Estate Transactions — English Dataset

100 sample records from the dataset "Tokyo Real Estate Transactions —
English Dataset": Chiyoda Ward (82 records) and Chuo Ward (18 records),
transactions in Q4 2025, in the full 34-column product format.

The full product covers all of Tokyo for the most recent 20 quarters
(155,771 records in the 2026-12-01 release), with a data dictionary and
a validation report for every release.

## Full dataset

The full dataset (2021-Q3 – 2026-Q2, 155,771 rows, 34 columns) is available on Gumroad:

- **Full dataset — $39:** https://temanashi.gumroad.com/l/mlllc
- **Monthly updates — $15/month:** https://temanashi.gumroad.com/l/yypfvy
- **Product page:** https://temanashi.pages.dev/en/data/tokyo-real-estate-transactions/

The same free sample is also available on:

- **Kaggle:** https://www.kaggle.com/datasets/temanashi/tokyo-real-estate-transactions-free-sample
- **Hugging Face:** https://huggingface.co/datasets/temanashi/tokyo-real-estate-transactions-free-sample
- **Zenodo:** https://zenodo.org/records/24735583 (DOI: 10.5281/zenodo.24735583)

## Contents

- `sample_100.csv` — 100 records, 34 columns (UTF-8)
- `data_dictionary.csv` — the definition of every column, with its
  original Japanese source field

## Source and licence

出典：国土交通省 不動産情報ライブラリ（https://www.reinfolib.mlit.go.jp/）
Source: Ministry of Land, Infrastructure, Transport and Tourism (MLIT),
Real Estate Information Library.

「不動産取引価格情報」（国土交通省）をもとに作成（英語化・整形・派生項目の追加を行ったもの）
Created from the "Real Estate Transaction Price Information" (MLIT),
with English translation, reformatting and derived columns added.
Distributed under the Public Data License (PDL 1.0).

このサービスは、国土交通省の不動産情報ライブラリのAPI機能を使用していますが、提供情報の最新性、正確性、完全性等が保証されたものではありません

Provenance of this sample: these records are taken directly from the
current production release of the dataset, which is produced from the
official MLIT API (XIT001). (An earlier version of this free sample,
distributed before the API pipeline went live, was prepared from a
third-party republication of the MLIT data; it was replaced with this
API-derived sample on 2026-12-01.)

## About the data

本データはアンケート調査に基づく取引価格情報であり、日本の全ての不動産取引を網羅するものではありません
The transaction price information is compiled from questionnaire
surveys of real estate transactions. It does not cover every
transaction in Japan, and figures are reference values reported by
survey respondents.

Notes on coverage within the columns: `district_code` is populated for
every record. `price_per_tsubo_jpy` and `unit_price_jpy_per_sqm` are
recorded by the source only for land-only transactions, so they are
blank on condominium and land-and-building records (in the full
product they are populated on 23,040 of 155,771 records — 100% of the
land-only records).

Derived columns in this sample: `period_iso` (e.g. 2025-Q4),
`building_age_years` (transaction year minus building year),
`trade_price_usd` (converted at the ECB reference rate USD/JPY 156.67
of 2025-12-31; see `fx_rate_jpy_usd` and `fx_date` on every row).
