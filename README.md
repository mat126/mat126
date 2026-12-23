# 👋 Hi, I'm Matteo Morella

💼 Junior Risk & Data Analyst in insurance  
🎓 MSc in Statistical and Actuarial Sciences, *110/110 cum laude*, Università degli Studi del Sannio  
📊 Data science and statistical modelling, applied to insurance regulation, healthcare and sports  
🧪 Into Bayesian methods, interpretable machine learning and reproducible research  
📍 Based in Italy

---

## 🏛️ Insurance regulation tools

Three open-source tools that make insurance regulation easier to search. They are unofficial and not endorsed by EIOPA or IVASS.

### 🔎 [EIOPA Q&A Explorer](https://github.com/mat126/eiopa-qa-explorer)
- Turns EIOPA's Excel export of about 2,800 regulatory Q&As (Solvency II, DORA, IDD, PRIIPs and others) into a searchable, classified catalogue, and tracks changes between snapshots
- Deterministic rules only, no generative AI: each extracted template, cell and article keeps the passage it comes from, and uncertain classifications are flagged for review
- Checked once on 50 held-out, manually annotated records: 76% accuracy on the primary topic (95% CI 63–86%), 98% on status
- 🌐 [Live app](https://mat126.github.io/eiopa-qa-explorer/)

### 📜 [IVASS Regulation Explorer](https://github.com/mat126/ivass-regulation-explorer)
- Classified catalogue of 269 regulations and *provvedimenti* issued by IVASS and its predecessor ISVAP, with links between amending and amended acts
- Verbatim excerpts from the official PDFs (scope, purpose, list of articles), searchable in a static web app in Italian and English
- Updated automatically with GitHub Actions; shares its topic taxonomy with EIOPA Q&A Explorer

### 📑 [RAG QRT](https://github.com/mat126/rag-qrt-SolvencyII)
- Question answering over Regulation (EU) 2023/894, the Solvency II quantitative reporting templates; answers cite annex, template, cell codes and page
- Hybrid retrieval (BM25 + bge-m3 embeddings, Reciprocal Rank Fusion, reranker) with generation by Qwen2.5-7B-Instruct, in English and Italian
- Correct source in the top 5 for all 31 development questions (MRR 0.737); an optimistic estimate, since the same set was used for tuning
- 🤗 [In-browser search demo on Hugging Face](https://huggingface.co/spaces/mat-126/rag-qrt)

---

## 🔍 Statistical modelling and machine learning

### 🧬 [Hybrid Stacking Model for Skin Cancer Triage](https://github.com/mat126/skin-cancer-classification)
- MSc thesis on the ISIC 2024 dataset (~401k lesion images + 55 metadata variables): an EfficientNetB0 CNN on images, stacked with FFNN, Random Forest and Gradient Boosting on metadata
- Logistic-regression meta-learner trained on out-of-fold predictions to prevent leakage
- Hold-out ROC-AUC 0.953 with 0.1% malignant cases; recall ≈ 0.87 at the Youden threshold. Results are preliminary until a corrected re-run, as discussed in the preprint
- Framed as decision support for triage, not diagnosis
- 📘 [English preprint](https://doi.org/10.5281/zenodo.24556044) · [Full thesis (Italian)](https://zenodo.org/records/17177700)

### 🎮 [Bayesian Ranking for Competitive Pokémon VGC](https://github.com/mat126/bayesian-ranking-vgc)
- Hierarchical Bayesian Bradley-Terry model fitted on 17.5k tournament matches, with team strength decomposed into species, moves, abilities, items and natures
- Additive and low-rank synergy variants in PyMC, sampled with NUTS on GPU (NumPyro); a Siamese Set Transformer in PyTorch as non-linear comparison
- Player skill has about 5× the dispersion of any team feature, and the Bayesian model beats the neural net on held-out log-loss (0.658 vs 0.669)
- 📝 [Write-up](https://mat126.github.io/bayesian-ranking-vgc/) · 📓 [GPU notebooks on Kaggle](https://www.kaggle.com/mat126)

### 🏆 [Swiss-System UEFA World Cup Qualification](https://github.com/mat126/bayesian-uefa-swiss)
- What if UEFA qualifying replaced the group stage with a Swiss system? 10,000 simulated tournaments for 54 national teams
- Match probabilities from a hierarchical Bayesian Poisson model in PyMC (Ranked Probability Score 0.160 on held-out matches, against 0.230 for a naive baseline)
- 📝 [Write-up](https://mat126.github.io/bayesian-uefa-swiss/) · 📘 [Preprint](https://zenodo.org/records/21794547)

### ⚽ [Expected Goals (xG) Model Selection in Football](https://github.com/mat126/Expected-Goals-xG-model-in-Football)
- Comparison of logistic regression, LDA, bagging, tuned random forest and feedforward neural networks
- Evaluated on ROC-AUC, calibration, Brier score and F1, with SHAP for explainability
- 📘 [Paper on Zenodo](https://doi.org/10.5281/zenodo.16034196) · 📊 [Dataset on Kaggle](https://www.kaggle.com/datasets/mat126/shots-dataset-for-footballsoccer)

---

## 🚧 In progress

- 🧪 [Bayesian Molecule Retrieval from MS/MS Spectra](https://github.com/mat126/bayesian-molecule-retrieval-casmi26): identifying small molecules from mass spectra as posterior inference over candidate structures, for the Kaggle competition Enveda CASMI 2026. The repo currently describes the planned method; no results yet.

---

## 🛠️ Languages & Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![LaTeX](https://img.shields.io/badge/LaTeX-47A141?style=flat-square&logo=latex&logoColor=white)
![PyMC](https://img.shields.io/badge/PyMC-3B5B9D?style=flat-square&logo=python&logoColor=white)
![JAX](https://img.shields.io/badge/JAX-8A2BE2?style=flat-square&logo=google&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visual-studio-code&logoColor=white)

---

## 📫 Contacts

- ✉️ Email: [mmorella9@gmail.com](mailto:mmorella9@gmail.com)
- 💼 LinkedIn: [matteo-morella](https://linkedin.com/in/matteo-morella)
- 📓 Kaggle: [mat126](https://www.kaggle.com/mat126)
- 🤗 Hugging Face: [mat-126](https://huggingface.co/mat-126)
- 🧠 ORCID: [0009-0008-6243-429X](https://orcid.org/0009-0008-6243-429X)
