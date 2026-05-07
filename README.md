# Numerically Stabilized Regularized Learning for Intrusion Detection

This repository contains the experimental code and aggregated results associated with the paper:

**Numerically Stabilized Regularized Learning for Intrusion Detection: Conditioning, Scaling, and Cross-Dataset Transfer Analysis**

The study presents a reproducible numerical-computational analysis of binary intrusion detection under class imbalance and cross-dataset shift. The goal is not to propose a new IDS architecture, but to analyze how numerical conditioning, feature scaling, L2-regularized logistic learning, threshold selection, false-alarm behavior, and feature-level distribution shift interact across heterogeneous network-security datasets.

\---

## 1\. Scope of the Study

The experiments focus on binary classification using:

* **CICIDS2017**
* **UNSW-NB15**
* **CIRA-CIC-DoHBrw-2020 / DoH-Combined Layer 1**
* **CIRA-CIC-DoHBrw-2020 / DoH-Combined Layer 2**

Cross-dataset transfer experiments are restricted to:

* **CICIDS2017**
* **UNSW-NB15**
* **DoH-Combined Layer 2**

DoH-Combined Layer 1 is excluded from cross-dataset transfer because its task is **DoH vs. non-DoH**, not benign-vs-attack detection. DoH-Combined Layer 3 is not included because the present study is restricted to binary detection tasks with validated label semantics; Layer 3 requires a separate multiclass or hierarchical evaluation protocol.

\---

## 2\. Main Contributions

This repository supports the following experimental components:

1. Dataset processing and split validation using five fixed random seeds.
2. Numerical conditioning audit before and after standard scaling.
3. L2-regularized logistic regression baseline under common and dataset-specific features.
4. Scaling ablation comparing median imputation only vs. median imputation plus standard scaling.
5. Cross-dataset transfer analysis using common standardized traffic features.
6. Relative transfer degradation analysis based on target in-domain baselines.
7. Distribution-shift analysis using a bounded Kolmogorov--Smirnov-based score.
8. Automatic LaTeX table export for reproducible manuscript tables.

\---

## 3\. Repository Structure

A recommended repository layout is:

```text
Numerically-Stabilized-Regularized/
│
├── README.md
│
├── scripts/
│   ├── 01\\\_check\\\_raw\\\_datasets.py
│   ├── 08\\\_train\\\_regularized\\\_logistic\\\_baseline.py
│   ├── 09\\\_aggregate\\\_logistic\\\_results.py
│   ├── 10\\\_ablation\\\_scaling\\\_effect.py
│   ├── 11\\\_cross\\\_dataset\\\_transfer.py
│   ├── 12\\\_transfer\\\_degradation\\\_analysis.py
│   ├── 13\\\_distribution\\\_shift\\\_analysis.py
│   └── 14\\\_export\\\_latex\\\_tables.py
```

The `data/` directory is intentionally not tracked because the original datasets are large and must be downloaded from their official providers.

\---

## 4\. Datasets

The datasets must be downloaded from their official public sources:

* CICIDS2017:  
https://www.unb.ca/cic/datasets/ids-2017.html
* UNSW-NB15:  
https://research.unsw.edu.au/projects/unsw-nb15-dataset
* CIRA-CIC-DoHBrw-2020 / DoH-Combined:  
https://www.unb.ca/cic/datasets/dohbrw-2020.html

This repository does not redistribute the raw datasets.

\---

## 5\. Expected Local Data Path

The experiments were developed using the following working data root:

```text
D:\\\\GestionUPS\\\\maaa\\\\Publicaciones\\\\2026\\\\ICNAAM2026\\\\paperICNAAM\\\\data
```

The processed datasets are expected under:

```text
data/processed/cicids2017/flows\\\_v1.parquet
data/processed/unsw-nb15/flows\\\_v1.parquet
data/processed/doh-combined/l1/flows\\\_v1.parquet
data/processed/doh-combined/l2/flows\\\_v1.parquet
```

Split identifiers are expected under:

```text
data/processed/<dataset>/splits/seed<seed>/
```

with files such as:

```text
train\\\_ids.parquet
val\\\_ids.parquet
test\\\_ids.parquet
```

For the DoH datasets, the expected paths are:

```text
data/processed/doh-combined/l1/splits/seed<seed>/
data/processed/doh-combined/l2/splits/seed<seed>/
```

\---

## 6\. Python Environment

The experiments require Python 3.10 or newer.

Install the main dependencies with:

```powershell
python -m pip install numpy pandas scikit-learn scipy pyarrow joblib
```

Recommended packages:

```text
numpy
pandas
scikit-learn
scipy
pyarrow
joblib
```

\---

## 7\. Random Seeds

All experiments use five fixed seeds:

```text
0, 42, 1337, 2026, 9999
```

