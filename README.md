
# 🛡️ Phishing Website Risk Prediction Using Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

## 📌 Project Overview

A machine learning-based cybersecurity project designed to identify potentially phishing websites through website feature analysis and URL-text classification.

The project compares four machine learning algorithms and includes an interactive Streamlit application that allows users to enter a URL and receive a predicted classification along with an estimated phishing risk score.

The system consists of two independent machine learning pipelines:

- **Feature-Based Classification:** Uses 51 precomputed website features to train and compare four classification algorithms.
- **URL-Based Classification:** Uses character-level TF-IDF and SGDClassifier to classify raw URL text through a Streamlit application.

## 🎯 Project Objectives

- Identify patterns associated with phishing websites.
- Perform data preprocessing and exploratory data analysis.
- Train and compare multiple machine learning classifiers.
- Evaluate model performance using classification metrics.
- Identify influential website features.
- Develop an interactive URL risk prediction application.

## ✨ Key Features

- Phishing and legitimate URL classification
- Interactive Streamlit interface
- Model-estimated phishing risk score
- Automatic URL validation
- Domain and protocol identification
- URL length analysis
- Machine learning model comparison
- Exploratory data analysis and visualization
- Feature importance analysis
- Reusable trained machine learning models

## 📊 Dataset

The project uses the **PhiUSIIL Phishing URL Dataset** from the UCI Machine Learning Repository.

| Attribute | Details |
|---|---|
| Dataset | PhiUSIIL Phishing URL Dataset |
| Source | UCI Machine Learning Repository |
| Total Records | 235,795 |
| Total Columns | 56 |
| Phishing Records | 100,945 |
| Legitimate Records | 134,850 |
| Selected Features | 51 |
| Training Split | 80% |
| Testing Split | 20% |

**Dataset Source:**  
[PhiUSIIL Phishing URL Dataset](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset)

### Important Features

- URL Length
- Domain Length
- URL Similarity Index
- HTTPS Status
- Number of Subdomains
- URL Obfuscation
- Lines of Website Code
- Password Field Presence

## 🏗️ System Architecture

### Pipeline A — Feature-Based Classification

```mermaid
flowchart TD
    A[PhiUSIIL Dataset] --> B[Data Preprocessing]
    B --> C[Exploratory Data Analysis]
    C --> D[Feature Selection]
    D --> E[Train-Test Split]
    E --> F[Machine Learning Models]
    F --> G[Model Evaluation]
    G --> H[Best Model Selection]
    H --> I[Save Decision Tree Model]
```

### Pipeline B — URL-Based Classification

```mermaid
flowchart TD
    A[URL and Label Dataset] --> B[URL Data Cleaning]
    B --> C[Train-Test Split]
    C --> D[Character-Level TF-IDF]
    D --> E[SGDClassifier]
    E --> F[Model Evaluation]
    F --> G[Refit and Save URL Model]
    G --> H[Streamlit Application]
    H --> I[User Enters URL]
    I --> J[URL Validation]
    J --> K[URL Model Prediction]
    K --> L[Classification and Risk Score]
```

## 🤖 Machine Learning Algorithms

### Feature-Based Models

| Algorithm | Description |
|---|---|
| Logistic Regression | Probability-based binary classification |
| Decision Tree | Rule-based classification using decision nodes |
| Random Forest | Ensemble of multiple decision trees |
| Extra Trees | Ensemble of randomized decision trees |

### URL-Based Model

- Character-Level TF-IDF Vectorization
- Character N-grams (3–5)
- Stochastic Gradient Descent Classifier
- Logistic Loss Function
- Balanced Class Weights

The URL-based model is trained independently of the original feature-based models.

## 📈 Model Performance

### Feature-Based Model Comparison

| Model | Accuracy |
|---|---:|
| Decision Tree | 100.0000% |
| Logistic Regression | 99.9979% |
| Random Forest | 99.9958% |
| Extra Trees | 99.9936% |

The Decision Tree was selected as the best-performing model based on the original held-out evaluation.

### URL-Based Model Performance

The URL-only classifier was evaluated on 47,074 held-out URL records.

| Metric | Score |
|---|---:|
| Accuracy | 99.62% |
| Precision | 100.00% |
| Recall | 99.10% |
| F1-Score | 99.55% |
| ROC-AUC | 99.88% |

### URL Model Dataset Split

