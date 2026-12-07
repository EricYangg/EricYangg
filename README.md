<h1 align="center">Hi, I'm Eric</h1>

<p align="center">
  Data Scientist and applied ML practitioner. Completed <strong>UBC Master of Data Science</strong> in June 2026.
</p>

<p align="center">
  <a href="https://linkedin.com/in/eric-yang2">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="https://public.tableau.com/app/profile/eric.yang1606">
    <img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white" alt="Tableau Portfolio">
  </a>
  <a href="https://sensorsportal.com/HTML/DIGEST/P_3266.htm">
    <img src="https://img.shields.io/badge/Publication-2C2C2C?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Publication">
  </a>
  <a href="mailto:eric99yang@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
</p>

---

## About

Toronto-based DS/ML practitioner with industry experience in financial data (CIBC) and infrastructure analytics (Citylitics), plus a peer-reviewed publication on AI-driven EEG signal classification.

## Current focus

- **Personal projects**: Exploring LLM applications, AI agents and MCP, and data warehousing.

## What I work on

- Data modeling and testing with dbt on BigQuery
- Applied machine learning and computer vision
- LLM-assisted classification and labeling workflows
- Reproducible ML pipelines (Docker, GitHub Actions CI/CD)
- Data quality and analytics for real business problems

## Tech stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white" alt="R">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white" alt="dbt">
  <img src="https://img.shields.io/badge/BigQuery-669DF6?style=flat&logo=googlebigquery&logoColor=white" alt="BigQuery">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/GCP-4285F4?style=flat&logo=googlecloud&logoColor=white" alt="GCP">
  <img src="https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white" alt="Tableau">
</p>

## Featured projects

### E-commerce dbt Warehouse on BigQuery

dbt star schema on BigQuery: 5 staging views and 7 marts built from 8,080 synthetic Shopify-style order records, deduplicated to 8,000 unique orders, with line items and refunds aggregated per order to prevent revenue double-counting. 59 dbt tests run in GitHub Actions CI on every push, reconciling order subtotals to line items and monthly totals to the fact table. README includes the lineage graph and documented modeling decisions (guest checkout, UTC vs Toronto order dates, net revenue definition).

[Repo](https://github.com/EricYangg/ecommerce-dbt)

### Retail Compliance Image Recognition (UBC MDS Capstone with GOcxm)

Three fine-tuned YOLO detectors for retail display compliance checks, reaching 92% to 98% F1 on 1,000+ annotated images, plus a Python consolidator that merges their outputs into one decision. Raised auto-approvals by 38% and cut manual reviews by 92% across 500+ demo submissions. Code is private under the partner agreement.

### Heart Failure Classification

End-to-end ML pipeline predicting heart failure risk from clinical data. **86% accuracy**, F1 0.88 on the positive class. Reproducible setup with Docker, Makefile, pytest, and GitHub Actions CI/CD. 4-person team, 226 commits across 59 branches.

[Repo](https://github.com/EricYangg/Heart-Failure-Classification)

### Brain-Robot Interface (peer-reviewed publication)

EEG-based real-time classification of directional thoughts to control a robot. Benchmarked Deep Learning CNNs (TensorFlow), XGBoost, and several Scikit-learn classifiers. **About 40% CNN validation accuracy across 5 classes (2x the 20% random baseline)**, given the noise floor of consumer-grade 8-channel EEG hardware.

Published in *Sensors & Transducers*, Vol. 257, Issue 3, May 2022, pp. 30 to 37.

[Read the paper](https://sensorsportal.com/HTML/DIGEST/P_3266.htm) · [Collab repo](https://github.com/ayyymiel/thebrainboys)

### USA Crime Tracker (MDS Data Visualization)

Shiny for Python dashboard exploring historical crime trends across U.S. cities and states, with a Parquet data layer queried through Ibis and DuckDB, and a chat assistant built on the Claude API with a TF-IDF RAG knowledge base of crime data definitions. 4-person team project for UBC MDS.

[Repo](https://github.com/UBC-MDS/DSCI-532_2026_13_usa-crime-tracker)

### IBM Applied Data Science Capstone

SpaceX Falcon 9 landing success prediction. Full pipeline including the SpaceX API and web scraping, feature engineering, classification models (Logistic Regression, SVM, KNN, Decision Tree), and Plotly Dash plus Folium dashboards for results visualization.

[Repo](https://github.com/EricYangg/IBM-Applied-Data-Science-Capstone)

## GitHub stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=EricYangg&show_icons=true&hide_border=true" alt="Eric's GitHub stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=EricYangg&layout=compact&hide_border=true" alt="Top languages" />
</p>
