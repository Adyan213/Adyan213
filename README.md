# Hi, I'm Adyan Mukadam 👋

I'm a Computer Science student at **Pillai College of Engineering** specializing in Biomedical Machine Learning, Medical Imaging AI, and Clinical Data Science. My work spans clinical risk prediction, medical image classification and detection, and survival analysis using real-world healthcare datasets, including MIMIC-IV electronic health records and NIH ChestX-ray14 radiographs.

I focus on building interpretable AI systems while investigating data leakage, dataset bias, clinical confounding, and the limitations of predictive models.

Currently building toward graduate school opportunities in **Biomedical ML, Health Informatics, and Medical AI**. I'm interested in research opportunities involving clinical machine learning, medical imaging, and AI-driven healthcare.

---

### 🛠️ Tech Stack

- **Languages:** Python, SQL, JavaScript (ES6+), C
- **ML & Deep Learning:** PyTorch, Scikit-learn, XGBoost, TensorFlow, torchvision
- **Medical Imaging & Vision:** OpenCV, CNNs, DenseNet121, object detection, Grad-CAM
- **Clinical Statistics:** Kaplan–Meier estimation, Cox proportional hazards, censoring, hazard ratios, concordance analysis
- **Explainability:** SHAP, Grad-CAM, feature importance, error analysis
- **Data & Infrastructure:** Google BigQuery, SQLite, Pandas, NumPy, Git/GitHub

---

### 🩺 Biomedical Machine Learning Projects

### 1. MIMIC-IV ICU Mortality Prediction & Survival Analysis
Python · XGBoost · SHAP · SQL · Google BigQuery · lifelines

An end-to-end clinical machine learning pipeline for in-hospital mortality prediction, extended with time-to-event analysis using MIMIC-IV v3.1.

- **Data Engineering:** Built SQL-based feature extraction pipelines in Google BigQuery, joining 8+ clinical tables to aggregate patient demographics, vital signs, laboratory measurements, and clinical variables.
- **Mortality Prediction:** Compared Logistic Regression (0.879 AUROC) and XGBoost (0.906 AUROC, 95% CI 0.898–0.912) on a patient-wise test set. Removing SOFA composite scores made no measurable difference (ΔAUROC +0.001, CI includes zero), suggesting the model learns organ-failure patterns from raw physiological features.
- **Leakage Prevention:** Identified and removed ICU length of stay as a predictor because it is only known after the stay ends, moved to a patient-wise train/test split so no patient appears in both sets, and fitted all preprocessing on training data only.
- **Model Interpretability:** Used SHAP to examine feature contributions, including age, Glasgow Coma Scale components, urine output, respiratory rate, and laboratory measurements, and checked calibration (Brier score 0.0645).
- **Survival Analysis:** Implemented Kaplan–Meier curves and Cox proportional hazards regression using first-day clinical features and a 24-hour landmark.
- **Model Evaluation:** Achieved a 0.807 held-out concordance index for the Cox model, used patient-level bootstrap confidence intervals for model comparisons, and tested proportional-hazards assumptions with Schoenfeld residuals.
- **Methodological Limitations:** Documented the effects of discharge-related censoring, landmark cohort selection, and non-proportional hazards.

**Research focus:** Clinical risk prediction, interpretable ML, prognostic modelling, survival analysis, and leakage-aware evaluation.

