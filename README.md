# Social Media Analytics - Text Analysis & Sentiment Analysis

This repository contains 10 Jupyter notebooks covering various text analysis and sentiment analysis case studies.

## Setup Instructions

### 1. Install Required Packages

Install all dependencies using pip:

```bash
pip install -r requirements.txt
```

Or install individually:

```bash
pip install pandas numpy matplotlib seaborn nltk scikit-learn textblob wordcloud scipy jupyter notebook
```

### 2. Download NLTK Data

After installing nltk, download the required data:

```python
import nltk
nltk.download('vader_lexicon')
nltk.download('punkt')
nltk.download('stopwords')
```

### 3. Download TextBlob Corpora

For TextBlob to work properly:

```bash
python -m textblob.download_corpora
```

## Notebooks Overview

1. **01_Twitter_Public_Opinion_Analysis.ipynb** - Analyze sentiment on AI/jobs debate
2. **02_Product_Review_Sentiment_Analysis.ipynb** - E-commerce product review analysis
3. **03_Movie_Review_Sentiment_Analysis.ipynb** - Movie review sentiment with ML classifiers
4. **04_Student_Feedback_Analysis.ipynb** - University course feedback analysis
5. **05_News_Article_Sentiment_Topic_Analysis.ipynb** - News topic classification
6. **06_Brand_Reputation_Analysis.ipynb** - Apple vs Samsung comparison
7. **07_Chatbot_Conversation_Analysis.ipynb** - Chatbot emotion detection
8. **08_Hotel_Restaurant_Review_Analysis.ipynb** - Aspect-based sentiment analysis
9. **09_Spam_vs_Genuine_Classification.ipynb** - Multi-model spam detection
10. **10_YouTube_Comments_Emotion_Analysis.ipynb** - YouTube comment emotion analysis

## Running the Notebooks

### Option 1: Jupyter Notebook
```bash
jupyter notebook
```

### Option 2: Jupyter Lab
```bash
jupyter lab
```

### Option 3: VS Code
Open the folder in VS Code and install the Jupyter extension.

## Key Libraries Used

- **pandas & numpy**: Data manipulation
- **matplotlib & seaborn**: Visualizations
- **nltk**: Natural Language Processing (VADER sentiment analyzer)
- **textblob**: Sentiment analysis and text processing
- **wordcloud**: Word cloud generation
- **scikit-learn**: Machine learning models and TF-IDF
- **scipy**: Statistical tests

## Using Real Datasets

Some notebooks support real-world datasets for more realistic analysis!

### ⚡ Automatic Download (Recommended)

**Notebooks 2, 3, and 8** include automatic dataset download using `kagglehub`.

**One-time setup required:** Kaggle API credentials (takes 2 minutes)
- See **[KAGGLE_SETUP.md](KAGGLE_SETUP.md)** for step-by-step instructions
- Get your API token from https://www.kaggle.com/settings

**After setup, just run the notebook** - it will:
1. Auto-install `kagglehub` if needed
2. Download the dataset from Kaggle (with your credentials)
3. Load and process the data automatically

**No manual downloading required!** The kagglehub download cell is already included in each notebook.

### Supported Datasets

**Notebook 2: Product Reviews**
- Dataset: Amazon Fine Food Reviews (568K reviews)
- Auto-download: `kagglehub.dataset_download("snap/amazon-fine-food-reviews")`

**Notebook 3: Movie Reviews**
- Dataset: IMDb Movie Reviews (50K reviews)
- Auto-download: `kagglehub.dataset_download("lakshmi25npathi/imdb-dataset-of-50k-movie-reviews")`

**Notebook 8: Hotel & Restaurant Reviews**
- Dataset: Yelp Academic Dataset OR Zomato Reviews
- Auto-download: `kagglehub.dataset_download("yelp-dataset/yelp-dataset")`

### Manual Download (Alternative)

If you prefer manual downloading:
1. Visit the [dataset links in DATASETS_GUIDE.md](DATASETS_GUIDE.md)
2. Download and extract the CSV/JSON files
3. Place them in the project directory
4. Run the notebook - it will detect and load the files

### Fallback to Synthetic Data

If neither auto-download nor manual files are available, notebooks automatically generate synthetic data so you can still learn the analysis techniques!

## Notes

- **Notebooks 2, 3, and 8** support both real datasets AND synthetic data
- If real datasets are not found, synthetic data is automatically generated
- **Notebooks 1, 4, 5, 6, 7, 9, and 10** use synthetic data for demonstration
- Each notebook is self-contained and can be run independently
- Results and visualizations are generated inline
