# 📧 Email Spam Detection

## Description

The objective of this project is to classify emails or messages as **Spam** or **Not Spam (Ham)** using machine learning techniques. The model analyzes the text content of messages and predicts whether they are unwanted or genuine.

---

## Dataset

* **Source:** Kaggle (SMS Spam Collection Dataset)
* **Description of data:**
  The dataset contains a collection of SMS messages labeled as:

  * **Spam** → unwanted or promotional messages
  * **Ham** → normal messages
    It includes two main columns: label and message.

---

## Steps Performed

1. **Data Cleaning**

   * Removed unnecessary columns
   * Converted labels (spam = 1, ham = 0)
   * Removed duplicate entries

2. **Exploratory Data Analysis**

   * Checked distribution of spam vs non-spam messages
   * Analyzed dataset structure

3. **Visualization**

   * Bar chart for spam vs ham distribution
   * Histogram for message length comparison

4. **Model Building**

   * Converted text into numerical form using TF-IDF
   * Applied Naive Bayes classifier
   * Trained the model using training data

---

## Results

* The model successfully classifies messages as spam or not spam
* Achieved good accuracy on test data
* **Metrics used:** Accuracy, Precision, Recall, F1-score
* Spam messages commonly contain words like *free, win, prize, urgent*

---

## Tools Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* NLTK

---

## Conclusion

This project demonstrates how machine learning and natural language processing techniques can be used to detect spam messages effectively. The Naive Bayes model provides good performance for text classification tasks.

---

## Author

Tanishka Vikrant Sonawane
