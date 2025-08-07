# 📰 Fake News Detection
A machine learning project to classify news articles as **real** or **fake** using text-based analysis.

🚀 Features
- Preprocesses and cleans news data
- Uses TF-IDF vectorization
- Trains 4 ML models:
  - Logistic Regression
  - Decision Tree
  - Gradient Boosting
  - Random Forest
- Includes manual input testing with model predictions

📁 Dataset
- Fake.csv – Fake news articles  
- True.csv – Real news articles  
> Place both files in the same directory as the script.

⚙️ How to Run
```bash
pip install pandas numpy seaborn matplotlib scikit-learn
python fakenews.py
````

Then enter any news text when prompted to test predictions.

📊 Output Example
```
LR Prediction: Fake News  
DT Prediction: Fake News  
GBC Prediction: Not a fake news  
RFC Prediction: Fake News
```

```

---

Let me know if you want to include a license or short contribution guide too.
```