These seeds are used to generate and validate repeated train-validation-test splits and to estimate mean performance with 95% confidence intervals.

\---

## 8\. Feature Sets

Two feature sets are used.

### 8.1 Common Features

These are used for all in-domain experiments and for cross-dataset transfer:

```text
duration
bytes\\\_fwd
bytes\\\_bwd
bps
```

### 8.2 Dataset-Specific Features

These include all available harmonized numerical features that are meaningful inside each dataset. Dataset-specific features are used only for in-domain experiments because some variables are structurally unavailable across datasets.

\---

## 9\. Experimental Pipeline

Run commands from the repository root:

```powershell
cd "D:\\\\GestionUPS\\\\maaa\\\\Publicaciones\\\\2026\\\\ICNAAM2026\\\\paperICNAAM"
```

### 9.1 Regularized Logistic Baseline

```powershell
python ".\\\\scripts\\\\08\\\_train\\\_regularized\\\_logistic\\\_baseline.py" `
  --datasets cicids2017 unsw-nb15 doh-combined-l1 doh-combined-l2 `
  --seeds 0 42 1337 2026 9999 `
  --feature-sets common\\\_features dataset\\\_features `
  --save-predictions
```

Aggregate the results:

```powershell
python ".\\\\scripts\\\\09\\\_aggregate\\\_logistic\\\_results.py"
```

Main outputs:

```text
results/regularized\\\_logistic/test\\\_metrics\\\_selected.csv
results/regularized\\\_logistic/val\\\_grid\\\_metrics.csv
results/regularized\\\_logistic/test\\\_metrics\\\_aggregated\\\_mean\\\_ci95.csv
results/regularized\\\_logistic/paper\\\_table\\\_logistic\\\_baseline.csv
results/regularized\\\_logistic/run\\\_config.json
```

\---

### 9.2 Scaling Ablation

```powershell
python ".\\\\scripts\\\\10\\\_ablation\\\_scaling\\\_effect.py" `
  --datasets cicids2017 unsw-nb15 doh-combined-l1 doh-combined-l2 `
  --seeds 0 42 1337 2026 9999 `
  --feature-sets common\\\_features dataset\\\_features `
  --preprocessing imputed\\\_raw imputed\\\_scaled
```

Main outputs:

```text
results/scaling\\\_ablation/test\\\_metrics\\\_selected.csv
results/scaling\\\_ablation/val\\\_grid\\\_metrics.csv
results/scaling\\\_ablation/test\\\_metrics\\\_aggregated\\\_mean\\\_ci95.csv
results/scaling\\\_ablation/paper\\\_table\\\_scaling\\\_ablation.csv
results/scaling\\\_ablation/run\\\_config.json
```

\---

### 9.3 Cross-Dataset Transfer

```powershell
python ".\\\\scripts\\\\11\\\_cross\\\_dataset\\\_transfer.py" `
  --datasets cicids2017 unsw-nb15 doh-combined-l2 `
  --seeds 0 42 1337 2026 9999 `
  --save-predictions
```

Main outputs:

```text
results/cross\\\_dataset\\\_transfer/cross\\\_dataset\\\_test\\\_metrics.csv
results/cross\\\_dataset\\\_transfer/cross\\\_dataset\\\_aggregated\\\_mean\\\_ci95.csv
results/cross\\\_dataset\\\_transfer/paper\\\_table\\\_cross\\\_dataset\\\_transfer.csv
results/cross\\\_dataset\\\_transfer/matrix\\\_f1.csv
results/cross\\\_dataset\\\_transfer/matrix\\\_far.csv
results/cross\\\_dataset\\\_transfer/matrix\\\_auroc.csv
results/cross\\\_dataset\\\_transfer/matrix\\\_aupr.csv
results/cross\\\_dataset\\\_transfer/run\\\_config.json
```

\---

### 9.4 Relative Transfer Degradation

```powershell
python ".\\\\scripts\\\\12\\\_transfer\\\_degradation\\\_analysis.py"
```

Main outputs:

```text
results/cross\\\_dataset\\\_transfer/transfer\\\_degradation\\\_seed\\\_level.csv
results/cross\\\_dataset\\\_transfer/transfer\\\_degradation\\\_aggregated\\\_mean\\\_ci95.csv
results/cross\\\_dataset\\\_transfer/paper\\\_table\\\_transfer\\\_degradation.csv
results/cross\\\_dataset\\\_transfer/matrix\\\_f1\\\_retention\\\_ratio.csv
results/cross\\\_dataset\\\_transfer/matrix\\\_far\\\_delta.csv
```

\---

### 9.5 Distribution-Shift Analysis

```powershell
python ".\\\\scripts\\\\13\\\_distribution\\\_shift\\\_analysis.py" `
  --datasets cicids2017 unsw-nb15 doh-combined-l2 `
  --seeds 0 42 1337 2026 9999 `
  --max-rows-per-split 100000
```

