In our project, we will focus on analogy and similarity tasks. A collection of tasks can be found in [4].

In order to understand the tasks, one shall first understand the vector offset method.

# The Vector Offset Method

Each relationship is characterized by a relation-specific vector offset in the vector space word representations. all pairs of words sharing a particular relation are related by the same constant offset. [1]

# Tasks

## Analogy Task

Consider the questions of the form “a is to b as c is to ___”. Given a:b, we search for d in c:d. This is done by subtracting the vector of b from a and adding the resulting vector to c. Then you search the words in your embedding to find the word closest to the result in terms of [cosine distance](https://en.wikipedia.org/wiki/Cosine_similarity) [1]

## Similarity

In a nutshell: Rating the relation similarity between one word pair with others.

Given two pairs of words, A:B and C:D, determine the degree to which the semantic relations between A and B are similar to those between C and D [2]. Here is why this task matters: Consider the following word pairs:
- dog:bark
- cat:meow
- car:vroom

These three X:Y pairs are all instances of the semantic relation ENTITY:SOUND. But notice that dog:bark is more similar to cat:meow than car:vroom. The discrete classification ENTITY:SOUND drops this information. With the similarity task, we focus on measuring the degree of relational similarity. [3]

## References

- [1] [Linguistic Regularities in Continuous Space Word Representations
](https://aclanthology.org/N13-1090.pdf)
- [2] [SemEval 2012 Task2](https://sites.google.com/site/semeval2012task2/home?authuser=0)
- [3] [Measuring Degrees of Relational Similarity:
SemEval-3 Task Proposal](https://drive.google.com/file/d/0BzcZKTSeYL8VWHZFZkh5LVIydkk/view?resourcekey=0-0DjkRLohlaoHCSFccu8D7A)
- [4] [SemEval Portal](https://aclweb.org/aclwiki/index.php?title=SemEval_Portal#Tasks_in_Semantic_Evaluation)