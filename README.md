# 🩺 Diabetes Prediction Web Application

An elegant, end-to-end Machine Learning web application designed to predict the likelihood of diabetes in individuals. Using the PIMA Diabetes Dataset and a support vector machine (SVM) classifier, this system processes critical health indicators to deliver immediate diagnostic assessments.

---

## 🚀 Key Features

* **Interactive Web App**: A stunning, modern, and highly intuitive user interface built with Streamlit.
* **Accurate Predictive Model**: Built with a Support Vector Machine (SVM) classification model trained on standard clinical indicators.
* **Instant Diagnostic Feedback**: Real-time evaluation of inputs with clear outcomes.
* **Standalone Prediction Script**: A lightweight Python script for quick CLI-based evaluation of individual health records.
* **Interactive Notebook**: Clean Jupyter Notebook documenting the complete exploratory data analysis (EDA), preprocessing, and model training workflow.

---

## 📊 Dataset & Clinical Indicators

The system is trained on the **PIMA Indians Diabetes Dataset**, which contains several clinical and diagnostic parameters:

| Parameter | Description |
| :--- | :--- |
| **Pregnancies** | Number of times pregnant |
| **Glucose** | Plasma glucose concentration a 2 hours in an oral glucose tolerance test |
| **Blood Pressure** | Diastolic blood pressure (mm Hg) |
| **Skin Thickness** | Triceps skin fold thickness (mm) |
| **Insulin** | 2-Hour serum insulin (mu U/ml) |
| **BMI** | Body mass index (weight in kg/(height in m)²) |
| **Diabetes Pedigree Function** | Diabetes pedigree function (genetic score) |
| **Age** | Age of the individual (years) |

---

## 🛠️ Project Structure

```bash
Diabetes-Prediction-main/
│
├── 📂 .devcontainer/             # DevContainer configuration for isolated development
│   └── devcontainer.json
│
├── 📊 Diabetes Predicition.ipynb # Jupyter Notebook (data analysis, model building)
├── 🌐 Diabetes prediction we app.py # Streamlit Web Application
├── 🔬 predictive system.py       # Standalone CLI predictive system
│
├── 🗃️ diabetes.csv               # Raw PIMA Diabetes Dataset
├── 💾 trained_model.pkl          # Saved trained SVM model (Pickle format)
├── 💾 trained_model.sav          # Saved trained SVM model (alternative format)
└── 📝 README.md                  # Detailed project documentation
```

---

## 🔧 Installation & Setup

Get the application up and running locally in just a few steps:

### 1. Prerequisite: Python
Make sure you have Python (version 3.8 to 3.11 recommended) installed on your system.

### 2. Set Up a Virtual Environment (Recommended)
Open your terminal inside the project directory and run:

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# On Windows (CMD):
.\venv\Scripts\activate.bat
# On macOS/Linux:
source venv/bin/activate
```

### 3. Install Dependencies
Install the required packages using `pip`:

```bash
pip install streamlit numpy pandas scikit-learn
```

---

## 🎮 How to Run the Applications

### Option A: Launch the Streamlit Web Application (Interactive UI)
This is the recommended way to use the application. Run the following command in your terminal:

```bash
streamlit run "Diabetes prediction we app.py"
```

Once executed, a local web server will spin up and open automatically in your browser (usually at `http://localhost:8501`).

---

### Option B: Run Standalone CLI Script
To run a quick command-line prediction with static input data defined inside `predictive system.py`:

```bash
python "predictive system.py"
```

---

### Option C: Exploratory Data Analysis & Notebook
To inspect the machine learning model training steps, data analysis, and validation score:

```bash
jupyter notebook "Diabetes Predicition.ipynb"
```

---

## 🧠 Model & Performance
* **Algorithm**: Support Vector Machine (SVM) Classifier
* **Kernel**: Linear
* **Standardization**: Feature scaling is applied to input parameters for optimal SVM convergence.
* **Outcome Labels**: `0` represents Non-Diabetic, `1` represents Diabetic.
