# Book Recommender System

A book recommendation system that uses semantic search, emotion analysis, and text classification to provide personalized book suggestions based on user queries, categories, and emotional tones.

![Gradio Dashboard Screenshot](assets/demo_test.png)

## 🚀 Features

- **Semantic Search**: Uses sentence transformers to find books based on content similarity
- **Emotion Analysis**: Analyzes book descriptions for emotional tones (joy, sadness, anger, fear, surprise, neutral)
- **Category Classification**: Automatically categorizes books into Fiction, Nonfiction, and Children's books
- **Interactive Web Interface**: Beautiful Gradio dashboard with book covers and descriptions
- **Multi-filter Support**: Filter recommendations by category and emotional tone

## 📊 Dataset
This project is built on top of the 7k Books with Metadata dataset.
[7k Books](https://www.kaggle.com/datasets/dylanjcastillo/7k-books-with-metadata)
The data set was cleaned and enriched to make it more useful for recommendations. The recomandation system uses a final curated dataset of ~5,200 books with:
- Book metadata (title, authors, publication year, ratings)
- Detailed descriptions
- Emotional sentiment scores
- Category classifications
- Book thumbnails 

## 🛠️ Technology Stack

- **Python 3.13**
- **Gradio**: Web interface framework
- **LangChain**: Document processing and vector search
- **Chroma**: Vector database for semantic search
- **Transformers**: Hugging Face models for emotion analysis and text classification
- **Sentence Transformers**: `all-MiniLM-L6-v2` for embeddings
- **Pandas & NumPy**: Data processing
- **Matplotlib & Seaborn**: Data visualization

## 📁 Project Structure

```
book-recommender/
├── assets/
│   └── demo_test.png                # Dashboard screenshot
├── gradio-dashboard.py              # Main application
├── data-exploration.ipynb           # Dataset analysis
├── sentiment-analysis.ipynb         # Emotion analysis pipeline
├── text-classification.ipynb        # Category classification
├── vector-search.ipynb              # Semantic search implementation
├── books_with_emotions.csv          # Final processed dataset
├── books_with_categories.csv        # Dataset with categories
├── books_cleaned.csv                # Cleaned dataset
├── tagged_description.txt           # Processed descriptions for vector search
├── cover-not-found.jpg              # Default book cover
├── requirements.txt                 # Python dependencies
├── README.md                        # Project documentation
└── venv/                           # Virtual environment (excluded from git)
    ├── bin/                        # Python executables
    ├── lib/                        # Installed packages
    └── [other venv files]
```

## 🚀 Quick Start

### Prerequisites

- Python 3.13+
- Virtual environment (recommended)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd book-recommender
   ```

2. **Create and activate virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install gradio langchain langchain-community langchain-chroma langchain-openai
   pip install transformers sentence-transformers chromadb
   pip install pandas numpy matplotlib seaborn
   pip install python-dotenv kagglehub tqdm
   ```

4. **Run the application**
   ```bash
   cd venv
   python gradio-dashboard.py
   ```

5. **Access the web interface**
   - Open your browser to the URL shown in the terminal (typically `http://127.0.0.1:7860`)

## 💡 How It Works

### 1. Data Processing Pipeline

The system processes books through several stages:

1. **Data Cleaning** (`data-exploration.ipynb`)
   - Removes books with missing descriptions
   - Filters books with at least 25 words in description
   - Handles missing metadata

2. **Category Classification** (`text-classification.ipynb`)
   - Uses zero-shot classification with BART model
   - Maps complex categories to simplified ones (Fiction, Nonfiction, Children's)
   - Achieves high accuracy in category prediction

3. **Emotion Analysis** (`sentiment-analysis.ipynb`)
   - Analyzes book descriptions sentence by sentence
   - Uses DistilRoBERTa emotion classification model
   - Extracts scores for emotions: happy, all/neutral, suprising, angry, suspensful, sad 

4. **Vector Search Setup** (`vector-search.ipynb`)
   - Creates embeddings using sentence transformers
   - Builds Chroma vector database for semantic search

### 2. Recommendation Algorithm

The recommendation system works in three steps:

1. **Semantic Search**: Finds 50 most similar books based on user query
2. **Category Filtering**: Filters results by selected category (if not "All")
3. **Emotion Sorting**: Sorts by emotional tone (if specified)

### 3. Web Interface

The Gradio dashboard provides:
- Text input for book descriptions
- Category dropdown (All, Fiction, Nonfiction, Children's Fiction, Children's Nonfiction)
- Emotional tone selector (All, Happy, Surprising, Angry, Suspenseful, Sad)
- Visual gallery with book covers and descriptions

## 🎯 Usage Examples

### Example Queries

- **"A story about forgiveness"** → Books with themes of redemption and forgiveness
- **"Children learning about nature"** → Educational children's books about the natural world
- **"Mystery thriller with suspense"** → Suspenseful mystery novels
- **"Historical fiction about war"** → Historical fiction with war themes

### Filtering Options

- **Category**: Narrow down to specific book types
- **Emotional Tone**: Find books that evoke specific emotions
- **Combined**: Use both filters for highly targeted recommendations

## 📈 Performance

- **Dataset Size**: ~5,200 books
- **Category Classification**: High accuracy using zero-shot learning
- **Emotion Analysis**: Comprehensive 7-emotion sentiment analysis
- **Search Speed**: Fast semantic search with vector embeddings
- **Interface**: Responsive web interface with real-time recommendations

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the project root (optional):
```
OPENAI_API_KEY=your_openai_key_here  # If using OpenAI embeddings instead of Hugging Face 
```

### Model Configuration

The system uses these pre-trained models:
- **Embeddings**: `sentence-transformers/all-MiniLM-L6-v2`
- **Emotion Analysis**: `j-hartmann/emotion-english-distilroberta-base`
- **Text Classification**: `facebook/bart-large-mnli`

## 📝 Development

### Running Individual Components

1. **Data Exploration**
   ```bash
   jupyter notebook data-exploration.ipynb
   ```

2. **Sentiment Analysis**
   ```bash
   jupyter notebook sentiment-analysis.ipynb
   ```

3. **Text Classification**
   ```bash
   jupyter notebook text-classification.ipynb
   ```

4. **Vector Search**
   ```bash
   jupyter notebook vector-search.ipynb
   ```

**Happy Reading! 📚**