| Dataset | Records |
|---|---:|
| Training | 188,296 |
| Testing | 47,074 |
| Total Cleaned URLs | 235,370 |

These results represent performance on held-out splits of the supplied dataset and do not guarantee equivalent performance on real-world websites.

## 🔍 Feature Importance

Permutation importance identified the following influential features in the original Decision Tree model:

| Rank | Feature |
|---|---|
| 1 | URLSimilarityIndex |
| 2 | LineOfCode |
| 3 | IsHTTPS |
| 4 | NoOfSubDomain |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and evaluation |
| TF-IDF | URL-text feature extraction |
| SGDClassifier | URL-text classification |
| Streamlit | Interactive web application |
| Joblib | Model serialization |
| Jupyter Notebook | Machine learning experimentation |

## 📂 Project Structure

Suggested repository organization:

```text
Phishing-Website-Risk-Prediction/
│
├── app.py
├── train_url_model.py
├── requirements.txt
├── README.md
│
├── notebook/
│   └── Original project notebook (.ipynb)
│
├── screenshots/
│   ├── home.png
│   ├── legitimate.png
│   ├── phishing.png
│   └── training.png
│
└── report/
    └── Project report (.pdf)
```

Generated model files and the downloaded dataset are not required to be committed to GitHub.

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/akshkraj/Phishing-Website-Risk-Prediction.git
```

```bash
cd Phishing-Website-Risk-Prediction
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Download the Dataset

Download the dataset from the UCI Machine Learning Repository.

Place the following CSV file in the project root directory:

```text
PhiUSIIL_Phishing_URL_Dataset.csv
```

### 4. Train the URL Classification Model

```bash
python train_url_model.py
```

Alternatively, specify the dataset filename:

```bash
python train_url_model.py --csv "PhiUSIIL_Phishing_URL_Dataset.csv"
```

After successful training, the following model file is generated:

```text
url_phishing_model.joblib
```

### 5. Run the Streamlit Application

```bash
streamlit run app.py
```

Open the local application in your browser:

```text
http://localhost:8501
```

## 💻 How to Use

1. Launch the Streamlit application.
2. Enter a website URL in the input field.
3. Click the **Scan URL** button.
4. View the predicted classification.
5. Review the estimated phishing score and URL details.

### Example Test URLs

Legitimate website example:

```text
https://www.google.com
```

Synthetic suspicious-style URL:

```text
http://account-verification.example.com/login
```

The suspicious-style example is fictional and intended only for testing.

## 📸 Application Screenshots

### Home Page

![Home Page](screenshots/home.png)

### Legitimate URL Prediction

![Legitimate Prediction](screenshots/legitimate.png)

### Suspicious URL Prediction

![Phishing Prediction](screenshots/phishing.png)

### Model Training Results

![Training Results](screenshots/training.png)

## ⚠️ Limitations

- The Streamlit scanner analyzes URL text only.
- It does not visit, crawl, or inspect live websites.
- It does not verify SSL certificates or domain ownership.
- The models are trained on a single public dataset.
- Evaluation is based on a single held-out split.
- Dataset-specific patterns may contribute to unusually high accuracy.
- The estimated phishing score is not a verified probability of fraud.
- The system cannot guarantee that a website is safe.

## 🚀 Future Enhancements

- Real-time webpage feature extraction
- Website reputation API integration
- SSL certificate and domain age analysis
- Browser extension development
- Independent external dataset validation
- Model calibration and hyperparameter tuning
- Real-time phishing threat monitoring
- Cloud deployment

## 🎓 Academic Information

- **University:** Lovely Professional University
- **Program:** B.Tech Computer Science and Engineering
- **Course:** INT234 – Predictive Analytics
- **Domain:** Machine Learning and Cybersecurity

## 👨‍💻 Author

**Akash K Raj**

B.Tech Computer Science and Engineering  
Lovely Professional University

- GitHub: [akshkraj](https://github.com/akshkraj)
- LinkedIn: [Akash K Raj](https://www.linkedin.com/in/akashkraj)

## 🙏 Acknowledgements

- UCI Machine Learning Repository
- PhiUSIIL Dataset Authors
- Scikit-learn
- Streamlit
- Lovely Professional University

## 📢 Disclaimer

This project was developed for academic and educational purposes. It is a machine learning prototype and should not be used as the sole mechanism for determining website safety.

---

⭐ If you find this project useful, consider starring the repository!
