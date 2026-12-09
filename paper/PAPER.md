# Diabetes Risk Intelligence: A Calibrated Ensemble Screening System with Explainable AI, Lab-Report Extraction, and Connected-Device Monitoring

**Sam Joseph Thimothy**¹, **Thavina A**¹

¹ Department of [to be filled by authors], Sathyabama Institute of Science and Technology, Chennai, India
Corresponding author: [email to be filled]

> **Screening aid — not a diagnosis.** Every output of this system is a risk
> estimate intended to support earlier clinical conversation, never to replace
> laboratory diagnosis or medical advice.

---

## Abstract

Early identification of people at elevated risk of type 2 diabetes remains a
practical challenge: risk models are often reported with a single accuracy
number, poorly calibrated probabilities, and no explanation a clinician or
patient can act on. This paper presents **Diabetes Risk Intelligence**, an
end-to-end screening system that couples a calibrated machine-learning
ensemble with an explainable web application. A soft-voting ensemble of five
diverse classifiers — logistic regression, support-vector machine,
random forest, gradient boosting, and XGBoost — is trained on the PIMA Indians
Diabetes dataset (768 records, 8 clinical features) with class-weighted
learning to handle imbalance. Raw ensemble scores are mapped to calibrated
probabilities with Platt scaling fitted on 5-fold out-of-fold predictions, the
decision threshold is tuned for the F1 score (selected threshold 0.26), and a
split-conformal procedure (α = 0.10) provides prediction intervals with
empirically verified coverage. On the held-out test set the calibrated model
achieves an F1 score of **0.727**, ROC-AUC of **0.825**, and recall of
**0.889** at the tuned threshold, improving F1 over the gradient-boosting
baseline (0.592) while favouring sensitivity, as appropriate for screening.
The model is served through a FastAPI backend behind a Next.js application
that adds SHAP-based per-patient explanations, a what-if lifestyle simulator,
lab-report text extraction, connected-device telemetry, and clinician
dashboards. The complete system — code, trained artifacts, and reproducibility
scripts — is publicly available, including a fully free deployment path.

**Keywords:** diabetes screening; ensemble learning; probability calibration;
conformal prediction; explainable AI (SHAP); FastAPI; Next.js

---

## 1. Introduction

Diabetes is one of the fastest-growing non-communicable diseases worldwide.
The World Health Organization reports that in 2022 an estimated 14% of adults
— 830 million people — were living with diabetes, and that diabetes was a
direct cause of 1.6 million deaths in 2021 [1]. Late detection drives most of
the complication burden: retinopathy, nephropathy, cardiovascular disease, and
amputation are far cheaper to prevent at the prediabetes stage than to treat
after diagnosis.

Machine learning models for diabetes risk prediction are now abundant in the
literature, yet three practical gaps recur. First, **discrimination is
reported without calibration**: a model can rank patients well (high AUC)
while its stated probabilities are systematically wrong, which misleads any
threshold-based referral decision. Second, **explanations are missing**:
a single risk percentage does not tell a patient which factors drove it or
what could be changed. Third, **systems stop at the notebook**: dataset,
training script, and metrics table exist, but no usable screening workflow
follows.

This work addresses all three gaps. Our contributions are:

1. A **calibrated soft-voting ensemble** (five complementary classifiers)
   with F1-tuned decision threshold and split-conformal prediction
   intervals, evaluated honestly against its strongest single-model baseline.
2. A **deployed screening application** (Next.js + FastAPI) integrating the
   model with SHAP explanations, a what-if simulator, lab-report extraction,
   connected-device telemetry, PDF risk reports, and doctor dashboards.
3. A **reproducible, free-to-run release**: dataset pipeline, training
   script, fitted artifacts, evaluation metadata, automated tests, and a
   no-cost deployment path (local Ollama or free-tier cloud providers).

## 2. Related Work

The PIMA Indians Diabetes Database, derived from a study by Smith et al. [2],
has been a standard benchmark since 1988, with early work applying neural
networks (ADAP) to forecast diabetes onset. Subsequent studies report a wide
range of classifiers — from logistic regression and decision trees to
gradient boosting — on the same 768-record dataset, frequently with accuracy
as the sole metric and without probability calibration.

Ensemble methods that average diverse learners typically improve robustness
over any single model [3]. Calibration — mapping raw scores to trustworthy
probabilities — was formalised by Platt [4] for support-vector machines and
later generalised in terms of reliability diagrams and calibration metrics
[5]. Conformal prediction [6] wraps any point predictor with prediction
intervals that carry a distribution-free coverage guarantee under
exchangeability, a property we exploit to communicate uncertainty around
individual risk scores. For explanation, SHAP (SHapley Additive
explanations) [7] attributes each prediction to its input features under
cooperative-game-theoretic axioms, enabling per-patient reasoning that is
faithful to the deployed model rather than to a surrogate.

