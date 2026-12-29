# 🛡️ CYBERSHIELD – AI-Powered Cyberbullying Detection System

## 📌 About the Project

CYBERSHIELD is a machine learning-based cyberbullying detection system designed to identify and classify potentially harmful text messages.

It uses Natural Language Processing (NLP) and machine learning algorithms to analyse tweets and predict their categories through an interactive Gradio web application.

The main goal of this project is to support digital safety by helping identify cyberbullying-related content.

## 🎯 Project Objectives

- Identify cyberbullying-related content in text messages.
- Classify tweets into different cyberbullying categories.
- Apply Natural Language Processing techniques.
- Build an interactive web application for text prediction.
- Promote awareness of online safety and responsible communication.

## ✨ Key Features

- Text-based cyberbullying detection.
- Six-category classification.
- Machine learning-based prediction.
- Interactive Gradio web interface.
- Real-time prediction results.
- Simple and user-friendly design.

## 🏷️ Supported Categories

The model classifies text into six categories:

1. Age
2. Ethnicity
3. Gender
4. Religion
5. Other Cyberbullying
6. Not Cyberbullying

## 🛠️ Technologies Used

| Technology          | Purpose                             |
| ------------------- | ----------------------------------- |
| Python              | Programming Language                |
| Google Colab        | Model Development                   |
| Pandas              | Data Processing                     |
| Scikit-learn        | Machine Learning                    |
| PyCaret             | Model Comparison and Training       |
| TF-IDF              | Text Feature Extraction             |
| Logistic Regression | Classification Algorithm            |
| Gradio              | Web Application                     |
| HTML                | Application Structure               |
| CSS                 | Interface Styling                   |
| GitHub              | Version Control and Project Hosting |

## 📂 Dataset Information

The project uses a Cyberbullying Classification Dataset containing tweets and their corresponding categories.

**Dataset Details:**

- Original dataset size: 47,692 records.
- Number of columns: 2.
- Input column: `tweet_text`
- Target column: `cyberbullying_type`
- Missing values: 0.
- Duplicate records: 36.

A balanced sample of 12,000 records was selected for model development, with 2,000 records from each category.

## ⚙️ Project Workflow

1. Collected and loaded the cyberbullying dataset.
2. Performed data inspection and preprocessing.
3. Selected a balanced dataset for training.
4. Applied TF-IDF for text feature extraction.
5. Compared machine learning models using PyCaret.
6. Selected Logistic Regression as the best-performing model.
7. Evaluated the model using classification metrics.
8. Finalized and saved the trained model.
9. Integrated the trained model into a Gradio application.
10. Tested the application using different tweet examples.

## 🤖 Model Development

PyCaret was used to simplify the machine learning workflow and compare classification algorithms.

**Selected Model:** Logistic Regression

**Feature Extraction:** TF-IDF (Term Frequency–Inverse Document Frequency)

The trained model analyses the input text and predicts one of the six supported categories.

## 📊 Model Performance

The model achieved the following results on the evaluation dataset:

| Evaluation Metric |  Score |
| ----------------- | -----: |
| Accuracy          | 81.01% |
| Precision         | 81.08% |
| Recall            | 81.01% |
| F1-Score          | 80.92% |

These results represent the model's performance on the evaluation data. Predictions may not always be correct.

## 🚀 Project Demo

Watch the CYBERSHIELD application demonstration:

▶️ [**Click Here to Watch CYBERSHIELD Demo**](https://youtu.be/8hR9UeTsuz0)

**Demo Video:** [https://youtu.be/8hR9UeTsuz0](https://youtu.be/8hR9UeTsuz0)

The demonstration includes:

- Opening the CYBERSHIELD application.
- Entering a tweet.
- Analysing the entered text.
- Displaying the predicted category.
- Testing different tweet examples.

## 🖥️ Application Interface

CYBERSHIELD provides a simple and interactive interface where users can enter text and view the predicted cyberbullying category.

## 💻 Installation and Execution

**Step 1: Clone the repository**

git clone [https://github.com/yazhisaisivakumar-alt/CYBERSHIELD](https://github.com/yazhisaisivakumar-alt/CYBERSHIELD)

**Step 2: Navigate to the project folder**

cd CYBERSHIELD

**Step 3: Install the required libraries**

pip install pandas gradio pycaret-core==3.5.0

**Step 4: Open the Google Colab notebook**

Open `CYBERSHIELD.ipynb` and execute the notebook cells in order.

**Note:** The dataset and trained model must also be available in the locations expected by the notebook. Installing the libraries alone does not provide these files.

## 📁 Project Structure

CYBERSHIELD/

├── CYBERSHIELD.ipynb

└── README.md

## 🔮 Future Enhancements

- Improve classification performance.
- Support additional languages.
- Develop a browser extension for online safety.
- Add a dashboard for analysing prediction statistics.
- Explore advanced NLP and deep learning techniques.

## ⚠️ Disclaimer

CYBERSHIELD is an educational machine learning project. Its predictions are not guaranteed to be accurate and should not be treated as a final judgement of a person's message or intentions.

## 👩‍💻 Developer

**Yazhisai Siva Kumar**

Artificial Intelligence and Machine Learning Student

GitHub: [yazhisaisivakumar-alt](https://github.com/yazhisaisivakumar-alt)

## ⭐ GitHub Repository

Explore the project source code and implementation:

[**CYBERSHIELD – GitHub Repository**](https://github.com/yazhisaisivakumar-alt/CYBERSHIELD)

---

⭐ If you find this project interesting, consider giving the repository a star!
