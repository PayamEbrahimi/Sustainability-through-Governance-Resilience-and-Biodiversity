# Biodiversity, Governance and Resilience: Global Literature Analysis


## Overview


This repository contains the data, code and analytical materials associated with the study:


**Sustainability through Governance, Resilience, and Biodiversity**


The study provides a global quantitative analysis of scientific research at the intersection of **biodiversity, governance and resilience (BGR)** over the period from **1 January 2000 to 1 August 2026**.


The literature search was conducted using Google Scholar with the exact search string:


> "Biodiversity, Governance, Resilience"


An initial set of **10,800 records** was manually screened. The final analytical corpus comprises **1,475 English-language, peer-reviewed journal articles**.


The literature-identification process was conducted manually, whereas subsequent data processing, bibliographic enrichment, text classification, statistical analysis, network analysis and visualization were implemented computationally in Python.


---


## Author


**Payam Ebrahimi**


Department of Reclamation of Arid and Mountainous Regions  
Faculty of Natural Resources  
University of Tehran  
Karaj, Iran


Email: ebrahimi1393@ut.ac.ir


---


## Repository structure


```text
BGR-literature-analysis/
│
├── README.md
│
├── code/
│   └── Data & Results.py
│
├── data/
│   ├── Data.txt
│   ├── My EndNote Library.enl
│   ├── Phase1.xlsx
│   ├── Phase2.xlsx
│   ├── Phase3.xlsx
│   └── Final_Dataset.xlsx
│
└── results/
    ├── figures/
    ├── tables/
    └── supplementary/
code/

Contains the main Python script used for data processing, bibliographic enrichment, text mining, analytical dataset construction, statistical analysis, network analysis and visualization.

data/

Contains the bibliographic source materials, intermediate datasets and final analytical dataset used in the study.

results/

Contains the outputs generated from the analytical pipeline, including figures, tables and supplementary materials.

Literature identification and screening

The literature search was conducted separately for each publication year from 2000 to 2026 using Google Scholar and the exact search string:

"Biodiversity, Governance, Resilience"

Records were manually examined, with 20 records assessed per Google Scholar results page.

The screening strategy was deliberately conservative to reduce premature exclusion of potentially relevant publications. The absence of a relevant record on an individual page was not considered sufficient grounds for terminating the search. Screening therefore continued across successive pages when the predefined three-concept criterion was not identified.

Five consecutive pages without an identified relevant publication were treated as an indication of diminishing retrieval yield rather than as an automatic stopping criterion.

As an additional safeguard, at least 400 records were manually examined for every publication year, corresponding to 20 results pages.

The complete literature identification and screening process was conducted manually over approximately two months, June and July 2026.

The initial search and screening process comprised 10,800 records. Following manual relevance and eligibility assessment and duplicate removal using EndNote, the final analytical corpus comprised 1,475 English-language, peer-reviewed journal articles.

Literature corpus

The final EndNote library contains the publications retained in the analytical corpus together with their available bibliographic information and article abstracts.

No full-text article collection was required for the analytical workflow. The repository is therefore intended primarily to provide the bibliographic corpus, abstracts, processed datasets and computational procedures underlying the study.

Analytical pipeline

The computational workflow was developed as Pipeline Version 1.0.0.

The main analytical script is:

code/Data & Results.py

The workflow consists of four principal data-processing phases followed by automated analysis and figure generation.

Phase 1 — RIS parsing and bibliographic extraction

The first stage parses RIS-format bibliographic records and extracts publication-level information, including:

authorship
publication year
title
journal
volume
issue
pages
DOI
abstract
keywords
ISSN

The resulting intermediate dataset is stored as:

data/Phase1.xlsx
Phase 2 — OpenAlex metadata enrichment

The second stage performs DOI-based metadata enrichment using the OpenAlex API.

Additional information includes:

author affiliations
participating countries
first-author country
institutional affiliation
publisher
document type
citation count
open-access status
OpenAlex keywords
OpenAlex topics
publication date
referenced works
retraction status
language

The enriched dataset is stored as:

data/Phase2.xlsx
Phase 3 — NLP abstract mining and thematic classification

The third stage applies rule-based natural-language-processing procedures to abstracts and bibliographic text.

The classification workflow includes:

abstract retrieval and reconstruction
keyword harmonization
country identification
continent identification
country-income classification
study-location identification
methodological classification
modelling and fieldwork identification
data-source classification
sample-size extraction
SDG classification
ecosystem classification
environmental-stressor classification
climate-zone classification
study-period extraction
policy-dimension identification
economic-analysis identification
Indigenous-dimension identification
gender-dimension identification
community-participation identification

The resulting dataset is stored as:

data/Phase3.xlsx
Phase 4 — Final analytical dataset

The fourth stage constructs the final analytical dataset and derives additional publication-level variables, including:

decade
international collaboration status
collaboration type
author-country income group
citation category
keyword count
abstract length
correspondence between author country and study country

The final structured dataset is stored as:

data/Final_Dataset.xlsx
Analytical outputs

The analytical pipeline includes automated generation of 47 figures covering multiple dimensions of the BGR research landscape.

The outputs include:

temporal evolution of publication output
cumulative research growth
citation dynamics
international collaboration
country-level research patterns
collaboration networks
journal structure
keyword and thematic evolution
methodological diversification
data-source structure
geographical research patterns
Sustainable Development Goal (SDG) distributions
SDG co-occurrence
ecosystem characteristics
environmental stressors
climate-zone patterns
policy orientation
economic dimensions
Indigenous dimensions
gender dimensions
community participation
thematic and interdisciplinary relationships

The generated outputs are organized in the:

results/

directory.

Software and dependencies

The computational workflow was developed in Python.

Pipeline version
1.0.0
Python libraries

The workflow uses the following Python packages:

pandas
numpy
openpyxl
requests
matplotlib
seaborn
scipy
plotly
networkx
matplotlib-venn
kaleido

Standard Python libraries used by the workflow include:

os
sys
re
json
time
logging
datetime
collections
pathlib
typing

The source script does not currently pin exact package versions. Exact dependency versions should therefore be recorded in a requirements.txt file for each formal repository release.

Computational environment

The workflow was developed and executed using Python and Visual Studio Code.

The main computational pipeline is contained in:

code/Data & Results.py

Input and output paths are defined within the script and should be adapted to the local computing environment before execution.

Reproducibility

Publication identification, relevance assessment and eligibility screening were performed manually before computational processing.

The Python workflow was applied only after construction of the final 1,475-publication corpus.

The computational workflow includes:

bibliographic record parsing;
DOI-based metadata enrichment;
abstract retrieval and reconstruction;
keyword harmonization;
text mining;
thematic classification;
geographical classification;
methodological classification;
SDG classification;
ecosystem and environmental-stressor classification;
policy and social-dimension classification;
final dataset construction;
statistical analysis;
collaboration and thematic network analysis; and
figure generation.

The code/, data/ and results/ directories collectively provide the materials required to inspect the analytical workflow and reproduce the reported computational analyses.

Data availability

The EndNote library containing the publications retained in the final analytical corpus, together with their available bibliographic information and article abstracts, is provided in the data/ directory.

The structured analytical datasets generated from this corpus are also provided, including the intermediate Phase 1–3 datasets and the final analytical dataset.

Bibliographic metadata retrieved from external services, including OpenAlex, remain subject to the terms and conditions of the respective data providers.

No full-text article collection is included as part of the analytical dataset.

Code availability

The Python code used for bibliographic processing, DOI-based metadata enrichment, data extraction and completion, abstract mining, text classification, dataset construction, statistical analysis, network analysis and visualization is provided in:

code/Data & Results.py

The code corresponds to Pipeline Version 1.0.0 and is intended to support inspection and reproduction of the principal data-processing and analytical procedures reported in the study.

Data-use and redistribution

No full-text article files are intentionally distributed as part of the analytical repository.

Bibliographic records, abstracts and metadata originating from external services remain subject to the terms, licensing conditions and redistribution policies of the respective sources.

Citation

Please cite the associated publication when using the literature corpus, analytical dataset, code or results provided in this repository.

Repository version

BGR Literature Analysis — Pipeline Version 1.0.0
