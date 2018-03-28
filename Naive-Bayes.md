# Theory

## Conditional Probability

In probability theory, the conditional probability of an event B is the probability that the event will occur, given the knowledge that an event A has already occurred. <img src="https://latex.codecogs.com/gif.latex?P(B|A)" title="P(B|A)" /> is the notation for the conditional probability of event B, given event A.
If events A and B are not independent, then the probability of the intersection of A and B (the probability that both events occur) is defined by <img src="https://latex.codecogs.com/gif.latex?P(A\cap&space;B)&space;=&space;P(A)P(B|A)" title="P(A\cap B) = P(A)P(B|A)" />. That is to say, by this definition, we can derive the conditional probability <img src="https://latex.codecogs.com/gif.latex?P(B|A)" title="P(B|A)" /> is as follows: (assumes the probability of event A occur <img src="https://latex.codecogs.com/gif.latex?P(A)" title="P(A)" /> is greater than 0)

<p align = "center">

<img src="https://latex.codecogs.com/gif.latex?P(B|A)&space;=&space;\frac{P(A\cap&space;B)}{P(A)}" title="P(B|A) = \frac{P(A\cap B)}{P(A)}" />

</p>

For the probability of the intersection of three events A, B, and C, we can follow the definition above and express as <img src="https://latex.codecogs.com/gif.latex?P(A\cap&space;B\cap&space;C)&space;=&space;P(A)P(B|A)P(C|A\cap&space;B)" title="P(A\cap B\cap C) = P(A)P(B|A)P(C|A\cap B)" />.

## Bayes Theorem

According to the conditional probability definition, Bayes theorem describes the probability of an event, based on prior knowledge of conditions that might be related to the event. Bayes theorem is stated mathematically as follows:

<p align = "center">

<img src="https://latex.codecogs.com/gif.latex?P(B|A)&space;=&space;\frac{P(A|B)P(B)}{P(A)}" title="P(B|A) = \frac{P(A|B)P(B)}{P(A)}" />

</p>

where A and B are events and <img src="https://latex.codecogs.com/gif.latex?P(A)" title="P(A)" /> is greater than 0.

- <img src="https://latex.codecogs.com/gif.latex?P(B|A)" title="P(B|A)" /> is the conditional probability as above: the probability of event B occurs, given event A has already occurred.
- <img src="https://latex.codecogs.com/gif.latex?P(A|B)" title="P(A|B)" /> is the probability of event A occurs, given event B has already occurred.
- <img src="https://latex.codecogs.com/gif.latex?P(A)" title="P(A)" /> and <img src="https://latex.codecogs.com/gif.latex?P(B)" title="P(B)" /> are the marginal probabilities of event A and event B.

The theorem is based on stating the probability of event A is the sum of the conditional probabilities of event A given that event B has or has not occurred, which can be expressed as follows:

<p align = "center">
<img src="https://latex.codecogs.com/gif.latex?P(A)&space;=&space;P(A|B)P(B)&space;&plus;&space;P(A|B^c)P(B^c)" title="P(A) = P(A|B)P(B) + P(A|B^c)P(B^c)" />
</p>

If event A and event B are independent, then:

<p align = "center">
<img src="https://latex.codecogs.com/gif.latex?P(A)P(B)&space;&plus;&space;P(A)P(B^c)&space;=&space;P(A)(P(B)&plus;P(B^c))&space;=&space;P(A)(1)&space;=&space;P(A)" title="P(A)P(B) + P(A)P(B^c) = P(A)(P(B)+P(B^c)) = P(A)(1) = P(A)" />
</p>

Therefore, the Bayes theorem can also be written as the following equation:

<p align = "center">

<img src="https://latex.codecogs.com/gif.latex?P(B|A)&space;=&space;\frac{P(A|B)P(B)}{P(A|B)P(B)&plus;P(A|B^c)P(B^c)}" title="P(B|A) = \frac{P(A|B)P(B)}{P(A|B)P(B)+P(A|B^c)P(B^c)}" />

<br>

<img src="https://latex.codecogs.com/gif.latex?\Rightarrow&space;P(B_i|A)&space;=&space;\frac{P(B|A_i)P(A_i)}{\sum_jP(B|A_j)P(A_j)&space;}" title="\Rightarrow P(B_i|A) = \frac{P(B|A_i)P(A_i)}{\sum_jP(B|A_j)P(A_j) }" />

</p>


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

