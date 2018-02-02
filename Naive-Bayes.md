# Theory

## Conditional Probability

## Bayes Theorem

## Naive Bayes Classifier

Naive Bayes classifier is a probabilistic classifier based on applying Bayes' Theorem of conditional probabilities with strong independence (naive) assumptions between each feature.

Naive Bayes is a technique for constructing classifiers: models that assign class labels to problem instances, represented as vectors of feature values, where the class labels are drawn from some finite set. It is a family of algorithms based on the principle of Bayes Theorem: all naive Bayes classifiers assume that the value of a particular feature is independent of the value of any other feature, given the class variable.

Naive Bayes classifiers can be trained very efficiently in a supervised learning setting. In many practical applications, parameter estimation for naive Bayes models uses the method of maximum likelihood. That is to say, one can work with the naive Bayes model without accepting Bayesian probability or using any Bayesian methods. Despite the naive design and oversimplified assumptions, naive Bayes classifiers have worked quite well in many complex real-world situations. An advantage of naive Bayes is that it only requires a small number of training data to estimate the parameters necessary for classification.

### Method

Based on Bayes theorem, the conditional probabilities of class <img src="https://latex.codecogs.com/gif.latex?y_k" title="y_k" />, given the data <img src="https://latex.codecogs.com/gif.latex?\vec{x}" title="\vec{x}" /> can be written as follows:

<br>

<img src="https://latex.codecogs.com/gif.latex?P(Y&space;=&space;y_k|X&space;=&space;\vec{x})&space;=&space;\frac{P(Y&space;=&space;y_k)P(X=\vec{x}|Y=y_k)}{P(X=\vec{x})}" title="P(Y = y_k|X = \vec{x}) = \frac{P(Y = y_k)P(X=\vec{x}|Y=y_k)}{P(X=\vec{x})}" />

<br>
<br>

