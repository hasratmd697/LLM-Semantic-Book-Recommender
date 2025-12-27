# 📚 Semantic Book Recommender

An intelligent book recommendation system powered by LLMs and semantic search. Find your next read by describing what you're looking for in natural language!

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Gradio](https://img.shields.io/badge/Gradio-4.0+-orange.svg)
![LangChain](https://img.shields.io/badge/LangChain-0.3+-green.svg)

## ✨ Features

- **Semantic Search**: Describe the type of book you want in natural language (e.g., "A story about forgiveness" or "A book to teach children about nature")
- **Category Filtering**: Filter recommendations by Fiction, Nonfiction, Children's Fiction, and more
- **Emotional Tone Selection**: Find books matching specific moods - Happy, Sad, Suspenseful, Surprising, or Angry
- **Visual Gallery**: Browse recommendations with book covers and descriptions
- **7K+ Books**: Powered by a curated dataset of over 7,000 books with metadata

## 🛠️ Tech Stack

- **Embeddings**: HuggingFace Sentence Transformers (`all-MiniLM-L6-v2`)
- **Vector Store**: ChromaDB for efficient similarity search
- **LLM Framework**: LangChain for document processing and retrieval
- **Text Classification**: Facebook BART for zero-shot classification
- **Sentiment Analysis**: Emotion detection for book descriptions
- **Web Interface**: Gradio for an interactive dashboard
- **Data Processing**: Pandas, NumPy, Matplotlib, Seaborn

## 📁 Project Structure

```
├── data-exploration.ipynb      # Dataset analysis and cleaning
├── vector-search.ipynb         # Semantic search implementation
├── text-classification.ipynb   # Fiction/Nonfiction classification
├── sentiment-analysis.ipynb    # Emotion analysis of descriptions
├── gradio-dashboard.py         # Web application
├── books_cleaned.csv           # Cleaned book dataset
├── books_with_categories.csv   # Books with predicted categories
├── books_with_emotions.csv     # Books with emotion scores
├── tagged_description.txt      # Indexed descriptions for search
├── requirements.txt            # Python dependencies
└── .env                        # Environment variables (API keys)
```

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or higher
- pip or conda package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/llm-semantic-book-recommender.git
   cd llm-semantic-book-recommender
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv .venv
   
   # Windows
   .venv\Scripts\activate
   
   # macOS/Linux
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables** (optional)
   ```bash
   # Create .env file for any API keys if needed
   touch .env
   ```

### Running the Application

1. **Process the data** (if starting fresh)
   
   Run the notebooks in order:
   - `data-exploration.ipynb` - Downloads and cleans the dataset
   - `vector-search.ipynb` - Sets up semantic search
   - `text-classification.ipynb` - Classifies books by category
   - `sentiment-analysis.ipynb` - Analyzes emotional tones

2. **Launch the dashboard**
   ```bash
   python gradio-dashboard.py
   ```

3. **Open your browser** and navigate to:
   ```
   http://127.0.0.1:7860
   ```

## 📊 Data Pipeline

```mermaid
graph LR
    A[Kaggle Dataset] --> B[Data Cleaning]
    B --> C[Text Classification]
    C --> D[Sentiment Analysis]
    D --> E[Vector Embeddings]
    E --> F[Gradio Dashboard]
```

1. **Data Exploration**: Download 7K books dataset from Kaggle, clean missing values, filter books with meaningful descriptions
2. **Vector Search**: Create embeddings using Sentence Transformers and store in ChromaDB
3. **Text Classification**: Use zero-shot classification to categorize books as Fiction/Nonfiction
4. **Sentiment Analysis**: Extract emotional scores (joy, sadness, anger, fear, surprise) from descriptions
5. **Dashboard**: Interactive Gradio interface for semantic book search

## 🎯 Usage Examples

| Query | Category | Tone | Result |
|-------|----------|------|--------|
| "A mystery set in Victorian London" | Fiction | Suspenseful | Sherlock Holmes-style novels |
| "Learning about space and planets" | Nonfiction | All | Astronomy books |
| "A heartwarming story about friendship" | All | Happy | Feel-good fiction |
| "Books about overcoming adversity" | All | Sad | Inspirational memoirs |

## 🔧 Configuration

The application uses local HuggingFace models, so no API keys are required for basic functionality. However, if you want to use cloud-based models:

```bash
# .env file
GOOGLE_API_KEY=your_google_api_key_here  # For Gemini models
OPENAI_API_KEY=your_openai_api_key_here  # For OpenAI models
```

## 📝 Notebooks Overview

### 1. Data Exploration (`data-exploration.ipynb`)
- Downloads the 7K books dataset from Kaggle
- Analyzes missing values and correlations
- Filters books with descriptions ≥25 words
- Creates cleaned dataset for further processing

### 2. Vector Search (`vector-search.ipynb`)
- Sets up HuggingFace embeddings
- Creates ChromaDB vector store
- Implements semantic similarity search
- Tests retrieval with sample queries

### 3. Text Classification (`text-classification.ipynb`)
- Uses Facebook BART for zero-shot classification
- Categorizes books into Fiction/Nonfiction
- Handles missing category labels
- Achieves ~85% accuracy on validation set

### 4. Sentiment Analysis (`sentiment-analysis.ipynb`)
- Extracts emotions from book descriptions
- Scores for: joy, sadness, anger, fear, surprise
- Enables mood-based filtering in the dashboard

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request


## 🙏 Acknowledgments

- Dataset: [7K Books with Metadata](https://www.kaggle.com/datasets/dylanjcastillo/7k-books-with-metadata) by Dylan Castillo
- Embeddings: [Sentence Transformers](https://www.sbert.net/) by UKPLab
- Vector Store: [ChromaDB](https://www.trychroma.com/)
- UI Framework: [Gradio](https://gradio.app/)

---

<p align="center">
  Made with ❤️ for book lovers
</p>
