# Generative AI and Large Language Models for Data Science
## Theory, Engineering, and Applied Projects

Felix Larry Essilfie, PhD · MetricScholar Press Ltd. · First edition · Advanced Data Science

**[Open the companion website](https://felixlarry7.github.io/generative-ai-for-data-science/)** · **[Run Python in the browser](https://felixlarry7.github.io/generative-ai-for-data-science/lab.html)** · [Download companion 1.1.1](https://felixlarry7.github.io/generative-ai-for-data-science/downloads/GAILM-Companion-1.1.1.zip)

The website, Python laboratory and downloads are public. No GitHub account, subscription or API key is required.

### Start with the grant notices

1. Open [Chapter 1](https://felixlarry7.github.io/generative-ai-for-data-science/lab.html?chapter=01). Select **Run code** and compare the two probabilities with the expected output.
2. Select **Apply change** and run again. Explain why the probability after four paid notices is still only 50%.
3. Choose one of 25 guided experiments, 13 original book listings or the [Python scratchpad](https://felixlarry7.github.io/generative-ai-for-data-science/lab.html?chapter=free). Save your code as a Python file and your result as text.

The lab loads a bundled Python runtime on first use. It runs locally with a 12-second time limit. Open **How to use the lab and check your browser** to reproduce all 63 output checks. The full notebooks use a separate [reference environment](https://felixlarry7.github.io/generative-ai-for-data-science/setup.html) for NumPy, PyTorch and other packages.

### Reader release and citation

**Version 1.1.1 · Zenodo DOI [10.5281/zenodo.25303130](https://doi.org/10.5281/zenodo.25303130)**

Essilfie, F. L. (2026). *Generative AI and large language models for data science: Theory, engineering, and applied projects* (First-edition reader companion, Version 1.1.1) [Computer software]. MetricScholar Press Ltd. [https://doi.org/10.5281/zenodo.25303130](https://doi.org/10.5281/zenodo.25303130)

[Studies and reproducible results](https://felixlarry7.github.io/generative-ai-for-data-science/studies.html) · [Original version 1.0.0 on Zenodo](https://doi.org/10.5281/zenodo.25298598) · [Citation](CITATION.cff) · [Terms](TERMS.txt)

The reader archive contains 25 notebooks, 50 Python listings, seven mathematical checks and six project protocols. The browser exercises extend the website. Keep the [version 1.1.1 checksum](https://felixlarry7.github.io/generative-ai-for-data-science/downloads/GAILM-Companion-1.1.1.sha256) with your results.

### Website source

[Download the Quarto site bundle](GAILM-Quarto-1.0.0.zip) · [Verify the site bundle](GAILM-Quarto-1.0.0.sha256)

The website build uses the existing first-edition bundle name. The current [reader archive](https://felixlarry7.github.io/generative-ai-for-data-science/downloads/GAILM-Companion-1.1.1.zip) is version 1.1.1. The unversioned ZIP at repository root is the original version 1.0.0 preserved for comparison with the original Zenodo record.


The website archive contains the Quarto sources and the prebuilt static site, including the Python runtime and editor. The site serves version 1.1.1 alongside the archived first release. The website can be updated independently. Extract the archive before using the instructions below.

- Run `python verify.py` in the extracted folder to check the downloads and local links.
- Run `python -m http.server 8000 --bind 127.0.0.1 --directory docs` and visit `http://127.0.0.1:8000/lab.html` to use the local lab. The runtime needs HTTP or HTTPS.
- The chapter worksheets, project protocols and setup guide use Quarto 1.8.27. After editing the QMD sources, run `quarto render documentation` followed by `python refresh.py`.
- The self-contained laboratory is in `docs/lab.html`, with the supporting scripts, styles, runtime and third-party notices in `docs/assets`. The supplementary folder contains the underlying teaching examples, the editor build source, and output checks.

## Corrections and teaching materials

Report a reproducible issue using the chapter, version and expected and observed results. Remove personal information and credentials. Email books@metricscholar.com for instructor enquiries. See the [corrections page](https://felixlarry7.github.io/generative-ai-for-data-science/errata.html).

## Version history

Version 1.1.1 · 16 December 2026 · GitHub Pages links and a [version-specific Zenodo DOI](https://doi.org/10.5281/zenodo.25303130). The computational study files and results are unchanged.

Version 1.1.0 · 16 December 2026 · Integrated training, retrieval and local service tests, six applied studies and corrected Chapter 23 input validation. Use the 1.1.0 checksum when reproducing this earlier revision.

Version 1.0.0 · 16 December 2026 · First release of the 25 laboratories, six project protocols, seven numerical checks and reproduction records.

## Permitted use

You may download and use these reader files for personal study, classroom use and reproducibility. When reporting results, identify the companion version and acknowledge the original sources.

MetricScholar Press and the respective rights holders reserve redistribution and commercial rights. For permission to redistribute or use the materials commercially, contact books@metricscholar.com.

These terms apply to the supplied reader resources. Third-party software, datasets and publications remain subject to their own terms. References to external collections do not grant permission to republish them. The textbook, instructor materials and MetricScholar branding are outside this permission.
