# CODSOFT Task 2: Credit Card Fraud Detection

This repository contains the code and documentation for **Task 2** of the CodSoft Machine Learning Internship. The goal of this project is to build a machine learning model capable of detecting fraudulent credit card transactions.

## 📌 Project Overview
Credit card fraud is a significant issue in the financial sector. This project uses **Logistic Regression** to classify transactions as either **Legitimate (0)** or **Fraudulent (1)**. 

Key challenges addressed in this project:
1.  **High Class Imbalance:** Fraud cases are extremely rare compared to normal transactions.
2.  **Feature Selection:** The dataset contains text data (merchant names, addresses) which were processed to focus on numerical patterns.

## 📂 Dataset
The dataset used for this project is the **Credit Card Transactions Fraud Detection Dataset** (simulated).

* **Source:** [Kaggle - Credit Card Fraud Detection](https://www.kaggle.com/datasets/kartik2112/fraud-detection)
* **Files used:**
    * `fraudTrain.csv` (Used for training and balancing)
    * `fraudTest.csv` (Used for final evaluation)

> **Note:** Due to the large file size, the dataset is not included in this repository. Please download it from the link above and place the CSV files in the project directory.

## 🛠️ Technologies Used
* **Python 3.8+**
* **Pandas:** For data manipulation and analysis.
* **NumPy:** For numerical operations.
* **Scikit-Learn:** For model building, training, and evaluation.
* **Matplotlib & Seaborn:** For data visualization (EDA).
* **Jupyter Notebook:** For interactive coding.

## ⚙️ Installation & Setup

1.  **Clone the Repository**
    ```bash
    git clone [https://github.com/your-username/CodSoft-Task2-CreditCardFraud.git](https://github.com/your-username/CodSoft-Task2-CreditCardFraud.git)
    cd CodSoft-Task2-CreditCardFraud
    ```

2.  **Install Required Libraries**
    Run the following command to install the necessary dependencies:
    ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn
    ```

3.  **Run the Notebook**
    Open `Credit_Card_Fraud_Detection.ipynb` in Jupyter Notebook or VS Code and run the cells step-by-step.

## 📊 Project Workflow

1.  **Data Loading:** Loaded the training and testing datasets separately.
2.  **Data Preprocessing:** * Removed non-numeric columns (e.g., name, merchant, address) to focus on `amt`, `city_pop`, `lat`, `long`, etc.
    * Checked for missing values.
3.  **Exploratory Data Analysis (EDA):** Visualized the severe class imbalance between fraud and legitimate transactions.
4.  **Handling Imbalance:** Applied **Undersampling** to create a balanced dataset (equal number of fraud and legitimate cases) for fair training.
5.  **Model Training:** Trained a **Logistic Regression** model on the balanced data.
6.  **Evaluation:** Tested the model on unseen data (`fraudTest.csv`) using Accuracy Score, Confusion Matrix, and Classification Report.

## 📈 Results
The model achieved high accuracy on the test data, successfully identifying fraudulent patterns.

* **Accuracy:** ~90%+ (Varies based on random seed)
* **Precision & Recall:** Analyzed via Classification Report to ensure frauds aren't missed.

## 🤝 Contributing
Feel free to fork this repository and submit pull requests. For major changes, please open an issue first to discuss what you would like to change.

## 📜 License
This project is open-source and available under the MIT License.
