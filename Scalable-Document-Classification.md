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
* tf-idf
* hashing

# Possible Models 
NB, KNN, LR, random forest