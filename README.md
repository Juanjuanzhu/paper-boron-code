# paper-boron-data

Paper Title: Hyperspectral Prediction of Soil Available Boron Using a Transformer Network with Sparse Attention Mechanism

Authors: Juanjuan Zhu 1,2, Zhaosheng Yao 1,2, Haidi Rao 1,2, Hainie Zha 1,2, Xianyang Wang 2, Ruihai Dong 3* and Shaowen Li 4

1 Anhui Provincial Key Laboratory of Intelligent Monitoring and Productivity Improvement of Cultivated Land, Anqing Normal University, Anqing 246133, China
2 School of Artificial Intelligence and Computer Science, Anqing Normal University, Anqing 246133, China
3 School of Computer Science, University College Dublin, Dublin D04V1W8, Ireland
4 School of Artificial Intelligence, Anhui Agricultural University, Hefei 230036, China

Abstract: Soil available boron (AB) is an essential micronutrient for plant development, but its accurate prediction from VIS-NIR spectra remains challenging because boron is a trace element whose spectral response is weak, diffuse, and largely indirect, being mediated through associations with soil organic matter, clay minerals, and moisture-sensitive matrix effects, particularly under small-sample conditions. To address this task, we develop a task-adapted sparse-attention modelling workflow for laboratory-scale VIS-NIR prediction of soil available boron under small-sample conditions, in which a constrained-neighbourhood sparse self-attention layer is inserted into a standard Transformer regressor so that long-range yet spectrally relevant dependencies can be captured while uninformative global interactions are suppressed. A total of 188 yellow-loam soil samples from southern Anhui, China, collected on a single Ocean Optics OFS-1700 spectrometer under controlled laboratory illumination, were analysed, and the workflow was compared against nine baselines (PLSR, SVR, random forest, XGBoost, 1D-CNN, LSTM, MobileNet_v3_small, VGG16, ResNet18) under seven preprocessing strategies with deterministic spectral augmentation, repeated-split validation, and uncertainty calibration. On the held-out test set the sparse-attention Transformer reached R² = 0.868, RMSE = 0.054 mg·kg⁻¹, RPD = 2.719 and RPIQ = 3.600, and deterministic preprocessing-based augmentation further improved stability to R² = 0.880 and RMSE = 0.041 mg·kg⁻¹, outperforming all nine baselines across principal metrics. We interpret these gains as evidence that constrained-neighbourhood sparse attention is a workable modelling choice for trace-element calibration on a single-soil-class, single-instrument dataset of about two hundred samples, and that the augmentation experiment mainly tests the stability of the model across different preprocessing representations of the same original spectra rather than its ability to generalise to new soils or new instruments. The scope of the present evidence is therefore limited to laboratory-scale screening on yellow-loam soils from southern Anhui acquired with the specific spectrometer used here; transfer to other soil taxonomic classes, spectrometers, sampling seasons, or field-illumination conditions has not been examined and would require dedicated cross-domain validation before any wider laboratory-to-field or operational use.

Keywords: soil available boron; VIS-NIR spectroscopy; sparse-attention Transformer; small-sample regression; preprocessing interaction; uncertainty calibration

*Corresponding author (Email): Ruihai Dong (ruihai.dong@ucd.ie)

The code and data used in this study are publicly available at GitHub: https://github.com/Juanjuanzhu/paper-boron-code.git, and are archived at Zenodo with DOI: 10.5281/zenodo.25153574.
