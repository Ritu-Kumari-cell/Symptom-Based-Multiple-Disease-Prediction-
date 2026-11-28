# Symptom-Based Multiple Disease Prediction Using Machine Learning

A machine-learning-based web application that predicts possible diseases based on user-reported symptoms. The application supports both manual symptom selection and natural-language symptom descriptions through an interactive Streamlit interface.

> **Disclaimer:** This project is developed for academic and educational purposes only. It is not a medical diagnostic tool and should not replace professional medical advice.

## 🚀 Features

- **Natural Language Symptom Input:** Enter symptoms using everyday language.
- **Manual Symptom Selection:** Select symptoms from the available list.
- **NLP-Based Processing:** Extracts and normalizes recognized symptom phrases.
- **Symptom Normalization:** Converts different expressions into a consistent symptom format.
- **Multi-Hot Encoding:** Converts symptoms into machine-learning-ready feature vectors.
- **Multiple ML Models:** Uses four machine-learning algorithms for disease prediction.
- **Disease Information:** Displays general information about predicted diseases.
- **Safety Guidance:** Provides guidance for selected serious symptoms.

## 🧠 Machine Learning Algorithms

The project implements and compares four machine-learning algorithms:

1. **Random Forest Classifier**
2. **XGBoost Classifier**
3. **K-Nearest Neighbors (KNN)**
4. **Decision Tree Classifier**

The models are evaluated using:
- Accuracy
- Precision
- Recall
- F1-Score
- Five-fold Stratified Cross-Validation

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Web application interface |
| Scikit-learn | Machine learning algorithms |
| XGBoost | Gradient boosting classifier |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Joblib | Model serialization |
| Plotly | Data visualization |
| Matplotlib | Visualization |

## ⚙️ System Workflow

1. **User Input:** The user enters symptoms through natural-language text or manual selection.
2. **NLP Processing:** The system extracts recognized symptoms and maps alternative phrases to standardized symptom names.
3. **Preprocessing:** Symptoms are cleaned, normalized, and converted into multi-hot encoded features.
4. **Model Prediction:** The processed features are passed to the trained machine-learning models.
5. **Result Generation:** The application displays preliminary disease predictions and relevant general information.
6. **Safety Guidance:** Additional guidance is displayed for selected serious symptoms.

## 📂 Dataset

The project uses a CSV-based dataset containing disease labels and associated symptoms.

- Target column: `Disease`
- Symptom columns: `Symptom_1` to `Symptom_17`

The dataset is preprocessed by normalizing symptom names and encoding disease labels before model training.

The project also uses a separate disease-description resource to display general information.

## 💻 Installation and Setup

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 2. Navigate to the Project Directory

```bash
cd <YOUR_PROJECT_FOLDER>
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install streamlit pandas numpy scikit-learn xgboost joblib plotly matplotlib
```

### 6. Run the Application

```bash
streamlit run app.py
```

Replace `app.py` with the actual Streamlit entry-point filename if it is different in your repository.

## 📊 Model Evaluation

The project report documents evaluation results from the available `model_results.json` artifact.

The recorded results include high scores across the four models. However, these results are specific to the dataset version used during evaluation and have not been independently validated on external clinical datasets.

Therefore, these scores should not be interpreted as evidence of real-world medical accuracy.

## 🔮 Future Enhancements

- Improve natural-language symptom processing.
- Integrate larger and more diverse datasets.
- Add SHAP or LIME for model explainability.
- Introduce uncertainty estimation and confidence indicators.
- Improve handling of incomplete and overlapping symptoms.
- Strengthen privacy and data security.
- Explore mobile application deployment.
- Perform independent external and clinical validation.

## ⚠️ Limitations

- Predictions depend on the quality and coverage of the training dataset.
- NLP processing is rule-based and supports recognized phrases and aliases.
- Independent external clinical validation has not been completed.
- Model explainability and uncertainty estimation are not fully implemented.
- The system is an academic prototype and must not be used as a substitute for professional medical diagnosis.

## 👩‍💻 Project Purpose

This project demonstrates the integration of Natural Language Processing, machine learning, feature engineering, and Streamlit to develop a symptom-based multiple disease prediction prototype.

It provides an academic foundation for exploring machine-learning-based healthcare applications and responsible disease prediction systems.

---

**Developed as an academic project using Python, Machine Learning, NLP, and Streamlit.**
