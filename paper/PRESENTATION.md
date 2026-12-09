# Presentation Script — Diabetes Risk Intelligence (10-minute talk)

Slide-by-slide outline with speaker notes. Suggested visuals reference the
repo's own screenshots (`assets/screenshots/`) and charts (`docs/assets/`).
Total speaking time ≈ 10 min + questions. Keep the screening disclaimer on
slides 2 and 13.

---

## Slide 1 — Title (0:30)
**On screen:** Title, authors, affiliation; hero image (`assets/hero.svg`).
**Say:** "Good morning. We built Diabetes Risk Intelligence — a diabetes
*screening* system that doesn't just output a percentage, but a calibrated
risk, an explanation, and a plan. I'm Sam, presenting our work with Thavina."

## Slide 2 — The problem (0:45)
**On screen:** 830M adults with diabetes (WHO 2022); cost of late detection.
Disclaimer chip: "Screening aid — not a diagnosis."
**Say:** "Most modelling papers stop at accuracy. Clinicians can't act on an
uncalibrated score with no reason attached. We targeted three gaps:
calibration, explanation, and a usable workflow."

## Slide 3 — What we built (0:45)
**On screen:** `docs/assets/gui-showcase.svg` + live demo URL.
**Say:** "A Next.js app over a FastAPI model API: screening wizard, SHAP
explanations, what-if simulator, lab-report extraction, device telemetry,
doctor dashboards."

## Slide 4 — Dataset (0:40)
**On screen:** PIMA features table (8 features), 768 records, women ≥21.
**Say:** "Public benchmark since 1988 [Smith et al.]. Small and
demographically narrow — we'll return to that limitation honestly."

## Slide 5 — The ensemble (1:00)
**On screen:** 5 estimator cards (LR, SVM-RBF, RF, GB, XGBoost) + soft voting.
**Say:** "Five diverse learners, class-weighted for imbalance instead of
resampling, so prevalence — and therefore calibration — stays natural."

## Slide 6 — Calibration + threshold (1:00)
**On screen:** `docs/assets/risk-threshold.svg`.
**Say:** "Raw ensemble averages lie about probabilities. Platt scaling fitted
on 5-fold out-of-fold scores fixes that. Then we tuned the threshold for F1:
0.26 — deliberately recall-first, because in screening a missed case costs
far more than a follow-up test."

## Slide 7 — Results (1:15)
**On screen:** `docs/assets/model-metrics.svg` + results table.
**Say:** "Calibrated ensemble: F1 0.727 vs 0.592 baseline, AUC 0.825,
recall 0.889. Calibration preserved ranking (AUC unchanged) but fixed the
probabilities — accuracy 0.708 to 0.766. Point at bars; don't read numbers."

## Slide 8 — Uncertainty (0:40)
**On screen:** conformal q = 0.696, α = 0.10, empirical coverage 88.3%.
**Say:** "Every score ships with a prediction interval. Nominal 90%,
observed 88.3% on the test set — the uncertainty we show users is real,
not decorative."

## Slide 9 — Explainability in the app (1:00)
**On screen:** `assets/screenshots/05_clinical_results_shap_simulator.png`.
**Say:** "SHAP attributes this patient's score to glucose, BMI, age… and the
what-if slider shows how the model responds to change. Illustrative of the
model — not medical advice."

## Slide 10 — Beyond the model (0:50)
**On screen:** OCR screenshot (`06_...`) + devices (`03_...`) thumbnails.
**Say:** "Lab reports are OCR-extracted into the same pipeline, and devices
stream telemetry into history trends — the model is one component of a
care workflow, with doctor dashboards consuming the same API."

## Slide 11 — Engineering (0:40)
**On screen:** architecture one-liner: Next.js → FastAPI /api/v1 → artifacts.
**Say:** "Versioned routers, fitted scaler+calibrator shipped with the model,
metadata JSON pinning threshold and metrics, automated tests, and a free
deployment path — local Ollama or free-tier cloud — so any clinic or student
can reproduce this exactly."

## Slide 12 — Limitations (0:50)
**On screen:** bullets — single narrow cohort; single split (selection
optimism); association ≠ causation; OCR depends on document quality.
**Say:** "We state these plainly: no external validation yet, and this must
never be used as diagnosis. That's precisely the future work."

## Slide 13 — Conclusion (0:40)
**On screen:** 3 takeaways + repo QR/link + "screening aid" disclaimer.
**Say:** "Calibrated ensemble F1 0.727 with recall-first thresholding,
conformal uncertainty, and explanations a patient can act on — fully open
source under MIT. Thank you; we'd welcome your questions."

## Slide 14 — Backup: likely questions (not presented unless asked)
- **Why threshold 0.26?** F1-grid-search optimum; recall 0.889 is the
  screening-correct operating point (missed cases are the expensive error).
- **Why not just gradient boosting?** AUC ties (0.823 vs 0.825) but recall
  at the tuned point and calibration are materially better; ensemble also
  showed better accuracy after calibration (0.766 vs 0.740).
- **Dataset bias?** Yes — Pima women ≥21 only. We claim nothing about other
  populations; external validation is future work #1.
- **Is it a diagnosis?** No. Screening aid; outputs are labelled as such in
  UI, PDFs, and the paper.
- **How is calibration done?** Platt (logistic) on 5-fold out-of-fold
  ensemble probabilities — stored as a separate artifact.
- **Can others reproduce?** Yes: `scripts/train_ensemble.py`, artifacts and
  `ensemble_meta.json` in the public repo; free local/cloud deployment.
- **What about SHAP fidelity?** SHAP explains the deployed ensemble
  (TreeExplainer/KernelSHAP over pipeline estimators); values shown are
  computed per request by the API.
