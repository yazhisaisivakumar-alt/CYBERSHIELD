# 🛡️ CYBERSHIELD – AI-Powered Cyberbullying Detection

\<p align="center">
&#x20; \<b>Detect Cyberbullying. Promote Digital Safety.\</b>
\</p>

## 📌 About the Project

CYBERSHIELD is a machine learning-based cyberbullying detection system designed to identify and classify potentially harmful text messages.

It uses Natural Language Processing (NLP) and machine learning algorithms to analyze tweets and predict their categories through a simple, interactive Gradio web application.

## 🎯 Project Objectives

- Identify cyberbullying-related content in text.
- Classify tweets into different categories.
- Explore machine learning techniques for text classification.
- Promote safer and more responsible online communication.

## ✨ Key Features

- Text-based cyberbullying detection.
- Six-category text classification.
- TF-IDF text feature extraction.
- Machine learning model comparison.
- Interactive Gradio user interface.
- Instant prediction results.

## 🛠️ Technologies Used

| Technology          | Purpose                         |
| ------------------- | ------------------------------- |
| Python              | Programming language            |
| Pandas              | Data handling and preprocessing |
| PyCaret             | Automated machine learning      |
| Scikit-learn        | Machine learning                |
| TF-IDF              | Text feature extraction         |
| Logistic Regression | Classification model            |
| Naive Bayes         | Model comparison                |
| Gradio              | Web application interface       |
| Google Colab        | Development environment         |

## 📂 Dataset Information

The project uses a cyberbullying tweets dataset containing approximately 47,692 records.

**Target column:** `cyberbullying_type`

**Input column:** `tweet_text`

### Classification Categories

1. Age
2. Gender
3. Religion
4. Ethnicity
5. Other Cyberbullying
6. Not Cyberbullying

A balanced sample of 12,000 records was selected for model development to reduce memory consumption.

## ⚙️ Project Workflow

1. Dataset collection and loading.
2. Data cleaning and preprocessing.
3. Removal of duplicate and missing records.
4. Balanced sampling of 12,000 records.
5. Text feature extraction using TF-IDF.
6. Model training and comparison.
7. Selection of the best-performing model.
8. Gradio application development.
9. Text prediction and classification.

## 🤖 Model Development

Two machine learning algorithms were compared using PyCaret:

- Logistic Regression
- Naive Bayes

**Selected Model: Logistic Regression**

Logistic Regression achieved better overall performance on the evaluated test split.

## 📊 Model Performance

| Evaluation Metric |  Score |
| ----------------- | -----: |
| Accuracy          | 81.01% |
| Precision         | 81.08% |
| Recall            | 81.01% |
| F1-Score          | 80.92% |

*Note: These metrics represent performance on the held-out test split of the 12,000-record sample, not the entire original dataset.*

## 🖥️ Application Interface

CYBERSHIELD provides an interactive Gradio application.

**How it works:**

1. Open the application.
2. Enter a tweet or text message.
3. Click the Analyse Tweet button.
4. View the predicted category.

## 🚀 Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/yazhisaisivakumar-alt/CYBERSHIELD.git
```

### 2. Navigate to the Project Folder

```bash
cd CYBERSHIELD
```

### 3. Install Required Libraries

```bash
pip install pandas gradio pycaret-core==3.5.0
```

### 4. Open the Notebook

Open `CYBERSHIELD.ipynb` using Google Colab or Jupyter Notebook.

### 5. Run the Notebook

Execute the cells in order to load the dataset, preprocess text, train the model, and launch the Gradio application.

**Note:** The dataset and trained model must be available in the expected paths before running the application. The notebook contains the development workflow.

## 📁 Project Structure

```text
CYBERSHIELD/
│
├── CYBERSHIELD.ipynb
└── README.md
```

## 🔮 Future Enhancements

- Improve classification accuracy.
- Evaluate performance for each category.
- Add more diverse training data.
- Improve text preprocessing.
- Deploy the application for wider accessibility.
- Add more advanced NLP techniques.

## ⚠️ Disclaimer

CYBERSHIELD is an educational machine learning project. Predictions may not always be accurate and should not be treated as definitive judgments about a person's message or intent.

## 👩‍💻 Developed By

**Yazhisai Siva Kumar**

AI & Machine Learning Student

## 🔗 Project Repository

[View CYBERSHIELD on GitHub](https://github.com/yazhisaisivakumar-alt/CYBERSHIELD)

---

\<p align="center">   \<b>CYBERSHIELD – Building Safer Digital Communities Through AI.\</b> \</p>