where:

  * <img src="https://latex.codecogs.com/gif.latex?X" title="X" />: the data matrix, <img src="https://latex.codecogs.com/gif.latex?n&space;\times&space;d" title="n \times d" /> matrix

     (<img src="https://latex.codecogs.com/gif.latex?n" title="n" /></a> instances, each with <img src="https://latex.codecogs.com/gif.latex?d" title="d" /> dimensions (features), each belongs to one of <img src="https://latex.codecogs.com/gif.latex?k" title="k" /> possible classes (levels)
  * <img src="https://latex.codecogs.com/gif.latex?\vec{x}&space;=&space;\{x_1,&space;x_2,&space;...&space;,&space;x_d\}&space;\in&space;X" title="\vec{x} = \{x_1, x_2, ... , x_d\} \in X" />: <img src="https://latex.codecogs.com/gif.latex?\vec{x}&space;\in&space;X" title="\vec{x} \in X" />, an instance in the data
  * <img src="https://latex.codecogs.com/gif.latex?Y" title="Y" />: the label vector, <img src="https://latex.codecogs.com/gif.latex?n&space;\times&space;1" title="n \times 1" /> vector
  * <img src="https://latex.codecogs.com/gif.latex?y_k" title="y_k" />: label for level <img src="https://latex.codecogs.com/gif.latex?k" title="k" />

<br>


However, in practice, it is intractable to deal with joint probabilities, especially when the dimensionality of the data <img src="https://latex.codecogs.com/gif.latex?\vec{x}" title="\vec{x}" /> is extremely high. (That is to say, <img src="https://latex.codecogs.com/gif.latex?d" title="d" /> is greatly large.)

Hence, "**naive**" Bayes assumes that each word conditionally independent of the others, given the label <img src="https://latex.codecogs.com/gif.latex?y_k" title="y_k" />. Therefore, the conditional probabilities of each word, given the label <img src="https://latex.codecogs.com/gif.latex?y_k" title="y_k" />, will not be affected by other words: <img src="https://latex.codecogs.com/gif.latex?P(x_i|Y&space;=&space;y_k,&space;\vec{x})&space;=&space;P(x_i|Y=y_k)" title="P(x_i|Y = y_k, \vec{x}) = P(x_i|Y=y_k)" />. Then the original problem above will be:

<br>

<img src="https://latex.codecogs.com/gif.latex?P(Y&space;=&space;y_k|X=\vec{x})&space;=&space;\frac{P(Y&space;=&space;y_k)\prod^d_i{&space;P(x_i|Y=y_k)}&space;}{P(X=\vec{x})}&space;\propto&space;P(Y&space;=&space;y_k)\prod^d_i{&space;P(x_i|Y=y_k)}" title="P(Y = y_k|X=\vec{x}) = \frac{P(Y = y_k)\prod^d_i{ P(x_i|Y=y_k)} }{P(X=\vec{x})} \propto P(Y = y_k)\prod^d_i{ P(x_i|Y=y_k)}" />

<br>
<br>

where:

  * <img src="https://latex.codecogs.com/gif.latex?X" title="X" />: the data matrix, <img src="https://latex.codecogs.com/gif.latex?n&space;\times&space;d" title="n \times d" /> matrix

     (<img src="https://latex.codecogs.com/gif.latex?n" title="n" /></a> instances, each with <img src="https://latex.codecogs.com/gif.latex?d" title="d" /> dimensions (features), each belongs to one of <img src="https://latex.codecogs.com/gif.latex?k" title="k" /> possible classes (levels)
  * <img src="https://latex.codecogs.com/gif.latex?\vec{x}&space;=&space;\{x_1,&space;x_2,&space;...&space;,&space;x_d\}&space;\in&space;X" title="\vec{x} = \{x_1, x_2, ... , x_d\} \in X" />: <img src="https://latex.codecogs.com/gif.latex?\vec{x}&space;\in&space;X" title="\vec{x} \in X" />, an instance in the data
  * <img src="https://latex.codecogs.com/gif.latex?x_i" title="x_i" />: value for feature <img src="https://latex.codecogs.com/gif.latex?i" title="i" />, <img src="https://latex.codecogs.com/gif.latex?i&space;=&space;1,&space;2,&space;...,&space;d" title="i = 1, 2, ..., d" />
  * <img src="https://latex.codecogs.com/gif.latex?Y" title="Y" />: the label vector, <img src="https://latex.codecogs.com/gif.latex?n&space;\times&space;1" title="n \times 1" /> vector
  * <img src="https://latex.codecogs.com/gif.latex?y_k" title="y_k" />: label for level <img src="https://latex.codecogs.com/gif.latex?k" title="k" />

<br>

Since the denominator is the same across all documents, we can effectively ignore it as a constant, thereby giving us a decision: We can compute the probability for each label <img src="https://latex.codecogs.com/gif.latex?y_k" title="y_k" />, then perform the classification and return the label with the highest probability as our prediction, which is obtaining <img src="https://latex.codecogs.com/gif.latex?\hat{y}" title="\hat{y}" /> as follows:

<br>

<img src="https://latex.codecogs.com/gif.latex?\hat{y}&space;=&space;\text{argmax}_{k\in1,&space;...,&space;K}P(Y=y_k)\prod^d_i{P(x_i|Y=y_k)}" title="\hat{y} = \text{argmax}_{k\in1, ..., K}P(Y=y_k)\prod^d_i{P(x_i|Y=y_k)}" />

<br>
<br>

# NB in Document Classification

In the document classification, we are curious about: "__*What is the probability of the document class, given the document itself?*__" If we are using individual word counts as features, then consider a document as a single instance <img src="https://latex.codecogs.com/gif.latex?\vec{x}" title="\vec{x}" /> with <img src="https://latex.codecogs.com/gif.latex?d" title="d" /> features, where <img src="https://latex.codecogs.com/gif.latex?d" title="d" /> is the number of unique words across all the vocabulary. Conditional independence in naive Bayes imposes the bag-of-words model, where word order does not matter, only word frequency.

Then, the word probabilities can be computed with simple term frequencies. Specifically, the probability of a particular word given a label <img src="https://latex.codecogs.com/gif.latex?y_k" title="y_k" />, <img src="https://latex.codecogs.com/gif.latex?P(x_i|Y=y_k)" title="P(x_i|Y=y_k)" />, is the frequency that word appears in documents of label <img src="https://latex.codecogs.com/gif.latex?y_k" title="y_k" /> divided by the total frequency that word appears in all documents.

# Drawbacks

The conditional independence assumption of naive Bayes is so critical: it substantially reduces the number of required estimated parameters. It works well in practice, however, it has some important drawbacks to be aware of:

1. Not Conditionally Independent

    In practice, replicates are common in the data, which are clearly dependent entities, but naive Bayes will treat them as independent to each other, given the class label.

2. Continuous Attributes

    In most data, including document classification, are not boolean. Rather, they are continuous. We can fairly modify Naive Bayes to Gaussian Naive Bayes, where attributes are i.i.d. Gaussian, but then we assume our data are Gaussian, which may not be true in practice.

3. Observed data in testing but not training

    In document classification, the parameters in training the naive Bayes classifier consists of word counting. However, when a word <img src="https://latex.codecogs.com/gif.latex?X_i" title="X_i" /> are in a testing set but not in training set, the corresponding probability <img src="https://latex.codecogs.com/gif.latex?P(X_i|Y)" title="P(X_i|Y)" /> will be 0 by default. The problem is, computing <img src="https://latex.codecogs.com/gif.latex?P(X_1|Y)P(X_2|Y)...P(X_n|Y)" title="P(X_1|Y)P(X_2|Y)...P(X_n|Y)" /> for a document with a single probabilty of 0 will result in a 0 for entire statement.

# Optimization

## Laplace Smoothing

### Introduction

### Pseudocount

### Application

  * Classification
  * Bag-of-words Model

## Regularization