## 3. Dataset

We use the **PIMA Indians Diabetes Database**: 768 records of female patients
aged 21 years or older of Pima heritage, each described by eight clinical
features — number of pregnancies, plasma glucose concentration, diastolic
blood pressure, triceps skin-fold thickness, 2-hour serum insulin, body mass
index, diabetes pedigree function, and age — and a binary outcome indicating
diagnosis within the observation window.

| Feature | Description |
|---|---|
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose concentration (2 h OGTT) |
| BloodPressure | Diastolic blood pressure (mm Hg) |
| SkinThickness | Triceps skin-fold thickness (mm) |
| Insulin | 2-hour serum insulin (µU/ml) |
| BMI | Body mass index (kg/m²) |
| DiabetesPedigreeFunction | Family-history risk score |
| Age | Age (years) |

The dataset is partitioned into training and test arrays
(`data/processed/X_train.npy`, `y_train.npy`, `X_test.npy`, `y_test.npy`)
produced by the project's preprocessing pipeline (`src/01_preprocessing.py`);
a fitted scaler is shipped with the inference artifacts so serving applies
exactly the training-time standardisation. The well-known zero-valued
measurements in this dataset are handled upstream in the preprocessing stage.

## 4. Methodology

### 4.1 Ensemble model

We train a **soft-voting ensemble** (average of predicted probabilities) of
five complementary classifiers, chosen for diversity of inductive bias:

| Estimator | Configuration |
|---|---|
| Logistic Regression | `max_iter=2000`, `class_weight="balanced"` |
| Support Vector Machine | RBF kernel, `C=1`, `class_weight="balanced"`, probability estimates |
| Random Forest | 200 trees, `max_depth=10`, `class_weight="balanced"` |
| Gradient Boosting | 100 estimators, `learning_rate=0.05`, `max_depth=3` |
| XGBoost | 200 estimators, `max_depth=3`, `learning_rate=0.05`, `subsample=0.8`, `colsample_bytree=0.8`, `scale_pos_weight = n_neg/n_pos` |

All estimators use `random_state=42`. Class imbalance is addressed per-model
(class weights / `scale_pos_weight`) rather than by resampling, preserving
the natural prevalence for calibration. The baseline for comparison is the
project's previously shipped tuned Gradient Boosting model.

### 4.2 Probability calibration

Raw soft-voting averages are not guaranteed to be calibrated. We therefore
fit a one-dimensional **Platt scaling** model (logistic regression) on
5-fold out-of-fold ensemble probabilities from the training data
(`cross_val_predict`, cv = 5), and apply it to the trained ensemble at
inference. This yields calibrated probabilities without shipping five refit
ensembles, and the fitted calibrator is stored as a separate artifact.

### 4.3 Threshold selection

A screening tool operates at a threshold, so we select it explicitly: a grid
search over thresholds 0.20–0.80 (step 0.01) maximising F1. For the
probabilistic ensemble this selects **t = 0.26**, reflecting the screening
preference for sensitivity (recall 0.889) over precision at the operating
point. The gradient-boosting baseline is reported at the conventional 0.5
threshold.

### 4.4 Conformal prediction intervals

To communicate uncertainty per patient, we compute a split-conformal
quantile of nonconformity scores at α = 0.10 (nominal 90% coverage):
**q = 0.696**. On the held-out test set the empirical coverage is **88.3%**,
close to the nominal level, supporting the use of the interval as an honest
"plausible risk range" in the user interface.

### 4.5 System architecture

The trained artifacts (ensemble, calibrator, scaler, and an
`ensemble_meta.json` recording features, threshold, conformal quantile, and
metrics) are served by a **FastAPI** backend exposing versioned routers under
`/api/v1` (screening, health score, ML inference, PDF export, history,
devices, third-party API, webhooks, cron, feature flags). A **Next.js**
frontend provides the screening wizard, SHAP force-plot explanations, a
what-if simulator for modifiable factors (BMI, glucose, activity), lab-report
upload with OCR text extraction, connected-device telemetry views, history
trends, doctor and admin dashboards, and PDF report generation. AI-assisted
summaries are provider-configurable (any OpenAI-compatible endpoint, local
Ollama, or free-tier cloud models) and are strictly separated from the
deterministic model outputs. A legacy Streamlit research application
(`app.py`) and the exploratory notebooks under `src/` preserve the modelling
provenance.

