# Preprocessing
1. stopwords
2. stemming
3. punctuation

# Feature Extraction
* Bag-of-words
  Bag-of-words, or BOW for short, is a simple feature extraction method. It is a representation of text that describes the occurrence of words within a document. The reason why it is called "bag" of words is that it does not care about the order of words but only cares about whether the word appears in the document or not.
  For example, for the two text documents as below:
  ```
  (1) John also likes to watch football games.
  (2) John likes to watch movies. Mary likes movies too.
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

* tf-idf
* hashing

# Possible Models 
NB, KNN, LR, random forest