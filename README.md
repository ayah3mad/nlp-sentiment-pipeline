# NLP Sentiment Analysis Pipeline

### A lightweight sentiment analysis pipeline in Python for predicting Positive/Negative sentiment in text.  
---

## 📒 Index
- [About](#-about)
- [Preprocessing](#-preprocessing)
- [Usage](#-usage)
- [Commands](#-commands)
- [File Structure](#-file-structure)
---

## 🔰 About 
This project is a sentiment analysis pipeline that uses:
- Text preprocessing (HTML entities, sentiment symbols, punctuation, stopwords, lemmatization with POS tagging)
- TF-IDF vectorization
- SVM classification

Dataset used: [Sentiment140](https://www.kaggle.com/datasets/kazanova/sentiment140)

>⚠️**Note:** Only a small subset of the dataset was used (4,000 tweets), so accuracy is not fully representative. 
---

## ⚡ Preprocessing
The following steps are applied to text before prediction:

1. Replace HTML entities (`&lt; → <`, `&gt; → >`, etc.)  
2. Replace sentiment symbols (`<3 → LOVE`, `:) → HAPPY`, etc.)  
3. Remove URLs, mentions, and domains; fix "in → ing"; reduce repeated letters  
4. Expand contractions (`don't → do not`)  
5. Convert ordinal numbers to words (`1st → first`)  
6. Remove non-English or malformed characters (`thï¿½m`, `h?t`)
7. Remove punctuation, keeping hyphens inside meaningful words  
8. Remove numbers  
9. Remove stopwords, keeping negation words (`not`, `no`, `never` ..)  
10. Remove extra spaces  

---
## ⚡ Usage
You can predict the sentiment of a text directly from your Command Prompt (Windows) or Terminal (macOS/Linux):

1. Clone the repository:
```bash
git clone https://github.com/ayah3mad/nlp-sentiment-pipeline.git
cd nlp-sentiment-pipeline 
```

2. Create a virtual environment and activate it:
```bash
# create virtual environment 
python -m venv venv   

# activate it
.\venv\Scripts\activate   # Windows
# source venv/bin/activate # Linux / Mac
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

4. Predict sentiment:
#### 🪟 On Windows (CMD):
```bash
python predict_nlp1.py --input "I absolutely love this product! It works perfectly."
```
#### 🍎 On macOS / Linux (Terminal):
```bash
python3 predict_nlp1.py --input "I absolutely love this product! It works perfectly."
```
> Output will show either **Positive** or **Negative**.
---
## 📦 Commands

| Command | Description |
|---------|-------------|
|`git clone <repo>`| Clone the repo |
| `python predict_nlp1.py --input "Your text"` | Predict sentiment of any text |

---

