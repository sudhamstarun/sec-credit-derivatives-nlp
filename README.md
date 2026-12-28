<div align="center">

<img src="Website/images/news.svg" width="96" height="96" alt="SEC Credit Derivatives NLP" />

# SEC Credit Derivatives NLP

**Investigating how mutual funds leverage Credit Default Swaps (CDS) in U.S. SEC filings using NLP.**

[![Stars](https://img.shields.io/github/stars/sudhamstarun/sec-credit-derivatives-nlp?style=flat-square&color=f9e2af)](https://github.com/sudhamstarun/sec-credit-derivatives-nlp/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-a6e3a1?style=flat-square)](LICENSE.md)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NLP](https://img.shields.io/badge/Focus-NLP%20%26%20Info%20Extraction-cba6f7?style=flat-square)](#)

*Undergraduate Computer Science Thesis — The University of Hong Kong*

</div>

---

## Overview

Before the SEC standardized fund holdings reporting in late 2016, mutual funds submitted routine filings (**N-CSR**, **N-CSRS**, and **N-Q**) in inconsistent HTML/text formats. Because Credit Default Swaps (CDS) are traded over-the-counter, public insight into fund exposure is limited—yet crucial for understanding hedging, speculation, and systemic risk.

This repository collects the full pipeline to crawl, preprocess, and extract structured and unstructured CDS mentions from **148 GB** of SEC filings.

## Related Repositories

| Repository | Purpose |
|---|---|
| [`awesome-ner`](https://github.com/sudhamstarun/awesome-ner) | BiLSTM-CRF / BiLSTM-CNN-CRF and CRF models for finance-domain Named Entity Recognition |
| [`cds-search-engine`](https://github.com/sudhamstarun/cds-search-engine) | Flask RESTful search engine over 16,813 extracted historical CDS mentions (2004–2017) |

## Repository Structure

```text
sec-credit-derivatives-nlp/
├── Data Crawling/                  # Scrapers to download N-CSR, N-CSRS, and N-Q filings from SEC EDGAR
├── Data Preprocessing/
│   ├── Restructuring Scripts/      # Shell/Perl/Python utilities to reorganize the 148 GB filing corpus
│   └── Sentence Extraction Scripts/# HTML tag cleaning and CDS sentence extraction
├── Rule-Based Extraction Method/   # Parser to extract CDS tables into clean CSV format
└── Website/                        # Project landing page, figures, and thesis reports (docs/)
```

## Quick Start

```bash
git clone https://github.com/sudhamstarun/sec-credit-derivatives-nlp.git
cd sec-credit-derivatives-nlp

python3 -m venv .venv
source .venv/bin/activate
pip install -r "Rule-Based Extraction Method/requirements.txt"
```

### Run Key Scripts

```bash
# Extract sentences mentioning CDS from a filing
python3 "Data Preprocessing/Sentence Extraction Scripts/sentenceExtract.py" <filing.txt|.html>

# Strip HTML tags and normalize filing text
python3 "Data Preprocessing/Sentence Extraction Scripts/HTML_Parser.py" <filing.txt|.html>

# Extract structured CDS tables to CSV
python3 "Rule-Based Extraction Method/Structured/parserExtractor.py" <filing.txt|.html>
```

## Reports

Project documentation is located in [`Website/docs/`](Website/docs/):
- `Project_Plan.pdf`
- `Interim_Report.pdf`
- `Final_Report_Data_Preprocessing.pdf`
- `Final_Report.pdf`

## Authors

- [Tarun Sudhams](https://github.com/sudhamstarun)
- [Varun Vamsi](https://github.com/Varunvamsi)

## License

Licensed under the [MIT License](LICENSE.md).
