# Submission Abstract Card — Diabetes Risk Intelligence

Use this exact text in the submission form / portal. Fill the bracketed
placeholders before submitting.

---

**Title:** Diabetes Risk Intelligence: A Calibrated Ensemble Screening System
with Explainable AI, Lab-Report Extraction, and Connected-Device Monitoring

**Authors:** Sam Joseph Thimothy¹, Thavina A¹
**Affiliation:** ¹ Department of [FILL: your department], Sathyabama Institute
of Science and Technology, Chennai, India
**Corresponding author:** [FILL: email]
**Track / category:** [FILL: e.g. Machine Learning / Health Informatics /
Student Research — as per the call for papers]

**Abstract (paste into portal):**

Early identification of people at elevated risk of type 2 diabetes remains a
practical challenge: risk models are often reported with a single accuracy
number, poorly calibrated probabilities, and no explanation a clinician or
patient can act on. This paper presents Diabetes Risk Intelligence, an
end-to-end screening system that couples a calibrated machine-learning
ensemble with an explainable web application. A soft-voting ensemble of five
diverse classifiers — logistic regression, support-vector machine, random
forest, gradient boosting, and XGBoost — is trained on the PIMA Indians
Diabetes dataset (768 records, 8 clinical features) with class-weighted
learning to handle imbalance. Raw ensemble scores are mapped to calibrated
probabilities with Platt scaling fitted on 5-fold out-of-fold predictions,
the decision threshold is tuned for the F1 score (selected threshold 0.26),
and a split-conformal procedure (α = 0.10) provides prediction intervals with
empirically verified coverage. On the held-out test set the calibrated model
achieves an F1 score of 0.727, ROC-AUC of 0.825, and recall of 0.889 at the
tuned threshold, improving F1 over the gradient-boosting baseline (0.592)
while favouring sensitivity, as appropriate for screening. The model is
served through a FastAPI backend behind a Next.js application that adds
SHAP-based per-patient explanations, a what-if lifestyle simulator,
lab-report text extraction, connected-device telemetry, and clinician
dashboards. The complete system — code, trained artifacts, and
reproducibility scripts — is publicly available under the MIT License,
including a fully free deployment path.

**Keywords:** diabetes screening; ensemble learning; probability calibration;
conformal prediction; explainable AI (SHAP); FastAPI; Next.js

**Code:** https://github.com/sam-black007/diabetes-prediction

---

## Pre-submission checklist

- [ ] Fill department + corresponding-author email above and in `PAPER.md`
- [ ] Confirm paper format from the call for papers (page limit, IEEE/ACM
      template or journal style, single vs double column)
- [ ] If two-column IEEE: export `PAPER.md` content into the IEEE conference
      LaTeX/Word template (sections map 1:1); keep figures from
      `docs/assets/model-metrics.svg` + `docs/assets/risk-threshold.svg`
      (convert SVG → PDF/PNG for LaTeX)
- [ ] Decide author order with co-author; confirm both names/initials spelling
- [ ] Screening disclaimer retained in paper AND slides (reviewers check this)
- [ ] Figures/tables numbered and referenced (Table I = features,
      Table II = estimators, Table III = results)
- [ ] Plagiarism/originality check via institution tool if required
- [ ] Keep the exact metrics reserved: F1 0.727 · AUC 0.825 · recall 0.889 ·
      threshold 0.26 · conformal coverage 88.3% @ α=0.10
