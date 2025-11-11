# ReviewScope: Crowdsourced Product Feedback Analyzer using NLP

ReviewScope is an interactive sentiment analysis and insights dashboard that helps product and marketing teams understand large-scale customer feedback. It takes customer reviews from platforms like Amazon or Reddit, processes them using state-of-the-art Natural Language Processing (NLP) models, and visualizes trends in a clear and actionable way.

The system is designed to run locally, ensuring privacy, low inference latency, and full control over data — without relying on external cloud APIs.

---

##  Objective

Modern businesses receive thousands of product reviews, but:
- They are high-volume, unstructured, and noisy.
- Manual reading is slow and impractical.
- Traditional sentiment tools often oversimplify or misclassify nuanced opinion.

ReviewScope aims to solve this by:
- Automatically classifying reviews into Positive, Neutral, and Negative sentiment.
- Allowing real-time exploration, trending analysis, and evidence-based interpretation.
- Supporting business or marketing analysts to detect issues early and make informed decisions.

---

##  Models Used

| Model | Purpose | Notes |
|------|---------|------|
| VADER (Lexicon-Based) | Baseline sentiment scoring | Fast, interpretable, but weak on nuanced language |
| LSTM Classifier | Prototype deep learning classifier | Improved context understanding, but inconsistent on longer sequences |
| RoBERTa (Fine-Tuned Transformer Model) | Final model for deployment | Achieved 91.8% accuracy with +34% improvement in negative sentiment recall and real-time inference (~26–42ms) |

Why RoBERTa?
- Handles sarcasm, negation, and product-specific phrasing better than lexicon approaches.
- Runs locally, preserving privacy and avoiding API usage costs.

---

##  Dashboard Features (Streamlit UI)

- Sentiment distribution visualization
- Time-based sentiment trend monitoring
- Review explorer with filter controls
- Classification confidence display
- Fully offline operation

---

##  Project Architecture

Raw Review Data (Amazon / Reddit / CSV)
↓
Text Preprocessing Pipeline
↓
Fine-tuned RoBERTa Sentiment Classifier
↓
Classification Output (pos / neu / neg)
↓
Streamlit Dashboard Visualization

---

##  Setup Instructions

1. Clone the Repository
```bash
git clone https://github.com/sidharthbudania/DES646.git
cd ReviewScope
2. Create and Activate a Virtual Environment
bash
Copy code
python -m venv venv
source venv/bin/activate         # MacOS / Linux
venv\Scripts\activate            # Windows
3. Install Dependencies
bash
Copy code
pip install -r requirements.txt
4. Download Required NLTK Resources (first-time only)
bash
Copy code
python -m nltk.downloader vader_lexicon punkt stopwords
5. Start the Streamlit Dashboard
bash
Copy code
streamlit run main.py
Your dashboard will now be accessible at:

arduino
Copy code
http://localhost:8501
 Requirements
nginx
Copy code
torch
transformers
streamlit
pandas
numpy
scikit-learn
nltk
scipy
matplotlib
seaborn
