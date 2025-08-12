# Heart Disease Prediction Project

## 📌 Overview
This project aims to predict the likelihood of heart disease using the UCI Heart Disease dataset.  
It includes data preprocessing, exploratory data analysis (EDA), feature selection, model training, hyperparameter tuning, and deployment via a Streamlit web app.

---

## 📂 Project Structure
- **notebooks/** → All project notebooks:
  - `01_data_preprocessing.ipynb`
  - `02_pca_analysis.ipynb`
  - `03_feature_selection.ipynb`
  - `04_supervised_learning.ipynb`
  - `05_unsupervised_learning.ipynb`
  - `06_hyperparameter_tuning.ipynb`
  - `07_deployment_colab_ngrok.ipynb`
- **data/** → Processed dataset files (`heart_disease_clean.csv`, etc.).
- **models/** → Saved machine learning models (`preprocessor.pkl`, `final_model.pkl`).
- **results/** → Generated figures and evaluation results.
- **ui/** → Streamlit app (`app.py`).

---

## 🚀 How to Run

### ▶️ Local Setup
1. Clone this repository:
   ```bash
   git clone https://github.com/USERNAME/Heart_Disease_Project.git
   cd Heart_Disease_Project

Install dependencies:
pip install -r requirements.txt


Run the app locally:
streamlit run ui/app.py

▶️ Google Colab Setup
Open 07_deployment_colab_ngrok.ipynb in Google Colab.
Run all cells.
Copy the generated ngrok link and open it in your browser.

📊 Models Used
Logistic Regression
Random Forest Classifier
Support Vector Machine (SVM)
KMeans Clustering (for unsupervised analysis)

requirements.txt
pandas
numpy
matplotlib
seaborn
scikit-learn
streamlit
pyngrok
joblib


👩‍💻 Author
Eman Mohamed
📧 Email: emanelsayed.sh4@gmail.com

