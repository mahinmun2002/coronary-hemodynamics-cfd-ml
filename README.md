# A CFD–Machine Learning Approach to Coronary Hemodynamic Prediction Under Pathological Blood Rheology and Complex Vascular Conditions

[![Journal](https://img.shields.io/badge/Simul._Model._Pract._Theory-Q1_%7C_Vol._153_(2026)-blue)](https://doi.org/10.1016/j.simpat.2026.103346)
[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.simpat.2026.103346-green)](https://doi.org/10.1016/j.simpat.2026.103346)
[![Role](https://img.shields.io/badge/Role-Co--Author-informational)](https://doi.org/10.1016/j.simpat.2026.103346)

**Official Publication:**  
Das, A., Sarwar, S. T., Muntasim, M., Khan, M. S., Bhowmick, S., Arnob, M. M. I., & Haque, M. R. (2026). *A CFD–machine learning approach to coronary hemodynamic prediction under pathological blood rheology and complex vascular conditions*. **Simulation Modelling Practice and Theory**, 153, 103346.  
🔗 **ScienceDirect (Official Link):** [https://doi.org/10.1016/j.simpat.2026.103346](https://doi.org/10.1016/j.simpat.2026.103346)

---

## Abstract

The present research explores a thorough hemodynamic analysis of pulsatile, non-Newtonian blood flow in a bifurcated coronary artery in both healthy and pathological circumstances, including aneurysm, stenosis, and bypass graft designs. The Carreau non-Newtonian formulation has been employed to simulate three idealized coronary artery models with four blood variations to reflect shear-thinning behavior under physiological settings. The novelty of this work lies in investigating the combined hemodynamic effects of stenosis, aneurysm, bypass grafting, and varied blood rheologies, while integrating a CFD-driven machine learning framework for rapid and accurate prediction of key hemodynamic parameters. The boundary conditions incorporating the Carreau viscosity model were implemented within a computational fluid dynamics framework, and the governing equations were solved to assess wall shear stress (WSS), pressure fluctuation, and velocity distribution. The results demonstrate that geometric irregularities and blood rheology jointly govern coronary hemodynamics such as anemic blood exhibits 30–45% higher velocities than healthy blood, whereas bypass grafting shortens the duration of low-WSS exposure in diabetic blood by approximately 15–20%. Stenotic regions generated high-velocity jet flows and elevated WSS. For rapid prediction, Extreme Gradient Boosting Regression (XGBR), Artificial Neural Networks (ANN), and Random Forest Regression (RFR) models were trained using the CFD dataset. Among them, XGBR achieved the most consistent performance (R² = 0.9332–0.9994, mean relative error <8%) and reduced computational time by approximately 98.84–98.95% compared with conventional CFD simulations. Although XGBR performed excellently for velocity, it showed large errors for WSS, while RF provided stable but comparatively lower precision, as confirmed by 5-fold cross validation. Future work will extend the CFD-XGBR framework to image-derived patient-specific geometries, compliant-wall modeling, and uncertainty-aware learning for personalized coronary treatment planning.

**Keywords:** Coronary hemodynamics · Non-Newtonian flow · Carreau model · CFD · Machine learning

---

## Author Contribution (Mahin Muntasim)

Collaborative conceptualization and preliminary model design, transient CFD simulations, data collection, result analysis, and manuscript preparation and review.

---

## Citation (BibTeX)

```bibtex
@article{das2026coronary,
  title   = {A CFD--machine learning approach to coronary hemodynamic prediction under pathological blood rheology and complex vascular conditions},
  author  = {Das, Arup and Sarwar, Syeda Tanjila and Muntasim, Mahin and Khan, Md. Sifat and Bhowmick, Suvro and Arnob, Md. Maruful Islam and Haque, Mohammad Rejaul},
  journal = {Simulation Modelling Practice and Theory},
  volume  = {153},
  pages   = {103346},
  year    = {2026},
  doi     = {10.1016/j.simpat.2026.103346}
}
```

---

## Access & Copyright Notice

This article is published by **Elsevier B.V.** (`© 2026 Elsevier B.V. All rights reserved`). Only publicly indexed bibliographic metadata and the public abstract are shown here. In compliance with publisher copyright, the full-text PDF, published figures, and raw simulation datasets are not hosted in this repository; please access the official article via [ScienceDirect](https://doi.org/10.1016/j.simpat.2026.103346).
