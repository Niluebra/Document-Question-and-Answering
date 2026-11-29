# Document-Question-and-Answering
This repository contains a simple and effective document question and answering pipeline. the main goal is to extract text from a PDF document, process a user's question and retrieve the most most accurate answer based on the document context.
This project was primarily build for learning purposes to understand the fundamental steps of an NLP pipeline.
# How It Works
## 1.text extraction :
use PyPDF2 to read and extract text from given text.
## 2.text proccessing:
utilizes spacy(en_core_web_sm) for text cleaning, including lowercasing, tokenization, lemmatization and removing stopwords and puctuation.
## 3.document chunking:
split the large text into smaller chunk to make the retrieval process more efficient.
## 4.retrieval (TF-IDF & Cosine similarity):
uses scikit-learn's TfidfVectorizer to convert the text chunks and the user's query into vectors. it then calculates the cosine similarity between the query and all the chunks to find the <b>best matching context</b>.
## 5.answer generating (Hugging face):
passes the user's query and the best matching context to a pre trained transformer model (deepset/roberta-base-squad2) using the hugging face pipeline. the model extract the exact answer from the context.
# Installation & Usage
to run this, you need to install the required dependencies:
<br><br>pip install spacy numpy PyPDF2 torch scikit-learn transformers
<br>python  -m spacy download en_core_web_sm
<br><br><b>Note: in the current notebook version the PDF path and the question are prompted via input(). for automated testing, you can hardcore the file path and the query.</b>
# Tech Stack & Libraries
<b>Language:</b> Python
<br><b>NLP & ML:</b> spaCy, scikit-learn, pyTorch, Hugging face transformers
<br><b>PDF processing:</b> PyPDF2
<br><b>Data Handling:</b> NumPy
# Future Improvements
since the project uses a classic information retrieval method (TF-IDF), future iteration will focus on modern semantic search techniques:
1. Replacing TF-IDF with <b>word embeddings</b> (like Word2Vec or GloVe) or <b>sentence transformers</b> for better semantic understanding.
2. Implementing a vector database (like FAISS) for faster and more accurate chunk retreival.
3. Building a user interface using Streamlit or Gradio. 
