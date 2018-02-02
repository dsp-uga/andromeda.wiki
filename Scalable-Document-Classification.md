# Preprocessing
1. stopwords
2. stemming
3. punctuation

# Feature Extraction
* Bag-of-words
  Bag-of-words, or BOW for short, is a simple feature extraction method. It is a representation of text that describes the occurrence of words within a document. The reason why it is called "bag" of words is that it does not care about the order of words but only cares about whether the word appears in the document or not.
  
  For example, for the two text documents as below:
  ```
  (1) John likes to watch movies. Mary likes movies too.
  (2) John also likes to watch football games.
  ```
  Based on the text documents, a list of distinct word is created.
  ```
  [
    "John",
    "likes",
    "to",
    "watch",
    "movies",
    "Mary",
    "too",
    "also",
    "football",
    "games"
  ]
  ```
  From here, document vectors could be created according to each word count in each document. In this case, vectors will look like:
  ```
  (1) [1, 2, 1, 1, 2, 1, 1, 0, 0, 0]
  (2) [1, 1, 1, 1, 0, 0, 0, 1, 1, 1]
  ```
* TF-IDF
  There's a problem with simple bag-of-words model that words appearing very frequently start to dominate in the document with large score. However, such words may not contain as much “informational content” to the model.

  TF-IDF is able to rescale the frequency of words by how often each of them appear in all documents. This could potentially weaken or solve the problem stated above.

  TF-IDF is short for Term Frequency – Inverse Document Frequency, or TF-IDF, where:
  ```
  Term Frequency: is a scoring of the frequency of the word in the current document.
  Inverse Document Frequency: is a scoring of how rare the word is across documents.
  
  IDF is calculated by log(N/n_t) 
  (where N is the number of documents
         nt is the number of documents the specific word t appears in)
  ```
  The scores are a weighting where not all words are equally as important or interesting.

The scores have the effect of highlighting words that are distinct (contain useful information) in a given document.
* hashing

# Possible Models 
NB, KNN, LR, random forest