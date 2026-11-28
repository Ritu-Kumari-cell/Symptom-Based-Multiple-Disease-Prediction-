
Symptom-Based Multiple Disease Prediction Using Machine Learning
A research-oriented web application that uses machine-learning models to
generate preliminary disease predictions from user-reported
symptoms. The application supports both manual symptom selection and
natural-language symptom descriptions through a Streamlit interface.
Important: This project is an academic prototype, not a medical
diagnostic system. Its predictions are not a substitute for assessment
by a qualified healthcare professional. Do not use it to make medical
decisions.

Overview
The project combines natural-language symptom processing, feature
engineering, and multiple machine-learning classifiers in one web-based
workflow. It is designed to demonstrate how structured and free-text
symptom inputs can be normalized and used for preliminary prediction.
Features
- Two input methods: Enter symptoms in natural language or select
  symptoms manually.
- Symptom extraction: Recognizes supported symptom phrases and
  aliases.
- Normalization: Converts recognized symptom expressions into a
  consistent representation.
- Negation handling: Includes rule-based handling for expressions
  such as "no", "not", and "without".
- Multi-hot encoding: Converts symptoms into feature vectors
  aligned with the trained models.
- Four-model comparison: Uses Random Forest, XGBoost, K-Nearest
  Neighbors (KNN), and Decision Tree classifiers.
- Disease information: Presents general disease descriptions
  alongside prediction output.
- Safety-oriented guidance: Provides red-flag guidance for
  selected serious symptoms.
How It Works
1. Symptom input: The user enters a symptom description or selects
   symptoms manually.
2. NLP processing: The application identifies recognized symptom
   phrases, applies aliases, handles supported negation patterns, and
   normalizes the extracted terms.
3. Feature engineering: The normalized symptoms are converted into
   a multi-hot feature vector matching the model's training features.
4. Model inference: The feature vector is passed to the trained
   classifiers.
5. Prediction presentation: The application presents preliminary
   model output, general disease information, and relevant safety
   guidance.
Machine-Learning Models
The project compares four classifiers:
  Model                               Description
  Random Forest                       Ensemble classifier based on
multiple decision trees

  XGBoost                             Gradient-boosted tree classifier

  K-Nearest Neighbors (KNN)           Classifier based on nearby training
examples
Decision Tree                       Tree-based classification model
The training workflow described in the project report uses a stratified
train/test split and five-fold stratified cross-validation. Evaluation
measures include accuracy, precision, recall, and F1-score.
Technology Stack
- Language: Python
- Web application: Streamlit
- Data processing: Pandas, NumPy
- Machine learning: Scikit-learn, XGBoost
- Model/artifact serialization: Joblib
- Visualization: Plotly, Matplotlib
- NLP: Rule-based phrase aliases, symptom extraction, and
  normalization
Dataset Format
The training dataset is described as a CSV file containing:
- A Disease target column.
- Symptom fields such as Symptom_1 through Symptom_17.
The training pipeline validates the disease target and symptom columns,
normalizes symptom values, and encodes disease labels. The application
also uses a separate disease-description resource for displaying general
information.

The report's example configuration refers to the dataset path:
../../frontend/data/dataset.csv
Make sure the dataset and any required supporting resources are present
at the paths configured in your local project. Do not upload private or
sensitive health information to a public repository.
Installation and Usage
The report identifies the required Python libraries, but does not
specify a single definitive application entry-point filename or a
complete repository directory listing. Adjust the commands below to
match the files in your project.
1. Clone the repository
git clone <your-repository-url>
cd <your-project-folder>
2. Create and activate a virtual environment
python -m venv venv
Windows (PowerShell):
.\venv\Scripts\Activate.ps1
macOS / Linux:
source venv/bin/activate
3. Install dependencies
pip install streamlit pandas numpy scikit-learn xgboost joblib plotly matplotlib
4. Configure project files
Place the dataset, disease-description resource, trained model files,
and preprocessing artifacts in the locations expected by your project
configuration. The model and preprocessing artifacts must correspond to
the same feature definitions used by the application.
5. Run the Streamlit application
Replace app.py with the actual Streamlit entry-point filename in your
repository:
streamlit run app.py
Evaluation Notes
The project report records the metrics available in its stored
model_results.json evaluation artifact. Those values are tied to the
dataset revision used to produce that artifact. The report also notes
differences between dataset versions and the absence of independent
external validation.

For that reason, the recorded scores should be treated as historical,
dataset-specific project results---not as evidence of clinical accuracy
or real-world reliability. Reproduce the evaluation with the exact
dataset and artifacts before reporting performance.
Limitations
- Results depend on the quality, coverage, and representativeness of
  the available symptom-disease dataset.
- Independent external validation and prospective clinical validation
  have not been completed.
- NLP processing is rule-based and only recognizes supported phrases
  and aliases.
- Handling of incomplete and overlapping symptoms remains limited.
- Formal explainability and calibrated uncertainty estimation are not
  fully implemented.
- Stored evaluation results may relate to an earlier dataset revision.
- The system must not be treated as a medical diagnosis.
Future Enhancements
- Train and validate using larger, multi-source datasets.
- Perform external and cross-population validation.
- Improve symptom-language processing while retaining safety controls.
- Handle incomplete and overlapping symptoms more robustly.
- Add explainability methods such as SHAP or LIME.
- Introduce calibrated uncertainty estimates and low-confidence flags.
- Strengthen privacy-preserving data handling.
- Consider mobile deployment after appropriate validation.
Responsible Use
This application is intended for educational and experimental use, such
as exploring symptom-intake interfaces and comparing machine-learning
approaches. Any real-world clinical use would require independent
validation, clinical expert review, privacy safeguards, regulatory
assessment, and other appropriate evaluation.

If someone is experiencing severe or rapidly worsening symptoms, they
should seek timely help from a qualified healthcare professional or
local emergency service rather than relying on this application.
Acknowledgement
This project was developed as an academic study of symptom-based machine
learning, natural-language symptom handling, comparative model
evaluation, and web-based presentation.