## 5. Results

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | Threshold |
|---|---:|---:|---:|---:|---:|---:|
| Gradient Boosting (baseline) | 0.740 | 0.659 | 0.537 | 0.592 | 0.823 | 0.50 |
| Soft-voting ensemble (raw) | 0.708 | 0.552 | 0.889 | 0.681 | 0.825 | 0.26 |
| **Ensemble + Platt calibration** | **0.766** | **0.615** | **0.889** | **0.727** | **0.825** | **0.26** |

Key observations:

- **Calibration helps where it should.** Platt scaling lifts accuracy
  (0.708 → 0.766) and F1 (0.681 → 0.727) at the tuned threshold while
  preserving the ranking quality (AUC unchanged at 0.825), confirming that
  the raw ensemble average was miscalibrated in regions that matter.
- **The operating point favours screening.** At t = 0.26 the system catches
  88.9% of true cases (recall), at the cost of precision 0.615 — the correct
  trade-off for a first-line screening aid, where a false negative is far
  costlier than a confirmatory follow-up.
- **F1 improves over the strong baseline.** Against tuned gradient boosting,
  calibrated-ensemble F1 rises from 0.592 to 0.727 (+0.135), driven almost
  entirely by recall (0.537 → 0.889) at equal AUC.

![Model comparison charts](../docs/assets/model-metrics.svg)

![Risk score gauge with tuned threshold and conformal marker](../docs/assets/risk-threshold.svg)

## 6. Discussion and Limitations

**Limitations.** (i) The PIMA cohort is demographically narrow (women ≥ 21 of
Pima heritage); performance on other populations is *not* established by our
experiments and external validation is required before any clinical-adjacent
use. (ii) Threshold tuning and conformal coverage are assessed on a single
held-out split; both carry selection optimism that a nested or prospective
evaluation would remove. (iii) The dataset contains no treatment, medication,
or longitudinal variables, so the model estimates association-driven risk,
not causal or interventional effects — the what-if simulator is illustrative
of the model's response surface, not medical advice. (iv) Lab-report OCR and
device integrations depend on document quality and third-party device APIs.

**Ethics and intended use.** The system is a screening *aid*: it estimates
risk to encourage timely diagnostic testing. Outputs are labelled as such in
the interface and in generated PDF reports. No protected health information
is required to run the model locally, and API keys are supplied only via
environment variables.

## 7. Conclusion and Future Work

A calibrated, conformal-wrapped ensemble, embedded in an explainable web
system, turns a benchmark classifier into a usable screening workflow:
F1 0.727, recall 0.889, AWS-independent deployment, and per-patient reasons
for every score. Future work targets external cohort validation,
subgroup calibration analysis, prospective evaluation with clinical partners,
and standards-based EHR integration (FHIR). The entire pipeline — data
preparation, training (`scripts/train_ensemble.py`), artifacts, tests, and
deployment definitions — is open source to support exactly that scrutiny.

---

## References

[1] World Health Organization. "Diabetes — fact sheet." WHO, 2024.
    (14% of adults, 830 million people, living with diabetes in 2022.)
[2] J. W. Smith, J. E. Everhart, W. C. Dickson, W. C. Knowler, and R. S.
    Johannes. "Using the ADAP learning algorithm to forecast the onset of
    diabetes mellitus." *Proc. Annual Symposium on Computer Application in
    Medical Care*, 1988.
[3] L. Breiman. "Bagging predictors." *Machine Learning*, 24(2), 1996;
    T. G. Dietterich, "Ensemble methods in machine learning," *MCS*, 2000.
[4] J. C. Platt. "Probabilistic outputs for support vector machines and
    comparisons to regularized likelihood methods." *Advances in Large
    Margin Classifiers*, 1999.
[5] A. Niculescu-Mizil and R. Caruana. "Predicting good probabilities with
    supervised learning." *Proc. ICML*, 2005.
[6] V. Vovk, A. Gammerman, and G. Shafer. *Algorithmic Learning in a Random
    World*. Springer, 2005.
[7] S. M. Lundberg and S.-I. Lee. "A unified approach to interpreting model
    predictions." *Proc. NeurIPS*, 2017.
[8] F. Pedregosa et al. "Scikit-learn: Machine learning in Python."
    *Journal of Machine Learning Research*, 12, 2011.
[9] T. Chen and C. Guestrin. "XGBoost: A scalable tree boosting system."
    *Proc. KDD*, 2016.
[10] American Diabetes Association. "Standards of Care in Diabetes — 2024."
    *Diabetes Care*, 47(Supplement 1), 2024.

## Acknowledgments

The authors thank the open-source community behind scikit-learn, XGBoost,
FastAPI, and Next.js. Source code, trained artifacts, and reproducibility
scripts: https://github.com/sam-black007/diabetes-prediction (MIT License).