Main outputs:

```text
results/distribution\\\_shift/distribution\\\_shift\\\_feature\\\_seed\\\_level.csv
results/distribution\\\_shift/distribution\\\_shift\\\_pair\\\_seed\\\_summary.csv
results/distribution\\\_shift/distribution\\\_shift\\\_pair\\\_aggregated\\\_mean\\\_ci95.csv
results/distribution\\\_shift/distribution\\\_shift\\\_feature\\\_aggregated\\\_mean\\\_ci95.csv
results/distribution\\\_shift/paper\\\_table\\\_distribution\\\_shift.csv
results/distribution\\\_shift/matrix\\\_composite\\\_shift\\\_score.csv
results/distribution\\\_shift/matrix\\\_mean\\\_ks\\\_statistic.csv
results/distribution\\\_shift/matrix\\\_mean\\\_wasserstein\\\_distance.csv
results/distribution\\\_shift/distribution\\\_shift\\\_vs\\\_transfer\\\_correlation.csv
results/distribution\\\_shift/run\\\_config.json
```

\---

### 9.6 Export LaTeX Tables

```powershell
python ".\\\\scripts\\\\14\\\_export\\\_latex\\\_tables.py"
```

Main outputs:

```text
results/latex\\\_tables/table\\\_01\\\_dataset\\\_summary.tex
results/latex\\\_tables/table\\\_02\\\_conditioning.tex
results/latex\\\_tables/table\\\_03\\\_logistic\\\_baseline.tex
results/latex\\\_tables/table\\\_04\\\_scaling\\\_ablation.tex
results/latex\\\_tables/table\\\_05\\\_transfer\\\_matrix\\\_f1.tex
results/latex\\\_tables/table\\\_06\\\_transfer\\\_matrix\\\_far.tex
results/latex\\\_tables/table\\\_07\\\_transfer\\\_degradation.tex
results/latex\\\_tables/table\\\_08\\\_distribution\\\_shift\\\_matrix.tex
results/latex\\\_tables/all\\\_tables\\\_combined.tex
results/latex\\\_tables/latex\\\_table\\\_manifest.csv
```

\---

## 10\. Main Reproducible Results

The repository includes aggregated tables used in the manuscript:

* Dataset summary and class distribution
* Numerical conditioning before and after scaling
* Regularized logistic baseline
* Scaling ablation
* Cross-dataset transfer matrices
* Transfer degradation analysis
* Distribution-shift matrices

All reported values are aggregated over five seeds and expressed as:

```text
mean ± 95% confidence interval
```

The confidence intervals use the Student-t multiplier for five seeds:

```text
t\\\_{0.975,4} = 2.776
```

\---

## 11\. Methodological Notes

### Numerical Conditioning

The spectral condition number is computed as:

```text
kappa\\\_2(X) = sigma\\\_max(X) / sigma\\\_min(X)
```

where `sigma\\\_max` and `sigma\\\_min` are the largest and smallest nonzero singular values of the feature matrix.

### Scaling

Two preprocessing variants are evaluated:

```text
imputed\\\_raw    = median imputation only
imputed\\\_scaled = median imputation + standard scaling
```

### Logistic Model

The main model is L2-regularized logistic regression with:

```text
class\\\_weight = balanced
solver = lbfgs
C ∈ {0.01, 0.1, 1.0, 10.0}
```

The decision threshold is selected on the validation set using balanced accuracy, F1-score, and FAR.

### Distribution Shift

The primary distribution-shift score is the mean Kolmogorov--Smirnov statistic over the four common features. Wasserstein distance and standardized location differences are retained as secondary descriptive indicators.

\---

## 12\. Citation

If you use this repository, please cite the associated manuscript:

```bibtex
@article{ArcosArgudo2026NumericallyStabilized,
  author  = {Arcos-Argudo, Miguel},
  title   = {Numerically Stabilized Regularized Learning for Intrusion Detection: Conditioning, Scaling, and Cross-Dataset Transfer Analysis},
  journal = {Mathematics},
  year    = {2026},
  note    = {Submitted}
}
```

\---

## 13\. Repository

Public repository:

```text
https://github.com/miguelarcosa/Numerically-Stabilized-Regularized.git
```

\---

## 14\. License

Please specify the license before public release.

Suggested options:

* MIT License, for code-oriented reuse.
* CC BY 4.0, for documentation and result tables.
* A dual license, such as MIT for code and CC BY 4.0 for manuscript-related materials.

\---

## 15\. Contact

**Miguel Arcos-Argudo**  
Universidad Politécnica Salesiana  
Ecuador

Repository:  
https://github.com/miguelarcosa/Numerically-Stabilized-Regularized.git

