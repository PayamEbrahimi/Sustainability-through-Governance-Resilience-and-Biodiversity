# Sustainability through Governance, Resilience, and Biodiversity


## Overview


This repository contains the data, computational code and analytical materials associated with the study:


**Sustainability through Governance, Resilience, and Biodiversity**


The study provides a global quantitative analysis of scientific research at the intersection of **biodiversity, governance and resilience (BGR)** for the period from **1 January 2000 to 1 August 2026**.


The literature search was conducted using Google Scholar with the exact search string:


> "Biodiversity, Governance, Resilience"


An initial **10,800 records** were manually screened. The final analytical corpus comprised **1,475 English-language, peer-reviewed journal articles**.


The literature identification and screening process was conducted manually, whereas subsequent data processing, bibliographic enrichment, text classification, statistical analysis, network analysis and visualization were implemented computationally in Python.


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
Sustainability-through-Governance-Resilience-and-Biodiversity/
│
├── README.md
└── BGR_Study_Materials.zip

The compressed archive contains the principal data and computational materials associated with the study.

Study materials

The archive contains:

Data & Results.py
Data.txt
Phase1.xlsx
Phase2.xlsx
Phase3.xlsx
Final_Dataset.xlsx
My EndNote Library.enl

These files represent the source bibliographic corpus, intermediate processing stages, final analytical dataset and computational workflow used in the study.

Literature identification and screening

The literature search was conducted separately for each publication year from 2000 to 2026 using Google Scholar and the exact search string:

"Biodiversity, Governance, Resilience"

Records were manually examined, with 20 records assessed per Google Scholar results page.

The screening strategy was deliberately conservative to reduce premature exclusion of potentially relevant publications. The absence of a relevant record on an individual page was not considered sufficient grounds for terminating the search. Screening therefore continued across successive pages when the predefined three-concept criterion was not identified.

Five consecutive pages without an identified relevant publication were treated as an indication of diminishing retrieval yield rather than as an automatic stopping criterion.

As an additional safeguard, at least 400 records were manually examined for every publication year, corresponding to 20 results pages.

The complete literature identification and screening process was conducted manually over approximately two months, June and July 2026.

The initial search and screening process comprised 10,800 records. Following manual relevance and eligibility assessment and duplicate removal using EndNote, the final analytical corpus comprised 1,475 English-language, peer-reviewed journal articles.

Analytical workflow

The computational workflow was developed in Python as Pipeline Version 1.0.0.

The main analytical script is:

Data & Results.py

The workflow consists of four principal data-processing phases followed by analytical processing and visualization.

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

The resulting intermediate dataset is stored in:

Phase1.xlsx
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

The enriched dataset is stored in:

Phase2.xlsx
Phase 3 — Text mining and thematic classification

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

The resulting dataset is stored in:

Phase3.xlsx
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

The final structured dataset is stored in:

Final_Dataset.xlsx
Analytical outputs

The analytical workflow was used to characterize multiple dimensions of the BGR research landscape, including:

temporal evolution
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

The resulting figures, tables and analytical outputs correspond to the analyses reported in the associated study.

Software and dependencies

The computational workflow was developed in Python.

Pipeline version

1.0.0

Python packages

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

Standard Python libraries are also used for file management, text processing, logging, date handling and data structures.

The current source code does not pin exact package versions. Exact dependency versions should therefore be recorded in a requirements.txt file for each formal repository release.

Computational environment

The workflow was developed and executed using Python and Visual Studio Code.

The main computational pipeline is contained in:

Data & Results.py

Input and output paths defined in the script may require adjustment to the local computing environment before execution.

Reproducibility

Publication identification, relevance assessment and eligibility screening were performed manually.

The Python workflow was applied only after construction of the final 1,475-publication corpus and was used for:

bibliographic processing;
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
visualization.

The archive therefore provides the principal computational materials required to inspect the data-processing and analytical workflow associated with the study.

Data availability

The EndNote library containing the publications retained in the final analytical corpus, together with their available bibliographic information and article abstracts, is included in the compressed archive.

The archive also contains the intermediate datasets and the final analytical dataset used in the study.

Bibliographic metadata retrieved from external services, including OpenAlex, remain subject to the terms and conditions of the respective data providers.

No full-text article collection is intended to be distributed as part of the analytical dataset.

Code availability

The Python code used for bibliographic processing, OpenAlex enrichment, data extraction and completion, text mining, dataset construction, statistical analysis, network analysis and visualization is provided in:

Data & Results.py

within the associated study archive.

Pipeline version: 1.0.0

Data-use and redistribution

No full-text article files are intentionally distributed as part of the study materials.

Bibliographic records, abstracts and externally retrieved metadata remain subject to the terms, licensing conditions and redistribution policies of their respective sources.

Citation

Please cite the associated publication when using the publication corpus, analytical datasets, code or other study materials provided in this repository.

Repository

Sustainability through Governance, Resilience, and Biodiversity

https://github.com/PayamEbrahimi/Sustainability-through-Governance-Resilience-and-Biodiversity
