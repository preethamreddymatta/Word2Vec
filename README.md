# Word2Vec

# NLP Word2Vec Implementation using Gensim

This repository demonstrates the fundamentals of Word2Vec embeddings using the pre-trained Google News Word2Vec model available through the Gensim library. The notebook explores word vector representations, semantic similarity, and vector arithmetic operations that showcase how Word2Vec captures relationships between words.

## Project Overview

Word2Vec is a popular Natural Language Processing (NLP) technique that converts words into dense numerical vectors while preserving semantic meaning. Words with similar meanings tend to have similar vector representations.

### In this notebook, we:

Load the pre-trained Google News Word2Vec model
Explore word embeddings
Calculate word similarities
Find semantically related words
Perform vector arithmetic on word embeddings
Understand how Word2Vec captures linguistic relationships
#### 🛠️ Technologies Used
Python
Gensim
Word2Vec
Google News Pre-trained Embeddings
Jupyter Notebook
📂 Project Structure
├── NLP_WORD2VEC.ipynb
├── README.md
🚀 Installation

#### Clone the repository:

git clone https://github.com/yourusername/NLP-Word2Vec.git
cd NLP-Word2Vec

#### Install the required package:

pip install gensim
📖 Usage

#### Open the notebook:

jupyter notebook NLP_WORD2VEC.ipynb

#### Run all cells to:

Load the pre-trained Google News Word2Vec model.
Retrieve word vectors.
Compute similarity scores.
Find related words.
Perform vector arithmetic operations.
#### 🔍 Key Concepts Demonstrated
1. Word Embeddings

Retrieve vector representations of words:

wv['King']
2. Vector Dimensions

Check embedding size:

vec_king.size

Output:

300

The Google News model represents each word using a 300-dimensional vector.

3. Similar Words

Find words that are semantically similar:

wv.most_similar('King')
4. Similarity Measurement

Calculate cosine similarity between words:

wv.similarity('man', 'king')
5. Word Analogies

Perform vector arithmetic:

vec = wv['king'] - wv['man'] + wv['woman']
wv.most_similar([vec])

#### Expected result:

Queen

This demonstrates that Word2Vec captures meaningful semantic relationships.

#### 📊 Learning Outcomes

After completing this notebook, you will understand:

How Word2Vec generates dense word representations
The concept of embedding dimensions
Semantic similarity between words
Cosine similarity in NLP
Word analogy and vector arithmetic
Using pre-trained embeddings with Gensim
### 🎯 Applications of Word2Vec
Sentiment Analysis
Spam Detection
Text Classification
Recommendation Systems
Search Engines
Chatbots
Information Retrieval
Document Clustering