- [📁 Repository](https://github.com/Adyan213/mimic-iv-mortality-prediction)
- [📓 Classification Notebook](https://github.com/Adyan213/mimic-iv-mortality-prediction/blob/main/mimic-iv-mortality-prediction.ipynb)
- [📓 Survival Analysis Notebook](https://github.com/Adyan213/mimic-iv-mortality-prediction/blob/main/MIMIC_IV_Survival_Analysis.ipynb)

#### 2. NIH ChestX-ray14 Multi-Label Disease Classification

**Python · PyTorch · DenseNet121 · Grad-CAM**

Built a multi-label deep learning pipeline to classify 14 thoracic disease labels using the NIH ChestX-ray14 dataset containing 112,120 frontal-view chest radiographs.

- **Architecture:** Fine-tuned an ImageNet-pretrained DenseNet121 using staged transfer learning, differential learning rates, and full-backbone fine-tuning.
- **Evaluation:** Achieved **0.788 macro AUROC** across 14 disease classes on the official NIH test split.
- **Interpretability:** Implemented Grad-CAM from scratch to visualize disease-specific activation maps and investigate false positives, false negatives, and model failure cases.
- **Ablation Study:** Compared weighted and unweighted binary cross-entropy loss to investigate the effects of class imbalance on model performance.

**Research focus:** Multi-label classification, transfer learning, explainable AI, and medical image evaluation.

- [📁 Repository](https://github.com/Adyan213/Chest-X-Ray14-Classification)

#### 3. RSNA Pneumonia Detection Challenge

**Python · Deep Learning · Object Detection · Medical Imaging**

Developed a pneumonia detection pipeline using chest radiographs and radiologist-annotated bounding boxes, with an emphasis on evaluation, dataset confounding, and generalization.

- **Object Detection:** Investigated pneumonia localization using bounding-box annotations and analyzed detection outputs.
- **Dataset Confounding:** Examined differences in pneumonia prevalence between AP and PA radiographs, identifying view position as a potential confounder.
- **Shortcut Learning:** Evaluated how view position, patient age, and sex could predict pneumonia labels without image features, highlighting the importance of non-image baseline comparisons.
- **Generalization:** Investigated overfitting through training-loss and validation-mAP trends and evaluated horizontal-flip augmentation.
- **Error Analysis:** Reviewed detection examples and considered the limitations of learning from observational medical imaging datasets.

**Research focus:** Object detection, dataset bias, shortcut learning, and robust medical imaging evaluation.

- [📁 Repository](https://github.com/Adyan213/RSNA-Pneumonia-Detection-Challenge)

#### 4. Chest X-Ray Pneumonia Classification

**Python · PyTorch · DenseNet121 · Grad-CAM**

Developed an end-to-end binary classification pipeline to distinguish normal chest radiographs from pneumonia cases.

- **Model Comparison:** Benchmarked a custom CNN against a DenseNet121 transfer learning model.
- **Performance:** Achieved **0.941 AUROC** and **0.87 macro F1-score**.
- **Interpretability:** Implemented Grad-CAM from scratch to visualize image regions contributing to model predictions.

**Research focus:** Transfer learning, binary classification, and visual model interpretability.

- [📁 Repository](https://github.com/Adyan213/Chest-X-Ray-Pneumonia-Classification)

#### 5. WiDS Datathon 2020 — ICU Mortality Prediction

**Python · Scikit-learn · XGBoost · Clinical Data Science**

Investigated mortality prediction using a dataset containing 91,713 ICU patient records.

- **Performance:** Achieved **0.900 AUROC** and **0.71 macro F1-score**.
- **Feature Analysis:** Compared baseline and tree-based models while examining the impact of removing precomputed clinical severity scores.
- **Key Finding:** Removing these scores did not substantially degrade predictive performance in the experiments, suggesting that other clinical variables retained considerable predictive information.

**Research focus:** Clinical risk prediction, feature dependence, and model comparison.

- [📁 Repository](https://github.com/Adyan213/WiDS-Datathon-2020-Mortality-Prediction)

---

### 🚀 Data Engineering & Core Software Projects

#### Indian Food Nutrition Analysis Dashboard

**Python · Streamlit · SQLite**

- Built a data ingestion pipeline to clean nutritional datasets and migrate CSV data into a structured SQLite database.
- Developed an interactive Streamlit dashboard for tracking nutritional information and daily dietary targets.

[📁 Repository](https://github.com/Adyan213/Indian-Food-Nutrition-Analysis)

#### FIFA World Cup 2026 Simulation Framework

**Python · XGBoost · Deep Learning · Monte Carlo Simulation**

- Developed a dual-engine prediction framework combining XGBoost and a deep neural network.
- Implemented a 1,000-iteration Monte Carlo simulation to explore tournament outcome distributions.

[🔗 Live App](https://fifa-world-cup-2026-predictor-mtu3qnzrb2wgk3nbecwwko.streamlit.app/) · [📁 Repository](https://github.com/Adyan213/FIFA-World-Cup-2026-Predictor)

#### GeneLife — Algorithmic Medical Report Generator

**JavaScript (ES6+)**

- Built a lightweight, client-side rule engine to process user-provided metrics and generate personalized preventive-health risk assessments.

[📁 Repository](https://github.com/Adyan213/GeneLife)

---

### 🔬 Research Interests

- Biomedical Machine Learning
- Medical Imaging and Computer-Aided Diagnosis
- Clinical Risk Prediction and Prognostic Modelling
- Survival Analysis and Time-to-Event Modelling
- Explainable and Interpretable AI
- Healthcare Data Science and Health Informatics
- Dataset Bias, Confounding, and Robust Model Evaluation

---

### 🎓 Education

**Computer Science — Pillai College of Engineering**

Interested in interdisciplinary research at the intersection of machine learning, healthcare, medical imaging, and clinical data science.

---

### 📬 Connect with Me

- **LinkedIn:** [Adyan Mukadam](https://www.linkedin.com/in/adyan-mukadam-44011a375/)
- **GitHub:** [Adyan213](https://github.com/Adyan213)

I'm interested in connecting with researchers and interdisciplinary teams working on biomedical AI, medical imaging, and clinical machine learning.
