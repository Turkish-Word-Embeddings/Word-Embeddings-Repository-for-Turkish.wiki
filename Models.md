# Word2Vec
* Papers
   * [Efficient Estimation of Word Representations in Vector Space](https://arxiv.org/pdf/1301.3781.pdf)
   * [Distributed Representations of Words and Phrases and their Compositionality](https://arxiv.org/pdf/1310.4546.pdf)
   * [Linguistic Features in Turkish Word Representations](https://www.cmpe.boun.edu.tr/~onurgu/publication/gungor-2017-linguistic/gungor-2017-linguistic.pdf)
   * [Intrinsic and Extrinsic Evaluation of Word Embedding Models](https://www.cmpe.boun.edu.tr/~gungort/papers/Intrinsic%20and%20Extrinsic%20Evaluation%20of%20Word%20Embedding%20Models.pdf)
* Implementation
   * [Gensim Word2Vec](https://radimrehurek.com/gensim/models/word2vec.html)
   * [Turkish Word2Vec](https://github.com/akoksal/Turkish-Word2Vec)

# GloVe (Global Vectors)

- [Paper](https://nlp.stanford.edu/pubs/glove.pdf)
- [Paper explanations (unofficial)](https://towardsdatascience.com/glove-research-paper-clearly-explained-7d2c3641b8a6#:~:text=Local%20Context%20Window%20Based%20Methods%3A&text=In%20Skip%2Dgram%2C%20the%20objective,context%20words(surrounding%20words).)
- [Github Repository](https://github.com/stanfordnlp/GloVe)
- [Türkçe GloVe - Repository for Turkish GloVe Word Embeddings](https://github.com/inzva/Turkish-GloVe)
- [glove-python](https://github.com/maciejkula/glove-python): Contains a script for processing a corpus and calculating similarity

# FastText
* Papers
   * [Enriching Word Vectors with Subword Information](https://arxiv.org/pdf/1607.04606.pdf)
* [Gensim FastText](https://radimrehurek.com/gensim/models/fasttext.html)
* [Reference Turkish Word Embeddings](https://fasttext.cc/docs/en/crawl-vectors.html)


# BERT (Bidirectional Encoder Representations from Transformers)

- [Github Repository](https://github.com/google-research/bert): Contains a guide for finetuning, "BERT FineTuning with Cloud TPUs" (There is a pretrained multilingual model, probably we will fine tune that.).
   - [Fine-tuning a BERT Model](https://www.tensorflow.org/tfmodels/nlp/fine_tune_bert): TensorFlow tutorial for fine-tuning a BERT model.
- [turkish-bert](https://github.com/stefan-it/turkish-bert): BERT models trained with Turkish corpus. Maybe we can fine tune these models.
- [Train BERT From Scratch](https://towardsdatascience.com/how-to-train-a-bert-model-from-scratch-72cfce554fc6): A guide on how to train a BERT model from scratch.

# ELMo (Embeddings from Language Models)
* Papers
   * [Deep contextualized word representations](https://arxiv.org/pdf/1802.05365.pdf)
* [ELMo TensorFlow](https://github.com/allenai/bilm-tf)
* [ELMo PyTorch](https://github.com/allenai/allennlp/blob/main/allennlp/modules/elmo.py)
* [PyTorch Implementation Wrapper](https://github.com/HIT-SCIR/ELMoForManyLangs)