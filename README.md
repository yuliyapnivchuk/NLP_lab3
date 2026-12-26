## Assignment Objective:

Learn natural language processing (NLP) techniques and gain practical experience working with NER, sentiment analysis, text similarity search, and keyword extraction tasks.

The laboratory work is to be completed using Python and libraries such as Transformers, spaCy, and other NLP tools.

## Data Preparation:

1. Download and extract the IMDb movie review dataset.
2. Perform text preprocessing (at your discretion).

## NLP Tasks:

### 1. Named Entity Recognition (NER):

Use the spaCy library or a model from Transformers to perform Named Entity Recognition (NER). Identify named entities (e.g., names, locations, organizations) in the texts.

**Task:** Select 20 different reviews from the IMDb dataset and perform NER on them. Display the identified named entities and their types.

### 2. Sentiment Analysis:

Use a pipeline from the Transformers library to analyze the sentiment of the text (positive or negative review).

**Task:** Perform sentiment analysis on 50 different reviews from the IMDb dataset. Display the results in the following format: review text, predicted sentiment (positive/negative), and model confidence.

### 3. Similarity Search:

Use a SentenceTransformer model to find reviews with similar meanings. Use cosine similarity to compare text embeddings.

**Task:** Select 2 positive and 2 negative reviews from the IMDb dataset, convert them into vectors using a SentenceTransformer model, and find the 5 most similar reviews for each one. Display these reviews along with their similarity scores.

**Additional task:** Check the sentiment of the reviews identified as similar. Does their sentiment match the sentiment of the original review?

[SentenceTransformers Documentation](https://sbert.net/)

### 4. Keyword Search (Keyword Extraction):

Use KeyBERT or any other method to extract keywords from the text.

**Task:** Extract the main keywords from the reviews selected in the previous task. Explain why these particular words are considered important keywords.

### 5. Text Summarization:

Use a pipeline from Transformers to generate a short summary for each review that is longer than the average review length in the dataset.

## Conclusions:

At the end of the lab assignment, please describe which models you chose for each task and explain why you selected them.

You can choose models from either spaCy or the [Hugging Face Hub](https://huggingface.co/models).
