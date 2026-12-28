<div align="center">

<img src="docs/readme-banner.svg" alt="ML-Based Malicious Android App Detection" width="100%"/>

<br/>

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Android Security](https://img.shields.io/badge/Android_Security-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/security)

**A machine-learning mini project that identifies malicious Android applications from the permissions they request.**

</div>

---

## 🛡️ About the Project

**Machine Learning Based Malicious Application Detection Using Android** is my **BCA mini project**, completed at **Dr. MGR Janaki College of Arts and Science for Women** with **Pantech e Learning** (15 February – 3 March 2023), as a team project with T. Revathi and P. Monisha.

Android apps ask for permissions such as reading SMS, accessing phone state, or using the network. Malicious apps often request unusual or sensitive permission combinations. This project studies those permission patterns and trains classification models to separate **benign** apps from **malware**.

> 🔒 **Safety note:** The dataset contains only permission features (0/1 values). It contains **no APK files and no executable malware samples**.

## 📊 Dataset

| Detail | Value |
|---|---|
| Total apps | **398** |
| Benign apps (`type = 0`) | 199 |
| Malware apps (`type = 1`) | 199 |
| Permission features | **330** binary features |
| Source | Permission-feature dataset supplied for the academic mini project |

## 🔬 Workflow

1. **Load & explore** the permission dataset with Pandas and NumPy.
2. **Check class balance** between benign and malware apps.
3. **Rank permissions** using chi-square feature selection (`SelectKBest`).
4. **Measure feature importance** with an `ExtraTreesClassifier`.
5. **Split** the data into training and test sets (80/20).
6. **Train two classifiers** — Linear SVM and Gaussian Naive Bayes.
7. **Evaluate** with accuracy scores and confusion matrices, visualised with Matplotlib and Seaborn.

## 🏆 Results

| Model | Accuracy |
|---|---|
| **Linear SVM (`LinearSVC`)** | **96.25%** |
| Gaussian Naive Bayes | 90.00% |

*Results are from the original BCA experiment recorded in the notebook.*

### 🚨 Strongest permission indicators

Permissions that stood out most in the analysis include:

- `READ_PHONE_STATE`
- `READ_SMS` · `WRITE_SMS` · `SEND_SMS` · `RECEIVE_SMS`
- `ACCESS_WIFI_STATE`

Sensitive SMS and phone-state access is a classic warning sign in malicious Android apps.

## 🧰 Tech Stack

| Area | Tools |
|---|---|
| Language | Python |
| Notebook | Jupyter Notebook |
| Data handling | Pandas, NumPy |
| Machine learning | Scikit-learn — `SelectKBest`, `ExtraTreesClassifier`, `LinearSVC`, `GaussianNB` |
| Visualisation | Matplotlib, Seaborn |

## 🚀 How to Run

```bash
git clone https://github.com/Subhashini-Anbalagan/ml-based-malicious-android-app-detection.git
cd ml-based-malicious-android-app-detection
pip install -r requirements.txt
jupyter notebook Android_malware.ipynb
```

Keep `Android_malware.ipynb` and `train_malware.csv` in the same folder, then run the notebook cells in order.

## 📁 Repository Structure

```text
ml-based-malicious-android-app-detection/
├── Android_malware.ipynb   # Complete ML experiment
├── train_malware.csv       # Permission-feature dataset
├── requirements.txt
├── docs/
│   └── readme-banner.svg
└── README.md
```

## 🌱 Limitations & Future Improvements

- Small dataset (398 apps) with permission-only, static features.
- No live APK scanning or Android app interface — this is an analysis/classification study.
- A larger, current dataset and leakage-free preprocessing (split before resampling) would give a stronger evaluation.
- Additional models (Random Forest, XGBoost) and dynamic behaviour features could be explored next.

## 👩‍💻 Team

- **A. Subhashini**
- T. Revathi
- P. Monisha

---

<div align="center">

**BCA Mini Project · Dr. MGR Janaki College of Arts and Science for Women · Pantech e Learning**

⭐ If you found this project interesting, feel free to star the repository!

</div>