For example, to obtain the class of label with largest probabilities, we will have to calculate the following two probabilities for each label:

- <img src="https://latex.codecogs.com/gif.latex?P(x_i|Y=y_k)&space;=&space;P(\text{word}_i|\text{label}_k)&space;=&space;\frac{\text{count}_i}{\text{total-count}_k}" title="P(x_i|Y=y_k) = P(\text{word}_i|\text{label}_k) = \frac{\text{count}_i}{\text{total-count}_k}" />

  The conditional probability of word i, given label k, is the same as the word count of word i in label k divided by the total word count in label k.

<br>

- <img src="https://latex.codecogs.com/gif.latex?P(Y=y_k)&space;=&space;P(\text{label}_k)&space;=&space;\frac{\text{document-number}_k}{\text{total-document-number}_k}" title="P(Y=y_k) = P(\text{label}_k) = \frac{\text{document-number}_k}{\text{total-document-number}_k}" />

  The prior probability of label k is the same as the number of documents in label k divided by the total numbers of documents in the whole training set.

Since many probabilities are multiplied, this can result in a floating point underflow. It is therefore better to perform the computation by adding logarithms transformation to the probabilities. The multiplication of the probabilities will become the summation of log-probabilities. The class with the highest log probability score is still the most probable.

Notice that if there is a word j in training data but not in testing data, the count of the word j will be 0, and the conditional probability of the word j, given label k, will be 0. Based on the equation above, the product of all probability will be 0. Since we can not always include all the words both in the training data and testing data, the problem of word count 0 will be solved by [Laplace Smoothing](https://github.com/dsp-uga/team-andromeda-p1/wiki/Naive-Bayes#laplace-smoothing).



# Drawbacks

The conditional independence assumption of naive Bayes is so critical: it substantially reduces the number of required estimated parameters. It works well in practice, however, it has some important drawbacks to be aware of:

1. **Not Conditionally Independent**

    In practice, replicates are common in the data, which are clearly dependent entities, but naive Bayes will treat them as independent to each other, given the class label.

2. **Continuous Attributes**

    In most data, including document classification, are not boolean. Rather, they are continuous. We can fairly modify Naive Bayes to Gaussian Naive Bayes, where attributes are i.i.d. Gaussian, but then we assume our data are Gaussian, which may not be true in practice.

3. **Observed data in testing but not training**

    In document classification, the parameters in training the naive Bayes classifier consists of word counting. However, when a word <img src="https://latex.codecogs.com/gif.latex?X_i" title="X_i" /> are in a testing set but not in training set, the corresponding probability <img src="https://latex.codecogs.com/gif.latex?P(X_i|Y)" title="P(X_i|Y)" /> will be 0 by default. The problem is, computing <img src="https://latex.codecogs.com/gif.latex?P(X_1|Y)P(X_2|Y)...P(X_n|Y)" title="P(X_1|Y)P(X_2|Y)...P(X_n|Y)" /> for a document with a single probabilty of 0 will result in a 0 for entire statement.

# Optimization

## Laplace Smoothing

Laplace Smoothing is also called additive smoothing or Lidstone smoothing (but it's different as Laplacian smoothing), which is a technique used to smooth categorical data.

In Naive Bayes document classifier, Laplace smoothing is used to fix the problem of zero word count. For those words in the training data but not in the testing data, Laplace smoothing can solve the problem of 0 conditional probability as follows:

<p align = "center">
<img src="https://latex.codecogs.com/gif.latex?P(\text{word}_i|\text{label}_k)=\frac{\text{count}_i&plus;1}{\text{total-count}_k&plus;V}" title="P(\text{word}_i|\text{label}_k)=\frac{\text{count}_i+1}{\text{total-count}_k+V}" />
</p>

Therefore, when the word count is zero, the nominator will be 1 instead of 0, then the conditional probability will not be 0 either. V in the denominator is the distinct words number of the whole training data. We implemented Laplace smoothing to all the conditional probabilities in our Naive Bayes classifier.

## Citation

[1] [Conditional Porbability - Yale University, Department of Statistics](http://www.stat.yale.edu/Courses/1997-98/101/condprob.htm)

[2] [Bayes Theorem - Wikipedia](https://en.wikipedia.org/wiki/Bayes%27_theorem)

[3] [Naive Bayes Text Classification - Stanford University](https://nlp.stanford.edu/IR-book/html/htmledition/naive-bayes-text-classification-1.html)

# Vectors, Mode, Classes
