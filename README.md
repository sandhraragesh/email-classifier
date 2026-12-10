# 📧 Email Spam Classification Using Machine Learning

## 📌 Project Overview

This project uses Machine Learning and Natural Language Processing (NLP) to classify SMS messages as **Spam** or **Not Spam**.

The model is trained using the Multinomial Naive Bayes algorithm and uses CountVectorizer to convert text messages into numerical features.

The goal is to identify unwanted or promotional messages automatically and distinguish them from legitimate messages.

## 🚀 Features

- SMS spam and ham classification.
- Text preprocessing and dataset cleaning.
- Duplicate and missing value handling.
- Text feature extraction using CountVectorizer.
- Classification using Multinomial Naive Bayes.
- Model evaluation using accuracy score.
- Prediction of new, user-provided messages.

## 🛠️ Technologies Used

- **Python** – Programming language
- **Pandas** – Data manipulation and analysis
- **Scikit-learn** – Machine Learning
- **CountVectorizer** – Text feature extraction
- **Multinomial Naive Bayes** – Classification algorithm
- **Google Colab / Jupyter Notebook** – Development environment

## 📂 Dataset

The project uses the `spam.csv` dataset.

The dataset contains two important columns:

| Column | Description |
|---|---|
| `v1` | Message category (ham or spam) |
| `v2` | Actual SMS message |

The original column names are renamed to `category` and `message`.

- Total records: 5,572
- Records after removing duplicates: 5,169
- Missing values: 0

## ⚙️ Project Workflow

### 1. Importing Libraries

Imported the required Python libraries, including Pandas and Scikit-learn.

### 2. Data Loading and Preprocessing

- Loaded the dataset using Pandas.
- Selected the required columns.
- Renamed columns to `category` and `message`.
- Removed duplicate records.
- Checked for missing values.
- Replaced `ham` with `not spam`.

### 3. Splitting the Dataset

The dataset was divided into training and testing sets.

- Training data: 80%
- Testing data: 20%

### 4. Feature Extraction

Used **CountVectorizer** to convert text messages into numerical feature vectors.

English stop words were removed during feature extraction.

### 5. Model Training

Used the **Multinomial Naive Bayes** algorithm to train the classification model.

### 6. Model Evaluation

Evaluated the trained model using the accuracy score on the testing dataset.

## 📊 Results

<details>
<summary>Model Performance</summary>

| Metric | Result |
|---|---|
| Algorithm | Multinomial Naive Bayes |
| Feature Extraction | CountVectorizer |
| Train-Test Split | 80:20 |
| Accuracy | **98.65%** |

</details>

The model achieved an accuracy of approximately **98.65%** on the test dataset.

## 💻 Installation and Usage

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/email-spam-classification.git
```

### 2. Navigate to the Project Directory

```bash
cd email-spam-classification
```

### 3. Install Required Libraries

```bash
pip install pandas scikit-learn
```

### 4. Add the Dataset

Place the `spam.csv` dataset in the project directory.

### 5. Run the Notebook

Open the Jupyter Notebook or upload it to Google Colab and execute the cells sequentially.

## 🔍 Sample Prediction

The model can predict whether a new SMS message is spam or not spam.

Example:

```python
message = cv.transform(
    ['Congratulations, you won a lottery']
).toarray()

result = model.predict(message)

print(result)
```

Output from the current notebook:

```text
['not spam']
```

## 📁 Project Structure

```text
Email-Spam-Classification/
│
├── spam.csv
├── Email_Spam_Classification.ipynb
└── README.md
```

## 🔮 Future Improvements

- Implement TF-IDF for feature extraction.
- Compare different Machine Learning algorithms.
- Improve text preprocessing.
- Build a simple web interface for real-time message classification.
- Save the trained model for future predictions.

## 👩‍💻 Author

**Sandhra R.**

B.Tech Computer Science and Engineering

GitHub: [Add your GitHub Profile Link](https://github.com/your-username)

---

⭐ If you find this project useful, consider giving the repository a star!
